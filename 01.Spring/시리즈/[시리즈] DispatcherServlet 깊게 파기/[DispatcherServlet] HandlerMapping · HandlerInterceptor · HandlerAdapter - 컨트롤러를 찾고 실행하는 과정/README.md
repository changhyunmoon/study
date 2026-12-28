# [DispatcherServlet] HandlerMapping · HandlerInterceptor · HandlerAdapter: 컨트롤러를 찾고 실행하는 과정

## 컨트롤러는 누가 찾고 누가 실행할까

이전 글에서는 요청이 톰캣에서 출발해 `DispatcherServlet`의 `doDispatch()`까지 내려오는 길을 따라갔다.<br>
이제 그 안으로 들어갈 차례다.

`GET /users/5`가 도착했다고 하자.<br>
컨트롤러 메서드는 수없이 많은데 어떻게 딱 맞는 하나를 찾아낼까?<br>
주소에 적힌 "5"는 누가 Long으로 바꿔서 넣어 줄까?

지금까지 온 길을 다시 그려 보면 아래와 같다.

```txt
HTTP 요청
  ↓
[Tomcat]  Connector: 소켓에서 읽어 HTTP 파싱, 요청 객체 생성
  ↓       Container: URL에 맞는 서블릿 선택
  ↓       Filter 체인 실행
  ↓       servlet.service(request, response) 호출
─────────────── 여기부터 Spring MVC ───────────────
[DispatcherServlet]  doDispatch()
  ↓
Controller → Service → Repository
```

모든 요청이 거쳐 가니 `DispatcherServlet`이 이 일을 다 할 것 같지만, 그렇지 않다.<br>
`doDispatch()`에서 정해진 순서대로 담당 객체를 부를 뿐이고, 실제 일은 각 담당 객체가 한다.<br>
컨트롤러를 찾고 실행하는 데 가장 중요한 담당은 셋이다.

| 객체 | 비유 | 꼭 기억할 것 |
| --- | --- | --- |
| HandlerMapping | 안내 데스크 | 앱을 시작할 때 등록표를 만들고, 요청 때는 찾기만 한다. <b>실행은 하지 않는다.</b> |
| HandlerInterceptor | 방 앞의 직원 | `preHandle()`이 false를 반환하면 컨트롤러가 실행되지 않는다. |
| HandlerAdapter | 비서 | 파라미터를 준비해 <b>컨트롤러를 실제로 실행</b>하고, 반환값을 처리한다. |

요청이 이 셋을 만나는 순서대로 따라가 본다.

## 첫 번째 질문: 이 요청은 누가 처리하는가

`doDispatch()`가 가장 먼저 찾아가는 곳은 `HandlerMapping`이다.<br>
요청을 처리할 컨트롤러 메서드를 찾아 주는 객체다.

가장 단순한 방법은 요청이 올 때마다 컨트롤러를 모두 훑는 것이다.<br>
하지만 그러면 요청마다 느려진다.<br>
그래서 앱을 시작할 때 등록표를 만들어 두고, 요청 때는 그 표에서 찾기만 한다.

`@RequestMapping` 계열을 담당하는 구현체는 `RequestMappingHandlerMapping`이다.<br>
이전 글에서 본 서블릿처럼, 여기도 상위 클래스마다 역할이 나뉘어 있다.

```txt
HandlerMapping                              getHandler() 하나가 핵심인 인터페이스
 └ AbstractHandlerMapping                   인터셉터, CORS 결합
    └ AbstractHandlerMethodMapping          등록표 관리, 메서드 검색
       └ RequestMappingInfoHandlerMapping   요청 조건 비교, 404/405 등 구분
          └ RequestMappingHandlerMapping    @Controller, @RequestMapping 해석
```

등록표가 어떻게 만들어지고 쓰이는지 아래 컨트롤러로 따라가 본다.<br>
일부러 `/me`와 `/{id}`를 함께 두었다.<br>
`/users/me`는 두 메서드에 모두 들어맞는 주소라서, 무엇이 선택될지 지켜볼 만하다.

```java
@RestController
@RequestMapping("/users")
class UserController {

    @GetMapping("/me")
    User me() { ... }

    @GetMapping("/{id}")
    User find(@PathVariable Long id) { ... }
}
```

### 앱을 시작할 때: 등록표 만들기

1. `RequestMappingHandlerMapping` 빈이 초기화될 때 `afterPropertiesSet()`이 `initHandlerMethods()`를 호출한다.
2. `initHandlerMethods()`가 컨테이너의 빈을 훑어 `@Controller`가 붙은 것을 고른다. `@RestController`도 안에 `@Controller`를 포함하므로 함께 골라진다.
3. 고른 빈에서 `@GetMapping` 같은 매핑 정보를 읽어 `MappingRegistry`에 저장한다.

위 컨트롤러라면 등록표는 이런 모양이 된다.

| 요청 조건 | 실행할 메서드 |
| --- | --- |
| `GET /users/me` | `UserController.me()` |
| `GET /users/{id}` | `UserController.find(Long)` |

### 요청이 왔을 때: 등록표에서 찾기

이제 `GET /users/me`가 들어오면 어느 쪽이 선택될까?<br>
검색은 두 단계로 이루어진다.<br>
변수가 없는 주소를 먼저 바로 찾아보고, 맞는 것이 없을 때만 등록표 전체를 비교한다.

- `GET /users/me` : 똑같은 주소가 등록되어 있으므로 바로 `me()`를 고른다. `/users/{id}`에도 들어맞는 주소지만 비교할 필요가 없다.
- `GET /users/5` : 똑같은 주소가 없으므로 전체를 비교해 `/users/{id}`에 맞는 `find()`를 고른다.

그래도 후보가 여러 개 남을 수 있다.<br>
그러면 더 구체적인 조건을 가진 쪽을 고른다.<br>
우열을 가릴 수 없으면 `Ambiguous handler methods mapped` 예외가 난다.

주소는 맞는데 HTTP 메서드가 다르면 405로 구분한다.<br>
예를 들어 `POST /users/me`는 주소가 없는 것이 아니라 메서드가 맞지 않는 것이다.

### 인터셉터와 묶어서 돌려준다

담당 메서드를 찾았으니 바로 실행하면 될 것 같은데, `HandlerMapping`은 메서드만 돌려주지 않는다.<br>
그 요청에 적용할 인터셉터(예: 로그인 검사)를 함께 묶어 `HandlerExecutionChain`으로 돌려준다.

```txt
[앱 시작]  @GetMapping 읽기 → 등록표 작성

[요청]     GET /users/me
             → 등록표에서 me() 찾기
             → 인터셉터와 묶기
             → DispatcherServlet에 전달
```

여기까지 와도 `me()`는 아직 실행되지 않았다.<br>
안내 데스크는 어느 방인지 알려 줄 뿐이다.<br>
실행은 `HandlerAdapter`의 몫이고, 그 전에 함께 묶여 온 인터셉터가 먼저 움직인다.

## 두 번째 질문: 들어가도 되는 요청인가

방은 찾았지만 문 앞에 누가 서 있다.<br>
`HandlerInterceptor`는 담당자의 방 앞에 서 있는 직원과 같다.<br>
손님이 방에 들어가기 전과 나온 후에 공통으로 할 일을 처리한다.<br>
덕분에 로그인 검사 같은 코드를 컨트롤러마다 반복하지 않아도 된다.

| 메서드 | 시점 | 쓰임 | 컨트롤러에서 예외가 나면 |
| --- | --- | --- | --- |
| `preHandle` | 컨트롤러 실행 전 | 로그인 검사, 시작 시간 기록 | 이미 실행됨 |
| `postHandle` | 컨트롤러가 정상 종료된 후, 뷰 렌더링 전 | 화면에 넘길 데이터 추가 | <b>실행되지 않음</b> |
| `afterCompletion` | 뷰 렌더링까지 모두 끝난 후 | 처리 시간 로그, 정리 작업 | 실행됨 |

표에서 눈여겨볼 것은 마지막 칸이다.<br>
컨트롤러에서 예외가 나면 `postHandle`은 건너뛴다.<br>
그래서 반드시 해야 하는 정리 작업은 `postHandle`이 아니라 `afterCompletion`에 둔다.<br>
처리 시간을 재는 인터셉터라면 아래처럼 쓴다.

```java
@Component
public class TimingInterceptor implements HandlerInterceptor {

    @Override
    public boolean preHandle(HttpServletRequest req, HttpServletResponse res, Object handler) {
        req.setAttribute("startTime", System.currentTimeMillis());
        return true;   // false면 여기서 중단
    }

    @Override
    public void afterCompletion(HttpServletRequest req, HttpServletResponse res,
                                Object handler, Exception ex) {
        long start = (Long) req.getAttribute("startTime");
        log.info("{} {}ms", req.getRequestURI(), System.currentTimeMillis() - start);
    }
}
```

시작 시간을 필드가 아니라 요청 객체에 저장한 점에 주의한다.<br>
인터셉터도 여러 요청이 함께 쓰는 객체라서 필드에 두면 값이 섞인다.

인터셉터는 만들기만 해서는 적용되지 않는다.<br>
`WebMvcConfigurer`에서 적용할 경로와 함께 등록해야 한다.

```java
@Override
public void addInterceptors(InterceptorRegistry registry) {
    registry.addInterceptor(timingInterceptor)
            .addPathPatterns("/users/**");
}
```

그런데 요청 앞뒤에 공통 작업을 끼워 넣는 것이라면 톰캣의 Filter도 있다.<br>
둘은 무엇이 다를까?<br>
차이는 위치다.<br>
Filter는 `DispatcherServlet`보다 앞에서 실행되어 어떤 컨트롤러가 선택될지 모른다.<br>
인터셉터는 매핑이 끝난 뒤 실행되므로 `handler` 인자로 실행될 메서드를 알 수 있다.

## 세 번째 질문: "5"는 어떻게 Long이 되는가

인터셉터가 문을 열어 주면 드디어 컨트롤러가 실행된다.<br>
그런데 막상 실행하려니 문제가 있다.<br>
컨트롤러 메서드는 파라미터의 개수도 타입도 제각각이다.<br>
`find(Long id)`를 부르려면 주소에서 "5"를 꺼내 Long으로 바꿔야 한다.

이 일을 맡는 것이 `HandlerAdapter`다.<br>
담당자에게 일을 시키는 비서처럼, 필요한 서류(파라미터)를 준비해 일을 맡기고 결과(반환값)를 정리한다.

`DispatcherServlet`이 이를 직접 알 필요가 없도록 `RequestMappingHandlerAdapter`가 아래 객체들과 함께 처리한다.

| 객체 | 하는 일 |
| --- | --- |
| ArgumentResolver | `@PathVariable`, `@RequestBody` 등 파라미터 값 준비 |
| ReturnValueHandler | 반환값 처리 (`@ResponseBody`면 본문에 쓰고, 문자열이면 뷰 이름으로 해석) |
| HttpMessageConverter | JSON ↔ 객체 변환 |

`HttpMessageConverter`는 따로 움직이지 않고 앞의 두 객체가 필요할 때 가져다 쓴다.<br>
`@RequestBody`를 읽을 때와 `@ResponseBody`를 쓸 때가 그렇다.

```txt
HandlerAdapter.handle()
  1. ArgumentResolver가 파라미터 값을 하나씩 준비
       @PathVariable Long id   → 경로의 "5"를 Long 5로 변환
       @RequestBody User user  → HttpMessageConverter가 JSON을 객체로 변환
  2. 컨트롤러 메서드 실행
  3. ReturnValueHandler가 반환값 처리
       @ResponseBody           → HttpMessageConverter가 객체를 JSON으로 변환해 응답에 씀
       뷰 이름 문자열            → 뷰 렌더링 단계로 넘김
```

처음에 궁금했던 "5"는 1번에서 Long이 된다.<br>
이 순서를 알면 오류가 난 위치도 짐작할 수 있다.<br>
요청 JSON의 형식이 잘못되면 1번에서 실패하므로 컨트롤러의 첫 줄도 실행되지 않는다.

## 컨트롤러가 끝나도 요청은 끝나지 않았다

컨트롤러가 값을 돌려줬다고 바로 응답이 나가는 것은 아니다.<br>
예외가 났을 수도 있고, 화면을 그려야 할 수도 있다.<br>
남은 일은 두 담당 객체가 맡는다.

- <b>HandlerExceptionResolver</b> : 처리 중에 난 예외를 응답으로 바꾼다. `@ControllerAdvice`의 `@ExceptionHandler`가 여기서 동작한다.
- <b>ViewResolver</b> : 뷰 이름으로 화면을 찾아 HTML을 렌더링한다. JSON만 반환하는 REST API에서는 쓰이지 않는다.

## 다시 처음부터 이어 보면

`GET /users/5`는 등록표에서 담당 메서드를 찾고, 인터셉터를 지나, "5"가 Long으로 바뀐 뒤에야 `find()`에 도착했다.<br>
전체를 한 흐름으로 이으면 아래와 같다.

```txt
DispatcherServlet.doDispatch()
  1. HandlerMapping      담당 메서드 찾기 + 인터셉터 묶기
  2. HandlerAdapter      그 메서드를 실행할 어댑터 고르기
  3. preHandle           실행 전 검사
  4. HandlerAdapter      파라미터 준비 → 컨트롤러 실행 → 반환값 처리
  5. postHandle          정상 종료 시에만
  6. 예외 처리 / 뷰 렌더링
  7. afterCompletion     마무리
```

`HandlerAdapter`가 두 번 나오는 점이 눈에 띈다.<br>
실행할 어댑터를 고르는 일은 `preHandle`보다 먼저, 실제 실행은 그 뒤에 일어난다.

이 흐름을 알면 문제가 생겼을 때 어디를 볼지도 정해진다.<br>
404나 405라면 등록표에서 찾는 1번을, 컨트롤러의 첫 줄도 실행되지 않았다면 3번의 인터셉터와 4번의 파라미터 준비를 먼저 본다.<br>
`DispatcherServlet`은 순서만 지휘하고 일은 담당자가 나눠 맡기 때문에, 문제가 생긴 자리도 담당자별로 좁힐 수 있다.

<!-- series:start -->

---

이전 글: [[DispatcherServlet] 상속 구조와 요청 처리 흐름](../[DispatcherServlet]%20상속%20구조와%20요청%20처리%20흐름/)

<!-- series:end -->
