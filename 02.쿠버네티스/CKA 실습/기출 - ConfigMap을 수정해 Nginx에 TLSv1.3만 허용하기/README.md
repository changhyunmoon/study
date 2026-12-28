# 기출: ConfigMap을 수정해 Nginx에 TLSv1.3만 허용하기

## 문제

```txt
nginx-static 네임스페이스에서 실행 중인 nginx-static이라는 이름의 Nginx Deployment가 있습니다.
이 Deployment는 nginx-config라는 ConfigMap을 사용해 구성되어 있습니다.

TLSv1.3 연결만 허용하도록 nginx-config ConfigMap을 업데이트하세요.
필요한 경우 리소스를 재생성(re-create), 재시작(restart), 또는 스케일링(scale)하세요.
명령어를 사용해 변경 사항을 테스트하세요.
```

## 무엇을 묻는 문제인가

ConfigMap을 수정하고, 그 수정을 실제로 돌고 있는 Pod에 반영하는 문제다.<br>
핵심은 두 가지다.

- Nginx의 허용 TLS 버전은 `ssl_protocols` 지시어가 정한다. 여기서 TLSv1.2를 빼고 TLSv1.3만 남긴다.
- ConfigMap을 고쳐도 이미 떠 있는 Pod의 Nginx는 새 설정을 읽지 않는다. 환경 변수로 넣은 값은 컨테이너가 시작할 때만 읽히고, 볼륨로 마운트한 파일은 시간이 지나면 바뀌지만 Nginx가 설정을 다시 로드하지는 않는다. 그래서 Deployment를 재시작해 Pod를 새로 띄운다.

Deployment 자체는 고칠 것이 없으므로 재생성이나 스케일링까지 할 필요는 없고, 재시작만 하면 된다.

## 풀이

### 1. ConfigMap 확인

```bash
kubectl -n nginx-static get configmap
# 네임스페이스에 있는 ConfigMap 목록과 기본 정보를 조회한다.
```

### 2. ssl\_protocols 수정

```bash
kubectl -n nginx-static edit configmap nginx-config
# nginx-config를 기본 편집기(vi)로 열어 직접 수정한다.
```

ConfigMap의 Nginx 설정에서 `ssl_protocols` 줄을 찾아 TLSv1.2를 지운다.

```txt
# 수정 전
ssl_protocols TLSv1.2 TLSv1.3;

# 수정 후
ssl_protocols TLSv1.3;
```

### 3. Deployment 재시작

```bash
kubectl -n nginx-static rollout restart deployment nginx-static
# ConfigMap을 수정해도 이미 떠 있는 Pod에는 자동으로 적용되지 않으므로,
# Deployment의 Pod들을 롤링 재시작해 새 설정을 읽게 만든다.

kubectl -n nginx-static rollout status deployment nginx-static
kubectl -n nginx-static get pod
# Pod들이 새로 만들어졌는지(AGE), 상태가 Running인지 확인한다.
```

`rollout restart`는 Pod 템플릿에 재시작 시각 어노테이션을 붙여 새 ReplicaSet을 만든다.<br>
업데이트 전략에 따라 Pod가 하나씩 교체되므로 서비스를 멈추지 않고 새 설정을 반영할 수 있다.

### 4. 테스트

문제에서 명령어로 테스트하라고 했으므로, TLSv1.2로는 연결이 실패하고 TLSv1.3으로는 성공하는지 `curl`로 확인한다.<br>
접속 주소는 문제에서 주는 호스트 이름이나 `kubectl -n nginx-static get svc`로 확인한 Service 주소를 쓴다.

```bash
curl -vk --tls-max 1.2 https://<접속 주소>
# TLSv1.2까지만 쓰도록 제한 → 핸드셰이크 실패가 정답

curl -vk --tlsv1.3 https://<접속 주소>
# TLSv1.3 → 정상 응답
```

## 주의할 점

- `ssl_protocols TLSv1.3;`의 버전 표기는 `TLSv1.3`처럼 `v`를 붙인다. 오타가 있으면 Nginx가 설정 오류로 뜨지 않아 Pod가 `CrashLoopBackOff`에 빠진다.
- 재시작을 빼먹으면 ConfigMap은 바뀌었지만 테스트에서는 여전히 TLSv1.2 연결이 성공한다.
- `rollout restart deployment nginx-static`에서 리소스 종류와 이름 사이는 띄어 쓴다. `deployment/nginx-static`처럼 슬래시로 이어 써도 된다.
