# 기출: NetworkPolicy를 지원하는 CNI 설치하기 (Flannel vs Calico)

## 문제

```txt
다음 조건을 만족하는 CNI(Container Network Interface)를 설치하고 구성하세요.
아래 옵션 중 하나를 선택할 수 있습니다:

다음 매니페스트를 사용한 Flannel
https://github.com/flannel-io/flannel/releases/download/v0.26.1/kube-flannel.yml

다음 매니페스트를 사용한 Calico
https://raw.githubusercontent.com/projectcalico/calico/v3.29.2/manifests/tigera-operator.yaml

선택한 CNI는 다음 조건을 허용해야 합니다:

Pod 간 통신

NetworkPolicy 적용

매니페스트 파일을 사용하여 설치해야 함(Helm 사용 금지)
```

## 무엇을 고를까: NetworkPolicy가 갈림길이다

CNI는 Pod에 인터페이스와 IP를 붙이고 노드 사이 통신을 만들어 주는 플러그인이다. 동작 원리는 [[쿠버네티스 네트워크] Namespace · CNI · Flannel · Service로 패킷 따라가기](../../../05.Infra/쿠버네티스/[시리즈]%20쿠버네티스%20네트워크%20깊게%20파기/[쿠버네티스%20네트워크]%20Namespace%20·%20CNI%20·%20Flannel%20·%20Service로%20패킷%20따라가기/)에 정리했다. CNI가 없으면 노드가 `NotReady`로 남고 Pod는 `ContainerCreating`에서 멈춘다.

두 옵션 모두 "Pod 간 통신"은 만족한다. 갈리는 조건은 <b>NetworkPolicy 적용</b>이다. NetworkPolicy는 쿠버네티스 API일 뿐이고, 실제로 패킷을 막는 일은 CNI 솔루션이 한다. <b>Flannel은 NetworkPolicy를 구현하지 않는다</b>. Flannel 환경에서도 NetworkPolicy 오브젝트는 오류 없이 만들어지지만 아무 트래픽도 막지 못한다. 그래서 답은 <b>Calico</b>다.

| 조건 | Flannel | Calico |
| --- | --- | --- |
| Pod 간 통신 | ✓ (VXLAN · host-gw) | ✓ (BGP · VXLAN · IPIP) |
| NetworkPolicy 적용 | ✗ | ✓ |
| 매니페스트로 설치 | ✓ | ✓ |

## 풀이: Calico를 operator 방식으로 설치

주어진 `tigera-operator.yaml`은 <b>operator만</b> 설치한다. operator는 `Installation` 리소스를 보고 실제 Calico(calico-node DaemonSet 등)를 띄우므로, 같은 버전의 `custom-resources.yaml`도 적용해야 설치가 끝난다.

### 1. operator 설치

```bash
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.29.2/manifests/tigera-operator.yaml
```

`apply` 대신 `create`를 쓴다. operator 매니페스트의 CRD가 커서 `apply`가 남기는 `last-applied-configuration` 주석 크기 제한(256KiB)에 걸려 실패할 수 있기 때문이다.

### 2. 클러스터의 Pod CIDR 확인

```bash
kubectl -n kube-system get cm kubeadm-config -o yaml | grep podSubnet
# 또는
kubectl cluster-info dump | grep -m1 cluster-cidr
```

### 3. Installation 리소스의 CIDR을 맞춰 생성

```bash
curl -O https://raw.githubusercontent.com/projectcalico/calico/v3.29.2/manifests/custom-resources.yaml
vi custom-resources.yaml
kubectl create -f custom-resources.yaml
```

```yaml
apiVersion: operator.tigera.io/v1
kind: Installation
metadata:
  name: default
spec:
  calicoNetwork:
    ipPools:
      - name: default-ipv4-ippool
        blockSize: 26
        cidr: 10.244.0.0/16        # 2단계에서 확인한 podSubnet으로 바꾼다 (기본값 192.168.0.0/16)
        encapsulation: VXLANCrossSubnet
        natOutgoing: Enabled
        nodeSelector: all()
```

`cidr`가 클러스터 Pod CIDR(kubeadm의 `--pod-network-cidr`)과 다르면 Pod IP가 엉뚱한 대역에서 나오거나 라우팅이 꼬인다. 시험에서 가장 많이 놓치는 부분이다.

### 4. 확인

```bash
kubectl get pods -n tigera-operator
kubectl get pods -n calico-system -w     # calico-node, calico-kube-controllers 등이 Running
kubectl get nodes                         # NotReady → Ready
```

NetworkPolicy가 실제로 동작하는지는 기본 차단 정책 하나로 확인할 수 있다.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
  namespace: default
spec:
  podSelector: {}        # 네임스페이스의 모든 Pod
  policyTypes:
    - Ingress            # 허용 규칙이 없으므로 들어오는 트래픽 전부 차단
```

이 정책을 적용한 뒤 다른 Pod에서 `default` 네임스페이스의 Pod로 `curl`을 보내 응답이 끊기면 NetworkPolicy가 적용되고 있는 것이다. 확인이 끝나면 정책을 지운다.

## 주의할 점

- <b>Helm을 쓰지 않는다</b>. 문제 조건이 매니페스트 설치다.
- 이미 다른 CNI(예: Flannel)가 깔려 있었다면 `/etc/cni/net.d`에 남은 이전 설정 파일이 사전순으로 먼저 선택될 수 있다. 새 Pod가 계속 `ContainerCreating`이면 이 디렉터리부터 본다.
- 매니페스트 URL의 버전(`v3.29.2`)을 operator와 custom-resources에서 똑같이 맞춘다.
