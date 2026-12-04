# 쿠버네티스 오브젝트와 매니페스트 기본 구조

## 쿠버네티스 오브젝트란

쿠버네티스 오브젝트는 클러스터의 상태를 나타내는 영속적인 엔티티다. Pod, Deployment, Service, ConfigMap처럼 클러스터 안에서 관리하는 모든 것이 오브젝트다. 오브젝트를 만든다는 것은 "클러스터가 이런 상태여야 한다"는 <b>의도를 기록</b>하는 것이다. 한 번 만들어 두면 컨트롤 플레인이 실제 상태를 계속 관찰하면서, 기록된 <b>원하는 상태(Desired State)</b>와 다르면 맞춰 나간다. 이렇게 차이를 계속 메우는 동작을 조정(reconciliation)이라고 한다. 예를 들어 replicas를 3으로 적어 둔 Deployment의 Pod 하나가 죽으면, 컨트롤러가 이를 알아채고 새 Pod를 띄워 다시 3개로 맞춘다.

자세한 개념은 공식 문서 [쿠버네티스 오브젝트 이해하기](https://kubernetes.io/ko/docs/concepts/overview/working-with-objects/kubernetes-objects/)에 정리되어 있다.

## 오브젝트의 종류: 기본 오브젝트와 컨트롤러

쿠버네티스를 구성하는 오브젝트는 크게 두 부류로 나눌 수 있다. 배포하고 관리하는 가장 기본 단위인 <b>기본 오브젝트</b>와, 기본 오브젝트를 대신 관리하면서 기능을 더한 <b>컨트롤러</b>다.

### 기본 오브젝트: Pod · Volume · Service · Namespace

<b>Pod</b>는 컨테이너를 담는 기본 단위이자 가장 작은 배포 단위다. 쿠버네티스는 컨테이너를 직접 다루지 않고 항상 Pod에 담아서 다룬다. Pod 하나에 컨테이너가 하나 이상 들어갈 수 있고, 같은 Pod의 컨테이너는 IP와 볼륨을 함께 쓴다.

![](images/img-ce5704f7.png)

<b>Volume</b>은 컨테이너에 저장 공간을 붙여 주는 오브젝트다. 컨테이너 안의 파일은 컨테이너가 재시작되면 사라지므로, 남겨야 하는 데이터는 볼륨에 둔다. 볼륨은 Pod가 실행될 때 컨테이너에 마운트되어 쓰이므로, 쉽게 <b>컨테이너의 외장 디스크</b>라고 생각하면 된다. NFS, Cinder, CephFS 같은 네트워크 스토리지부터 AWS EBS 같은 클라우드 스토리지까지 다양한 유형을 지원한다. 유형에 따라 수명이 다르다. `emptyDir`처럼 Pod 안에 만들어져 Pod와 함께 사라지는 볼륨도 있고, NFS나 EBS처럼 Pod 바깥에 있어 Pod가 사라져도 데이터가 남는 볼륨도 있다. Pod와 따로 오래 살아야 하는 저장 공간은 PV · PVC로 연결한다.

![](images/img-74942b90.png)

<b>Service</b>는 여러 Pod 앞에 고정된 접속 지점을 두는 오브젝트다. 클러스터 안의 Pod는 언제든 삭제됐다 다시 만들어질 수 있는 반영속적인 존재이고, 만들어질 때마다 새 내부 IP를 받는다. 그래서 Pod IP로는 클러스터 안팎과의 통신을 유지하기 어렵다. Service는 <b>레이블</b>로 같은 레이블을 가진 Pod들을 묶어 단일 엔드포인트를 제공하고, 클러스터 안에서 고정된 IP를 가진다. Pod가 바뀌어도 Service의 IP는 그대로이므로 통신이 끊기지 않는다.

![](images/img-9d75f59f.png)

여기서 쓰인 <b>레이블(label)</b>은 쿠버네티스 리소스를 고르는 데 쓰는 키-값 꼬리표다. 모든 리소스는 레이블을 가질 수 있고, selector로 특정 레이블을 가진 리소스만 골라낼 수 있다. 이렇게 고른 리소스를 Service에 연결하거나, 네트워크 접근 권한을 주거나, 컨트롤러의 관리 대상으로 삼는 등 여러 곳에 쓴다.

<b>Namespace</b>는 클러스터 안의 리소스를 논리적으로 나누는 단위다. 하나의 물리 클러스터를 팀별 · 환경별(dev, prod)로 나눠 쓰는 칸막이라고 보면 된다. 같은 이름의 리소스도 네임스페이스가 다르면 별개이고, 권한(RBAC)과 리소스 할당량(ResourceQuota)도 네임스페이스 단위로 걸 수 있다. 단, 노드나 PV처럼 클러스터 전체에 속하는 리소스는 네임스페이스에 들어가지 않는다.

![](images/img-0a58dbd2.png)

### 컨트롤러: 기본 오브젝트를 대신 관리한다

기본 오브젝트만으로도 애플리케이션을 배포하고 운영할 수는 있지만, Pod가 죽을 때마다 손으로 다시 띄우고 개수를 맞추기는 번거롭다. 그래서 쿠버네티스는 이를 자동으로 관리하는 하이레벨 오브젝트인 <b>컨트롤러</b>를 제공한다. 종류로는 ReplicationController, ReplicaSet, Deployment, StatefulSet, DaemonSet, Job, CronJob이 있다.

<b>ReplicationController(RC)</b>는 Pod 수를 관리하는 가장 오래된 컨트롤러다. 지정한 replica 수보다 Pod가 많으면 지우고, 적으면 새로 만든다. 사용자가 직접 만든 Pod는 죽으면 그대로 끝이지만, RC가 관리하는 Pod는 삭제되거나 예기치 않게 종료되면 RC가 자동으로 새 Pod로 교체한다. RC는 세 부분으로 구성된다.

| 구성 요소 | 역할 |
| --- | --- |
| Selector | 레이블을 기준으로 관리할 Pod를 고른다. RC는 <b>등호 기반</b> selector(`app = web`)만 쓸 수 있다 |
| Replica | RC가 유지할 Pod 수. 3이면 Pod를 3개 띄워 둔다 |
| Template | Pod를 새로 만들 때 쓸 Pod 정의 (컨테이너 이미지, 포트 등) |

![](images/img-bb511028.png)

RC의 후속이 <b>ReplicaSet</b>이다. 하는 일은 같지만 selector에 `matchExpressions`로 `In`, `NotIn`, `Exists` 같은 <b>집합 기반</b> 조건을 쓸 수 있다. 지금은 RC 대신 ReplicaSet을 쓰고, ReplicaSet도 직접 만들기보다 그 위의 Deployment가 만들게 한다. 나머지 컨트롤러는 쓰임새로 구분된다.

| 컨트롤러 | 쓰임 |
| --- | --- |
| Deployment | ReplicaSet을 관리하며 무중단 배포 · 롤백을 담당 (상태 없는 앱) |
| StatefulSet | 고정된 이름 · 개별 스토리지가 필요한 상태 있는 앱 (DB 등) |
| DaemonSet | 모든 노드에 Pod를 하나씩 (로그 수집기, CNI 에이전트 등) |
| Job | 한 번 실행하고 끝나는 작업 (성공할 때까지 재시도) |
| CronJob | 정해진 시각마다 Job을 만든다 |

## 매니페스트의 4개 최상위 블록

오브젝트는 보통 YAML로 작성한 매니페스트 파일로 정의한다. 쿠버네티스 매니페스트는 어떤 오브젝트든 다음 4개의 최상위 블록으로 구성된다.

```yaml
apiVersion: apps/v1        # API 그룹과 버전
kind: Deployment           # 오브젝트 종류(구분 기준)
metadata:                  # 이름, 네임스페이스, 레이블 등 메타데이터
  name: web-api
spec:                      # 원하는 상태(Desired State) 명세
  replicas: 3
```

| 필드 | 의미 | 예 |
| --- | --- | --- |
| `apiVersion` | 이 오브젝트를 정의하는 API 그룹과 버전 | `v1`, `apps/v1`, `networking.k8s.io/v1` |
| `kind` | 오브젝트의 종류. 무엇을 만들지 구분하는 기준 | `Pod`, `Deployment`, `Service` |
| `metadata` | 오브젝트를 식별하는 정보. `name`은 필수이고 `namespace`, `labels`, `annotations` 등을 둔다 | `name: web-api` |
| `spec` | 원하는 상태. 내용은 kind마다 다르다 | Deployment는 `replicas`, `template` 등 |

여기에 클러스터가 직접 채우는 `status` 필드가 하나 더 있다. `spec`이 "이렇게 되어야 한다"라면 `status`는 "지금 실제로 이렇다"를 나타내고, 컨트롤러는 둘을 비교해 차이를 메운다. 매니페스트에는 `status`를 쓰지 않으며, `kubectl get deploy web-api -o yaml`로 조회하면 확인할 수 있다.

## kind로 오브젝트를 구분한다

`kind`에는 `Deployment`, `Service`, `ConfigMap`, `Ingress`, `Pod` 같은 리소스 타입을 지정한다. 값은 대소문자를 구분하는 파스칼 표기(첫 글자 대문자)로 적어야 한다.

kind마다 속한 API 그룹이 정해져 있으므로 `apiVersion`도 그에 맞춰 써야 한다.

| kind | apiVersion |
| --- | --- |
| Pod, Service, ConfigMap, Secret | `v1` (core 그룹은 그룹 이름 없이 버전만 쓴다) |
| Deployment, StatefulSet, DaemonSet | `apps/v1` |
| Ingress | `networking.k8s.io/v1` |
| HorizontalPodAutoscaler | `autoscaling/v2` |

클러스터가 지원하는 kind와 API 그룹은 `kubectl api-resources`로, 특정 필드의 의미는 `kubectl explain deployment.spec`으로 확인할 수 있다.

한 파일에 여러 오브젝트를 담을 때는 `---`로 문서를 나눈다. Deployment와 그것을 노출하는 Service를 한 파일에 같이 두는 식이다.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-api
spec:
  replicas: 3
  # ...
---
apiVersion: v1
kind: Service
metadata:
  name: web-api
spec:
  # ...
```
