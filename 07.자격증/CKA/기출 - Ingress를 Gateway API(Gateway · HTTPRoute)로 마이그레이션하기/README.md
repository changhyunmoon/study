# 기출: Ingress를 Gateway API(Gateway · HTTPRoute)로 마이그레이션하기

## 문제

```txt
기존 웹 애플리케이션을 Ingress에서 Gateway API로 마이그레이션하세요.
HTTP 요청이 정상 처리(HTTP Success)되도록 유지해야 합니다.
클러스터에는 nginx라는 이름의 GatewayClass가 설치되어 있습니다.

먼저, web이라는 이름의 기존 Ingress 리소스에 있던 TLS 및 리스너 구성을 유지하면서
호스트네임이 gateway.web.k8s.local인 web-gateway라는 이름의 Gateway를 생성하세요.

다음으로, web이라는 이름의 현재 Ingress 리소스에 있던 기존 라우팅 규칙을 유지하면서
호스트네임이 gateway.web.k8s.local인 web-route라는 이름의 HTTPRoute를 생성하세요.
```

## Ingress와 Gateway API

Ingress는 호스트 · 경로 기반 라우팅과 TLS termination을 제공하는 L7 진입 리소스다.<br>
다만 스펙이 단순해서, 헤더 기반 라우팅이나 트래픽 비율 분할 같은 기능은 컨트롤러마다 다른 어노테이션으로 풀어야 했다.

Gateway API는 이를 이어받는 새 표준이다.<br>
가장 큰 차이는 하나의 Ingress에 몰려 있던 설정을 역할별 리소스로 나눈 것이다.

| 리소스 | 담당하는 것 | 주로 관리하는 사람 |
| --- | --- | --- |
| GatewayClass | 어떤 컨트롤러(구현체)가 Gateway를 처리할지 | 인프라 제공자 |
| Gateway | 트래픽을 받을 리스너(포트 · 프로토콜 · 호스트 이름)와 TLS 설정 | 클러스터 운영자 |
| HTTPRoute | 호스트 · 경로 · 헤더 조건에 따라 어느 Service로 보낼지 | 애플리케이션 개발자 |

이렇게 나눠 두면 개발자는 자기 네임스페이스에서 HTTPRoute만 관리하고, 공유 Gateway의 TLS 인증서나 포트는 운영자가 따로 관리할 수 있다.<br>
헤더 매칭, 가중치 기반 트래픽 분할, 요청 · 응답 헤더 수정 같은 기능도 어노테이션이 아니라 스펙 안에 들어 있어 구현체가 바뀌어도 같은 YAML을 쓸 수 있다.<br>
HTTP 외에 gRPC · TCP · TLS 라우트도 같은 방식으로 다룬다.

그래서 이 문제는 Ingress 하나에 들어 있던 설정을 두 리소스로 나눠 옮기는 것이다.

- Ingress의 `tls`(호스트 · 시크릿)와 리스너 → <b>Gateway</b>
- Ingress의 `rules`(경로 · 백엔드 Service) → <b>HTTPRoute</b>

## 풀이

순서는 다음과 같다.

1. 기존 Ingress 설정 확인
2. `web-gateway` Gateway 생성
3. `web-route` HTTPRoute 생성
4. 테스트 후 Ingress 삭제

### 1. 기존 Ingress 확인

```bash
kubectl get ingress web -o yaml
# 기존 Ingress 리소스의 전체 YAML 설정을 출력한다.
```

여기서 옮겨야 할 값을 모두 메모해 둔다.

- `spec.tls[].secretName` : TLS 인증서 시크릿 이름 → Gateway의 `certificateRefs`
- `spec.rules[].http.paths[]` : `path`, `pathType`, 백엔드 Service 이름 · 포트 → HTTPRoute의 `rules`

### 2. Gateway 생성

<b>web-gateway.yaml</b>

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: web-gateway
spec:
  gatewayClassName: nginx               # 문제에서 주어진 GatewayClass
  listeners:
    - name: https
      protocol: HTTPS
      port: 443
      hostname: gateway.web.k8s.local
      tls:
        mode: Terminate                 # Gateway에서 TLS를 해제한다
        certificateRefs:
          - kind: Secret
            name: <tls-secret-name>     # Ingress의 spec.tls[].secretName
```

### 3. HTTPRoute 생성

<b>web-route.yaml</b>

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: web-route
spec:
  parentRefs:
    - name: web-gateway                 # 이 라우트를 붙일 Gateway
  hostnames:
    - "gateway.web.k8s.local"
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /                    # Ingress의 path
      backendRefs:
        - name: <service-name>          # Ingress의 backend service
          port: <port>                  # service port
```

Ingress에 경로가 여러 개 있었다면 `rules` 항목을 경로마다 하나씩 만든다.<br>
Ingress의 `pathType: Prefix`는 `PathPrefix`로, `Exact`는 `Exact`로 옮긴다.

### 4. 적용 · 테스트 · Ingress 삭제

```bash
kubectl apply -f web-gateway.yaml
kubectl apply -f web-route.yaml

kubectl get gateway web-gateway        # PROGRAMMED가 True인지, 할당된 주소 확인
kubectl describe httproute web-route   # Accepted · ResolvedRefs 조건이 True인지 확인

curl https://gateway.web.k8s.local
# 인증서가 자체 서명이면 -k를 붙인다.

kubectl delete ingress web
# 새 경로가 정상 응답하는 것을 확인한 뒤 기존 Ingress를 지운다.
```

## 주의할 점

- `gatewayClassName`은 문제에서 준 `nginx`를 쓴다. `kubectl get gatewayclass`로 이름을 한 번 더 확인할 수 있다.
- TLS 시크릿은 Gateway와 같은 네임스페이스에 있어야 바로 참조할 수 있다. Ingress와 같은 네임스페이스에 Gateway를 만들면 문제가 없다.
- HTTPRoute의 `hostnames`는 Gateway 리스너의 `hostname`과 맞아야 라우트가 붙는다. 어긋나면 HTTPRoute는 만들어지지만 요청이 백엔드로 가지 않는다.
- Ingress는 테스트에서 새 경로가 동작하는 것을 확인한 뒤에 지운다. 먼저 지우면 실패했을 때 원래 설정을 다시 볼 수 없다.
