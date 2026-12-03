# Deployment 밖의 주요 오브젝트: 노출 · 설정 · 상태 · 스토리지 · 자가 치유

## 한눈에 보기

Deployment로 Pod를 띄우는 것만으로는 서비스가 완성되지 않는다. 트래픽을 Pod까지 보내고, 설정을 주입하고, 데이터를 남기고, 죽은 Pod를 살리고 개수를 조절하는 일을 각각 다른 오브젝트가 맡는다.

| 역할 | 오브젝트 |
| --- | --- |
| 트래픽 노출과 연결 | Service, Ingress |
| 설정과 민감 정보 분리 | ConfigMap, Secret |
| 상태 저장과 노드 단위 배치 | StatefulSet, DaemonSet |
| 스토리지 연결 | PV, PVC |
| 자가 치유와 스케일링 | Liveness · Readiness · Startup Probe, HPA |

## 트래픽 노출과 연결: Service, Ingress

Pod는 다시 만들어질 때마다 IP가 바뀐다. 그래서 Pod IP로 직접 통신하면 Pod가 교체될 때마다 연결이 끊긴다.

<b>Service</b>는 Label Selector로 대상 Pod들을 묶어 <b>고정된 가상 IP와 DNS 이름</b>을 부여하고, 들어온 트래픽을 살아 있는 Pod들로 로드밸런싱한다. 클러스터 안에서는 `<서비스명>.<네임스페이스>.svc.cluster.local` 같은 이름으로 찾아갈 수 있다. 노출 범위에 따라 클러스터 내부용 `ClusterIP`(기본값), 노드 포트로 여는 `NodePort`, 클라우드 로드밸런서를 붙이는 `LoadBalancer` 타입이 있다.

<b>Ingress</b>는 클러스터 외부에서 들어오는 HTTP 요청을 <b>호스트(도메인)나 URL 경로 기준</b>으로 내부 Service에 라우팅하는 규칙 오브젝트다. 예를 들어 `api.example.com`은 API Service로, `/admin` 경로는 관리자 Service로 보낼 수 있다. Ingress는 규칙일 뿐이라, 실제로 트래픽을 처리하는 Ingress Controller(예: ingress-nginx)가 클러스터에 설치돼 있어야 동작한다.

## 설정과 민감 정보 분리: ConfigMap, Secret

설정값을 컨테이너 이미지에 넣어 두면 설정이 바뀔 때마다 이미지를 다시 만들어야 한다. 그래서 설정을 별도 오브젝트로 빼 두고, Pod에 환경 변수나 파일(볼륨)로 주입한다.

- <b>ConfigMap</b> : 일반 설정 데이터를 키-값 또는 파일 형태로 관리한다.
- <b>Secret</b> : 비밀번호, 토큰, 인증서 같은 민감 정보를 관리한다. 값은 base64로 인코딩되어 저장되지만 이것은 암호화가 아니다. 기본 설정에서는 누구나 디코딩할 수 있으므로, RBAC으로 접근을 막고 etcd 암호화를 켜는 식으로 따로 보호해야 한다.

## 상태 저장과 노드 단위 배치: StatefulSet, DaemonSet

<b>StatefulSet</b>은 Pod마다 <b>고정된 네트워크 신원과 독립된 영속 스토리지(PVC)</b>를 유지해야 하는 상태성 워크로드(DB, 메시지 큐 등)에 쓴다. Deployment의 Pod는 이름이 무작위이고 서로 구분되지 않지만, StatefulSet의 Pod는 `db-0`, `db-1`처럼 순번이 붙은 이름을 갖고, 다시 만들어져도 같은 이름과 같은 PVC를 그대로 물려받는다. Pod 생성과 삭제도 순번 순서대로 하나씩 진행한다.

<b>DaemonSet</b>은 클러스터의 <b>모든 노드마다 Pod를 1개씩</b> 자동으로 띄운다. 노드가 새로 추가되면 그 노드에도 자동으로 Pod가 생긴다. 로그 수집기, 모니터링 에이전트, 네트워크 플러그인처럼 노드마다 하나씩 있어야 하는 것들에 쓴다.

## 스토리지 연결: PV, PVC

<b>PV(PersistentVolume)</b>는 클러스터에 프로비저닝된 실제 스토리지 자원이고, <b>PVC(PersistentVolumeClaim)</b>는 워크로드가 "이 용량에 이 접근 모드인 스토리지를 달라"고 요청하는 명세다. 조건이 맞는 PV와 PVC가 연결(Bound)되고, Pod는 PVC를 통해 스토리지를 쓴다.

접근 모드에는 한 노드에서만 읽고 쓰는 `ReadWriteOnce`, 여러 노드에서 읽기만 하는 `ReadOnlyMany`, 여러 노드에서 읽고 쓰는 `ReadWriteMany`가 있다. PV는 관리자가 미리 만들어 둘 수도 있고(정적 프로비저닝), StorageClass를 지정한 PVC가 들어오면 그때 자동으로 만들어질 수도 있다(동적 프로비저닝).

## 자가 치유와 스케일링: Probe, HPA

컨테이너 프로세스가 떠 있다고 해서 요청을 제대로 처리할 수 있는 것은 아니다. 교착 상태에 빠졌거나 아직 준비 중일 수 있다. <b>Probe</b>는 kubelet이 주기적으로 컨테이너를 검사해 이를 판단하게 해 준다.

| Probe | 확인하는 것 | 실패하면 |
| --- | --- | --- |
| Liveness | 컨테이너가 살아서 제대로 동작하는가 | 컨테이너를 재시작한다 |
| Readiness | 지금 요청을 받을 준비가 됐는가 | Service의 트래픽 대상에서 빠진다 (재시작하지 않는다) |
| Startup | 앱 시작이 끝났는가 | 성공할 때까지 다른 Probe를 멈춰 둔다. 제한 안에 성공하지 못하면 재시작한다 |

Startup Probe는 기동이 느린 앱이 다 뜨기도 전에 Liveness Probe에 걸려 계속 재시작되는 것을 막는 용도다.

<b>HPA(HorizontalPodAutoscaler)</b>는 CPU · 메모리 사용량이나 커스텀 메트릭을 기준으로 Deployment(또는 StatefulSet)의 replicas 수를 최소값과 최댓값 사이에서 자동으로 늘리고 줄인다. CPU · 메모리 기준으로 쓰려면 사용량을 모아 주는 metrics-server가 클러스터에 설치돼 있어야 하고, Pod에 resources.requests가 설정돼 있어야 사용률을 계산할 수 있다.
