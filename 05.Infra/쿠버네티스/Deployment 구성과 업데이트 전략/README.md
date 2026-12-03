# Deployment 구성과 업데이트 전략

## Deployment가 하는 일

Deployment는 <b>ReplicaSet의 상위 개념</b>으로, Pod와 ReplicaSet의 배포를 관리하는 오브젝트다. 구조는 `Deployment → ReplicaSet → Pod` 순서로 쌓인다. Deployment가 ReplicaSet을 만들고, ReplicaSet은 지정한 수의 Pod가 항상 떠 있도록 유지한다.

ReplicaSet만으로도 Pod 개수는 맞출 수 있다. 그런데도 Deployment를 쓰는 이유는 <b>버전 교체</b> 때문이다. 이미지를 바꾸면 Deployment는 새 버전용 ReplicaSet을 만들어 늘리고 이전 ReplicaSet을 줄이며, 이전 ReplicaSet 기록을 남겨 두어 롤백도 할 수 있다. 그래서 운영 중에 애플리케이션의 새 버전을 배포하거나, 부하가 증가해 Pod를 추가하는 등의 일을 모두 Deployment로 관리한다. ReplicaSet은 보통 직접 만들지 않는다.

## Deployment 구성

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo-deployment
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: demo-container
          image: nginx:latest
```

- `.spec.replicas` : 유지할 Pod 수
- `.spec.selector` : 이 Deployment가 관리할 Pod를 고르는 조건 (레이블)
- `.spec.template` : 만들 Pod의 구성. 여기에 컨테이너 이미지, 포트 등을 정의한다

`selector.matchLabels`는 `template.metadata.labels`와 반드시 일치해야 한다. Deployment는 자기가 만든 Pod를 이 레이블로 찾아 개수를 세기 때문이고, 둘이 다르면 생성 단계에서 거부된다.

## 생성과 확인

YAML 파일을 구성한 뒤 다음 명령어로 생성한다.

```bash
kubectl apply -f deployment.yaml
```

아래 명령어로 Deployment, ReplicaSet, Pod가 차례로 만들어진 것을 확인할 수 있다.

```bash
kubectl get deploy
kubectl get replicaset
kubectl get pod
```

ReplicaSet 이름은 `demo-deployment-<해시>`, Pod 이름은 `demo-deployment-<해시>-<임의 문자열>` 형태로 붙는다. 이름만 봐도 어느 Deployment와 ReplicaSet에서 나온 Pod인지 알 수 있다.

## 업데이트 전략: RollingUpdate와 Recreate

새 버전을 배포할 때 기존 Pod를 어떻게 교체할지는 `.spec.strategy.type`으로 정한다. 크게 두 가지가 있다.

| 전략 | 동작 | 다운타임 | 언제 쓰는가 |
| --- | --- | --- | --- |
| RollingUpdate (기본값) | 새 Pod를 조금씩 늘리면서 기존 Pod를 조금씩 줄인다 | 없음 | 대부분의 무중단 배포 |
| Recreate | 기존 Pod를 모두 내린 뒤 새 Pod를 띄운다 | 있음 | 두 버전이 동시에 떠 있으면 안 되는 경우 |

RollingUpdate는 교체 속도를 두 값으로 조절한다.

- `maxSurge` : 교체 중에 replicas보다 추가로 더 띄울 수 있는 Pod 수 (기본 25%)
- `maxUnavailable` : 교체 중에 사용 불가 상태가 되어도 되는 Pod 수 (기본 25%)

```yaml
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
```

위처럼 설정하면 새 Pod 하나가 준비된 뒤에야 기존 Pod 하나를 내리므로, 교체 중에도 replicas 수가 줄지 않는다.

Recreate는 잠깐 서비스가 멈추지만, 서로 다른 버전이 같은 데이터를 동시에 건드리면 안 되거나 한 Pod만 붙을 수 있는 볼륨(ReadWriteOnce)을 쓸 때 안전하다.

배포 진행 상황은 `kubectl rollout status deployment/demo-deployment`로 보고, 문제가 생기면 `kubectl rollout undo deployment/demo-deployment`로 이전 ReplicaSet으로 되돌린다.
