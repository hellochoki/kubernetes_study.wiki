# Pod
- 여러 컨테이너를 감싸고 있는 콩껍질과 같다.
- 노드에서 컨테이너를 실행하기 위한 가장 기본적인 배포 단위
- 여러 노드에 1개 이상의 Pod을 분산 배포/실행 가능 ( Pod Replicas )


# 특징
- 쿠버네티스가 Pod 생성 시 노드에서 유일한 IP를 할당 ( 서버 분리 효과 )
- Pod 내부 컨테이너 간에 localhost로 통신 가능 -> 포트 충돌 주의
- Pod 안에서 네트워크와 볼륨 등 자원을 공유함


### PodIP는 클러스터 안에서만 접근할 수 있다.
- 클러스터 외부 트래픽을 받기 위해서는 **Service 혹은 Ingress 오브젝트**가 필요함

### Pod 개수 변경
kubectl scale deployment orderapp --replicas=3
kubectl scale 명령어로 개수 조정, --replicas=3 명령어로 3개 실행 시키기

kubectl get pod


# Pod : Container = 1:1 or 1:N 결정
