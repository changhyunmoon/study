# JDK 21 전환 후 JAX-WS 구현체가 없어 vCenter(SOAP) 연결이 실패할 때

## 코드는 그대로인데 연결이 끊겼다

배치 프로젝트를 JDK 21로 전환한 뒤, vCenter에서 데이터를 가져오는 배치 두 개가 실패하기 시작했다.<br>
하나는 알람을, 다른 하나는 호스트와 VM 정보를 수집하는 배치다.

두 배치 모두 vCenter에 연결하는 단계에서 멈췄다.<br>
연동 코드는 한 줄도 바뀌지 않았고, 달라진 것은 JDK 버전뿐이었다.

그렇다면 질문은 하나로 좁혀진다.<br>
<b>JDK를 올렸을 뿐인데 왜 외부 시스템과의 연결이 끊길까?</b>

## 두 배치는 무엇으로 vCenter와 대화하고 있었나

실마리는 vCenter와 통신하는 방식에 있다.<br>
vCenter의 API(vSphere Web Services)는 REST가 아니라 SOAP 기반이고, Java에서는 보통 <b>JAX-WS</b>로 호출한다.

JAX-WS에 문제가 생기면 보통 다음 둘 중 하나를 만난다.

```txt
# JAX-WS API 자체가 없을 때
java.lang.NoClassDefFoundError: javax/xml/ws/Service

# API 인터페이스는 있는데 구현체가 없을 때
javax.xml.ws.WebServiceException: Provider com.sun.xml.internal.ws.spi.ProviderImpl not found
```

어느 쪽이든 네트워크나 vCenter 서버의 문제가 아니다.<br>
SOAP 요청을 만들어 보낼 라이브러리가 우리 쪽에 없다는 뜻이다.

그런데 연동 코드도 의존성도 그대로인데 라이브러리만 없어졌다.<br>
그렇다면 지금까지 이 라이브러리는 어디에서 오고 있었을까?

## 범인은 JDK에서 조용히 빠진 모듈이었다

그동안 JAX-WS를 넣어 준 것은 JDK 자신이었다.<br>
JDK 8까지는 JAX-WS(`javax.xml.ws`)와 JAXB(`javax.xml.bind`) 같은 Java EE 모듈이 JDK에 들어 있었다.<br>
따로 의존성을 추가하지 않아도 SOAP 클라이언트가 동작한 이유다.

이 모듈들은 JDK 9에서 deprecated되고, <b>JDK 11에서 완전히 제거</b>됐다 (JEP 320).<br>
JDK 21로 올라오면서 배치가 기대고 있던 구현체가 함께 사라졌고, 그래서 코드를 건드리지 않았는데도 연결이 실패한 것이다.

## 직접 넣으면 된다, 그런데 어떤 버전을?

원인을 알고 나면 방향은 분명하다.<br>
JDK가 더 이상 주지 않으니 구현체를 라이브러리로 직접 넣으면 된다.<br>
JAX-WS의 참조 구현체는 `com.sun.xml.ws:jaxws-rt`다.

그런데 아무 버전이나 넣을 수는 없다.<br>
Java EE가 Jakarta EE로 넘어가면서 패키지 이름이 바뀌었기 때문이다.

| jaxws-rt 버전 | 패키지 | 비고 |
| --- | --- | --- |
| 2.3.x | `javax.xml.ws.*` | 기존 JDK 8 코드와 생성된 SOAP 스텁을 그대로 쓸 수 있다 |
| 3.x · 4.x | `jakarta.xml.ws.*` | 코드의 import와 스텁을 모두 jakarta로 바꿔야 한다 |

최신 버전을 고르면 연결 하나를 고치려다 연동 코드와 스텁을 전부 손봐야 한다.<br>
기존 코드는 `javax.xml.ws`를 쓰고 있었으므로, javax 패키지를 쓰는 마지막 계열인 <b>2.3.7</b>을 추가했다.

```groovy
dependencies {
    implementation 'com.sun.xml.ws:jaxws-rt:2.3.7'
}
```

## 한 줄로 끝나지 않는 이유

여기서 한 가지를 더 확인해야 한다.<br>
jaxws-rt는 혼자 오지 않고 JAX-WS · JAXB API, SAAJ 같은 하위 라이브러리를 끌고 온다.

이 하위 라이브러리는 다른 의존성이나 BOM(예: Spring Boot 3의 의존성 관리) 때문에 jakarta 패키지를 쓰는 새 버전으로 올라갈 수 있다.<br>
그러면 API는 jakarta, 코드와 구현체는 javax가 되어 다시 클래스를 찾지 못한다.<br>
구현체를 넣고도 처음과 같은 자리로 돌아오는 셈이다.

어떤 모듈이 올라갔는지는 의존성 트리에서 `->`로 버전이 바뀐 항목을 보면 찾을 수 있다.

```bash
./gradlew dependencies --configuration runtimeClasspath | grep -E "xml.ws|xml.bind|saaj"
```

그래서 jaxws-rt를 추가하면서 하위 라이브러리도 javax 패키지를 쓰는 버전으로 함께 고정했다.<br>
고정하는 방법은 아래와 같다.

```groovy
// 예: 하위 API를 javax 패키지를 쓰는 2.3.x 계열로 고정
configurations.all {
    resolutionStrategy {
        force 'jakarta.xml.ws:jakarta.xml.ws-api:2.3.3'
        force 'jakarta.xml.bind:jakarta.xml.bind-api:2.3.3'
    }
}
```

이 설정은 언뜻 이상해 보인다.<br>
javax로 고정한다면서 이름이 `jakarta.*`인 artifact를 적었기 때문이다.<br>
하지만 <b>2.3.x는 안의 패키지가 아직 </b><b>`javax.*`</b>이고, 패키지까지 jakarta로 바뀐 것은 3.0부터다.<br>
버전을 고를 때 artifact 이름이 아니라 버전 번호를 봐야 하는 이유다.

## 같은 작업에서 만난 또 하나의 벽, 뷰

이 작업에서는 알람 이름을 저장하는 컬럼의 길이도 `varchar(100)`에서 `varchar(255)`로 늘렸다.<br>
간단한 변경처럼 보이지만 PostgreSQL에서는 바로 바꿀 수 없었다.<br>
이 컬럼을 읽는 뷰가 있었기 때문이다.

그래서 뷰 삭제 → 컬럼 변경 → 뷰 재생성 순서로 적용했다.<br>
PostgreSQL이 왜 이를 막는지와 자세한 절차는 [View와 CTE(WITH 절): 개념과 차이, 재귀 CTE, 뷰가 참조하는 컬럼 바꾸기](../../../03.데이터베이스/기본%20개념/View와%20CTE%28WITH%20절%29%20-%20개념과%20차이,%20재귀%20CTE,%20뷰가%20참조하는%20컬럼%20바꾸기/)에 정리했다.

## 이 문제가 남긴 것

코드가 그대로여도 코드가 기대던 것은 바뀔 수 있다.<br>
이번에는 그것이 JDK 안에 들어 있던 모듈이었다.<br>
JDK를 올릴 때 다음 두 가지를 먼저 확인하면 같은 문제를 피할 수 있다.

- JDK 11부터 JAX-WS · JAXB는 JDK에 없다. SOAP를 쓰는 코드를 JDK 8에서 올릴 때는 구현체를 의존성으로 추가해야 한다.
- 코드가 `javax.*`면 2.3.x, `jakarta.*`면 3.x 이상을 쓴다. 두 계열이 섞이지 않도록 하위 라이브러리 버전까지 확인한다.
