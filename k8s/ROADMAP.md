# ssurak 쿠버네티스 → AWS 자동배포 학습 로드맵

> 단일 NestJS 서비스(ssurak)를 로컬 쿠버네티스에 올리고,
> 최종적으로 AWS(ECR + EKS)에서 `git push` 만으로 자동 배포되게 만드는 과정.
> **MSA로 바꿀 필요 없다.** 단일 서비스 그대로 진행한다.

## Kubernetes / 배포 학습

ssurak를 로컬 쿠버네티스 → AWS(ECR/EKS) 자동배포로 올리는 단계별 로드맵과
매니페스트는 [`k8s/`](k8s/) 폴더에 있다. 상세 단계는 [`k8s/ROADMAP.md`](k8s/ROADMAP.md) 참고.

- `kubectl apply -f k8s/` 로 전체 배포 (namespace → config → mysql/redis → ssurak 순)
- 이미지 빌드: `docker build -t ssurak:local --target prod -f apps/ssurak/Dockerfile .`
- 빠른 접속 확인: `kubectl port-forward -n spaceorder svc/ssurak 8080:80` → `curl localhost:8080/`

## 이 폴더의 파일 구조와 명명 규칙

쿠버네티스 매니페스트는 "한 리소스(또는 한 컴포넌트) = 한 YAML 파일"이 표준이다.
폴더는 보통 `k8s/`, `manifests/`, `deploy/` 중 하나를 쓴다. (여기선 `k8s/`)
파일명 앞 **숫자 접두사**는 `kubectl apply -f k8s/` 시 **알파벳 순서로 적용**되는 걸 이용해
의존성 순서(네임스페이스 → 설정 → DB → 앱)를 보장하기 위한 관례다.

| 파일                | 리소스                | 역할                                   |
| ------------------- | --------------------- | -------------------------------------- |
| `00-namespace.yaml` | Namespace             | 리소스를 담는 논리적 공간 `spaceorder` |
| `01-configmap.yaml` | ConfigMap             | 비밀 아닌 환경변수 (포트, 호스트명 등) |
| `02-secret.yaml`    | Secret                | 비밀번호·토큰 (DB/JWT/Redis)           |
| `10-mysql.yaml`     | StatefulSet + Service | MySQL (영속 데이터 → StatefulSet)      |
| `11-redis.yaml`     | Deployment + Service  | Redis (socket.io 어댑터에 필수)        |
| `20-ssurak.yaml`    | Deployment + Service  | NestJS 앱 본체                         |
| `21-ingress.yaml`   | Ingress               | 외부 HTTP 라우팅 (선택)                |

> 더 큰 규모가 되면 `Helm 차트`(today/infra 방식)나 `Kustomize`(base/overlays)로
> 환경별(dev/stg/prod) 분리를 한다. → 3단계 참고.

---

## 핵심 객체 5개만 먼저 이해하기

| 객체                 | 한 줄 정의                             | 비유                 |
| -------------------- | -------------------------------------- | -------------------- |
| **Pod**              | 컨테이너 1개+ 를 감싼 최소 실행 단위   | 실행 중인 컨테이너   |
| **Deployment**       | Pod를 N개 유지·재시작·무중단 교체      | 컨테이너 관리 매니저 |
| **Service**          | 여러 Pod 앞의 고정 IP/DNS + 로드밸런싱 | 내부 로드밸런서      |
| **ConfigMap/Secret** | 환경변수·비밀값 주입                   | `.env` 파일          |
| **Ingress**          | 외부 HTTP → 내부 Service 라우팅        | nginx 리버스프록시   |

---

## 1단계 — 로컬 클러스터에 앱 띄우기 (가장 중요, 여기 시간 투자)

> 목표: ssurak + MySQL + Redis 를 로컬 k8s에 올리고 health 엔드포인트 확인.

### 1-1. 클러스터 준비 확인

```bash
kubectl get nodes      # docker-desktop  Ready  control-plane  ✅ (이미 완료)
kubectl config current-context   # docker-desktop 인지 확인
```

### 1-2. 앱 이미지 빌드 (로컬 docker 데몬에 직접)

docker-desktop의 쿠버네티스는 로컬 docker 이미지를 그대로 본다(레지스트리 불필요).
프로젝트 루트(`space-order/`)에서:

```bash
docker build -t ssurak:local --target prod -f apps/ssurak/Dockerfile .
```

> `--target prod` = 프로덕션 스테이지(`node dist/main`). 매니페스트의
> `image: ssurak:local`, `imagePullPolicy: IfNotPresent` 와 짝을 이룬다.

### 1-3. 시크릿 값 채우기

`k8s/02-secret.yaml` 의 `_change_me` 값들을 실제 값으로 바꾼다(로컬 학습용 아무 값).
`DATABASE_URL` 의 비밀번호가 `DB_PASSWORD` 와 일치해야 한다.

### 1-4. 전체 적용

```bash
kubectl apply -f k8s/
```

### 1-5. 상태 확인 (가장 많이 쓰는 명령들)

```bash
kubectl get pods -n spaceorder            # 전체 Pod 상태 (READY 1/1, Running 목표)
kubectl get pods -n spaceorder -w         # 실시간 변화 관찰 (-w = watch)
kubectl logs -n spaceorder deploy/ssurak -f      # 앱 로그 (-f = follow)
kubectl describe pod -n spaceorder <pod명>          # 문제 진단 (이벤트 확인)
```

> Pod가 안 뜨면 보통: 이미지 못 찾음(`ErrImagePull`) → 1-2 빌드 확인,
> 또는 Redis/DB 미준비로 앱이 죽고 재시작(`CrashLoopBackOff`) → logs 확인.

### 1-6. DB 마이그레이션 (최초 1회)

프로덕션 이미지에는 prisma 스키마가 없으므로, 로컬에선 MySQL 포트를 당겨서
호스트에서 마이그레이션을 돌리는 게 가장 간단하다.

```bash
# 터미널 A: MySQL을 로컬 3306으로 포워딩
kubectl port-forward -n spaceorder svc/mysql 3306:3306

# 터미널 B: 호스트에서 마이그레이션 (DATABASE_URL은 localhost로)
DATABASE_URL="mysql://spaceorder:spaceorderpw_change_me@localhost:3306/spaceorder" \
  pnpm --filter=@spaceorder/db exec prisma migrate deploy
```

### 1-7. 앱 접속 확인 (port-forward 방식 = 가장 빠름)

```bash
kubectl port-forward -n spaceorder svc/ssurak 8080:80
# 다른 터미널 또는 브라우저에서:
curl http://localhost:8080/         # {"status":"ok","timestamp":...}
# http://localhost:8080/docs        # Swagger
```

✅ 여기까지 되면 "컨테이너를 쿠버네티스로 운영"하는 기본은 끝.

---

## 2단계 — 운영 감각 익히기 (개념 체화)

같은 매니페스트로 아래를 실험해본다(코드 수정 없이 동작 관찰):

```bash
# 스케일: Pod를 3개로 늘렸다가 되돌리기
kubectl scale -n spaceorder deploy/ssurak --replicas=3
kubectl get pods -n spaceorder        # 3개로 늘어남, Service가 자동 분산

# 자가복구: Pod 하나를 강제로 죽여보기 → Deployment가 즉시 새로 띄움
kubectl delete pod -n spaceorder <ssurak-pod명>

# 롤링 업데이트: 이미지 새로 빌드 후 재배포 → 무중단 교체 관찰
docker build -t ssurak:local --target prod -f apps/ssurak/Dockerfile .
kubectl rollout restart -n spaceorder deploy/ssurak
kubectl rollout status  -n spaceorder deploy/ssurak
```

(선택) Ingress Controller 설치해서 도메인으로 접속:

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/cloud/deploy.yaml
# /etc/hosts 에  127.0.0.1 ssurak.localhost  추가 후
kubectl apply -f k8s/21-ingress.yaml
# http://ssurak.localhost 접속
```

---

## 3단계 — Helm으로 패키징 (today/infra `charts/tracker` 따라하기)

> 목표: 지금 `k8s/`의 하드코딩된 **ssurak 앱 매니페스트(20·21번)** 를 Helm 차트로 바꿔
> dev/prod 환경을 values 파일로 분리한다. **네임스페이스·설정·DB·Redis(00·01·02·10·11)는
> 그대로 raw 매니페스트로 둔다** — today/infra도 RDS/Redis는 차트 밖 Terraform이 담당한다.

Helm 한 줄 정의: **k8s YAML을 "틀(templates) + 값(values)"로 쪼개, 환경별 복붙 없이 찍어내는 도구.**
`helm`이 로컬에서 템플릿+값을 합쳐 순수 k8s 객체로 적용하고, 그 묶음을 "릴리스"로 추적(롤백 가능)한다.

### 3-0. Helm 설치 확인

```bash
brew install helm        # 이미 있으면 생략
helm version             # v3.x 확인
```

### 3-1. 차트 골격 생성 (그리고 비우기)

today/infra처럼 `charts/` 아래에 만든다. `helm create`는 샘플을 잔뜩 만들어주므로,
학습을 위해 **우리가 쓸 것만 남기고 비운다.**

```bash
cd /Users/inseong/IdeaProjects/after/ssurak/infra
mkdir -p charts
helm create charts/ssurak
# 샘플 템플릿/값 제거 → 우리 매니페스트로 직접 채울 것
rm -rf charts/ssurak/templates/* charts/ssurak/charts charts/ssurak/values.yaml
```

남는 것: `charts/ssurak/Chart.yaml`, `charts/ssurak/.helmignore`, 빈 `templates/`.

### 3-2. Chart.yaml — 차트 신분증

`charts/ssurak/Chart.yaml`:

```yaml
apiVersion: v2          # v2 = Helm 3 차트
name: ssurak
description: ssurak NestJS 앱 차트
type: application
version: 0.1.0          # 차트(틀) 버전
appVersion: "0.1.0"     # 앱 버전
```

### 3-3. values.yaml — 모든 "손잡이"의 기본값

`20-ssurak.yaml`·`21-ingress.yaml`에서 하드코딩됐던 값을 전부 여기로 끌어낸다.
`charts/ssurak/values.yaml`:

```yaml
nameOverride: ""
fullnameOverride: ""

replicaCount: 1

image:
  repository: ssurak
  tag: "local"
  pullPolicy: IfNotPresent   # 로컬 빌드 이미지용

# 차트 밖에서 kubectl apply 한 ConfigMap/Secret 을 envFrom 으로 주입
config:
  configMapName: ssurak-config
  secretName: ssurak-secret

service:
  port: 80            # Service 노출 포트

containerPort: 8080   # 앱이 듣는 포트 (Dockerfile EXPOSE 8080)

healthCheck:
  enabled: true
  path: /
  livenessInitialDelay: 20
  readinessInitialDelay: 10

resources:
  requests:
    cpu: 100m
    memory: 256Mi
  limits:
    cpu: "1"
    memory: 512Mi

ingress:
  enabled: true
  className: nginx
  host: ssurak.localhost
  rewriteTarget: /
```

### 3-4. templates/_helpers.tpl — 이름·라벨 공통 함수

`charts/ssurak/templates/_helpers.tpl`:

```text
{{- define "ssurak.name" -}}
{{- default .Chart.Name .Values.nameOverride | trunc 63 | trimSuffix "-" }}
{{- end }}

{{- define "ssurak.fullname" -}}
{{- if .Values.fullnameOverride }}
{{- .Values.fullnameOverride | trunc 63 | trimSuffix "-" }}
{{- else }}
{{- $name := default .Chart.Name .Values.nameOverride }}
{{- if contains $name .Release.Name }}
{{- .Release.Name | trunc 63 | trimSuffix "-" }}
{{- else }}
{{- printf "%s-%s" .Release.Name $name | trunc 63 | trimSuffix "-" }}
{{- end }}
{{- end }}
{{- end }}

{{- define "ssurak.selectorLabels" -}}
app.kubernetes.io/name: {{ include "ssurak.name" . }}
app.kubernetes.io/instance: {{ .Release.Name }}
{{- end }}

{{- define "ssurak.labels" -}}
{{ include "ssurak.selectorLabels" . }}
app.kubernetes.io/managed-by: {{ .Release.Service }}
{{- end }}
```

> `contains $name .Release.Name` 덕분에 `helm install ssurak ...` 시 이름이
> `ssurak-ssurak`이 아니라 그냥 `ssurak`이 된다(릴리스명에 차트명이 이미 포함되므로).

### 3-5. templates/deployment.yaml — 20번을 템플릿화

`charts/ssurak/templates/deployment.yaml` (← `k8s/20-ssurak.yaml`의 Deployment):

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "ssurak.fullname" . }}
  labels:
    {{- include "ssurak.labels" . | nindent 4 }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      {{- include "ssurak.selectorLabels" . | nindent 6 }}
  template:
    metadata:
      labels:
        {{- include "ssurak.selectorLabels" . | nindent 8 }}
    spec:
      containers:
        - name: {{ .Chart.Name }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          imagePullPolicy: {{ .Values.image.pullPolicy }}
          ports:
            - containerPort: {{ .Values.containerPort }}
          envFrom:
            - configMapRef:
                name: {{ .Values.config.configMapName }}
            - secretRef:
                name: {{ .Values.config.secretName }}
          {{- if .Values.healthCheck.enabled }}
          livenessProbe:
            httpGet:
              path: {{ .Values.healthCheck.path }}
              port: {{ .Values.containerPort }}
            initialDelaySeconds: {{ .Values.healthCheck.livenessInitialDelay }}
            periodSeconds: 15
          readinessProbe:
            httpGet:
              path: {{ .Values.healthCheck.path }}
              port: {{ .Values.containerPort }}
            initialDelaySeconds: {{ .Values.healthCheck.readinessInitialDelay }}
            periodSeconds: 10
          {{- end }}
          {{- with .Values.resources }}
          resources:
            {{- toYaml . | nindent 12 }}
          {{- end }}
```

> 비교 포인트: `replicas: 1` → `{{ .Values.replicaCount }}`,
> `image: ssurak:local` → `{{ .Values.image.repository }}:{{ .Values.image.tag }}`.
> **하드코딩이 전부 `.Values.*` 로 바뀐 것**뿐이다.

### 3-6. templates/service.yaml

`charts/ssurak/templates/service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: {{ include "ssurak.fullname" . }}
  labels:
    {{- include "ssurak.labels" . | nindent 4 }}
spec:
  type: ClusterIP
  selector:
    {{- include "ssurak.selectorLabels" . | nindent 4 }}
  ports:
    - port: {{ .Values.service.port }}
      targetPort: {{ .Values.containerPort }}
      protocol: TCP
```

### 3-7. templates/ingress.yaml — nginx 그대로 (Istio 아님!)

> ⚠️ today/infra의 `charts/tracker`는 ingress가 **Istio**(Gateway/VirtualService)다.
> 우리는 2단계에서 깐 **nginx Ingress**를 그대로 템플릿화한다.

`charts/ssurak/templates/ingress.yaml` (← `k8s/21-ingress.yaml`):

```yaml
{{- if .Values.ingress.enabled }}
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: {{ include "ssurak.fullname" . }}
  labels:
    {{- include "ssurak.labels" . | nindent 4 }}
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: {{ .Values.ingress.rewriteTarget }}
spec:
  ingressClassName: {{ .Values.ingress.className }}
  rules:
    - host: {{ .Values.ingress.host }}
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: {{ include "ssurak.fullname" . }}
                port:
                  number: {{ .Values.service.port }}
{{- end }}
```

### 3-8. 환경별 values — dev / prod 분리

**차이 나는 값만** 적는다 (나머지는 `values.yaml` 기본값을 그대로 씀).

`charts/ssurak/values-dev.yaml`:

```yaml
replicaCount: 1
image:
  repository: ssurak
  tag: "local"
  pullPolicy: IfNotPresent
ingress:
  host: ssurak.localhost
```

`charts/ssurak/values-prod.yaml`:

```yaml
replicaCount: 3
image:
  repository: <계정ID>.dkr.ecr.ap-northeast-2.amazonaws.com/ssurak  # 4단계 ECR
  tag: "v1"
  pullPolicy: Always
ingress:
  host: ssurak.example.com
resources:
  requests: { cpu: 250m, memory: 512Mi }
  limits:   { cpu: "1",  memory: 1Gi }
```

> dev=로컬이미지·IfNotPresent·1개, prod=ECR·Always·3개. **틀은 그대로, 값만 다르다.**

### 3-9. 렌더링 검증 (적용 전 필수!)

클러스터에 넣기 **전에**, 템플릿+값이 무슨 YAML로 변하는지 눈으로 확인한다.

```bash
helm lint ./charts/ssurak                                          # 문법 검사
helm template ssurak ./charts/ssurak -f charts/ssurak/values-dev.yaml | less
```

`{{ }}` 가 전부 실제 값으로 치환된 순수 k8s YAML이 보이면 성공.

### 3-10. 배포 (raw 앱 매니페스트 제거 후 Helm으로 교체)

> 같은 이름의 Deployment/Service/Ingress가 raw로 떠 있으면 충돌한다.
> **앱(20·21)만** 지우고, 네임스페이스·설정·DB·Redis(00·01·02·10·11)는 유지한다.

```bash
# 1) 기존 raw 앱 매니페스트 제거 (DB/설정은 그대로 둠)
kubectl delete -f k8s/20-ssurak.yaml -f k8s/21-ingress.yaml

# 2) (안 깔려 있으면) 공유 리소스 먼저 적용
kubectl apply -f k8s/00-namespace.yaml -f k8s/01-configmap.yaml \
  -f k8s/02-secret.yaml -f k8s/10-mysql.yaml -f k8s/11-redis.yaml

# 3) Helm으로 앱 배포
helm upgrade --install ssurak ./charts/ssurak \
  -n spaceorder -f charts/ssurak/values-dev.yaml
```

`--install` = 릴리스가 없으면 설치, 있으면 업그레이드 (한 명령으로 둘 다 처리).

### 3-11. 운영 — Helm만의 기능 체감

```bash
helm list -n spaceorder                      # 릴리스 목록
helm status ssurak -n spaceorder             # 현재 상태
helm history ssurak -n spaceorder            # 리비전 이력
# 값 바꿔 재배포 → 리비전 2 생성
helm upgrade ssurak ./charts/ssurak -n spaceorder \
  -f charts/ssurak/values-dev.yaml --set replicaCount=2
helm rollback ssurak 1 -n spaceorder         # 리비전 1로 원클릭 롤백 (kubectl엔 없는 기능)
helm uninstall ssurak -n spaceorder          # 이 릴리스가 만든 객체 전부 삭제
```

✅ 여기까지 되면 "환경별 values 분리 + 릴리스 단위 배포/롤백"이라는 Helm의 핵심을 손에 익힌 것.

> **Terraform과의 차이**: Terraform = AWS 인프라(클러스터/RDS/네트워크)를 만든다.
> Helm = 그 클러스터 "안에" 앱을 배포한다. 둘은 담당 영역이 다르다.
>
> **tracker 주의**: today/infra의 `charts/tracker`는 프로덕션 EKS용이라 Istio·Datadog·
> 1Password·ECR이 붙어 있다. 위 ssurak 차트는 그중 **핵심 패턴(templates / values /
> _helpers / 환경 분리)** 만 가져온 로컬 학습용 최소 버전이다.

---

## 4단계 — AWS 올리기 (ECR + EKS)

> 여기서부터 과금된다. 실습 후 반드시 `terraform destroy` / 클러스터 삭제.

1. **ECR** (이미지 저장소) 생성 → 로컬 이미지를 태그 후 push
   ```bash
   aws ecr create-repository --repository-name ssurak
   docker tag ssurak:local <계정ID>.dkr.ecr.ap-northeast-2.amazonaws.com/ssurak:v1
   aws ecr get-login-password | docker login --username AWS --password-stdin <계정ID>.dkr.ecr.ap-northeast-2.amazonaws.com
   docker push <계정ID>.dkr.ecr.ap-northeast-2.amazonaws.com/ssurak:v1
   ```
2. **EKS** 클러스터 생성 — 입문은 `eksctl create cluster` 가 가장 쉽다.
   (today/infra처럼 Terraform으로 만드는 건 그 다음 단계)
3. MySQL/Redis는 컨테이너 대신 **RDS / ElastiCache** 로 교체(매니지드).
   `DATABASE_URL`/`REDIS_HOST` 만 그 엔드포인트로 바꾸면 매니페스트는 거의 그대로 동작.
4. `kubectl`의 context를 EKS로 바꾸고 `kubectl apply -f k8s/` → 클라우드 배포 확인.

---

## 5단계 — CI: git push → 이미지 자동 빌드 (GitHub Actions)

`.github/workflows/deploy.yml` 로:
`push` → 이미지 빌드 → ECR push → (태그 갱신). ssurak의 기존 Dockerfile 그대로 사용.

---

## 6단계 — CD: 컨테이너 자동 트리거 (GitOps, today/infra 방식)

- **ArgoCD** 설치 → 이 git 저장소를 바라보게 설정(선언적 동기화).
- **ArgoCD Image Updater** → ECR에 새 이미지가 올라오면 **자동 감지 후 클러스터에 배포**.
- 이게 네가 원하던 "AWS 자동 배포 + 컨테이너 트리거"의 최종형이다.
  (today/infra의 `charts/argo-cd/values-image-updater.yaml` 이 정확히 이 구성)

---

## 진행 체크리스트

- [ ] 1단계: 로컬 k8s에 ssurak+MySQL+Redis 배포, `curl localhost:8080/` 성공
- [ ] 2단계: scale / delete pod / rollout 실험으로 자가복구·무중단 체감
- [ ] 3단계: Helm 차트로 변환, dev/prod values 분리
- [ ] 4단계: ECR push + EKS(eksctl) 배포 성공
- [ ] 5단계: GitHub Actions로 빌드→ECR 자동화
- [ ] 6단계: ArgoCD로 자동 배포 트리거 완성
