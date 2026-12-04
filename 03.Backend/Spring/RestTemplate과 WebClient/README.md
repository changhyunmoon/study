# RestTemplate과 WebClient

## RestTemplate이란

RestTemplate은 HTTP 통신을 위한 스프링 프레임워크의 클래스다. RESTful API 웹 서비스와 쉽게 주고받을 수 있도록 만들어졌고, 외부 도메인에서 데이터를 가져오거나 외부로 데이터를 보낼 때 쓴다. URL, HTTP 메서드, 헤더, 바디를 직접 조립하고 응답을 파싱하는 반복 작업을 `getForObject`, `postForEntity`, `exchange` 같은 메서드 한 번으로 줄여 준다.

![](images/img-62dc6101.png)

```java
RestTemplate restTemplate = new RestTemplate();

// GET : 응답 바디를 바로 객체로 받는다
User user = restTemplate.getForObject("https://api.example.com/users/{id}", User.class, 1);

// POST : 상태 코드와 헤더까지 함께 받는다
ResponseEntity<User> res = restTemplate.postForEntity("https://api.example.com/users", newUser, User.class);
```

## 동기 · 블로킹 방식으로 동작한다

RestTemplate은 HTTP 요청과 응답을 동기식으로 처리한다. 요청을 보낸 스레드는 응답을 받을 때까지 블로킹되어 다른 일을 하지 못한다. 요청 하나에 스레드 하나가 묶이는 구조라 코드는 단순하지만, 응답이 느린 외부 API를 많이 호출하면 대기 중인 스레드가 쌓여 스레드 풀이 고갈될 수 있다.

## MessageConverter로 바디를 변환한다

RestTemplate은 `HttpMessageConverter`를 사용해 요청·응답 바디의 데이터 형식을 변환하고, 요청·응답 헤더의 콘텐츠 형식(`Content-Type`, `Accept`)을 설정한다. 예를 들어 Jackson이 클래스패스에 있으면 `MappingJackson2HttpMessageConverter`가 등록되어, 자바 객체를 보내면 JSON으로 직렬화하고 JSON 응답은 지정한 클래스로 역직렬화한다. 그래서 위 예시처럼 `User.class`만 넘겨도 바로 객체를 받을 수 있다.

## 내부 HTTP 클라이언트와 커넥션 풀

RestTemplate은 실제 통신을 `ClientHttpRequestFactory`가 만든 HTTP 클라이언트에 맡긴다. `new RestTemplate()`으로 만들면 기본값인 `SimpleClientHttpRequestFactory`가 쓰이는데, 이것은 JDK의 `HttpURLConnection`을 사용하며 커넥션 풀을 직접 관리하지 않는다. 커넥션 풀이 필요하면 `HttpComponentsClientHttpRequestFactory`를 지정해 Apache HttpClient를 쓰도록 바꾼다. Spring Boot의 `RestTemplateBuilder`는 클래스패스에 Apache HttpClient가 있으면 이것을 자동으로 고른다.

```java
RestTemplate restTemplate = new RestTemplate(new HttpComponentsClientHttpRequestFactory());
```

## WebClient

WebClient는 Spring WebFlux에 포함된 HTTP 클라이언트로, 기본이 <b>논블로킹 · 비동기</b> 방식이다. 요청을 보내면 결과를 바로 기다리지 않고 `Mono`(값 0\~1개)나 `Flux`(값 0\~N개)를 돌려주며, 응답이 오면 그때 이어서 처리한다. 적은 수의 스레드로 많은 요청을 동시에 처리할 수 있다.

기본 커넥터는 Reactor Netty이고, 커넥션 풀도 Reactor Netty가 관리한다.

```java
WebClient client = WebClient.create("https://api.example.com");

Mono<User> mono = client.get()
        .uri("/users/{id}", 1)
        .retrieve()
        .bodyToMono(User.class);

// 비동기로 이어서 처리
mono.subscribe(user -> log.info("user = {}", user));

// 동기 결과가 꼭 필요할 때만 block()
User user = mono.block();
```

`block()`을 호출하면 동기처럼 결과를 기다릴 수 있다. Spring MVC 애플리케이션에서 WebClient만 가져다 쓸 때는 이렇게 써도 되지만, WebFlux 애플리케이션의 이벤트 루프 스레드에서 `block()`을 호출하면 그 스레드가 막혀 전체 처리량이 떨어지므로 하지 않는다.

## 비교와 선택

| 구분 | RestTemplate | WebClient |
| --- | --- | --- |
| 소속 | spring-web (Spring MVC) | spring-webflux |
| 처리 방식 | 동기 · 블로킹 | 비동기 · 논블로킹 (`block()`으로 동기 사용 가능) |
| 기본 HTTP 클라이언트 | JDK `HttpURLConnection` (Apache HttpClient로 교체 가능) | Reactor Netty |
| 커넥션 풀 | 기본은 없음. Apache HttpClient 등으로 교체해야 사용 | Reactor Netty가 기본 제공 |
| API 스타일 | 템플릿 메서드 (`getForObject` 등) | 체이닝(fluent) API |

RestTemplate은 Spring 5.0부터 유지보수 모드여서 버그 수정만 이뤄지고 새 기능은 추가되지 않는다. 그래서 새 코드에서는 다음 기준으로 고른다.

- 동시에 많은 외부 호출을 처리해야 하거나 WebFlux 기반이면 → WebClient
- 동기 방식이면 충분한 Spring MVC 애플리케이션이면 → Spring 6.1부터 추가된 `RestClient`. RestTemplate과 같은 동기 방식이면서 WebClient처럼 체이닝 API를 제공한다.
- 이미 RestTemplate으로 작성된 코드는 그대로 동작하므로 급하게 바꿀 필요는 없다.
