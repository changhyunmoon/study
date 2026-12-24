# [쿠버네티스 네트워크] Service 타입 네 가지: ClusterIP · NodePort · LoadBalancer · ExternalName 실습

## Service가 필요한 이유

Pod는 근본적으로 클러스터 내부에서만 접근할 수 있다.<br>
Pod IP는 클러스터 네트워크 안에서만 의미가 있는 주소라, 클러스터 밖에서는 그 Pod에 직접 요청할 수 없다.<br>
Pod를 밖에서 열어 보려면 `kubectl port-forward`로 포트포워딩을 하거나 Service 오브젝트를 써야 한다.<br>
포트포워딩은 내 PC와 Pod 사이에 임시 터널을 뚫는 테스트 목적의 기능이므로, 실제 서비스에서는 Service 리소스를 다룰 줄 알아야 한다.

또 하나의 문제는 Pod IP가 고정되지 않는다는 점이다.<br>
Pod는 오토스케일링 · 재배포 · 장애 복구 때마다 동적으로 생성 · 삭제 · 재시작되고, 그때마다 IP가 바뀐다.<br>
그래서 Service는 대상 Pod 목록을 IP로 고르지 않고, Pod에 붙은 <b>Label</b>과 이를 고르는 <b>Label Selector</b>로 고른다.<br>
새 Pod가 떠도 라벨만 맞으면 자동으로 대상에 들어간다.

정리하면 Service는 라벨로 묶인 Pod들 앞에 <b>변하지 않는 접속 지점</b>을 만들어 주는 리소스다.<br>
하는 일은 크게 두 가지다.

- <b>고유한 이름 부여</b> : 여러 Pod를 대표하는, 클러스터 안에서 쓸 수 있는 고유 도메인(`서비스명.네임스페이스.svc.cluster.local`)을 준다. 이 이름은 클러스터 DNS(CoreDNS)가 API 서버의 Service 정보를 보고 응답한다. Service 오브젝트 자체는 다른 리소스처럼 etcd에 저장된다.
- <b>로드밸런싱</b> : 여러 Pod로 요청을 나눠 보낸다. IP · 포트 기준으로 연결을 분배하는 <b>L4 로드밸런서</b>로 동작하며, HTTP 경로나 호스트 기준 분배(L7)는 Ingress의 몫이다.

![](images/img-b3f01387.png)

## Service 타입 한눈에 보기

Service는 어디까지 노출하느냐에 따라 네 가지 타입으로 나뉜다.<br>
앞의 세 타입은 안쪽부터 한 겹씩 감싼 구조라서, NodePort는 ClusterIP를, LoadBalancer는 (대개) NodePort를 포함한다.<br>
ExternalName만 성격이 완전히 다르다.

| 타입 | 노출 범위 | 하는 일 |
| --- | --- | --- |
| ClusterIP (기본값) | 클러스터 내부 | 가상 IP와 DNS 이름으로 들어온 요청을 대상 Pod들에 로드밸런싱한다. 외부 트래픽은 받지 않는다 |
| NodePort | 클러스터 내부 + 노드 IP | ClusterIP를 감싸, 모든 노드의 같은 포트로 외부 트래픽을 받는다. 흐름은 결국 ClusterIP와 같다 |
| LoadBalancer | 외부 로드밸런서 주소 | 클러스터 밖에 있는 클라우드 프로바이더의 로드밸런서와 연동해 외부 트래픽을 받고, Service로 넘겨 L4 분배가 일어나게 한다. 로드밸런서에서 Pod까지의 경로는 환경에 따라 다르다 |
| ExternalName | 클러스터 내부 DNS 이름 | 클러스터 안에서 밖(외부 도메인)으로 나가는 요청을 위한 별칭이다. Pod를 가리키지 않는다 |

## 공통 준비 · 웹 Pod 3개 만들기

이제 각 타입을 뜯어보고 직접 적용해 본다.<br>
각 YAML을 표시된 파일 이름으로 같은 폴더에 저장하고, `kubectl`이 실습 클러스터에 연결된 상태에서 그 폴더에서 명령을 실행한다.<br>
명령은 Windows PowerShell과 `default` 네임스페이스 기준이다.<br>
앞의 세 Service(ClusterIP · NodePort · LoadBalancer)는 `app: storefront` 라벨이 붙은 같은 웹 Pod 3개를 가리키며, 원하는 Service만 골라 적용할 수 있다.<br>
ExternalName은 웹 Pod 없이 단독으로 실습할 수 있다.

그림의 점선은 리소스 사이의 설정 · 관리 관계를, 실선은 실제 연결이나 DNS 메시지의 흐름을 나타낸다.<br>
Pod A · B · C는 읽기 쉽게 붙인 예시 이름이다.

`replicas: 3`과 Pod 템플릿으로 nginx를 하나씩 실행하는 웹 Pod 3개를 만든다.<br>
`get pods`의 `IP`와 `NODE` 열에서 각 Pod의 주소와 배치된 노드를 확인한다.<br>
노드 수와 배치는 클러스터마다 달라진다.<br>
이후 Service를 추가해도 웹 Pod 수는 3개 그대로다.

<b>00-web-deployment.yaml</b>

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shop-web-deploy      # Pod 3개를 유지하는 Deployment 이름
spec:
  replicas: 3
  selector:
    matchLabels:
      app: storefront
  template:
    metadata:
      labels:
        app: storefront      # 아래 세 Service가 찾는 Pod 라벨
    spec:
      containers:
        - name: web-server
          image: nginxdemos/hello:plain-text
          ports:
            - containerPort: 80   # nginx가 요청을 받는 포트
```

```powershell
kubectl -n default apply -f 00-web-deployment.yaml
kubectl -n default rollout status deployment/shop-web-deploy
kubectl -n default get pods -l app=storefront -o wide
```

```mermaid
flowchart TD
  D["Deployment · shop-web-deploy"] -. "복제 수 3 유지" .-> RS["ReplicaSet"]
  subgraph N["워커 노드 · 배치 예시"]
    P1["Pod A · 자기 IP:80 · nginx"]
    P2["Pod B · 자기 IP:80 · nginx"]
    P3["Pod C · 자기 IP:80 · nginx"]
  end
  RS -.-> P1
  RS -.-> P2
  RS -.-> P3
```

## 1. ClusterIP

![](images/img-905318b8.png)

### 뜯어보기

- Service의 가장 기본이 되는 타입이며, `type`을 생략하면 ClusterIP가 된다. 쿠버네티스 클러스터 내부 통신 목적으로만 쓸 수 있고 외부 트래픽은 받을 수 없다.
- Pod에 부여되는 Pod IP는 내부 전용이고 수시로 바뀐다. 반면 Service 오브젝트는 <b>ClusterIP</b>라는 고정된 가상 IP를 가진다.
- ClusterIP가 받는 IP 대역을 Service CIDR(Cluster IP CIDR)이라고 한다. 클러스터의 Service CIDR은 다음처럼 확인할 수 있다. kube-apiserver의 `--service-cluster-ip-range` 플래그 값을 찾는 방법이라, kubeadm처럼 apiserver가 Pod로 도는 클러스터에서 결과가 나온다.

```bash
kubectl cluster-info dump | grep -m 1 service-cluster-ip-range
```

- Service는 Deployment 같은 다른 리소스와 마찬가지로 Label Selector로 연결할 Pod 목록을 관리한다. 고른 Pod들의 실제 IP:포트는 EndpointSlice에 기록된다.
- 역할을 나누면, Service는 클라이언트가 접속할 지점을 제공하고 EndpointSlice는 요청을 넘길 대상의 주소와 준비 상태를 기록한다. 라벨이 맞아도 아직 트래픽을 받을 준비(`Ready`)가 되지 않은 Pod, 예를 들어 readinessProbe를 통과하지 못한 Pod는 준비되지 않은 대상으로 표시되어 분배에서 빠진다. 그래서 막 뜨는 중이거나 상태가 나쁜 Pod로는 요청이 가지 않는다.
- ClusterIP로 들어온 요청은 대상 Pod들에 L4 계층에서 로드밸런싱된다.
- ClusterIP뿐 아니라 클러스터 내부 DNS가 Service 이름을 이 IP에 연결해 주므로, Service 이름만으로도 통신할 수 있다. 이처럼 배포된 애플리케이션이 어디에 있는지 이름으로 찾아내는 장치를 <b>서비스 디스커버리</b>라고 한다. Docker Compose에서도 서비스명으로 바로 다른 컨테이너를 부를 수 있는데, 같은 개념이다.

### 실습 · 주문 Pod가 웹 앱을 호출한다

주문을 처리하는 다른 Pod가 웹 Pod의 IP를 몰라도 늘 같은 이름으로 쇼핑몰에 접속하게 한다.

<b>01-clusterip.yaml</b>

```yaml
apiVersion: v1
kind: Service
metadata:
  name: shop-internal
spec:
  type: ClusterIP
  selector:
    app: storefront          # 이 라벨이 붙은 Pod를 선택
  ports:
    - port: 8080             # 다른 Pod가 shop-internal:8080으로 접속
      targetPort: 80         # 선택된 Pod에서 nginx가 듣는 포트
```

<b>명령과 관찰할 결과</b>

```powershell
kubectl -n default apply -f 01-clusterip.yaml
kubectl -n default get svc shop-internal
kubectl -n default get endpointslice -l kubernetes.io/service-name=shop-internal -o wide
kubectl -n default run shop-http-check --rm -i --restart=Never --image=busybox:1.36 -- wget -qO- http://shop-internal:8080
```

`get svc`에는 Service IP와 `8080/TCP`가 나온다.<br>
EndpointSlice의 주소를 공통 준비 단계의 Pod IP와 비교한다.<br>
마지막 명령은 임시 클라이언트 Pod에서 HTTP 요청을 한 번 보내고 종료한다.<br>
nginx 응답의 `Server address`에는 선택된 웹 Pod의 IP와 80번 포트가 보인다.

<b>적용 후 구성과 연결 경로</b>

`shop-internal` Service에 클러스터 내부용 가상 IP가 할당된다.<br>
클러스터 DNS는 `shop-internal`을 이 IP로 해석한다.<br>
쿠버네티스는 `app: storefront`에 맞는 Pod 주소와 준비 상태를 EndpointSlice에 기록하고, 클러스터 네트워크는 준비된 대상 중 하나로 새 연결을 보낸다.

```mermaid
flowchart TD
  S["논리 설정 · shop-internal / ClusterIP / port 8080"] -. "selector: app=storefront" .-> E["EndpointSlice · 웹 Pod 주소와 준비 상태"]
  subgraph N["실행 위치 예시 · 워커 노드"]
    A["호출하는 주문 Pod"] -->|"shop-internal:8080 → 가상 IP:8080"| R["노드의 Service 전달 규칙"]
    R -->|"이번 연결"| B["웹 Pod B · nginx:80"]
    C["웹 Pod A · nginx:80"]
    D["웹 Pod C · nginx:80"]
  end
  E -. "대상 목록 반영" .-> R
```

## 2. NodePort

![](images/img-5717d6fb.png)

### 뜯어보기

- NodePort는 Service를 클러스터 외부에 노출할 수 있는 타입이다.
- ClusterIP 타입을 한 번 더 감싸서 만들어진 것이므로, NodePort를 써도 ClusterIP를 동일하게 쓸 수 있다.
- NodePort Service는 <b>모든 쿠버네티스 노드의 같은 포트</b>를 연다. 포트 번호는 기본적으로 30000\~32767 범위에서 자동 배정되며, 이 범위 안에서 직접 지정할 수도 있다. 이 포트로 들어온 새 연결은 Service의 전달 규칙에 따라 준비된 Pod 하나로 연결된다. 그 Pod가 접속한 노드가 아닌 다른 노드에 있어도 된다.
- 즉, ClusterIP에 Service 포트와 Pod가 쓸 공통 타깃 포트를 지정하는 설정은 그대로 두고, 거기에 모든 노드 IP에 공통의 NodePort를 여는 설정이 추가된 것이다.

### 실습 · 개발 PC에서 노드 IP로 접속한다

노드 IP까지 통신할 수 있는 개발 PC에서 쇼핑몰을 열어 본다.<br>
노드에 접속할 때 쓸 번호를 `31000`으로 정한다.

<b>02-nodeport.yaml</b>

```yaml
apiVersion: v1
kind: Service
metadata:
  name: shop-node
spec:
  type: NodePort
  selector:
    app: storefront          # 이 라벨이 붙은 Pod를 선택
  ports:
    - port: 8080             # 클러스터 안에서는 shop-node:8080으로도 접속
      targetPort: 80         # 선택된 Pod에서 nginx가 듣는 포트
      nodePort: 31000        # 노드 IP와 함께 사용하는 포트
```

<b>명령과 관찰할 결과</b>

```powershell
kubectl -n default apply -f 02-nodeport.yaml
kubectl -n default get svc shop-node
kubectl get nodes -o wide
$nodeIP = Read-Host '이 PC에서 접근 가능한 노드 IP'
curl.exe "http://${nodeIP}:31000/"
```

`PORT(S)`의 `8080:31000/TCP`는 내부 Service 포트와 NodePort를 순서대로 표시한다.<br>
마지막 명령에 응답한 Pod는 접속한 노드와 다른 노드에 있을 수도 있다.<br>
`31000`이 비어 있고 PC에서 해당 노드 IP의 TCP 31000에 접근할 수 있어야 이 경로를 시험할 수 있다.

<b>적용 후 구성과 연결 경로</b>

`shop-node` Service에 ClusterIP와 NodePort `31000`이 할당된다.<br>
각 노드의 대상 인터페이스에 같은 번호의 전달 규칙이 생긴다.<br>
`8080`은 내부 Service 포트이고 `31000`은 노드로 들어오는 포트다.<br>
두 경로 모두 웹 Pod의 `80`으로 이어진다.

```mermaid
flowchart TD
  S["논리 설정 · shop-node / nodePort 31000 / targetPort 80"]
  PC["개발 PC"] -->|"노드 A의 IP:31000"| R
  subgraph NA["워커 노드 A"]
    R["NodePort 전달 규칙 · 31000"]
    P1["웹 Pod A · nginx:80"]
  end
  subgraph NB["워커 노드 B"]
    R2["NodePort 전달 규칙 · 31000"]
    P2["웹 Pod B · nginx:80"]
    P3["웹 Pod C · nginx:80"]
  end
  S -.-> R
  S -.-> R2
  R -->|"이번 연결은 노드 B의 Pod로 전달"| P2
```

NodePort에는 한계가 있다.<br>
클라이언트가 어느 노드의 IP로 접속할지 직접 골라야 하고, 그 노드가 죽으면 다른 노드로 자동으로 넘어가 주지 않는다.<br>
예를 들어 노드가 3개면 어느 노드로 접근해도 NodePort로 연결되지만, 어떤 노드가 살아 있는지는 클라이언트가 알 수 없다.<br>
그래서 모든 노드를 바라보는 로드밸런서가 앞에 하나 더 필요하다.<br>
브라우저는 NodePort에 직접 요청하는 대신 로드밸런서에 요청하고, 로드밸런서가 살아 있는 노드를 골라 보내면 이 단점이 사라진다.<br>
이것이 다음 타입인 LoadBalancer다.

## 3. LoadBalancer

![](images/img-abd81e16.png)

### 뜯어보기

- LoadBalancer 타입의 Service는 클라우드 프로바이더가 제공하는 로드밸런서와 연동되는 기능이다. Service를 만들면 클라우드 컨트롤러가 클러스터 밖에 로드밸런서를 <b>동적으로 생성</b>하고, Service를 지우면 함께 지운다.
- 예를 들어 AWS에서는 기본 클라우드 컨트롤러가 Classic Load Balancer를, AWS Load Balancer Controller를 설치하면 NLB를 만든다. L4인 Service와 달리 L7 로드밸런서인 ALB는 Ingress로 구성한다.
- 어떤 로드밸런서를 어떻게 만들지는 Service의 <b>어노테이션</b>으로 클라우드마다 지정한다. 예를 들어 AWS Load Balancer Controller가 이 Service를 맡아 NLB를 만들게 하려면 다음 어노테이션을 붙인다. 내부 전용 LB로 바꾸는 것 같은 다른 설정도 같은 방식으로 어노테이션을 추가한다.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: public-api-lb
  annotations:
    # AWS Load Balancer Controller가 NLB를 프로비저닝하게 한다
    service.beta.kubernetes.io/aws-load-balancer-type: external
spec:
  type: LoadBalancer
  selector:
    app: gateway-api
  ports:
    - name: http
      protocol: TCP
      port: 80         # 외부 LB 리스너 포트
      targetPort: 8080 # 컨테이너 포트
```

- 클라우드가 아닌 환경(온프레미스, minikube 같은 로컬 개발 클러스터)에는 로드밸런서를 만들어 줄 주체가 없어서, 그대로 쓰면 주소가 할당되지 않는다. 이때는 MetalLB 같은 기술을 설치하거나, minikube라면 `minikube tunnel`을 실행해 LoadBalancer 타입을 쓸 수 있다.
- LoadBalancer Service에도 ClusterIP가 할당된다. 외부 로드밸런서는 구현에 따라 노드의 NodePort를 거쳐 전달하거나 Pod IP로 직접 전달한다.

### 실습 · 고객이 로드밸런서 주소로 접속한다

고객에게 노드 목록을 알려 주지 않고 쇼핑몰 접속 주소 하나를 제공한다.

<b>03-loadbalancer.yaml</b>

```yaml
apiVersion: v1
kind: Service
metadata:
  name: shop-lb
spec:
  type: LoadBalancer
  selector:
    app: storefront          # 이 라벨이 붙은 Pod를 선택
  ports:
    - port: 8080             # 로드밸런서 주소로 접속할 때 사용하는 포트
      targetPort: 80         # 선택된 Pod에서 nginx가 듣는 포트
```

<b>명령과 관찰할 결과</b>

```powershell
kubectl -n default apply -f 03-loadbalancer.yaml
kubectl -n default get svc shop-lb -w
# EXTERNAL-IP에 값이 뜨면 Ctrl+C로 조회를 끝낸다.
$lbAddress = Read-Host '할당된 IP 또는 호스트 이름'
curl.exe "http://${lbAddress}:8080/"
```

`EXTERNAL-IP` 열에는 숫자 IP나 호스트 이름이 표시된다.<br>
해당 주소에 접근 가능한 PC에서 호출하면 nginx 응답이 온다.<br>
로드밸런서 연동이 없는 환경에서는 주소가 `\<pending>`으로 남을 수 있다.<br>
NodePort를 사용하는 구현에서는 `shop-lb`가 자체로 할당받은 포트를 쓰며, 앞 예제의 `shop-node:31000`에 의존하지 않는다.

<b>적용 후 구성과 연결 경로</b>

`shop-lb` Service를 만들면 연동된 컨트롤러가 로드밸런서를 구성하고 접속 IP 또는 호스트 이름을 Service 상태에 기록한다.<br>
이 YAML은 로드밸런서의 8080번 포트와 웹 Pod의 80번 포트를 연결한다.<br>
아래는 노드를 거치는 환경의 예다.<br>
구현에 따라 로드밸런서가 Pod IP를 직접 대상으로 삼을 수도 있다.

```mermaid
flowchart TD
  S["논리 설정 · shop-lb / port 8080 / targetPort 80"] -. "컨트롤러가 구성" .-> LB["로드밸런서 · 할당된 주소:8080"]
  U["클러스터 밖의 고객"] -->|"HTTP 연결"| LB
  subgraph N["클러스터 · 노드를 경유하는 구성 예시"]
    R["노드의 전달 규칙 · shop-lb용 NodePort"]
    P["웹 Pod C · nginx:80"]
    R -->|"이번 연결"| P
  end
  LB --> R
```

## 4. ExternalName

![](images/img-c1b3567a.png)

### 뜯어보기

- ExternalName은 앞의 세 타입과 전혀 다른 성격의 Service다. 들어오는 트래픽을 Pod로 보내는 것이 아니라, 클러스터 안에서 <b>밖으로 나가는 요청</b>의 목적지를 이름으로 바꿔 주는 용도다.
- Service가 Pod를 가리키는 대신 외부 도메인을 가리키도록 구성한다. 클러스터 DNS가 `externalName`에 지정된 도메인을 CNAME으로 응답하고, 클라이언트는 이름을 해석한 뒤 외부 서버에 직접 연결한다.
- 보통 클러스터 외부에 있는 레거시 시스템을 쿠버네티스로 마이그레이션하는 상황에 쓸 수 있다. 앱은 처음부터 Service 이름으로 호출하게 두고, 나중에 그 시스템이 클러스터 안으로 들어오면 Service만 바꾸면 된다.
- 다만 실제로는 앞의 세 타입에 비해 많이 쓰이지 않는다.

### 실습 · 외부 시스템을 클러스터 안의 별칭으로 찾는다

앱이 `partner-api`라는 이름으로 외부 시스템을 찾게 한다.<br>
실습에서는 외부 도메인으로 `example.com`을 사용하고 DNS 응답을 관찰한다.

<b>04-externalname.yaml</b>

```yaml
apiVersion: v1
kind: Service
metadata:
  name: partner-api
spec:
  type: ExternalName
  externalName: example.com  # 클러스터 DNS가 별칭에 대해 돌려주는 도메인
```

<b>명령과 관찰할 결과</b>

```powershell
kubectl -n default apply -f 04-externalname.yaml
kubectl -n default get svc partner-api
kubectl -n default run shop-dns-check --rm -i --restart=Never --image=busybox:1.36 -- nslookup -type=CNAME partner-api.default.svc.cluster.local.
```

`get svc`의 타입은 `ExternalName`이고 `CLUSTER-IP`는 `\<none>`이다.<br>
마지막 명령에서 `example.com`을 가리키는 CNAME을 확인한다.<br>
이 명령이 시험하는 범위는 그림의 ① · ②이고, ③은 이후 앱이 실제로 통신할 때의 경로다.<br>
DNS 접미사가 다른 클러스터에서는 `cluster.local`을 해당 접미사로 바꾼다.

<b>적용 후 구성과 연결 경로</b>

`partner-api` Service를 만들면 클러스터 DNS가 그 이름을 `example.com`의 CNAME(별칭)으로 응답한다.<br>
이 구성의 결과는 DNS 이름 하나다.<br>
웹 Pod, 전용 가상 IP, 트래픽을 중계하는 프록시는 생기지 않는다.<br>
외부 서버는 이미 존재하며 클라이언트가 DNS 조회 후 직접 연결한다.

```mermaid
flowchart TD
  S["논리 설정 · partner-api / externalName: example.com"] -. "DNS 별칭 등록" .-> D
  subgraph K["클러스터 내부"]
    P["호출하는 Pod"]
    D["클러스터 DNS"]
    P -->|"① partner-api의 이름 조회"| D
    D -->|"② CNAME = example.com"| P
  end
  P -->|"③ 대상 IP를 알아낸 후 앱이 직접 연결"| X["클러스터 밖 · 외부 서버"]
```

동작 원리와 구현별 차이는 [Kubernetes Service 공식 문서](https://kubernetes.io/ko/docs/concepts/services-networking/service/)에서 확인할 수 있다.

<!-- series:start -->

---

이전 글: [[쿠버네티스 네트워크] Namespace · CNI · Flannel · Service로 패킷 따라가기](../[쿠버네티스%20네트워크]%20Namespace%20·%20CNI%20·%20Flannel%20·%20Service로%20패킷%20따라가기/)

<!-- series:end -->
