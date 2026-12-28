# 기출: 삭제된 MariaDB Deployment를 기존 PV로 복구하기

## 문제

사용자가 실수로 `mariadb` 네임스페이스의 MariaDB Deployment를 삭제했다. <b>기존 PersistentVolume(PV)을 재사용하여 데이터를 보존하면서 MariaDB Deployment를 복구하라.</b>

클러스터에는 재사용할 수 있도록 보존된 PV가 하나 있다. 다음 작업을 수행하라.

1. `mariadb` 네임스페이스에 이름이 `mariadb`인 PersistentVolumeClaim(PVC)을 생성하라. 접근 모드는 `ReadWriteOnce`, 요청할 스토리지 용량은 `250Mi`이다.
2. `~/mariadb-deploy.yaml` 파일을 수정하여 MariaDB Deployment가 앞에서 만든 PVC를 사용하도록 하라.
3. 수정한 Deployment 파일을 클러스터에 적용하라.

## 현재 상황 읽기

[쿠버네티스 클러스터 구조와 동작 원리](../../기본%20개념/쿠버네티스%20클러스터%20구조와%20동작%20원리/)로 보면, Deployment가 삭제되면서 장부에서 "MariaDB를 1개 유지하라"는 주문이 사라졌고, 그 결과 ReplicaSet과 Pod도 함께 사라졌다. PVC도 없는 상태다. 남아 있는 것은 PV 하나뿐이다.

| 오브젝트 | 상태 |
| --- | --- |
| Deployment | 없음 |
| Pod | 없음 |
| PVC | 없음 |
| PV | 남아 있음 (데이터 무사) |

PV가 살아남은 것은 PV의 보존 정책(`persistentVolumeReclaimPolicy`)이 `Retain`이기 때문이다. `Delete`였다면 PVC가 지워질 때 실제 저장 공간까지 함께 삭제됐을 것이다. 따라서 할 일은 간단하다. 사라진 PVC를 다시 만들어 남아 있는 PV에 연결하고, Deployment가 그 PVC를 쓰도록 해서 다시 장부에 적으면 된다.

## 1. 남아 있는 PV 확인하기

PVC를 만들기 전에, 연결할 PV의 조건부터 확인한다.

```bash
kubectl get pv
kubectl describe pv <pv-name>
```

볼 것은 네 가지다.

- `STATUS`: `Available`이어야 새 PVC와 연결될 수 있다.
- `CAPACITY`: PVC가 요청하는 250Mi 이상이어야 한다.
- `ACCESS MODES`: `RWO`(ReadWriteOnce)를 지원해야 한다.
- `STORAGECLASS`: PVC에 같은 값을 적어야 한다.

만약 `STATUS`가 `Released`라면, PV에 예전 PVC의 연결 정보(`claimRef`)가 남아 있어서 새 PVC와 연결되지 않는다. 이때는 `claimRef`를 지워 `Available`로 돌려야 한다.

```bash
kubectl patch pv <pv-name> -p '{"spec":{"claimRef":null}}'
```

## 2. PVC 만들기

PV의 조건에 맞춰 PVC를 작성한다.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mariadb
  namespace: mariadb
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 250Mi
  storageClassName: <PV의 STORAGECLASS 값>
```

```bash
kubectl apply -f pvc.yaml
kubectl get pvc -n mariadb   # STATUS가 Bound인지 확인
```

PVC가 PV와 연결(Bound)되려면 접근 모드가 맞고, PV 용량이 요청량 이상이고, `storageClassName`이 같아야 한다. 특히 `storageClassName`을 빼먹기 쉽다. 이 값을 생략하면 클러스터의 기본 StorageClass가 자동으로 붙어서, 남아 있는 PV 대신 새 빈 볼륨이 만들어질 수 있다. PV에 StorageClass가 없다면 `storageClassName: ""`처럼 빈 문자열을 명시해야 한다. 특정 PV에 확실하게 붙이고 싶다면 `spec.volumeName: <pv-name>`을 함께 적어 직접 지정할 수도 있다.

## 3. Deployment 파일 수정하기

`~/mariadb-deploy.yaml`을 열어 Pod 템플릿에 PVC를 볼륨으로 연결한다. Pod는 PV를 직접 가리키지 않고 PVC 이름(`claimName`)으로 저장 공간을 쓴다.

```yaml
spec:
  template:
    spec:
      containers:
        - name: mariadb
          image: mariadb
          volumeMounts:
            - name: mariadb-data
              mountPath: /var/lib/mysql   # MariaDB 데이터 디렉터리
      volumes:
        - name: mariadb-data
          persistentVolumeClaim:
            claimName: mariadb
```

파일에 이미 `volumes` 항목이 있다면 그 볼륨의 종류만 `persistentVolumeClaim`으로 바꾸고, `volumeMounts`의 `name`과 `volumes`의 `name`이 서로 같은지 확인한다. 네임스페이스가 `mariadb`로 지정돼 있는지도 함께 본다. PVC는 같은 네임스페이스의 Pod에서만 쓸 수 있다.

## 4. 적용하고 확인하기

```bash
kubectl apply -f ~/mariadb-deploy.yaml
kubectl get deploy,pod -n mariadb
kubectl get pvc -n mariadb
```

Deployment가 다시 장부에 적히면 컨트롤러가 Pod를 만들고, scheduler가 노드를 정하고, kubelet이 PVC에 연결된 기존 PV를 마운트해 MariaDB를 띄운다. Pod가 `Running`이고 PVC가 `Bound`라면 복구가 끝난 것이다. MariaDB는 이전 데이터가 들어 있는 디렉터리를 그대로 읽어 올라오므로 데이터도 보존된다.

시험에서는 PVC가 `Pending`에 머물며 시간을 잡아먹는 경우가 많다. 그럴 때는 `kubectl describe pvc mariadb -n mariadb`의 Events를 보고 StorageClass, 용량, 접근 모드 중 무엇이 PV와 다른지부터 확인한다.
