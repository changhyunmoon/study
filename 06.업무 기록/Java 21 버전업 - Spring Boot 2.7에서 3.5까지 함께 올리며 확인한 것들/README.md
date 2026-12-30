# Java 21 버전업: Spring Boot 2.7에서 3.5까지 함께 올리며 확인한 것들

## 업무 배경

고객사에서 버전업을 요청해, Java 8로 운영하던 시스템을 Java 21로 올리게 되었다.

Spring Boot 3은 Java 17 이상이 필요하다.<br>
그래서 Java 21에 맞춰 Spring Boot도 2.7에서 3.5로 함께 올렸다.

## Java 21에는 무엇이 추가됐을까

업그레이드하는 김에 Java 21에 어떤 것들이 추가됐는지도 조사하게 되었다.<br>
내용이 길어 [Java 21의 새로운 기능: 가상 스레드 · 순차 컬렉션 · 레코드 패턴 · switch 패턴 매칭 · 세대별 ZGC](../../07.기타/Java/Java%2021의%20새로운%20기능%20-%20가상%20스레드%20·%20순차%20컬렉션%20·%20레코드%20패턴%20·%20switch%20패턴%20매칭%20·%20세대별%20ZGC/)에 따로 정리했다.

## 왜 Java만 올릴 수 없을까

Java, Spring, Tomcat의 버전은 서로 맞물려 있다.<br>
Spring 6은 Java 17 이상을 요구하고, `javax` 대신 `jakarta` 패키지를 사용한다.<br>
그래서 Tomcat도 `jakarta`를 지원하는 버전이어야 한다.

`javax`가 `jakarta`로 바뀐 것은 Java EE가 Eclipse 재단으로 넘어간 뒤의 상표권 문제 때문이다.<br>
Spring 5는 변경 전, Spring 6은 변경 후를 기준으로 하므로 이번 버전업에서 이 차이를 한 번에 넘어야 했다.<br>
바뀐 배경은 [javax.servlet과 jakarta.servlet: Servlet API 패키지 전환과 버전 호환성](../../01.Spring/기본%20개념/javax.servlet과%20jakarta.servlet%20-%20Servlet%20API%20패키지%20전환과%20버전%20호환성/)에 정리했다.

### 어떤 버전끼리 맞을까

Spring은 버전에 따라 필요한 Java와 어울리는 Tomcat이 다르다.

- <b>Spring 5.3</b>: Java 8 이상, `javax`, Tomcat 9
- <b>Spring 6.0</b>: Java 17 이상, `jakarta`, Tomcat 10 이상
- <b>Spring 6.1\~6.2</b>: Java 17 이상, `jakarta`, Tomcat 10.1 권장

Tomcat은 버전에 따라 지원하는 Servlet과 최소 Java 버전이 다르다.

- <b>Tomcat 9.0</b>: Servlet 4.0, `javax`, Java 8 이상
- <b>Tomcat 10.0</b>: Servlet 5.0, `jakarta`, Java 8 이상
- <b>Tomcat 10.1</b>: Servlet 6.0, `jakarta`, Java 11 이상
- <b>Tomcat 11.0</b>: Servlet 6.1, `jakarta`, Java 17 이상

Tomcat 9는 `javax`를 쓰는 마지막 버전이다.<br>
9에서 10 이상으로 올리려면 서버만 바꿔서는 안 되고 코드도 함께 바꿔야 한다.<br>
이번에 맞춘 Java 21, Spring 6.2, Tomcat 10.1은 이 조건을 모두 만족한다.

## 함께 업그레이드한 것들

| 항목 | 버전업 전 | 버전업 후 |
| --- | --- | --- |
| Java | 8 | 21 |
| Spring Boot | 2.7.18 | 3.5.16 |
| Spring Framework | 5.3.31 | 6.2.19 |
| Hibernate | 5.6.15 | 6.6.53 |
| Thymeleaf | 3.0.15 | 3.1.5 |
| Thymeleaf Layout Dialect | 3.2.1 | 3.4.0 |
| 내장 Tomcat | 9.0.83 | 10.1.55 |
| 패키지 이름 | `javax.*` | `jakarta.*` |
| QueryDSL | 5.0.0 | 5.1.0 (jakarta) |
| MyBatis Starter | 2.3.2 | 3.0.5 |
| HikariCP | 3.4.1 | 6.3.3 |
| Lettuce (Redis) | 5.2.2 | 6.6.0 |
| GitLab API | 4.14.28 | 6.0.0 |
| API 문서 (springdoc) | `openapi-ui` 1.8.0 | `starter-webmvc-ui` 2.8.9 |
| 요청 추적 | Spring Cloud Sleuth | Micrometer Tracing |

## 버전업하면서 신경 쓴 것들

### 1. javax를 한꺼번에 바꾸지 않았다

Spring Boot 3은 Java EE 대신 Jakarta EE를 사용하므로 `javax.persistence`, `javax.servlet` 같은 패키지를 `jakarta`로 바꿔야 한다.

하지만 모든 `javax`가 대상은 아니다.<br>
`javax.sql`, `javax.crypto`는 Java EE가 아니라 JDK에 속해 이름이 그대로다.

vSphere SDK에서 쓰는 `javax.xml.ws`도 유지했다.<br>
SDK가 기존 패키지를 기준으로 만들어져 있어, 우리 코드만 바꾸면 서로 맞지 않기 때문이다.<br>
이 패키지의 구현체를 라이브러리로 넣어야 하는 이유는 [JDK 21 전환 후 JAX-WS 구현체가 없어 vCenter(SOAP) 연결이 실패할 때](../../05.문제%20해결/Java/JDK%2021%20전환%20후%20JAX-WS%20구현체가%20없어%20vCenter%28SOAP%29%20연결이%20실패할%20때/)에 정리했다.

### 2. Spring Boot 3에서 쓸 수 없는 라이브러리는 교체했다

숫자만 올려서는 안 되는 라이브러리도 있었다.

- Spring Cloud Sleuth는 Spring Boot 3을 지원하지 않아 후속인 Micrometer Tracing으로 바꿨다.
- API 문서는 기존 `openapi-ui`가 Spring Boot 2용이라 `starter-webmvc-ui`로 교체했다.
- QueryDSL은 엔티티의 패키지가 바뀐 만큼 jakarta용을 사용했다.

### 3. 빌드가 되어도 모든 화면을 다시 확인했다

컴파일이 된다고 똑같이 동작하는 것은 아니다.<br>
템플릿 문법이나 문자열로 적은 정렬 조건은 실행해야 오류가 드러난다.<br>
그래서 사용자 화면 약 150개, 관리자 화면 약 270개 주소를 직접 열어 점검했다.

발견한 문제는 버전업으로 생긴 것과 원래 있던 것으로 나눴다.<br>
버전업 전 소스에도 같은 문제가 있는지 비교해야 원인을 제대로 찾을 수 있기 때문이다.<br>
아래 4\~7번은 이 점검에서 찾은 버전업 문제다.

### 4. 화면이 중간에 끊기는 문제: Thymeleaf 3.1

일부 화면이 중간까지만 그려지고 아래의 입력 칸과 저장 버튼이 나오지 않았다.<br>
응답 코드는 200이라 겉으로는 정상처럼 보였다.

원인은 Thymeleaf 3.1이 보안을 위해 `th:utext`, `th:attr` 같은 문법 안에서 스프링 빈을 직접 부르지 못하게 막은 것이었다.

수정은 `th:with`로 값을 변수에 먼저 담는 방식으로 정했다.<br>
보안 제한을 우회하지 않으면서 화면의 동작은 그대로 유지할 수 있기 때문이다.

```html
<!-- 버전업 전 -->
<p th:utext="${@messageService.get('guide')}"></p>

<!-- 버전업 후 -->
<p th:with="guide=${@messageService.get('guide')}" th:utext="${guide}"></p>
```

어느 버전의 어느 자리부터 막히는지는 [타임리프 버전을 올린 뒤 th:inline='text' 안의 @빈 호출이 실패할 때](../../05.문제%20해결/Spring/타임리프%20버전을%20올린%20뒤%20th%20-inline='text'%20안의%20@빈%20호출이%20실패할%20때/)에 정리했다.

### 5. 조회와 저장이 실패하는 문제: Hibernate 6.6

목록 일부가 500 오류로 열리지 않았다.<br>
정렬 기준에 Java 필드명이 아니라 DB 컬럼명이 적혀 있었기 때문이다.<br>
Hibernate 5.6은 모르는 이름을 SQL에 그대로 넘겨 우연히 동작했지만, 6.6은 바로 오류를 낸다.

```java
// 버전업 전: DB 컬럼명
sortColumn = "order_id";

// 버전업 후: 엔티티 필드명
sortColumn = "orderId";
```

Java는 21로 두고 Hibernate 버전만 바꿔 실행해 보니 결과가 반대로 나왔다.<br>
덕분에 Java가 아니라 Hibernate가 원인임을 확인했고, 정렬값을 원칙대로 필드명으로 바꾸기로 했다.

저장에서도 차이가 있었다.<br>
새 데이터의 번호를 `0`으로 보내면 Hibernate 6.6은 새 데이터가 아니라 이미 지워진 데이터로 본다.<br>
그래서 번호가 `0`이면 `null`로 바꿔, 새 데이터임을 분명히 알리는 방향으로 정했다.

### 6. 오류 사유가 사라지는 문제: Java 21

오류가 나면 안내 문구 대신 사유 없는 500 응답만 나왔다.

공통 예외 처리에서 리플렉션으로 `Throwable`의 내부 값을 바꾸고 있었던 것이 문제였다.<br>
Java 17부터는 JDK 내부에 이렇게 접근할 수 없다.<br>
그래서 Java 21에서는 예외 처리 자체가 실패했다.

`--add-opens` 옵션으로 막힌 접근을 열 수도 있다.<br>
하지만 모든 서버의 실행 옵션에 넣어야 하고, 하나라도 빠지면 같은 문제가 다시 생긴다.<br>
완성된 문구는 이미 다른 변수에 있었으므로, 내부 값을 바꾸는 코드를 없애는 쪽을 택했다.

### 7. 없는 주소가 500으로 나오는 문제: Spring 6

없는 주소를 열면 404가 아니라 500이 나왔다.<br>
Spring 6.1부터는 이때 `NoResourceFoundException`을 던지는데, 공통 예외 처리가 모든 예외를 500으로 바꾸고 있었다.

이 예외만 따로 받아 404로 응답하는 방법으로 정했다.<br>
잘못된 주소 요청이 서버 장애처럼 보이지 않게 하면서, 다른 오류는 기존대로 500으로 처리하기 위해서다.

## 더 확인해야 할 것들

직접 겪은 문제 외에도, Java 8과 Spring 5에서 올라올 때 사라지거나 기본값이 바뀌는 기능이 있다.<br>
사용 중이라면 함께 확인해야 한다.

- <b>JAXB 등 Java EE 모듈</b>: Java 11에서 JDK 밖으로 빠졌다. `javax.xml.bind` 등을 쓰고 있다면 라이브러리를 따로 추가한다.
- <b>파일 업로드</b>: Spring 6에서 `CommonsMultipartResolver`가 제거됐다. `StandardServletMultipartResolver`로 바꾼다.
- <b>주소 끝의 슬래시</b>: `/users`로 만든 주소를 `/users/`로 부르면 이제 404가 나온다. 끝에 슬래시를 붙여 호출하는 곳이 있는지 찾는다.
- <b>Ehcache 2</b>: Spring 6에서 지원이 제거됐다. Ehcache 3의 jakarta용으로 바꾼다.
- <b>Joda-Time</b>: Spring의 날짜 변환 지원이 제거됐다. `java.time`으로 옮긴다.
- <b>원격 호출</b>: Hessian, HTTP Invoker, JMS Invoker 등의 지원이 제거됐다. 쓰고 있다면 REST API 등 다른 방식으로 바꿔야 한다.
- <b>화면 기술</b>: Apache Tiles와 FreeMarker의 JSP 지원이 제거됐다.
- <b>XML 메시지 변환</b>: `SourceHttpMessageConverter`가 기본으로 등록되지 않는다. `javax.xml.transform.Source`를 주고받는다면 직접 설정한다.
- <b>`web.xml`</b>: 사용한다면 스키마 네임스페이스도 Jakarta EE로 바꾼다.

코드를 바로 고치기 어려운 기존 애플리케이션은 Apache가 제공하는 Tomcat Migration Tool for Jakarta EE도 검토할 수 있다.<br>
빌드된 파일 안의 `javax`를 `jakarta`로 바꿔 주는 도구다.
