# PV · PVC · StorageClass와 볼륨 프로비저닝 흐름

## 왜 스토리지를 여러 단계로 나눌까

애플리케이션이 데이터를 남기려면 스토리지가 꼭 필요하다.<br>
그런데 Pod는 언제든 지워지고 다시 만들어지므로, 데이터는 Pod 바깥에 따로 살아 있어야 한다.<br>
쿠버네티스는 이를 위해 <b>PV</b>, <b>PVC</b>, <b>StorageClass</b>라는 세 가지 개념을 둔다.

쿠버네티스는 Pod와 실제 디스크를 바로 잇지 않고 <b>실제 디스크 → PV → PVC → Pod</b>처럼 여러 단계의 연결점을 둔다.<br>
핵심 이유는 관심사의 분리다.

실제 디스크(NFS, EBS, Ceph 등)는 인프라 영역이고, Pod에서 스토리지를 쓰는 것은 애플리케이션 영역이다.<br>
둘을 바로 연결하면 개발자가 IP 주소나 디스크 ID 같은 스토리지 구현 세부를 알아야 한다.<br>
스토리지 백엔드가 바뀌면 모든 Pod 매니페스트도 고쳐야 한다.

그래서 PV는 실제 스토리지를 쿠버네티스 오브젝트로 등록하는 역할을 맡고, PVC는 개발자가 필요한 스토리지를 요청하는 역할을 맡는다.

| 구분 | 역할 |
| --- | --- |
| 실제 디스크 · 외부 스토리지 | 물리 또는 클라우드 스토리지 리소스 그 자체 |
| PV | 실제 스토리지를 쿠버네티스가 인식할 수 있게 등록한 오브젝트. 스토리지의 <b>공급</b> |
| PVC | 개발자가 필요한 스토리지 스펙을 선언한 오브젝트. 스토리지의 <b>소비</b> |
| StorageClass | PV를 손으로 만들지 않고, PVC가 생성될 때 PV를 자동으로 프로비저닝하게 해 주는 템플릿 |

이 구조 덕분에 스토리지 백엔드를 NFS에서 Ceph로 바꾸더라도 PV나 StorageClass만 고치면 된다.<br>
Pod와 PVC는 건드릴 필요가 없다.

## PV · PVC · StorageClass 각각의 역할

### PV (PersistentVolume)

PV는 클러스터 관리자가 미리 구성해 둔 스토리지 리소스다.<br>
실제 디스크, NFS 마운트, 클라우드 디스크 같은 구체적인 스토리지 하나를 나타낸다.

PV는 Pod에 종속되지 않는 독립된 객체다.<br>
Pod가 지워져도 PV는 남는다.<br>
관리자가 손으로 만들 수도 있고(정적 프로비저닝), StorageClass를 통해 자동으로 만들어지게 할 수도 있다(동적 프로비저닝).

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-ex
spec:
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: /mnt/data
```

### PVC (PersistentVolumeClaim)

PVC는 사용자가 필요한 스토리지를 요청하는 객체다.<br>
일종의 스토리지 요청서로 이해하면 된다.<br>
원하는 용량과 접근 방식(accessModes)을 적어 요청한다.

PVC가 생성되면 쿠버네티스는 조건에 맞는 PV를 찾아 바인딩한다.<br>
맞는 PV가 없고 StorageClass가 지정돼 있으면 그 StorageClass로 PV를 새로 만든다.

### StorageClass

StorageClass는 동적 프로비저닝을 위해 쓴다.<br>
PVC에 `storageClassName`을 적으면, 그 StorageClass에 정의된 방식(어떤 프로비저너로, 어떤 정책으로)대로 PV가 자동으로 만들어진다.

### 전체 흐름

1. 관리자가 PV를 직접 만들거나, StorageClass를 통해 PV가 자동 생성되도록 설정해 둔다.
2. 사용자는 PVC로 필요한 스토리지를 요청한다.
3. 쿠버네티스는 조건에 맞는 PV를 PVC에 바인딩한다.
4. Pod는 PVC를 볼륨으로 선언하고 `volumeMounts`로 컨테이너 경로에 마운트해 실제 스토리지에 접근한다.

## PV와 PVC는 디스크가 아니라 API 객체다

PV와 PVC 자체는 물리 디스크가 아니다.<br>
"어떤 스토리지를 어떻게 쓸지"를 적어 둔 <b>선언적 리소스 객체</b>일 뿐이다.<br>
실제 데이터가 들어가는 물리 스토리지는 별도의 저장소나 워커 노드 디스크에 따로 만들어진다.

`kubectl apply`로 PV나 PVC를 만들면 요청은 kube-apiserver를 거친다.<br>
그리고 컨트롤 플레인의 etcd에 스펙과 상태가 키-값으로 저장된다.<br>
앞의 `pv-ex`도 etcd에 적힌 기록이지 디스크 그 자체가 아니다.

## 정적 프로비저닝: PV를 만들고 PVC로 바인딩하기

정적 프로비저닝은 관리자가 용량, 접근 모드, 반환 정책, 경로를 정한 PV를 먼저 만들어 두는 방식이다.<br>
그다음 이를 요청하는 PVC를 만들어 `Bound` 상태로 연결한다.

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: app-pv
spec:
  capacity:
    storage: 2Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: manual
  hostPath:
    path: /mnt/app-data
```

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: app-pvc
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: manual
  resources:
    requests:
      storage: 1Gi
```

이 PVC가 `app-pv`에 바인딩되는 조건은 다음과 같다.

- PVC의 요청 용량(1Gi)이 PV 용량(2Gi) 이하여야 한다.
- 접근 모드가 맞아야 한다.
- `storageClassName`이 같아야 한다. 여기서는 둘 다 `manual`이다.

PV와 PVC는 1:1로 묶인다.<br>
그래서 1Gi를 요청했더라도 2Gi짜리 PV 전체가 이 PVC에 묶이고, 남는 1Gi를 다른 PVC가 나눠 쓸 수는 없다.

## 동적 프로비저닝: StorageClass로 PV 자동 생성하기

동적 프로비저닝은 미리 만든 PV 없이, PVC가 가리키는 StorageClass를 통해 PV가 자동으로 생성되게 하는 방식이다.

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-storage
provisioner: rancher.io/local-path
volumeBindingMode: WaitForFirstConsumer
reclaimPolicy: Delete
```

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: dynamic-pvc
spec:
  storageClassName: fast-storage
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
```

`provisioner`는 실제로 볼륨을 만들어 줄 주체다.<br>
여기서는 노드의 로컬 디렉터리를 볼륨으로 내어 주는 local-path 프로비저너를 쓴다.

`volumeBindingMode`의 기본값은 `Immediate`다.<br>
이때는 PVC가 만들어지자마자 볼륨을 만들고 바인딩한다.<br>
그러면 볼륨은 A 존(또는 A 노드)에 생겼는데 Pod는 B 노드에 스케줄링되는 토폴로지 불일치가 생길 수 있다.

`WaitForFirstConsumer`를 쓰면 이 PVC를 쓰는 Pod가 스케줄링될 때까지 볼륨 생성과 바인딩을 미룬다.<br>
그래서 Pod가 갈 노드에 맞춰 볼륨이 만들어진다.<br>
노드 로컬 디스크를 쓰는 local-path처럼 볼륨이 특정 노드에 묶이는 경우 특히 중요하다.

## 동적 프로비저닝이 Pod에 볼륨을 붙이기까지

동적 PV를 쓰는 Pod 하나가 만들어지면 여러 컴포넌트가 차례로 움직인다.

![](images/img-4307dcc4.png)

1. 사용자가 동적 PV를 쓰는 PVC를 참조하는 Pod를 만든다.
2. Scheduler가 Pod 구성, 노드 상태, PV 구성을 보고 Pod를 알맞은 워커 노드에 스케줄링한다.
3. PV Controller가 Pod가 쓰는 PVC가 `Pending` 상태임을 감지한다. 그리고 볼륨 플러그인을 호출해 실제 볼륨과 PV 객체를 만든다.
4. AD(Attach/Detach) Controller가 Pod와 PVC가 연결 대기(To Be Attached) 상태임을 감지한다. 그리고 볼륨 플러그인을 호출해 저장 장치를 대상 워커 노드에 연결(attach)한다.
5. 워커 노드에서 kubelet의 Volume Manager가 저장 장치가 연결될 때까지 기다린다. 연결되면 볼륨 플러그인으로 장치를 노드의 글로벌 디렉터리에 마운트한다.
6. kubelet이 컨테이너 런타임(CRI, 예: containerd)으로 Pod의 컨테이너를 띄운다. 이때 bind mount로 글로벌 디렉터리에 마운트된 볼륨을 컨테이너 안 경로에 매핑한다.

이 순서는 Pod가 먼저 노드에 배치된 뒤 볼륨이 만들어지는 흐름이라 `WaitForFirstConsumer` 방식과 같다.<br>
`Immediate`라면 3단계(볼륨 생성)가 Pod 스케줄링보다 먼저 일어난다.

위 흐름은 쿠버네티스에 내장된 in-tree 볼륨 플러그인 기준이다.<br>
요즘 주로 쓰는 CSI 드라이버에서는 external-provisioner, external-attacher 같은 사이드카가 볼륨 생성과 연결을 대신 맡는다.<br>
다만 전체 단계는 같다.

## PV Controller가 하는 일

PV Controller는 kube-controller-manager 안에서 PV와 PVC를 관리하는 컨트롤러다.<br>
PV와 PVC를 바인딩하고, 볼륨의 프로비저닝부터 삭제까지 생명주기를 관리한다.

![](images/img-cf7581c9.png)

핵심 동작은 세 가지다.

- <b>정적 프로비저닝</b> : 새 PVC에 맞는 PV가 이미 있는지 찾는다.
- <b>동적 프로비저닝</b> : 맞는 PV가 없고 StorageClass가 지정돼 있으면 PV를 새로 만든다.
- <b>바인딩</b> : 찾거나 만든 PV를 PVC와 연결한다. 연결되면 PV와 PVC 모두 `Bound` 상태가 된다.

## PV의 생애주기와 Reclaim Policy

PV의 상태는 다음 명령으로 볼 수 있다.

```bash
kubectl get pv
```

PV는 다음 상태를 거친다.

| 상태 | 의미 |
| --- | --- |
| Available | 아직 어떤 PVC에도 바인딩되지 않아 사용할 수 있는 상태 |
| Bound | 특정 PVC에 바인딩된 상태 |
| Released | 바인딩됐던 PVC가 삭제된 상태. 데이터는 남아 있지만 그대로는 다른 PVC에 재사용할 수 없다 |
| Failed | 자동 회수(reclaim)에 실패한 상태 |

PVC가 삭제됐을 때 PV를 어떻게 처리할지는 <b>Reclaim Policy</b>(`persistentVolumeReclaimPolicy`)가 정한다.

| 정책 | 동작 |
| --- | --- |
| Retain | PV와 실제 데이터를 그대로 둔다. PV는 `Released`가 되고, 관리자가 직접 정리하거나 재사용 처리를 해야 한다 |
| Delete | PV 객체와 함께 실제 스토리지(클라우드 디스크 등)까지 삭제한다. 동적 프로비저닝으로 만든 PV의 기본값이다 |
| Recycle | 볼륨 안의 데이터를 지우고(`rm -rf`) 다시 `Available`로 돌린다. 지금은 사용 중단(deprecated)되어 동적 프로비저닝을 쓰도록 권장한다 |

중요한 데이터라면 `Retain`을 써야 PVC를 실수로 지워도 데이터가 남는다.

## 바인딩이 안 될 때 먼저 확인할 것

PVC가 `Pending`에 머물러 있다면 StorageClass 이름부터 맞춰 본다.

```bash
kubectl get sc,pv,pvc
```

이 명령으로 StorageClass, PV, PVC를 한 번에 보고, StorageClass 이름과 PVC의 `storageClassName`이 정확히 같은지 확인한다.<br>
이름이 한 글자만 달라도 PVC는 바인딩되지 않는다.<br>
그다음 용량과 접근 모드를 확인한다.
