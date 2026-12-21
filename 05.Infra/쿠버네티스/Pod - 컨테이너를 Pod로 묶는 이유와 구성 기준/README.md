# Pod: 컨테이너를 Pod로 묶는 이유와 구성 기준

## 노드 › Pod › 컨테이너

쿠버네티스에서 워크로드는 <b>노드 > Pod > 컨테이너</b>의 계층으로 실행된다.<br>
노드는 Pod가 실행되는 머신이고, Pod는 컨테이너 하나 이상을 담는 단위다.<br>
Pod 하나는 항상 노드 하나에서만 실행되며, 여러 노드에 걸쳐 나뉘지 않는다.

여기서 자연스럽게 질문이 생긴다.<br>
컨테이너를 직접 다루면 될 텐데 왜 Pod라는 한 단계가 더 필요할까?<br>
필요한 프로세스를 모두 컨테이너 하나에 넣으면 안 될까?

## 왜 프로세스를 컨테이너 하나에 몰아 넣지 않는가

컨테이너는 <b>프로세스 하나를 실행하는 것을 전제로</b> 설계됐다.<br>
컨테이너 런타임은 컨테이너의 메인 프로세스(PID 1) 하나만 지켜보고, 그 프로세스가 죽으면 컨테이너가 종료된 것으로 본다.

컨테이너 하나에 서로 관련 없는 프로세스를 여러 개 넣으면 다음 문제가 생긴다.

- <b>프로세스 관리가 사용자 책임이 된다</b>: 모든 프로세스를 띄우고, 그중 하나가 죽으면 다시 살리는 메커니즘을 직접 만들어야 한다 (supervisord 같은 도구를 안에 넣는 식). 쿠버네티스는 컨테이너 안의 다른 프로세스가 죽었는지 알 수 없다.
- <b>로그를 구분하기 어렵다</b>: 모든 프로세스가 같은 표준 출력으로 로그를 기록하므로, 어느 프로세스가 남긴 로그인지 파악하기 매우 어렵다.
- <b>따로 다룰 수 없다</b>: 프로세스 하나만 재시작하거나 이미지를 따로 업데이트할 수 없다.

그래서 프로세스는 컨테이너마다 하나씩 나눈다.<br>
그런데 어떤 프로세스들은 서로 붙어서 동작해야 한다.<br>
예를 들어 웹 서버와, 그 서버가 남긴 로그 파일을 읽어 수집기로 보내는 프로세스가 그렇다.

여러 프로세스를 한 컨테이너에 묶지 않으면서도, 이렇게 붙어 있어야 하는 컨테이너들을 하나의 단위로 관리할 상위 구조가 필요하다.<br>
이것이 <b>Pod</b>다.

## Pod 안의 컨테이너가 공유하는 것

Pod는 컨테이너들을 같은 노드에 함께 배치하고, 일부 자원을 공유하게 한다.<br>
각 컨테이너는 여전히 따로따로 프로세스를 실행하지만, 마치 한 머신에서 돌아가는 프로세스처럼 협력할 수 있다.

- <b>네트워크</b>: Pod 안의 컨테이너는 같은 Network Namespace에서 실행되므로 <b>같은 IP 주소와 포트 공간</b>을 공유한다. 서로 `localhost`로 통신하고, 같은 포트를 두 컨테이너가 동시에 쓸 수는 없다.
- <b>볼륨</b>: Pod에 정의한 볼륨을 여러 컨테이너가 함께 마운트해 파일을 주고받을 수 있다.
- 파일 시스템과 프로세스 공간은 기본적으로 컨테이너마다 따로다. 각 컨테이너는 자기 이미지의 파일 시스템을 본다.

Pod끼리는 클러스터 전체에 걸친 하나의 플랫한 네트워크에 있다.<br>
모든 Pod는 다른 Pod의 IP로 바로 접근할 수 있고, 그 사이에 NAT가 없다.<br>
이 네트워크가 실제로 어떻게 만들어지는지는 [쿠버네티스 네트워크: Namespace · CNI · Flannel · Service로 패킷 따라가기](https://app.notion.com/p/42cc64b6af2781b7a4b5f5b61d63e8ca)에 정리했다.

## Pod에 무엇을 넣을까

Pod를 각각 별도의 머신처럼 생각할 수 있지만, 실제 머신과 달리 Pod는 <b>특정한 애플리케이션 하나만</b> 호스팅한다.<br>
또 Pod는 상대적으로 오버헤드가 적어서 필요한 만큼 만들어도 된다.

그래서 모든 것을 Pod 하나에 넣는 대신, <b>애플리케이션을 여러 Pod로 나누고, 각 Pod에는 밀접하게 관련된 구성 요소나 프로세스만 넣는다</b>.

예를 들어 프런트엔드 서버와 DB를 한 Pod에 넣으면 두 가지가 아쉽다.

- 두 컨테이너가 항상 같은 노드에서 실행되므로, 노드가 여럿이어도 한 노드의 자원만 쓴다.
- 스케일링 단위가 Pod이므로, 프런트엔드만 늘리려고 해도 DB까지 같이 늘어난다. 두 구성 요소는 부하 특성이 다르기 때문에 따로 늘려야 한다.

### 한 Pod에 넣을지 나눌지 정하는 질문

두 컨테이너를 한 Pod에 넣을지 별도의 Pod로 나눌지는 다음 질문으로 판단한다.

1. 컨테이너를 함께 실행해야 하는가, 아니면 서로 다른 호스트에서 실행해도 되는가?
2. 여러 컨테이너가 모여 하나의 구성 요소를 이루는가, 아니면 각각 개별 구성 요소인가?
3. 컨테이너를 함께 스케일링해야 하는가, 개별적으로 스케일링해야 하는가?

세 질문 모두 "함께"라면 한 Pod에, 하나라도 "따로"라면 별도 Pod에 둔다.<br>
기본은 <b>Pod 하나에 컨테이너 하나</b>이고, 여러 컨테이너는 메인 컨테이너를 보조하는 경우에만 쓴다.

| 패턴 | 하는 일 | 예 |
| --- | --- | --- |
| 사이드카(Sidecar) | 메인 컨테이너 옆에서 보조 기능을 더한다 | 로그 수집기, 서비스 메시 프록시(Envoy) |
| 어댑터(Adapter) | 메인의 출력을 표준 형식으로 바꿔 내보낸다 | 애플리케이션 지표를 Prometheus 형식으로 변환하는 exporter |
| 앰배서더(Ambassador) | 메인 대신 외부와의 연결을 맡는다 | DB 연결 프록시 |
| 초기화 컨테이너(Init) | 메인이 시작하기 전에 한 번 실행하고 끝난다 | 설정 파일 준비, 의존 서비스 대기 |

사이드카를 쓴 Pod는 다음처럼 정의한다.<br>
두 컨테이너가 `emptyDir` 볼륨을 함께 마운트해, 웹 서버가 쓴 로그를 사이드카가 읽는다.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web
  labels:
    app: web
spec:
  containers:
    - name: nginx
      image: nginx:1.27
      ports:
        - containerPort: 80
      volumeMounts:
        - name: logs
          mountPath: /var/log/nginx
    - name: log-shipper
      image: busybox:1.36
      command: ["sh", "-c", "tail -F /logs/access.log"]
      volumeMounts:
        - name: logs
          mountPath: /logs
  volumes:
    - name: logs
      emptyDir: {}
```

사이드카는 오랫동안 위처럼 일반 컨테이너로 넣어 왔다.<br>
쿠버네티스 1.29부터는 `initContainers`에 `restartPolicy: Always`를 주는 <b>네이티브 사이드카</b>가 기본으로 켜져 있다.<br>
메인 컨테이너보다 먼저 시작하고 나중에 종료되도록 순서가 보장된다.

## Pod 정의의 구성: metadata · spec · status

Pod를 조회하면(`kubectl get pod web -o yaml`) 다른 오브젝트와 마찬가지로 세 부분이 보인다.

| 부분 | 내용 | 누가 쓰나 |
| --- | --- | --- |
| `metadata` | 이름, 네임스페이스, 레이블 등 Pod를 식별하는 기타 정보 | 사용자 |
| `spec` | Pod의 컨테이너, 볼륨, 기타 데이터 등 Pod 자체에 관한 실제 명세 | 사용자 |
| `status` | Pod 상태, 각 컨테이너의 설명과 상태, Pod 내부 IP 등 실행 중인 Pod의 현재 정보 | 클러스터 (읽기 전용) |

`status`에서 자주 보는 필드는 다음과 같다.

```yaml
status:
  phase: Running              # Pending · Running · Succeeded · Failed · Unknown
  podIP: 10.244.1.10          # Pod 내부 IP
  hostIP: 192.168.100.11      # Pod가 실행 중인 노드 IP
  conditions:                 # PodScheduled → Initialized → ContainersReady → Ready
    - type: Ready
      status: "True"
  containerStatuses:
    - name: nginx
      ready: true
      restartCount: 0
      state:
        running:              # waiting · running · terminated 중 하나
          startedAt: "2026-12-21T01:00:00Z"
```

Pod가 뜨지 않을 때는 `phase`보다 `containerStatuses`의 `state`를 본다.<br>
`waiting`의 `reason`에 `ImagePullBackOff`, `CrashLoopBackOff`처럼 멈춘 이유가 들어 있다.
