# [쿠버네티스 네트워크] Namespace · CNI · Flannel · Service로 패킷 따라가기

## 패킷 하나를 따라가 보는 이유

Pod에 IP가 붙는다는 것도, Service를 만들면 이름으로 호출할 수 있다는 것도 알지만, 막상 "그래서 패킷이 실제로 어디를 지나가는가"라고 물으면 답하기 어렵다.<br>
쿠버네티스 네트워크는 기능 이름을 따로 외우기보다, <b>패킷 하나가 출발지 컨테이너에서 목적지 Pod까지 이동하는 장면을 순서대로</b> 따라가 보는 편이 훨씬 잘 이해된다.<br>
이 글은 Flannel을 기준으로 컨테이너의 Namespace부터 CNI, Service, kube-proxy까지를 하나의 흐름으로 잇는다.

쿠버네티스는 네트워크에 대해 <b>세 가지 요구사항</b>만 정해 둔다.<br>
이 요구사항은 CNI가 아니라 쿠버네티스가 정한 것이고, 구현은 CNI 플러그인에 맡긴다.

1. 모든 Pod는 클러스터 안에서 <b>고유한 IP</b>를 가진다.
2. 같은 노드의 Pod끼리 통신할 수 있다.
3. 다른 노드의 Pod와도 <b>NAT 없이</b> 그 IP 그대로 직접 통신할 수 있다.

공식 문서의 Pod 네트워크 모델은 여기에 몇 가지를 덧붙인다.

- Pod IP는 주소 계열마다 하나씩 받는다. IPv4 · IPv6 듀얼 스택 클러스터라면 Pod 하나가 두 주소를 가진다.
- NetworkPolicy 등으로 의도적으로 격리한 경우가 아니면, 같은 노드든 다른 노드든 프록시나 주소 변환 없이 직접 통신할 수 있어야 한다.
- 노드의 에이전트(kubelet, 시스템 데몬 등)는 그 노드의 모든 Pod와 통신할 수 있어야 한다.

예를 들어 다른 노드에 있는 api Pod가 `10.244.2.7`을 받고 TCP 8080에서 수신한다면, frontend Pod는 그냥 `10.244.2.7:8080`으로 요청하면 된다.<br>
호출하는 쪽은 api가 어느 노드에 배치됐는지 알아낼 필요가 없다.<br>
쿠버네티스는 이 약속만 정의하고, 실제 전달 경로는 클러스터의 네트워크 구현체(CNI 솔루션)가 만든다.

네트워크와 관련된 일은 여러 컴포넌트가 나눠 맡는다.<br>
아래 표가 글 전체의 지도다.

| 하는 일 | 담당 | 실행 형태 |
| --- | --- | --- |
| Pod의 Network Namespace 만들기 | 컨테이너 런타임 (containerd 등) | Pod 생성 시 |
| Pod에 인터페이스 · IP 붙이기 | CNI 플러그인 바이너리 | Pod마다 한 번 실행하고 종료 |
| 노드 사이 경로 · 오버레이 유지 | CNI 노드 에이전트 (flanneld, calico-node 등) | DaemonSet으로 항상 실행 |
| 이름 → IP 변환 | CoreDNS | Deployment로 항상 실행 |
| Service IP → Pod IP 변환 | kube-proxy (iptables · IPVS) 또는 Cilium | DaemonSet으로 항상 실행 |
| NetworkPolicy 적용 | CNI 솔루션 (Calico, Cilium 등) | 노드 에이전트 |

## 1. Namespace: 어디까지 격리하고 어디까지 공유할까

컨테이너는 별도의 가상 머신이 아니라 <b>Linux Namespace로 시야를 제한한 프로세스</b>다.<br>
Namespace 종류마다 격리하는 자원이 다르다.

| Namespace | 격리하는 것 |
| --- | --- |
| UTS | 호스트 이름 |
| IPC | 공유 메모리, 세마포어 같은 프로세스 간 통신 자원 |
| <b>Network</b> | <b>네트워크 인터페이스, IP, 라우팅 테이블, iptables, 포트 공간</b> |
| PID | 프로세스 ID (컨테이너 안에서는 자기 프로세스가 1번) |
| Mount | 파일 시스템 마운트 지점 |
| User | UID · GID 매핑 |

컨테이너마다 모든 것을 따로 쓰면 될 것 같지만, 쿠버네티스의 최소 배포 단위는 컨테이너가 아니라 <b>Pod</b>다.<br>
Pod 안에는 애플리케이션 컨테이너와 사이드카(로그 수집기, 프록시 등)처럼 서로 붙어서 움직여야 하는 컨테이너가 함께 들어간다.<br>
이 컨테이너들이 네트워크까지 완전히 분리되어 있으면 매번 서로의 IP를 찾아 연결해야 한다.<br>
그래서 쿠버네티스는 <b>Pod 안의 컨테이너들이 Network Namespace를 하나 공유</b>하게 만든다.

같은 Pod의 컨테이너는 한 집에 사는 룸메이트와 같다.<br>
방(PID · Mount · 파일 시스템)과 짐은 각자 관리하지만, 집 주소(IP)와 현관(포트)은 함께 쓴다.<br>
그 결과는 다음과 같다.

- Pod 안의 컨테이너들은 <b>같은 IP와 라우팅 테이블</b>을 쓰고, `localhost`로 서로 통신한다.
- <b>포트 공간도 하나</b>라서, 컨테이너 A가 8080을 쓰고 있으면 컨테이너 B는 8080을 쓸 수 없다 (`address already in use`).

공유 Network Namespace는 <b>pause 컨테이너</b>(인프라 컨테이너)가 갖고 있다.<br>
Pod가 만들어질 때 pause가 맨 먼저 떠서 아무 일도 하지 않고 Network Namespace를 붙잡고 있고, 앱 컨테이너들은 그 Namespace에 들어가(join) 실행된다.<br>
그래서 앱 컨테이너가 죽었다가 재시작해도 Pod의 IP는 바뀌지 않는다.

![Pod 안의 세 컨테이너가 Network Namespace 하나를 공유한다](images/img-c124ce9a.svg)
*Pod 안의 세 컨테이너가 Network Namespace 하나를 공유한다*

```bash
# 같은 Pod의 두 컨테이너에서 IP를 보면 똑같다
kubectl exec mypod -c app     -- ip addr show eth0
kubectl exec mypod -c sidecar -- ip addr show eth0

# 노드에서 pause 컨테이너(sandbox) 확인 (containerd 환경)
crictl pods
```

## 2. CNI: Pod에 IP를 붙여 주는 표준

Pod 안의 통신은 해결됐다.<br>
이제 Pod 바깥으로 나가야 한다.<br>
방금 만든 Network Namespace는 빈 방과 같아서 `lo` 말고는 인터페이스가 없다.<br>
여기에 랜선을 꽂고 IP를 주는 일을 <b>CNI</b>가 한다.

### CNI는 규약이고, 플러그인은 실행 파일이다

<b>CNI(Container Network Interface)</b>는 컨테이너 네트워킹을 제어하는 플러그인을 만들기 위한 표준이다.<br>
컨테이너를 네트워크에 붙이는 절차는 대략 정해져 있다: Network Namespace 생성 → 브리지 생성 → veth pair 생성 → 한쪽 끝은 컨테이너 안, 다른 끝은 브리지에 연결 → IP 할당 → 인터페이스 활성화 → NAT 설정.<br>
그런데 컨테이너 런타임과 오케스트레이터마다 이 네트워크 계층을 제각각 구현하면 각자 따로 발전해 호환이 깨진다.<br>
그래서 네트워크 설정을 <b>별도 플러그인으로 분리하고, 런타임이 플러그인을 부르는 방법만 공통 인터페이스로 정한 것</b>이 CNI다.<br>
CoreOS가 rkt를 위해 만들었고(Docker는 CNM이라는 다른 모델을 썼다), 쿠버네티스가 Pod 간 통신에 CNI를 채택하면서 사실상의 표준이 됐다.<br>
쿠버네티스뿐 아니라 Amazon ECS처럼 컨테이너 런타임을 포함한 여러 플랫폼이 CNI를 쓴다.

CNI는 지금 CNCF(Cloud Native Computing Foundation)가 관리하는 프로젝트이고, 스펙과 함께 bridge · host-local 같은 참조 플러그인을 제공한다.

![](images/img-3b695ac6.png)

예를 들어 web UI, login, 장바구니(cart) 컨테이너가 여러 호스트에 나뉘어 떠 있는 애플리케이션을 생각해 보자.<br>
세 컨테이너는 서로 통신해야 하는데, 서로 다른 호스트의 컨테이너끼리 통신하려면 그 사이의 네트워크를 구성해 주는 CNI가 반드시 설치되어 있어야 한다.

| 구분 | 무엇인가 | 예 |
| --- | --- | --- |
| CNI Spec | 런타임과 플러그인 사이의 호출 규약. 설정 형식(JSON), 명령(ADD · DEL · CHECK · VERSION), 환경 변수, 결과 형식을 정한다 | [github.com/containernetworking/cni](http://github.com/containernetworking/cni) |
| CNI 플러그인 | 규약을 따르는 <b>실행 파일</b> | bridge, host-local, flannel, calico |

책임은 깔끔하게 나뉜다.<br>
<b>런타임</b>은 Network Namespace를 만들고 플러그인을 ADD · DEL로 부르기만 한다.<br>
<b>플러그인</b>은 인터페이스를 만들고 IP를 할당하고 결과를 돌려준다.<br>
그래서 런타임을 바꾸지 않고도 플러그인을 Flannel에서 Calico로 바꿀 수 있다.

CNI 플러그인이 Pod 하나를 네트워크에 붙일 때 하는 일은 다음 네 가지로 정리된다.

1. Pod의 Network Namespace에 네트워크 인터페이스를 만든다.
2. Pod에 IP 주소를 할당한다.
3. Pod 쪽 인터페이스와 노드 쪽 인터페이스를 veth pair로 연결한다.
4. 라우팅 정보나 오버레이 네트워크 구성을 설정한다.

![](images/img-a980af27.png)

### 누가 CNI를 부르는가

![Pod 생성부터 CNI 플러그인 실행까지의 호출 구조 (Flannel)](images/img-bc268b4d.svg)
*Pod 생성부터 CNI 플러그인 실행까지의 호출 구조 (Flannel)*

1. kube-scheduler가 Pod를 노드에 배정하면, 그 노드의 <b>kubelet</b>이 apiserver를 watch하다가 이를 알아챈다.
2. kubelet은 CRI(gRPC)로 <b>containerd</b>에 Pod sandbox를 만들라고 요청한다. containerd는 pause 컨테이너와 Network Namespace를 만든다. kubelet이 CNI를 직접 부르지 않는다는 점에 주의한다 (dockershim이 제거된 1.24부터는 CNI 호출이 런타임 몫이다).
3. containerd가 `/etc/cni/net.d`에서 설정 파일을 고르고, `/opt/cni/bin`에서 설정의 `type`과 같은 이름의 실행 파일을 찾아 실행한다.
4. Flannel 플러그인은 직접 인터페이스를 만들지 않는다. flanneld가 써 둔 `/run/flannel/subnet.env`에서 이 노드의 서브넷을 읽은 뒤, <b>bridge 플러그인에 일을 넘긴다(delegate)</b>. bridge 플러그인은 cni0 · veth pair를 만들고, <b>host-local IPAM</b>에서 IP 하나를 받아 붙인다.
5. 결과(붙인 IP 등)가 JSON으로 containerd에 돌아오면, 그다음에 runc로 앱 컨테이너를 시작한다.

플러그인 호출은 단순하다.<br>
<b>환경 변수 + 표준 입력(JSON 설정)</b>으로 실행 파일을 부르고, 결과는 표준 출력(JSON)으로 받는다.

```bash
CNI_COMMAND=ADD \
CNI_CONTAINERID=abc123 \
CNI_NETNS=/var/run/netns/abc123 \
CNI_IFNAME=eth0 \
CNI_PATH=/opt/cni/bin \
/opt/cni/bin/bridge < /etc/cni/net.d/10-bridge.conf
```

| 환경 변수 | 의미 |
| --- | --- |
| `CNI_COMMAND` | `ADD`(연결) · `DEL`(해제) · `CHECK`(상태 확인) · `VERSION`(지원 버전) |
| `CNI_CONTAINERID` | 컨테이너(sandbox) ID |
| `CNI_NETNS` | 인터페이스를 만들 Network Namespace 경로 |
| `CNI_IFNAME` | 컨테이너 안 인터페이스 이름 (보통 `eth0`) |
| `CNI_PATH` | 플러그인 실행 파일을 찾을 경로 |

### 설정 파일과 실행 파일의 위치

| 경로 | 내용 | containerd 설정 키 |
| --- | --- | --- |
| `/opt/cni/bin/` | 플러그인 실행 파일 (bridge, host-local, loopback, portmap, flannel …) | `bin_dir` |
| `/etc/cni/net.d/` | 플러그인 설정 파일 (`.conf` 단일, `.conflist` 체이닝) | `conf_dir` |

```toml
# /etc/containerd/config.toml
[plugins."io.containerd.grpc.v1.cri".cni]
  bin_dir  = "/opt/cni/bin"
  conf_dir = "/etc/cni/net.d"
```

설정 디렉터리에 파일이 여러 개 있으면 <b>파일 이름 사전순으로 첫 번째 파일 하나만</b> 쓴다.<br>
그래서 `10-`, `99-` 같은 숫자 접두사로 우선순위를 정한다.<br>
기본 bridge 설정 예시는 다음과 같다.

```json
{
  "cniVersion": "1.0.0",
  "name": "mynet",
  "type": "bridge",
  "bridge": "cni0",
  "isGateway": true,
  "ipMasq": true,
  "ipam": {
    "type": "host-local",
    "subnet": "10.244.1.0/24",
    "routes": [ { "dst": "0.0.0.0/0" } ]
  }
}
```

| 필드 | 의미 |
| --- | --- |
| `type` | `/opt/cni/bin`에서 찾을 실행 파일 이름 |
| `bridge` | 만들거나 쓸 브리지 이름 |
| `isGateway` | 브리지에 IP를 주고 Pod의 기본 게이트웨이로 쓸지 |
| `ipMasq` | Pod가 클러스터 밖으로 나갈 때 노드 IP로 SNAT할지 |
| `ipam.type` | IP 할당을 맡길 IPAM 플러그인 |
| `ipam.subnet` | 이 노드에서 나눠 줄 Pod IP 대역 |
| `ipam.routes` | Pod 안에 넣을 경로 (`0.0.0.0/0` = 기본 경로) |

Flannel을 설치하면 생기는 설정은 훨씬 짧다.<br>
`ipam`이 없는데, 서브넷은 flanneld가 노드마다 정해 `subnet.env`에 써 두고, flannel 플러그인이 이 값으로 bridge + host-local 설정을 만들어 넘기기 때문이다.

```json
{
  "name": "cbr0",
  "cniVersion": "0.3.1",
  "plugins": [
    { "type": "flannel", "delegate": { "hairpinMode": true, "isDefaultGateway": true } },
    { "type": "portmap", "capabilities": { "portMappings": true } }
  ]
}
```

```bash
# /run/flannel/subnet.env (flanneld가 노드마다 작성)
FLANNEL_NETWORK=10.244.0.0/16   # 클러스터 전체 Pod 대역
FLANNEL_SUBNET=10.244.1.1/24    # 이 노드가 받은 대역 (cni0 = .1)
FLANNEL_MTU=1450                # VXLAN 포장 50바이트를 뺀 MTU
FLANNEL_IPMASQ=true
```

CNI를 교체할 때 자주 겪는 함정이 있다.<br>
이전 CNI의 설정 파일이 `/etc/cni/net.d`에 남아 있으면 사전순으로 그 파일이 먼저 선택돼 새 Pod가 `ContainerCreating`에서 멈춘다.<br>
설정 파일만 있고 실행 파일이 없을 때도 같다.<br>
CNI를 바꿀 때는 이전 설정 파일을 지우거나 옮긴다.

### IPAM: IP는 누가 나눠 주는가

| IPAM | 동작 | 쓰임 |
| --- | --- | --- |
| host-local | 노드에 할당된 대역 안에서 IP를 골라 `/var/lib/cni/networks/(네트워크명)/`에 파일로 기록 | 쿠버네티스에서 사실상 기본 (Flannel 등) |
| dhcp | 외부 DHCP 서버에서 임대 | 쿠버네티스에서는 거의 안 씀 |
| 자체 IPAM | 솔루션이 클러스터 전체 대역을 직접 관리 | Calico(calico-ipam), Weave, Cilium |

### 실제 CNI 솔루션은 두 겹으로 되어 있다

Pod마다 한 번 실행되고 끝나는 바이너리로는 "다른 노드로 가는 경로를 계속 관리하는" 일을 할 수 없다.<br>
그래서 Flannel · Calico · Cilium 같은 솔루션은 두 겹으로 나뉜다.

| 층 | 위치 · 생명주기 | 하는 일 |
| --- | --- | --- |
| CNI 바이너리 | `/opt/cni/bin`, Pod 생성 · 삭제 때마다 실행 후 종료 | veth 생성, IP 할당 (노드 안 연결) |
| 노드 에이전트 | DaemonSet Pod, 항상 실행 | 노드 서브넷 관리, 노드 간 라우팅 · 오버레이, NetworkPolicy 규칙 |

설치할 때는 DaemonSet의 init container가 바이너리를 호스트의 `/opt/cni/bin`에 복사하고 설정 파일을 `/etc/cni/net.d`에 만든다.<br>
에이전트 Pod 자신은 `hostNetwork: true`로 노드 네트워크를 그대로 쓰기 때문에, "CNI가 없으면 CNI Pod도 못 뜬다"는 닭과 달걀 문제가 생기지 않는다.

## 3. 같은 노드 안: veth pair와 cni0 브리지

bridge 플러그인이 만드는 핵심 부품은 두 가지다.

- <b>veth pair</b>: 양 끝이 이어진 가상 랜선. 한쪽 끝으로 들어간 패킷은 반드시 반대쪽 끝으로 나온다. 한쪽은 Pod 안의 `eth0`, 다른 쪽은 노드의 `vethXXX`가 된다.
- <b>cni0 브리지</b>: 노드 안의 가상 L2 스위치. 모든 Pod의 veth가 여기 꽂히고, 브리지 자신은 `10.244.1.1`을 갖고 Pod들의 기본 게이트웨이가 된다.

플러그인이 하는 일을 명령으로 풀면 다음과 같다.

```bash
# (노드에서 처음 한 번) 브리지 만들기
ip link add cni0 type bridge
ip addr add 10.244.1.1/24 dev cni0
ip link set cni0 up

# (Pod마다) veth pair를 만들고 한쪽을 Pod netns로 넣기
ip link add vethXXX type veth peer name eth0
ip link set eth0 netns cni-abc123
ip link set vethXXX master cni0
ip link set vethXXX up

# Pod netns 안에서 IP · 기본 경로 설정
ip netns exec cni-abc123 ip addr add 10.244.1.10/24 dev eth0
ip netns exec cni-abc123 ip link set eth0 up
ip netns exec cni-abc123 ip route add default via 10.244.1.1
```

![같은 노드의 Pod A → Pod B: veth → cni0 → veth](images/img-685430ea.svg)
*같은 노드의 Pod A → Pod B: veth → cni0 → veth*

Pod A(`10.244.1.10`)가 Pod B(`10.244.1.11`)로 보내면, 둘은 같은 `/24` 대역이므로 라우팅 없이 ARP로 B의 MAC을 찾아 바로 보낸다.<br>
패킷은 A의 `eth0` → `vethA` → cni0(MAC 주소 표를 보고 스위칭) → `vethB` → B의 `eth0`으로 간다.<br>
노드의 물리 NIC는 전혀 거치지 않는다.

veth의 짝은 `@ifN` 표기로 찾는다.<br>
Pod 안에서 `ip link`를 보면 `3: eth0@if7`처럼 나오는데, "내 짝은 상대 쪽(노드)의 7번 인터페이스"라는 뜻이다.<br>
노드에서 `ip link`로 7번을 찾으면 `7: vethb42afc2f@if3`이 보인다.<br>
인터페이스 번호는 Namespace마다 따로 매기므로, 노드의 veth 여러 개가 모두 `@if3`이어도 정상이다.

## 4. 다른 노드로: 물리 네트워크는 Pod 대역을 모른다

Flannel은 클러스터 전체 Pod 대역(`10.244.0.0/16`)을 노드마다 `/24`씩 나눠 준다.<br>
Node 1은 `10.244.1.0/24`, Node 2는 `10.244.2.0/24`를 쓴다.

Node 1의 Pod A가 Node 2의 Pod B(`10.244.2.30`)로 보내면, 패킷은 cni0을 지나 노드의 기본 경로를 따라 물리 네트워크로 나간다.<br>
그런데 물리 스위치와 라우터가 아는 것은 `192.168.100.0/24` 같은 <b>노드 대역뿐</b>이다.<br>
`10.244.2.30`은 처음 보는 주소라서 어디로 보낼지 모르고 버린다.<br>
클라우드라면 VPC가 "내가 할당하지 않은 IP"라며 버린다(AWS의 Source/Dest Check).

![물리 네트워크는 Pod 대역(10.244.x.x)을 모른다](images/img-d3522867.svg)
*물리 네트워크는 Pod 대역(10.244.x.x)을 모른다*

해결책은 두 갈래다.<br>
물리 네트워크에게 <b>Pod 대역 경로를 알려 주거나</b>, 물리 네트워크가 아는 <b>노드 주소로 포장해서</b> 보내는 것이다.

### 방법 1. Native Routing: 경로를 알려 준다

각 노드(와 필요하면 라우터)에 "이 Pod 대역은 저 노드로 가라"는 경로를 넣는다.

```bash
# Node 1의 라우팅 테이블
10.244.2.0/24 via 192.168.100.12 dev eth0
```

![Native Routing: Pod 패킷이 포장 없이 그대로 노드 사이를 오간다](images/img-9f4720bc.svg)
*Native Routing: Pod 패킷이 포장 없이 그대로 노드 사이를 오간다*

패킷의 출발지 · 목적지가 Pod IP 그대로이므로 tcpdump로 추적하기 쉽고, 포장 비용이 없어 가장 빠르다.<br>
대신 경로를 누가 어떻게 관리하느냐가 핵심이 된다.

- <b>손으로 넣기</b> (Kubernetes the Hard Way): 노드가 늘 때마다 모든 노드에 추가해야 하고, 재부팅하면 사라진다.
- <b>Flannel host-gw 백엔드</b>: flanneld가 노드마다 위 경로를 자동으로 넣는다. 단, 노드들이 <b>같은 L2 네트워크</b>에 있어야 한다 (다음 홉이 바로 상대 노드여야 하므로).
- <b>Calico BGP</b>: 각 노드가 BGP로 자기 Pod 대역을 광고해, 라우터까지 경로를 배운다. L3로 떨어진 노드 사이에서도 된다.
- <b>클라우드 네이티브</b>: AWS VPC CNI, GKE VPC-native, Azure CNI처럼 Pod에 처음부터 VPC가 아는 IP를 준다.

### 방법 2. Overlay Network (VXLAN): 포장해서 보낸다

물리 네트워크를 전혀 건드리지 않는 방법이다.<br>
Pod 패킷을 통째로 <b>노드 IP가 적힌 바깥 패킷 안에 넣어서</b> 보낸다.<br>
물리 네트워크는 바깥 헤더(노드 → 노드)만 보고 평소처럼 전달하고, 도착한 노드가 포장을 벗겨 안쪽 Pod 패킷을 꺼낸다.<br>
택배 상자 안에 편지를 넣어 보내는 것과 같다.<br>
Flannel의 기본 백엔드가 이 <b>VXLAN</b>이다.

![VXLAN: flannel.1이 Pod 패킷을 노드 주소로 한 번 더 감싼다](images/img-afedaa4e.svg)
*VXLAN: flannel.1이 Pod 패킷을 노드 주소로 한 번 더 감싼다*

1. Pod A의 패킷이 cni0에 도착한다. Node 1의 라우팅 테이블에는 flanneld가 넣어 둔 `10.244.2.0/24 via 10.244.2.0 dev flannel.1 onlink` 경로가 있어서, 패킷은 <b>flannel.1</b>로 간다.
2. flannel.1은 VXLAN 터널의 끝점(<b>VTEP</b>)이다. flanneld가 미리 채워 둔 ARP · FDB 표를 보고 "10.244.2.0 대역의 VTEP은 192.168.100.12에 있다"는 것을 안다.
3. 커널이 원래 Pod 패킷 앞에 <b>VXLAN 헤더(VNI 1) + UDP(목적지 포트 8472) + 바깥 IP(192.168.100.11 → 192.168.100.12)</b>를 붙여 eth0으로 내보낸다.
4. 물리 네트워크는 노드 → 노드 패킷으로 보고 그대로 전달한다.
5. Node 2의 커널이 UDP 8472로 들어온 패킷을 flannel.1에서 풀고, 안쪽 패킷(목적지 `10.244.2.30`)을 cni0 → veth → Pod B로 넘긴다.

```bash
# VXLAN 인터페이스 정보 (VNI · 포트 · 바깥 출구)
ip -d link show flannel.1
# 다른 노드 Pod 대역으로 가는 경로
ip route | grep flannel.1
# 상대 VTEP의 MAC ↔ 노드 IP 매핑 (FDB)
bridge fdb show dev flannel.1
# 실제로 포장된 패킷 보기
tcpdump -ni eth0 udp port 8472
```

포장에는 대가가 있다.<br>
VXLAN 포장은 <b>50바이트</b>(바깥 Ethernet 14 + IP 20 + UDP 8 + VXLAN 8)를 차지하므로, 노드 MTU가 1500이면 Pod MTU는 1450으로 줄어든다.<br>
MTU가 어긋나면 작은 요청은 잘 되는데 큰 응답만 멈추는 증상이 생긴다.<br>
포장하고 푸는 CPU 비용도 든다.

| 비교 | Native Routing | Overlay (VXLAN) |
| --- | --- | --- |
| 패킷 모양 | Pod IP 그대로 | Pod 패킷을 노드 IP 패킷으로 감쌈 |
| 물리 네트워크 요구 | Pod 대역 경로를 알아야 함 (L2 인접 · BGP · VPC 라우팅) | 노드끼리 UDP 8472로 통하기만 하면 됨 |
| 성능 | 포장 비용 없음, MTU 그대로 | 헤더 50바이트 · 포장 처리 비용 |
| 추적 · 디버깅 | 쉬움 | 바깥 · 안쪽 헤더를 같이 봐야 함 |
| 대표 | Flannel host-gw, Calico BGP, AWS VPC CNI | Flannel VXLAN(기본), Calico VXLAN · IPIP, Cilium Geneve |

## 5. Service와 kube-proxy: ClusterIP는 가상 IP다

Pod는 장애나 재배포 때마다 새 IP로 다시 만들어지고, replica 수도 늘고 준다.<br>
그래서 Pod IP를 직접 부르지 않고 Service의 고정된 ClusterIP와 DNS 이름을 쓴다.<br>
Service는 selector에 맞는 Pod들의 실제 IP:포트 목록을 <b>EndpointSlice</b>로 관리하고, Pod가 교체되면 컨트롤러가 이 목록을 자동으로 갱신한다.<br>
각 노드의 <b>kube-proxy</b>는 EndpointSlice를 지켜보다가 "ClusterIP로 온 패킷을 이 Pod들 중 하나로 보내라"는 규칙을 노드 커널(iptables · IPVS)에 써 둔다.

여기서 중요한 사실은 <b>ClusterIP가 어떤 인터페이스에도 붙어 있지 않은 가상 IP</b>라는 점이다.<br>
ClusterIP로 가는 패킷을 받아 주는 장치는 없고, 패킷이 노드를 떠나기 전에 커널 규칙이 목적지를 실제 Pod IP로 바꿔 버릴 뿐이다.<br>
그래서 iptables 모드에서는 ClusterIP에 `ping`을 해도 응답이 없다 (규칙이 TCP · UDP 포트에만 걸려 있다).<br>
Service가 동작하지 않는 것이 아니다.

## 6. `curl http://backend-api` 뒤에서 벌어지는 일

지금까지의 부품을 모두 엮어 보자.<br>
Node 1의 Order Pod(`10.244.1.10`)가 같은 네임스페이스의 backend-api Service를 부른다.

```bash
curl http://backend-api/api
```

![이름 해석 → ClusterIP → DNAT → 노드 간 전달 → 도착](images/img-80590273.svg)
*이름 해석 → ClusterIP → DNAT → 노드 간 전달 → 도착*

<b>① CoreDNS가 Service 이름을 ClusterIP로 바꾼다</b>

Pod의 `/etc/resolv.conf`는 kubelet이 만들어 넣으며, nameserver가 CoreDNS의 Service IP(kube-dns)다.

```bash
nameserver 10.96.0.10
search default.svc.cluster.local svc.cluster.local cluster.local
options ndots:5
```

`backend-api`처럼 점이 5개보다 적은 이름은 search 목록을 차례로 붙여 본다.<br>
그래서 같은 네임스페이스라면 첫 시도인 `backend-api.default.svc.cluster.local`에서 바로 `10.96.0.50`을 얻는다.<br>
다른 네임스페이스의 Service는 `backend-api.(네임스페이스)`처럼 네임스페이스까지 적어야 한다.<br>
CoreDNS로 가는 이 질의도 kube-dns Service를 거치므로, 아래 ③과 같은 DNAT를 똑같이 겪는다.

<b>② 클라이언트는 ClusterIP를 목적지로 패킷을 만든다</b>

Order Pod의 애플리케이션은 아무것도 모른 채 `10.244.1.10:41000 → 10.96.0.50:80` 패킷을 만들어 eth0으로 내보낸다.<br>
패킷은 veth를 지나 노드의 네트워크 스택에 들어온다.

<b>③ kube-proxy가 써 둔 iptables 규칙이 실제 Pod로 DNAT한다</b>

노드 커널의 nat 테이블에서 패킷이 규칙을 따라 내려간다.

- `KUBE-SERVICES`: 목적지가 `10.96.0.50:80`인 패킷을 이 Service의 체인으로 보낸다.
- `KUBE-SVC-…`: Endpoint가 3개라면 1/3, 1/2, 나머지 확률로 하나를 무작위로 고른다 (`-m statistic --mode random`).
- `KUBE-SEP-…`: 고른 Endpoint로 <b>목적지 주소를 바꾼다(DNAT)</b>.

```txt
10.244.1.10:41000 → 10.96.0.50:80
                      ↓ DNAT
10.244.1.10:41000 → 10.244.2.30:8080
```

```bash
# Service 체인 확인
iptables -t nat -L KUBE-SERVICES -n | grep backend-api
# 변환 기록(conntrack) 확인
conntrack -L -d 10.96.0.50
```

<b>④ 목적지 Pod가 다른 노드면, 4장의 방법으로 넘어간다</b>

이제 목적지는 평범한 Pod IP다.<br>
같은 노드면 cni0으로, 다른 노드면 Flannel VXLAN(flannel.1 → eth0 → 물리 네트워크) 또는 Native Routing으로 Node 2에 간다.

<b>⑤ 도착, 그리고 응답</b>

Node 2에서 포장을 벗긴 패킷이 cni0 → veth를 거쳐 backend-api Pod의 8080 포트에 도착한다.<br>
응답은 `10.244.2.30:8080 → 10.244.1.10:41000`으로 출발하는데, Node 1 커널의 <b>conntrack</b>이 ③에서 한 변환을 기억하고 있다가 출발지를 `10.96.0.50:80`으로 되돌려 놓는다.<br>
그래서 Order Pod 입장에서는 자기가 보낸 ClusterIP가 답한 것으로 보이고, TCP 연결이 정상으로 이어진다.

![패킷 주소 변화 한눈에 보기 (파랑 = 바뀐 주소, 베이지 = 노드 사이 포장)](images/img-9209dec1.svg)
*패킷 주소 변화 한눈에 보기 (파랑 = 바뀐 주소, 베이지 = 노드 사이 포장)*

한 줄짜리 `curl` 뒤에는 결국 <b>DNS 조회 → ClusterIP 매칭 → Endpoint 선택 → DNAT → 노드 간 라우팅(또는 VXLAN) → 역변환</b>이 순서대로 이어져 있다.

## 7. CNI 솔루션 비교와 NetworkPolicy

NetworkPolicy는 쿠버네티스 API일 뿐이고, 실제로 패킷을 막는 일은 CNI 솔루션이 한다.<br>
참조 플러그인(bridge 등)만으로는 같은 노드 통신밖에 안 되므로, 실제 클러스터는 오버레이 · IPAM · NetworkPolicy를 묶은 솔루션을 쓴다.

| 솔루션 | 노드 간 통신 | IPAM | NetworkPolicy |
| --- | --- | --- | --- |
| bridge (참조 플러그인) | ✗ (같은 노드만) | host-local | ✗ |
| Flannel | VXLAN · host-gw | host-local | ✗ |
| Calico | BGP · VXLAN · IPIP | calico-ipam | ✓ |
| Cilium | Geneve · VXLAN · Native (eBPF) | 자체 | ✓ (L7까지) |
| Canal | Flannel VXLAN | host-local | ✓ (Calico가 담당) |

<b>Flannel은 NetworkPolicy를 구현하지 않는다</b>. Flannel 환경에서 NetworkPolicy를 만들면 오류 없이 생성은 되지만 아무것도 막지 못한다.<br>
정책이 필요하면 Calico · Cilium(또는 Canal)을 고른다.

## 8. 막혔을 때 어디부터 볼까

| 증상 | 의심할 곳 | 확인 |
| --- | --- | --- |
| 노드가 `NotReady`, Pod가 `ContainerCreating` | CNI 미설치 · 설정 파일 없음 · 실행 파일 없음 | `ls /etc/cni/net.d /opt/cni/bin`, `kubectl describe pod` 이벤트 |
| CNI를 바꿨는데 새 Pod가 안 뜸 | 이전 CNI 설정 파일이 사전순으로 먼저 선택됨 | `ls /etc/cni/net.d` |
| 같은 노드는 되는데 다른 노드 Pod만 안 됨 | 노드 간 UDP 8472 차단(VXLAN), 경로 누락 | `ip route`, `tcpdump -ni eth0 udp port 8472` |
| 작은 요청은 되는데 큰 응답만 멈춤 | MTU 불일치 | Pod · flannel.1 · eth0의 MTU 비교 |
| Pod IP로는 되는데 Service 이름으로 안 됨 | CoreDNS 문제 | `kubectl exec -- nslookup backend-api` |
| Service 이름은 풀리는데 접속이 안 됨 | Endpoint 없음 (selector · readiness) 또는 kube-proxy 규칙 | `kubectl get endpointslice`, `iptables -t nat -L KUBE-SERVICES -n` |
| ClusterIP에 ping이 안 됨 | 정상 (가상 IP, TCP · UDP 포트에만 규칙) | `curl`로 포트를 지정해 확인 |

> <b>한 장 요약</b>
>
> - <b>Pod 안</b>: 컨테이너들이 pause가 쥔 Network Namespace 하나를 공유 → `localhost` 통신, 포트 공유.
> - <b>Pod 만들 때</b>: kubelet → containerd → CNI 바이너리(ADD). Flannel은 flanneld의 서브넷 정보로 bridge + host-local에 위임해 veth · cni0 · IP를 만든다.
> - <b>같은 노드</b>: veth → cni0(L2 스위치) → veth.
> - <b>다른 노드</b>: 물리 네트워크는 Pod 대역을 모른다 → 경로를 알려 주거나(Native Routing) 노드 주소로 포장한다(VXLAN, flannel.1, UDP 8472, MTU −50).
> - <b>Service</b>: 이름 → CoreDNS → ClusterIP(가상) → kube-proxy의 iptables DNAT → 실제 Pod. 응답은 conntrack이 되돌린다.
> - <b>NetworkPolicy</b>가 필요하면 Flannel이 아니라 Calico · Cilium.

<!-- series:start -->

---

다음 글: [[쿠버네티스 네트워크] Service 타입 네 가지: ClusterIP · NodePort · LoadBalancer · ExternalName 실습](../[쿠버네티스%20네트워크]%20Service%20타입%20네%20가지%20-%20ClusterIP%20·%20NodePort%20·%20LoadBalancer%20·%20ExternalName%20실습/)

<!-- series:end -->
