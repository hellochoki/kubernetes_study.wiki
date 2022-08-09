### Service 의 필요성 
Pod의 IP는 생성 시마다 변경되기 때문에, 클라이언트가 항상 최신 상태의 Pod IP를 알고 있어야 함.
Pod IP는 클러스터 내부에서만 접근할 수 있는 문제점도 존재


# Service 
Pod 추상화 = Pod들의 단일 EndPoint + LoadBalancing

-  파드 클라이언트는 Service IP:Port를 이용해서 파드와 통신할 수 있다

- Service는 Selector에 의해 선택된 파드 집합 중 임의의 파드로 트래픽을 전달한다.

      apiVersion: v1
      kind: Service
      metadata: 
        name: order
        namespace: snackbar
        labels: 
          app: order
      spec: 
        selector:
          app: order           # 유입된 트래픽을 전달할 파드 집합
        ports:
          - port: 80           # 노출할 서비스 포트
            targetPort: 8080   # 서비스 포트와 연결할 컨테이너 포트, **containerPort와 일치해야 함**


# Endpoint
Service가 노출하는 Pod IP와 Port의 최신 목록

- Service 리소스를 생성하면 Service와 같은 이름으로 Endpoints 리소스가 생성된다
- Service에 선언한 Selector의 Pod 집합이 변경될 때마다 Endpoints 목록도 업데이트 된다
- Service가 받은 트래픽을 EndPoints 중에 하나로 리다이렉트한다.


# Service와 통신하는 방법 2가지
      Service: payment
      Internal IP: 10.80.2.141

1. 컨테이너 환경변수에 설정된 Service IP와 Port를 이용
- 쿠버네티스가 Pod를 생성할 때 컨테이너 환경변수에 모든 Service IP와 Port 를 추가한다.
- OOO_SERVICE_HOST, OOO_SERVICE_PORT
- 주의 1. Service를 클라이언트 Pod보다 먼저 생성해야 한다.
- 주의 2. 다른 namespace에 있는 Service 환경변수는 설정되지 않는다.

2. **Service 이름**으로 DNS 서버에 질의하여 Service IP를 알아내는 방법
- 쿠버네티스가 클러스터 실행 시 DNS 서버에 해당하는 Pod 를 실행 ->  DNS 서버 IP주소를 컨테이너의 /etc/resolve.conf 파일에 등록한다.
- Service 이름으로 요청을 실행하면 DNS 서버로부터 Service IP를 조회할 수 있다.
- DNS 조회 시에는 뒤에 svc.cluster.local 이라는 도메인 접미사가 붙게 됨 ( ex. snackbar.svc.cluster.local )


# Service Type
기능이 적은 순.
Service 타입에 따라 클라이언트가 Service에 접근할 수 있는 방식이 달라짐

1. ClusterIP
- 기본 Service 타입, Pod IP처럼 **외부에서는 접근할 수 없는 IP를 할당받는다. 클러스터 내부 통신용으로 사용**

2. NodePort
- 외부에서 접근할 수 있는 External IP가 아니라 NodePort를 할당 받는다.
- 할당받은 노드 Port를 통해 들어온 트래픽을 파드 집합으로 포워딩한다. 
- 포트 포워딩 : NodePort -> Service Port -> Container Port 방식
- 한계점 : 특정 노드가 사용할 수 없는 상태라면, 사용 불가

3. LoadBalancer
- 클라우드 서비스의 Load Balancer를 프로비저닝하고 External IP를 할당 받는다.
- 클라이언트는 Load Balancer IP를 통해 특정 서비스로 외부 트래픽을 포워딩할 수 있다.

