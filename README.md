# ssurak-infra

NestJS 백엔드 [**ssurak**](https://github.com/kisn3089/ssurak) 서비스를 **`Kubernetes` + `Helm` + `Istio` 서비스 메쉬**로 패키징·보안화한 인프라입니다. 애플리케이션 코드를 변경하지 않고 **엣지 라우팅 · mTLS · JWT 인증/인가**를 사이드카 계층에서 제공합니다.

---

## 아키텍처

![인프라 아키텍처](images/architecture-infra.png)

```
외부(api.dev.ssurak.com)
   │
   ▼
[istio-ingressgateway] ──mTLS──▶ ssurak Pod (2/2: Envoy 사이드카 + 앱)
   ▲                                  │ PeerAuthentication: STRICT
   │ Gateway + VirtualService          │ RequestAuthentication: JWT
   │ (api-gateway 차트)                 │ AuthorizationPolicy: 인가
   └──────────────                     ▼
                            평문(메쉬 밖) → MySQL / Redis (사이드카 없음)
```

- **메쉬 안 (Data Plane)**: `istio-ingressgateway`, `ssurak` — Envoy 사이드카 주입
- **메쉬 밖**: `mysql`, `redis` — `sidecar.istio.io/inject: "false"` 로 제외 (DB/캐시는 상태를 가지므로 메쉬에서 분리, 프로덕션의 RDS/ElastiCache 구조와 정합)
- **Control Plane / 관측**: `istiod`, `Kiali`, `Prometheus` (istio-system)

---

## 기술 스택

| 계층           | 사용 기술                                                                         |
| -------------- | --------------------------------------------------------------------------------- |
| 오케스트레이션 | Kubernetes (docker-desktop)                                                       |
| 패키징         | Helm 3 (환경별 `values-dev` / `values-prod`)                                      |
| 서비스 메쉬    | Istio 1.30 (demo profile)                                                         |
| 보안           | mTLS(PeerAuthentication STRICT), JWT(RequestAuthentication + AuthorizationPolicy) |
| 관측           | Kiali + Prometheus                                                                |
| 상태 저장소    | MySQL 8.0(StatefulSet+PVC), Redis 7.0(Deployment)                                 |

---

## 저장소 구조

```
infra/
├── k8s/                        # 공유 인프라 raw 매니페스트 (한 번 적용)
│   ├── 00-namespace.yaml         # spaceorder (istio-injection=enabled)
│   ├── 01-configmap.yaml         # ssurak-config (비밀 아닌 env)
│   ├── 02-secret.yaml            # ssurak-secret (DB/JWT/Redis 비밀값)
│   ├── 10-mysql.yaml             # MySQL StatefulSet+PVC (사이드카 제외)
│   ├── 11-redis.yaml             # Redis Deployment (사이드카 제외)
├── charts/
│   ├── ssurak/                 # 애플리케이션 차트 (워크로드 + 보안)
│   │   ├── templates/
│   │   │   ├── deployment.yaml    # 앱 + 사이드카 주입
│   │   │   ├── service.yaml
│   │   │   └── auth.yaml          # PeerAuthentication / RequestAuthentication / AuthorizationPolicy
│   │   └── values{,-dev,-prod}.yaml
│   └── api-gateway/            # 엣지 라우팅 차트 (Istio Gateway + VirtualService)
│       ├── templates/ingress.yaml
│       └── values{,-dev,-prod}.yaml
└── images/                     # 아키텍처 다이어그램 + Kiali 스크린샷
```

---

## 사전 준비

- Docker Desktop의 Kubernetes 활성화 (`kubectl config current-context` → `docker-desktop`)
- `helm`, `istioctl` 설치
- ssurak 이미지 빌드 ([ssurak](https://github.com/kisn3089/ssurak) 루트에서):
  ```bash
  docker build -t ssurak:dev --target prod -f apps/ssurak/Dockerfile .
  ```

---

## 보안 설계 (3계층)

```
[외부] ─① Gateway(L7) ─② mTLS(전송 암호화) ─③ JWT(인증/인가) ─▶ ssurak
```

| 계층          | 리소스                                                 | 동작                                                                  |
| ------------- | ------------------------------------------------------ | --------------------------------------------------------------------- |
| ① 엣지 라우팅 | Gateway + VirtualService                               | 허용 호스트(`api.dev.ssurak.com`)만 진입 → 내부 Service로             |
| ② 전송 보안   | PeerAuthentication **STRICT** (ssurak 워크로드 scoped) | 사이드카 간 mTLS 자동 암호화, 평문 인바운드 거부                      |
| ③ 인증/인가   | RequestAuthentication + AuthorizationPolicy            | JWT 검증(잘못된 토큰 401) + 경로별 인가(공개 경로 외 토큰 없으면 403) |

> mTLS는 네임스페이스 전체가 아닌 **ssurak 워크로드에만** STRICT로 적용 → MySQL/Redis(메쉬 밖)는 영향 없음.

---

## 환경 분리 (dev / prod)

공통 템플릿 + `values-<env>.yaml` 오버레이로 분리합니다.

|             | dev                           | prod                  |
| ----------- | ----------------------------- | --------------------- |
| 호스트      | `api.dev.ssurak.com`          | `api.ssurak.com`      |
| 이미지      | `ssurak:dev` / `IfNotPresent` | ECR 이미지 / `Always` |
| 서비스 대상 | `ssurak-dev`                  | `ssurak-prod`         |

배포: `-f charts/<chart>/values-prod.yaml` 로 교체.

---

## 검증 (Kiali)

`istioctl dashboard kiali` → `spaceorder` 그래프에서:

- 엣지의 **자물쇠(🔒)** = mTLS 적용 구간
- mTLS 강제 검증: 사이드카 있는 클라이언트는 ssurak 호출 **성공**, 사이드카 없는 클라이언트는 STRICT 정책에 의해 **거부**
- `images/` 에 대시보드·메쉬 그래프·Istio 설정 스크린샷 수록

---

## 로컬 → 프로덕션(AWS) 확장

`values`의 엔드포인트·도메인·이미지만 교체하면 동일 구조로 확장됩니다.

| 구성요소  | 로컬(현재)                | 프로덕션                         |
| --------- | ------------------------- | -------------------------------- |
| 클러스터  | docker-desktop            | EKS                              |
| DB / 캐시 | 컨테이너                  | RDS / ElastiCache                |
| 외부 진입 | port-forward + /etc/hosts | LoadBalancer(ELB) + DNS          |
| TLS       | HTTP                      | cert-manager + 와일드카드 인증서 |
| 이미지    | 로컬 빌드                 | ECR                              |
| 배포      | `helm` CLI                | ArgoCD(GitOps)                   |

---
