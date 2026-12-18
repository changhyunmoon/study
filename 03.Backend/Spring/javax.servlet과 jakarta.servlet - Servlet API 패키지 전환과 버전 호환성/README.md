# javax.servlet과 jakarta.servlet: Servlet API 패키지 전환과 버전 호환성

## 같은 API, 다른 패키지

`javax.servlet`은 Java EE 시절부터 써 온 Servlet API 패키지이다.<br>
`jakarta.servlet`은 Jakarta EE 9부터 쓰는 Servlet API 패키지이다.

웹 요청과 응답을 처리한다는 역할은 그대로 이어진다.<br>
하지만 Java는 두 패키지의 클래스를 서로 다른 타입으로 취급한다.<br>
그래서 프로젝트가 쓰는 라이브러리와 서버 버전에 맞춰 둘 중 하나를 골라 써야 한다.

이 차이를 이해하려면 먼저 Servlet이 무엇이고 Spring이 그 위에서 어떻게 동작하는지 알아야 한다.

## Servlet이란

Servlet(서블릿)은 자바로 서버 쪽 웹 요청을 처리하기 위한 표준 기술이다.<br>
Servlet API는 HTTP 요청, 응답, 세션 등을 다루는 클래스와 인터페이스를 정의한다.

API는 "이런 메서드가 있어야 한다"는 약속일 뿐이고, 실제 구현과 실행은 Tomcat 같은 <b>Servlet 컨테이너</b>가 맡는다.<br>
컨테이너는 소켓에서 HTTP 요청을 읽어 `HttpServletRequest` 객체로 만들고 알맞은 서블릿을 호출한다.<br>
서블릿이 끝나면 `HttpServletResponse`에 담긴 내용을 다시 HTTP 응답으로 내보낸다.

Spring MVC도 이 구조 위에서 동작한다.<br>
Spring MVC의 `DispatcherServlet`은 이름 그대로 하나의 서블릿이다.<br>
컨테이너가 넘겨준 요청을 받아 알맞은 컨트롤러로 나눠 준다.

```txt
클라이언트(브라우저)
        │ HTTP 요청
        ▼
Servlet 컨테이너(Tomcat)
        │ HttpServletRequest
        ▼
Servlet / Spring MVC의 DispatcherServlet
        │ HttpServletResponse
        ▼
클라이언트(HTTP 응답)
```

자주 만나는 Servlet API는 다음과 같다.

| 주요 API | 역할 |
| --- | --- |
| HttpServlet | HTTP 요청을 처리하는 서블릿의 기반 클래스 |
| HttpServletRequest | 요청 파라미터, 헤더, URL 등의 정보 조회 |
| HttpServletResponse | 응답 상태 코드, 헤더, 본문 설정 |
| HttpSession | 여러 요청에 걸쳐 사용자 세션 상태 관리 |
| Filter | 요청 및 응답 전후에 공통 로직 실행 |

이 API들이 들어 있는 패키지 이름이 어느 시점에 통째로 바뀌었다.<br>
그 배경은 다음과 같다.

## 왜 javax에서 jakarta로 바뀌었나

- <b>2017년</b> — Oracle이 Java EE 기술을 Eclipse Foundation으로 이전하기 시작했다.
- <b>2018년</b> — Java EE의 새 이름이 Jakarta EE로 정해졌다.
- <b>2019년</b> — Jakarta EE 8이 나왔다. 이 버전은 기존 `javax.*` 패키지를 그대로 유지했다.
- <b>2020년</b> — Jakarta EE 9부터 `jakarta.*` 패키지로 전환되었다.

패키지를 바꾼 이유는 상표 문제이다.<br>
Oracle과 Eclipse Foundation의 합의에서 `javax` 네임스페이스는 Oracle의 상표와 묶여 있었다.<br>
그래서 Eclipse Foundation은 기존 `javax.*` API를 그 이름 그대로 수정하거나 확장할 수 없었다.

결국 API를 계속 발전시키려면 새 네임스페이스로 옮겨야 했다.<br>
Jakarta EE 9는 기능 추가 없이 패키지 이름만 `jakarta.*`로 바꾼 릴리스이다.

Servlet API도 마찬가지로 4.0에서 5.0으로 넘어갈 때의 핵심 변화가 패키지 변경이었다.<br>
이후 Servlet 6.0, 6.1도 `jakarta.servlet`을 쓰며 명세가 계속 발전하고 있다.

## 차이점과 버전 호환성

두 패키지는 쓰이는 플랫폼, 명세 버전, 서버, 프레임워크 버전이 모두 갈린다.

| 구분 | javax.servlet | jakarta.servlet |
| --- | --- | --- |
| 플랫폼 | Java EE 및 Jakarta EE 8 | Jakarta EE 9 이상 |
| Servlet 명세 | 4.0 이하 | 5.0 이상 |
| 대표 Maven 의존성 | `javax.servlet:javax.servlet-api` | `jakarta.servlet:jakarta.servlet-api` (5.0 이상) |
| Tomcat | 9.x 이하 | 10.x 이상 |
| Spring | Spring Framework 5 / Spring Boot 2.x | Spring Framework 6 이상 / Spring Boot 3.x 이상 |

### Tomcat과 Spring Boot 버전별 대응

| Tomcat 버전 | Servlet 버전 | 패키지 | 대표 Spring Boot 조합 |
| --- | --- | --- | --- |
| 9.0 | 4.0 | javax.servlet | 2.7 |
| 10.0 | 5.0 | jakarta.servlet | — |
| 10.1 | 6.0 | jakarta.servlet | 3.x |
| 11.0 | 6.1 | jakarta.servlet | 4.0 |

Spring Boot 열은 내장 Tomcat을 쓸 때의 대표 조합이다.<br>
Jetty, Undertow 같은 다른 Servlet 컨테이너를 쓴다면 지원 버전을 따로 확인해야 한다.

## 코드 비교

코드에서 달라지는 것은 import 문의 패키지 이름이다.<br>
클래스 이름과 메서드는 그대로이다.

### 기존 Java EE / Spring Boot 2.x

```java
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
```

### Jakarta EE / Spring Boot 3.x 이상

```java
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
```

Spring MVC 컨트롤러에서는 아래처럼 쓴다.<br>
Spring Boot 3.x 기준 예제이다.

```java
import jakarta.servlet.http.HttpServletRequest;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class HelloController {

    @GetMapping("/hello")
    public String hello(HttpServletRequest request) {
        return "HTTP Method: " + request.getMethod();
    }
}
```

브라우저에서 `GET /hello`를 호출하면 `HTTP Method: GET`이라는 응답을 받는다.<br>
Spring Boot 2.x라면 import만 `javax.servlet.http.HttpServletRequest`로 바꾸면 된다.

## 의존성 설정 (Gradle)

외부 Tomcat에 WAR로 배포하는 일반 Servlet 프로젝트라면 Servlet API를 `compileOnly`로 지정한다.

Servlet API의 구현은 배포할 서버가 이미 갖고 있다.<br>
그래서 컴파일할 때만 필요하고 WAR 안에는 넣지 않는다.<br>
직접 넣으면 서버의 API와 겹쳐 클래스 충돌이 날 수 있다.

Tomcat 9.0 (Servlet 4.0)

```groovy
dependencies {
    compileOnly 'javax.servlet:javax.servlet-api:4.0.1'
}
```

Tomcat 10.1 (Servlet 6.0)

```groovy
dependencies {
    compileOnly 'jakarta.servlet:jakarta.servlet-api:6.0.0'
}
```

Spring Boot 웹 프로젝트는 보통 Servlet API 의존성을 따로 추가하지 않는다.<br>
웹 스타터가 호환되는 Servlet API와 내장 Tomcat을 함께 관리해 주기 때문이다.

```groovy
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-web'
}
```

의존성 이름만 보고 판단하면 안 되는 경우도 있다.<br>
Jakarta Servlet 4.0은 Maven 좌표가 `jakarta.servlet:jakarta.servlet-api`인데도 실제 Java 패키지는 `javax.servlet`이다.<br>
따라서 의존성 이름과 함께 명세 버전을 꼭 확인한다.

## 두 패키지가 섞일 때 생기는 문제

Java는 패키지 이름을 포함한 전체 클래스 이름으로 타입을 구분한다.<br>
그래서 아래 두 타입은 이름이 비슷해도 서로 호환되지 않는다.

```txt
javax.servlet.http.HttpServletRequest
jakarta.servlet.http.HttpServletRequest
```

예를 들어 Spring Boot 3.x 프로젝트에서 `javax.servlet` 기반의 옛 라이브러리를 쓰면 환경에 따라 다음 문제가 생길 수 있다.

- `package javax.servlet does not exist` — 해당 API 의존성이 없어 컴파일에 실패한다.
- `NoClassDefFoundError: javax/servlet/...` — 실행 중에 기존 타입을 로딩하지 못한다.
- `incompatible types` — 서로 다른 패키지의 타입을 넘기거나 대입했다.

세 경우 모두 해결책은 같다.<br>
그 라이브러리의 Jakarta 대응 버전으로 올리는 것이다.

Spring Boot 2.x에서 3.x로 올린다면 다음 항목을 함께 확인한다.

1. Java 17 이상과 Spring Boot 3.x 호환 버전을 쓴다.
2. Servlet 관련 import를 `jakarta.servlet.*`로 바꾼다.
3. 직접 추가한 Servlet API와 서드파티 라이브러리를 호환 버전으로 바꾼다.
4. 외부 서버에 배포한다면 Servlet 컨테이너 버전과 배포 설정을 확인한다.

바뀌는 것은 Servlet만이 아니다.<br>
JPA의 `javax.persistence` → `jakarta.persistence`처럼 다른 Jakarta EE 표준 API도 함께 바뀐다.<br>
반면 `javax.sql`, `javax.crypto`처럼 Java SE에 속한 패키지는 Jakarta EE와 관계가 없으므로 그대로 쓴다.

## 핵심 정리

- Spring Boot 2.x에서는 `javax.servlet`을 쓴다.
- Spring Boot 3.x 이상에서는 `jakarta.servlet`을 쓴다.
- Servlet의 기본 웹 처리 방식은 그대로 이어진다. 다만 패키지가 바뀐 타입은 서로 호환되지 않으므로 서버, 프레임워크, 의존성의 버전을 맞춰야 한다.

## 출처

- [Jakarta Servlet 5.0 명세](https://jakarta.ee/specifications/servlet/5.0/jakarta-servlet-spec-5.0.html) · [Servlet 5.0 변경 이력](https://jakarta.ee/specifications/servlet/5.0/jakarta-servlet-spec-5.0.html#_changes_since_jakarta_servlet_4_0)
- [Eclipse Foundation의 전환 배경](https://www.eclipse.org/community/eclipse_newsletter/2019/may/jakartafuture.php) · [Jakarta EE FAQ](https://jakarta.ee/about/faq/)
- [Tomcat 버전별 Servlet 명세](https://tomcat.apache.org/whichversion.html)
- [Spring Boot 2.7 요구 사항](https://docs.spring.io/spring-boot/docs/2.7.18/reference/html/getting-started.html) · [Spring Boot 3.0 마이그레이션 가이드](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.0-Migration-Guide) · [Spring Boot 4.0 요구 사항](https://docs.spring.io/spring-boot/4.0/system-requirements.html)
- [Jakarta Servlet 4.0 API 문서](https://jakarta.ee/specifications/servlet/4.0/apidocs/javax/servlet/Servlet.html)
- [Jakarta EE 9 하위 호환성 명세](https://jakarta.ee/specifications/platform/9/jakarta-platform-spec-9.html)
