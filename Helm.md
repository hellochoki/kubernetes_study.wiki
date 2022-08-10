# HELM (헬름,헴)
- k8s용 패키지 매니저
- HELM : 조타수가 조종하는 '키'
- 패키지 = 쿠버네티스 리소스의 집합 = 차트
- Kubernetes에서 한 애플리케이션을 위해서 여러 오브젝트가 필요한 경우 각각 배포하지 않고 Helm을 통해 한번에 배포하며 관리할 수 있다.

### History
- 2015 Deis Labs에서 시작하여 Kubernetes에 편입
- 2018 CNCF 프로젝트 편입, graduated 

### 용어 정리
- 차트(chart): 쿠버네티스용 어플리케이션 패키지
- 설정(config): 차트에 적용될 어플리케이션 설정
- 릴리즈(release): Helm 차트를 통해 배포된 어플리케이션


# Helm Chart
- 쿠버네티스 어플리케이션을 만들기 위한 모든 정보를 묶어놓은 단위


# Helm Components
- Helm CLI
- 개발언어: Golang
- 데이터베이스: Kubernetes Secret


# 구조
- 외부 요청을 실행하는 CLI, 수행하는 Library 로 이루어져 있다
- Helm에서 생성한 release 정보는 kubernetes secret에 존재 ( configmap, postgreSQL 도 지원 )
- Namespace 기반 Release
