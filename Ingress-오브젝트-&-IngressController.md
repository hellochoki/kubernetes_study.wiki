# Ingress ( 규칙 )
- Service 추상화. 의미있는 단일 엔드포인트 제공
- Service(LoadBalancer type) 수 만큼의 Public IP가 발생하는 것을 방지
- 트래픽을 Service로 분산하기 위한 라우팅 규칙 모음
- 클라이언트가 호출한 Host 헤더나 Path 등을 통해 Service를 구분하고 트래픽을 포워딩

# Ingress Controller ( 객체 )
- Ingress 규칙에 따라 트래픽 분산을 실행하기 위한 리소스
- 다양한 종류의 Ingress Controller가 존재
- 참고 : https://kubernetes.io/ko/docs/concepts/services-networking/ingress-controllers/#%EC%B6%94%EA%B0%80-%EC%BB%A8%ED%8A%B8%EB%A1%A4%EB%9F%AC
- 참고 : https://bit.ly/3HoWwAK

      apiVersion: networking.k8s.io/v1
      kind: Ingress
      metadata:
        name: snackbar
        namespace : snackbar
      spec:
        rules:
          - host: order.fast-snackbar.com  # Host 헤더가 일치하는 요청만 매칭
          http:
            paths:
              - pathType: Prefix 
                path: /                    # /로 시작하는 모든 경로에 매칭
                backend:                   # order 서비스의 80 포트로 포워딩
                  service:          
                    name: order            # 서비스 이름
                    port:
                      number:80            # 서비스 포트


###
host, path 등으로 분류할 수 있고, default backend 등을 설정 가능하다.


# 특징
- 클라이언트는 클러스터 안에 있는 여러 Service를 하나의 IP로 접근할 수 있다.
- 쿠버네티스 클러스터에 존재하는 Service 리소스에 대한 라우팅 규칙을 선언한다.
- Ingress Controller가 받은 HTTP Request의 Host 헤더 정보나 URL Path에 따라 여러 서비스로 트래픽을 분산할 수 있다.