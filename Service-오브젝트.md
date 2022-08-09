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
          app: order
        ports:
          - port: 80
            targetPort: 8080
