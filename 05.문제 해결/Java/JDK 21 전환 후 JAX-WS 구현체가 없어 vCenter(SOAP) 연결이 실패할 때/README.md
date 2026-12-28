# JDK 21 전환 후 JAX-WS 구현체가 없어 vCenter(SOAP) 연결이 실패할 때

## 문제

배치 프로젝트를 JDK 21로 전환한 뒤, vCenter에서 알람과 호스트 · VM 정보를 가져오는 배치(AlarmBatch, VpxvHostVmInfoBatch)가 vCenter에 연결하지 못하고 실패했다.<br>
코드는 바뀐 것이 없고 JDK 버전만 올렸다.

vCenter의 API(vSphere Web Services)는 SOAP 기반이고, Java에서는 보통 <b>JAX-WS</b>로 호출한다.<br>
이런 상황에서는 보통 다음 중 하나가 난다.

```txt
# JAX-WS API 자체가 없을 때
java.lang.NoClassDefFoundError: javax/xml/ws/Service

# API 인터페이스는 있는데 구현체가 없을 때
javax.xml.ws.WebServiceException: Provider com.sun.xml.internal.ws.spi.ProviderImpl not found
```

## 원인: JDK 11부터 JAX-WS가 JDK에서 빠졌다

JDK 8까지는 JAX-WS(`javax.xml.ws`)와 JAXB(`javax.xml.bind`) 같은 Java EE 모듈이 JDK에 들어 있었다.<br>
따로 의존성을 추가하지 않아도 SOAP 클라이언트가 동작했다.

이 모듈들은 JDK 9에서 deprecated되고, <b>JDK 11에서 완전히 제거</b>됐다 (JEP 320).<br>
그래서 JDK 8에서 잘 돌던 코드를 JDK 11 이상(여기서는 21)에서 돌리면, JAX-WS 구현체를 찾지 못해 vCenter 연결이 실패한다.

## 해결: jaxws-rt를 추가하고 javax 버전으로 고정한다

JDK가 더 이상 주지 않으니 JAX-WS 구현체를 라이브러리로 직접 넣는다.<br>
참조 구현체가 `com.sun.xml.ws:jaxws-rt`다.

여기서 <b>버전 선택</b>이 중요하다.<br>
Java EE가 Jakarta EE로 넘어가면서 패키지 이름이 바뀌었기 때문이다.

| jaxws-rt 버전 | 패키지 | 비고 |
| --- | --- | --- |
| 2.3.x | `javax.xml.ws.*` | 기존 JDK 8 코드와 생성된 SOAP 스텁을 그대로 쓸 수 있다 |
| 3.x · 4.x | `jakarta.xml.ws.*` | 코드의 import와 스텁을 모두 jakarta로 바꿔야 한다 |

기존 vCenter 연동 코드는 `javax.xml.ws`를 쓰므로 javax 패키지를 쓰는 마지막 계열인 <b>2.3.7</b>을 추가했다.

```groovy
dependencies {
    implementation 'com.sun.xml.ws:jaxws-rt:2.3.7'
}
```

그런데 jaxws-rt만 추가하면 끝나지 않을 수 있다.<br>
jaxws-rt가 끌고 오는 하위 라이브러리(JAX-WS · JAXB API, SAAJ 등)가 다른 의존성이나 BOM(예: Spring Boot 3의 의존성 관리) 때문에 jakarta 패키지를 쓰는 새 버전으로 올라갈 수 있다.<br>
그러면 API는 jakarta, 코드와 구현체는 javax가 되어 다시 클래스를 찾지 못한다.

그래서 하위 라이브러리도 javax 패키지를 쓰는 버전으로 고정한다.<br>
어떤 모듈이 올라갔는지는 의존성 트리에서 `->`로 버전이 바뀐 항목을 보고 찾는다.

```bash
./gradlew dependencies --configuration runtimeClasspath | grep -E "xml.ws|xml.bind|saaj"
```

```groovy
// 예: 하위 API를 javax 패키지를 쓰는 2.3.x 계열로 고정
configurations.all {
    resolutionStrategy {
        force 'jakarta.xml.ws:jakarta.xml.ws-api:2.3.3'
        force 'jakarta.xml.bind:jakarta.xml.bind-api:2.3.3'
    }
}
```

artifact 이름이 `jakarta.*`여도 <b>2.3.x는 안의 패키지가 아직 </b><b>`javax.*`</b>다.<br>
패키지가 jakarta로 바뀐 것은 3.0부터다.<br>
그래서 버전을 고를 때는 artifact 이름이 아니라 버전 번호를 본다.

## 함께 적용한 DB 변경

같은 작업에서 알람 이름 컬럼(`vcenteralarm.vcenteralarmname`)의 길이도 `varchar(100)`에서 `varchar(255)`로 늘렸다.<br>
이 컬럼은 `v_alarm` 뷰가 쓰고 있어서 PostgreSQL에서 바로 바꿀 수 없었다.<br>
뷰 삭제 → 컬럼 변경 → 뷰 재생성 순서로 적용했고, 자세한 이유와 절차는 [View와 CTE(WITH 절): 개념과 차이, 재귀 CTE, 뷰가 참조하는 컬럼 바꾸기](https://app.notion.com/p/433c64b6af2781b28c43deb36c13882c)에 정리했다.

## 정리

- JDK 11부터 JAX-WS · JAXB는 JDK에 없다. SOAP를 쓰는 코드를 JDK 8에서 올릴 때는 구현체를 의존성으로 추가해야 한다.
- 코드가 `javax.*`면 2.3.x, `jakarta.*`면 3.x 이상을 쓴다. 두 계열이 섞이지 않도록 하위 라이브러리 버전까지 확인한다.
