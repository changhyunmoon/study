# 기출: HPA로 Deployment 자동 확장하기 (축소 안정화 기간 포함)

## 문제

`autoscale` 네임스페이스에 `apache-server`라는 이름의 새 HorizontalPodAutoscaler(HPA)를 만든다.<br>
이 HPA는 같은 네임스페이스에 있는 기존 `apache-server` Deployment를 대상으로 한다.

- Pod당 목표 CPU 사용률은 50%다.
- 최소 Pod 수는 1개, 최대 Pod 수는 4개다.
- 축소 안정화 기간(downscale stabilization window)은 30초로 설정한다.

## HPA란

<b>HPA(HorizontalPodAutoscaler)</b>는 CPU, 메모리 같은 지표를 보고 Deployment의 Pod 개수를 자동으로 늘리거나 줄이는 오브젝트다.<br>
이름의 "Horizontal"은 Pod 하나의 CPU · 메모리를 키우는 것(수직 확장)이 아니라 <b>Pod의 개수 자체를 늘린다(수평 확장, 스케일 아웃)</b>는 뜻이다.<br>
부하가 정해 둔 목표치를 넘으면 Pod를 늘리고, 부하가 줄면 다시 줄인다(스케일 인).

동작은 controller-manager 안의 <b>HPA 컨트롤러</b>가 맡는다.<br>
컨트롤러는 주기적으로(기본 15초) metrics-server에서 Pod들의 사용량을 읽고, 필요한 replica 수를 계산해 대상 Deployment의 `replicas`를 고친다.<br>
실제로 Pod를 만들고 지우는 것은 그 뒤의 Deployment · ReplicaSet 컨트롤러다.<br>
필요한 replica 수는 다음 식으로 구한다.

```txt
원하는 replica 수 = ceil( 현재 replica 수 × 현재 지표값 / 목표 지표값 )
예) Pod 2개, 평균 CPU 90%, 목표 50%  →  ceil(2 × 90 / 50) = ceil(3.6) = 4
```

CPU 사용률 50%는 노드 CPU의 50%가 아니라 <b>컨테이너가 요청한 CPU(`resources.requests.cpu`) 대비</b> 50%다.<br>
그래서 대상 Deployment의 컨테이너에 `requests.cpu`가 없으면 사용률을 계산할 수 없고, metrics-server가 설치되어 있지 않아도 지표를 읽지 못한다.<br>
두 경우 모두 `kubectl get hpa`의 TARGETS가 `<unknown>/50%`로 나온다.

## HPA 매니페스트 구성

HPA는 현재 `autoscaling/v2` API로 작성한다.<br>
예전 자료에 나오는 `autoscaling/v2beta1` · `v2beta2`는 각각 1.25 · 1.26에서 제거되었다.<br>
v2beta1의 `targetAverageUtilization` 필드도 v2에서는 `target.type: Utilization` + `averageUtilization`으로 바뀌었다.

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: hpa-test
spec:
  scaleTargetRef:          # 누구의 replica 수를 조절할지
    apiVersion: apps/v1
    kind: Deployment
    name: deployment-hpa
  minReplicas: 1           # 최소 replica
  maxReplicas: 5           # 최대 replica
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 30   # Pod 평균 CPU 사용률 목표 30%
```

| 필드 | 의미 |
| --- | --- |
| `scaleTargetRef` | 개수를 조절할 대상 (Deployment, StatefulSet 등) |
| `minReplicas` · `maxReplicas` | 부하와 관계없이 지킬 하한 · 상한 |
| `metrics` | 어떤 지표를 어떤 목표값에 맞출지. 여러 개를 주면 각각 계산해 가장 큰 replica 수를 고른다 |
| `behavior` | 늘리고 줄이는 속도 · 안정화 기간 같은 세부 정책 |

## 축소 안정화 기간이란

부하는 오르내리기를 반복한다.<br>
지표가 잠깐 내려갈 때마다 바로 Pod를 줄이면, 곧바로 다시 늘리는 일이 반복된다(flapping).<br>
<b>축소 안정화 기간</b>(`behavior.scaleDown.stabilizationWindowSeconds`)은 이를 막기 위해, 줄일 때 최근 그 기간 동안 계산된 추천값 중 가장 큰 값을 고르게 한다.<br>
그래서 부하가 내려간 뒤에도 그 상태가 기간 내내 이어져야 실제로 Pod가 줄어든다.

축소 안정화 기간의 기본값은 300초(5분)이고, 확장(`scaleUp`)의 기본값은 0초다.<br>
늘릴 때는 빠르게, 줄일 때는 천천히 반응하는 것이 기본 성격이다.<br>
이 문제는 이 값을 30초로 줄여 더 빨리 줄어들게 하라는 것이다.

## 풀이

`kubectl autoscale` 명령으로도 HPA를 만들 수 있지만, 이 명령에는 `behavior`를 설정하는 옵션이 없다.<br>
안정화 기간까지 한 번에 넣으려면 YAML로 작성하는 편이 빠르다.

```yaml
# hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: apache-server
  namespace: autoscale
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: apache-server
  minReplicas: 1
  maxReplicas: 4
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 50
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 30
```

```bash
kubectl apply -f hpa.yaml
```

명령으로 먼저 만든 뒤 `behavior`만 추가하는 방법도 있다.

```bash
kubectl autoscale deployment apache-server -n autoscale \
  --name=apache-server --cpu-percent=50 --min=1 --max=4
kubectl edit hpa apache-server -n autoscale   # spec.behavior.scaleDown.stabilizationWindowSeconds: 30 추가
```

## 확인

```bash
kubectl get hpa apache-server -n autoscale
kubectl describe hpa apache-server -n autoscale
```

`get hpa`에서 REFERENCE가 `Deployment/apache-server`, MINPODS · MAXPODS가 1 · 4인지 본다.<br>
`describe hpa`에서는 Behavior의 Scale Down 항목에 안정화 기간 30초가 들어갔는지 확인한다.<br>
TARGETS가 `<unknown>`이면 앞에서 본 대로 metrics-server와 Deployment의 `requests.cpu`를 점검한다.
