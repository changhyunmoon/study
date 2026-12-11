# Spring Profile로 환경별 설정 나누기

## 왜 Profile을 나누는가

하나의 애플리케이션은 보통 여러 환경을 거친다.<br>
개발자 PC(local), 개발 서버(dev), 테스트 서버(test), 운영 서버(prod)처럼 환경이 나뉘고, 현업에서는 이 환경 수만큼 N개의 Profile을 둔다.

환경마다 코드는 같아도 <b>설정값(Property)</b>은 다르다.<br>
DB 접속 주소와 계정, 외부 API URL, 캐시 사용 여부, 로깅 레벨 같은 값이 대표적이다.<br>
이 값을 코드에 박거나 배포할 때마다 손으로 바꾸면 실수가 생기기 쉽다.<br>
Profile은 환경별 설정을 미리 나눠 두고, 실행할 때 어떤 환경인지 고르기만 하면 그 값이 적용되게 하는 기능이다.

예를 들어 로컬에서는 SQL과 디버그 로그를 자세히 보고 싶지만, 운영에서는 로그가 너무 많으면 디스크와 성능에 부담이 된다.<br>
이때 Profile별로 로깅 레벨을 다르게 두면 코드 수정 없이 해결된다.

## 환경별 설정 파일 나누기

Spring Boot는 `application.yml`(또는 `.properties`)을 공통 설정으로 읽고, 활성화된 Profile이 있으면 `application-{profile}.yml`을 추가로 읽는다.<br>
같은 키가 양쪽에 있으면 <b>Profile 파일의 값이 공통 값을 덮어쓴다</b>. 그래서 모든 환경에 같은 값은 공통 파일에, 환경마다 다른 값만 Profile 파일에 둔다.

```txt
src/main/resources/
├─ application.yml          ← 공통 설정
├─ application-local.yml    ← local 전용
├─ application-dev.yml
└─ application-prod.yml
```

```yaml
# application.yml (공통)
spring:
  application:
    name: order-api
logging:
  level:
    root: INFO
```

```yaml
# application-local.yml
logging:
  level:
    com.example: DEBUG
    org.hibernate.SQL: DEBUG
```

```yaml
# application-prod.yml
logging:
  level:
    root: WARN
    com.example: INFO
```

파일 하나에 모든 Profile을 담을 수도 있다.<br>
YAML에서는 `---`로 문서를 나누고, 문서마다 어느 Profile일 때 적용할지 적는다.<br>
Spring Boot 2.4부터는 `spring.config.activate.on-profile`을 쓴다.<br>
이전 버전에서 쓰던 `spring.profiles` 키는 2.4부터 deprecated되었다.

```yaml
logging:
  level:
    root: INFO
---
spring:
  config:
    activate:
      on-profile: prod
logging:
  level:
    root: WARN
```

## Profile 활성화하기

어떤 Profile로 실행할지는 `spring.profiles.active`로 정한다.<br>
여러 개를 쉼표로 함께 켤 수도 있다.<br>
값을 주는 방법은 여러 가지인데, 배포 환경에서는 보통 환경 변수나 실행 인자로 준다.

```bash
# 실행 인자
java -jar app.jar --spring.profiles.active=prod

# JVM 시스템 프로퍼티
java -Dspring.profiles.active=dev -jar app.jar

# 환경 변수 (컨테이너 · 쿠버네티스에서 자주 쓴다)
SPRING_PROFILES_ACTIVE=prod java -jar app.jar
```

아무 Profile도 켜지 않으면 `default` Profile로 실행된다.<br>
이때는 `application.yml`과, 있다면 `application-default.yml`만 적용된다.<br>
운영 서버에서 Profile 지정을 빠뜨리면 로컬용 설정으로 뜰 수 있으므로, 공통 파일에는 위험하지 않은 기본값만 두는 편이 안전하다.

## 코드에서 Profile별로 빈 고르기

설정값뿐 아니라 빈(Bean) 자체를 환경마다 바꾸고 싶을 때는 `@Profile`을 쓴다.<br>
해당 Profile이 활성화되었을 때만 그 빈이 등록된다.<br>
`!`를 붙이면 "그 Profile이 아닐 때"라는 뜻이다.

```java
@Configuration
public class MailConfig {

    @Bean
    @Profile("prod")
    public MailSender smtpMailSender() {
        return new SmtpMailSender();     // 운영: 실제 메일 발송
    }

    @Bean
    @Profile("!prod")
    public MailSender fakeMailSender() {
        return new LoggingMailSender();  // 그 외: 로그만 남김
    }
}
```

## 주의할 점

- 비밀번호, API 키 같은 민감한 값은 Profile 파일에 그대로 적어 저장소에 올리지 않는다. 환경 변수나 외부 비밀 저장소(쿠버네티스 Secret 등)로 주입하고, 설정 파일에는 `${DB_PASSWORD}`처럼 자리만 둔다.
- Profile 이름을 셀 수 없이 늘리면 어떤 값이 어디서 왔는지 추적하기 어려워진다. 환경 단위(local · dev · test · prod)로 나누는 것이 기본이다.
- 어떤 Profile로 떴는지는 애플리케이션 시작 로그의 `The following 1 profile is active: "prod"` 줄(Spring Boot 3 기준)에서 확인할 수 있다.
