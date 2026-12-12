# AGENTS.md

ssurak 인프라 설정과 설계 문서를 두는 폴더입니다. `k8s/`에는 Kubernetes 매니페스트와 로드맵(로컬 전용, git 제외), `charts/`에는 Helm 차트가 있습니다.

## AWS 작업 도구

AWS 관련 요청은 설치된 경우 `aws-core` 플러그인(Agent Toolkit for AWS)을 참고한다.

- 설계·구현 절차는 `aws-core`의 스킬(`aws-containers`, `aws-networking`, `aws-iam`, `aws-observability`, `aws-security`, `aws-well-architected-review` 등)을 먼저 확인한다.
- 공식 문서 확인과 실제 리소스 조회는 `aws-mcp` MCP 서버를 사용한다. MCP는 `ssurak-mcp-readonly` 프로필 전용이며 기본 리전은 `ap-northeast-2`다.
- 리소스 생성·변경·삭제, 다른 프로필로 전환, 시크릿 값 조회는 사용자가 명시적으로 요청하고 승인한 경우에만 한다.
- `k8s/02-secret.yaml`의 값은 출력하거나 다른 파일에 복사하지 않는다.
