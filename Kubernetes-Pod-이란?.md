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

### Pod : Container = 1:1 or 1:N 결정 시 고려 사항
1) 컨테이너들의 라이프 사이클이 같은가? 
- Pod lifecycle = Container lifecycle
2) 스케일링 요구사항이 같은가?
- 웹 서버 vs 데이터베이스, 트래픽이 많은 서비스 vs 적은 서비스
3) 인프라 활용도가 더 높아지는 방향으로
- 쿠버네티스가 노드 리소스 등 여러 상태를 고려하여 Pod를 스케쥴링


# 노드 배포 과정
1. API Server가 사용자로부터 Pod 배포 요청을 수락한다.
2. Replication Controller가 요청 받은 수만큼 Pod Replica를 생성한다 ( Pod desired state == current state )
3. Scheduler가 Pod을 배포할 적절한 노드를 선택한다 ( nodeSelector )
4. 선택된 node 내의 kublet가 이벤트를 수신하고, Container Runtime에게 이미지를 다운로드하고 컨테이너를 실행하는 명령을 내린다.
5. kublet은 배포가 잘 완료되었는지, 상태를 API Server로 주기적으로 전송


# Pod 오브젝트 표현 방법

    apiVersion: v1            # Kubernetes API 버전  
    kind: Pod                 # 오브젝트 타입
    metadata:                 # 오브젝트를 유일하게 식별하기 위한 정보
      name: kube basic        # 오브젝트 이름
      labels:                 # 오브젝트 집합을 구할 때 사용할 이름표
      app: kube-basic 
      project: fastcampus 
    spec:                     # 사용자가 원하는 오브젝트의 바람직한 상태
      nodeSelector:           # Pod를 배포할 노드
      containers:             # Pod 안에서 실행할 컨테이너 목록
      volumes:                # 컨테이너가 사용할 수 있는 볼륨 목록


### volume type
hostPath, gitRepo, ConfigMap, Secret ... 
https://kubernetes.io/docs/concepts/storage/volumes

# Pod 한계점
1. Pod이 종료된 경우 -> Self-Healing이 없음 

-> **사용자가 선언한 수만큼 Pod를 유지**해주는 ReplicaSet 오브젝트 도입

2. Pod IP는 외부에서 접근할 수 없다, 그리고 생성할 떄마다 IP가 변경된다.

-> 클러스터 **외부에서 접근**할 수 있는 고정적인 단일 엔드포인트가 필요함

-> Pod 집합을 클러스터 외부로 노출하기 위하여 Service 오브젝트 도입


