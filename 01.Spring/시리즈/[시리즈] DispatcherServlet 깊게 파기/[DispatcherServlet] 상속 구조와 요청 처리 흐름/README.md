# [DispatcherServlet] 상속 구조와 요청 처리 흐름

## DispatcherServlet에는 왜 doGet()이 없을까

스프링으로 컨트롤러를 만들 때는 `@GetMapping` 하나만 붙이면 된다.<br>
그러면 누군가 요청을 받아 그 메서드를 불러 준다.<br>
그 일을 하는 것이 스프링 MVC에서 모든 요청을 가장 먼저 받는 서블릿, `DispatcherServlet`이다.

서블릿이라면 초기화하는 `init()`과 GET 요청을 받는 `doGet()`이 있어야 할 것 같다.<br>
그런데 `DispatcherServlet`의 코드를 열어 보면 둘 다 보이지 않는다.<br>
그렇다면 <b>요청은 대체 어디로 들어와서 컨트롤러까지 가는 걸까?</b>

답은 이 클래스의 위쪽에 있다.<br>
상속 관계를 거슬러 올라가 보면 다음과 같다.

```txt
Servlet (I)      ServletConfig (I)
      └──────┬──────┘
       GenericServlet (A)        ← 둘 다 구현, config 보관
             │
        HttpServlet (A)          ← HTTP 메서드 분기 (doGet, doPost...)
─────────────┼──────────── 여기까지 서블릿 표준, 아래는 스프링
       HttpServletBean (A)       ← 서블릿 설정값을 필드에 주입
             │
       FrameworkServlet (A)      ← 스프링 컨테이너 연결
             │
       DispatcherServlet         ← 컨트롤러를 찾아 실행하고 응답 생성

(I) 인터페이스, (A) 추상 클래스
```

생각보다 많은 클래스가 겹쳐 있다.<br>
사라진 `init()`과 `doGet()`은 이 중 어딘가에 있을 것이다.

따라갈 때 볼 것은 하나다.<br>
상위 클래스는 공통 부분을 구현하고, 아직 정할 수 없는 부분은 메서드로 비워 둔다.<br>
그 <b>빈자리를 다음 클래스가 어떻게 채우는지</b>를 보며 맨 위에서부터 내려가 본다.

## 톰캣이 아는 것은 Servlet뿐이다

### Servlet: 모든 것이 시작되는 약속

맨 위에는 `Servlet` 인터페이스가 있다.<br>
구현은 없고, 서블릿이라면 가져야 할 메서드만 정해 두었다.

```java
public interface Servlet {
    void init(ServletConfig config) throws ServletException;
    void service(ServletRequest req, ServletResponse res) throws ServletException, IOException;
    void destroy();

    ServletConfig getServletConfig();
    String getServletInfo();
}
```

| 메서드 | 호출 시점 | 역할 |
| --- | --- | --- |
| `init` | 인스턴스 생성 후 1번 | 초기화. 예외가 나면 서비스에 투입되지 않음 |
| `service` | 요청마다 | 실제 요청 처리 |
| `destroy` | 서블릿이 내려갈 때 1번 | 자원 정리 |

그럼 이 메서드들은 누가 부를까?<br>
개발자가 아니라 서블릿 컨테이너다.<br>
톰캣이 하는 일을 단순화하면 아래와 같다.

```java
Servlet servlet = (Servlet) clazz.getDeclaredConstructor().newInstance();
servlet.init(config);
servlet.service(req, res);   // 요청마다 반복
servlet.destroy();
```

요청이 들어오는 입구를 찾았다.<br>
톰캣은 `DispatcherServlet`이 무엇인지 모르고, 그저 `Servlet`의 `service()`를 부를 뿐이다.<br>
인스턴스는 하나만 만들어 두고 `service()`만 요청마다 반복해서 부른다는 점은 뒤에서 다시 중요해진다.

### ServletConfig: init()에 딸려 오는 설정

위 코드에서 `init()`에 넘긴 `config`는 무엇일까?<br>
`ServletConfig`는 서블릿 하나에 대한 설정을 담는 인터페이스이고, 구현 객체는 톰캣 같은 서블릿 컨테이너가 만든다.

```java
public interface ServletConfig {
    String getServletName();
    ServletContext getServletContext();
    String getInitParameter(String name);
    Enumeration<String> getInitParameterNames();
}
```

- `getInitParameter` : 서블릿에 지정한 초기화 값(init-param)을 이름으로 꺼낸다.
- `getServletContext` : 웹 애플리케이션 전체가 공유하는 `ServletContext`를 꺼낸다.

이름이 비슷하지만 범위가 다르다.<br>
`ServletConfig`는 서블릿마다 하나씩, `ServletContext`는 웹 애플리케이션마다 하나씩 있다.

### GenericServlet: 첫 번째 빈자리를 채우다

약속만 있는 `Servlet`을 직접 구현하면 config 보관 같은 코드를 매번 써야 한다.<br>
그래서 바로 아래의 `GenericServlet`이 이런 반복 코드를 미리 채워 두었다.<br>
이제 하위 클래스가 반드시 구현해야 하는 것은 `service()` 하나로 줄어든다.

찾던 `init()`이 여기서 처음 나온다.<br>
그런데 하나가 아니라 둘이다.

```java
public void init(ServletConfig config) throws ServletException {  // 톰캣이 호출
    this.config = config;
    this.init();
}

public void init() throws ServletException { }  // 하위 클래스용

public abstract void service(ServletRequest req, ServletResponse res)
        throws ServletException, IOException;
```

- <b>`init()`</b><b>이 2개인 이유</b> : config 보관은 `GenericServlet`이 맡고, 하위 클래스는 인자 없는 `init()`에 초기화 코드만 작성하면 되도록 나눈 것이다.
- <b>`service()`</b><b>가 abstract인 이유</b> : 요청을 어떻게 처리할지 이 단계에서는 아직 알 수 없기 때문이다.

`GenericServlet`은 `Servlet`이면서 `ServletConfig`도 구현한다.<br>
그래서 `getServletConfig().getInitParameter("name")` 대신 `getInitParameter("name")`으로 바로 쓸 수 있다.

### HttpServlet: doGet()은 여기에 있었다

남은 빈자리는 `service()`다.<br>
`HttpServlet`은 이것을 구현해, 요청을 HTTP 메서드별 `doXxx()`로 나눠 준다.<br>
처음에 찾던 `doGet()`이 태어나는 곳이 여기다.<br>
이번에는 `service()`가 2개 있다.

```java
public void service(ServletRequest req, ServletResponse res)                // 1
protected void service(HttpServletRequest req, HttpServletResponse resp)    // 2
```

- <b>1번</b> : `Servlet` 인터페이스의 메서드이다. HTTP 타입으로 형변환한 뒤 2번을 호출하고, HTTP 요청이 아니면 `ServletException`을 던진다.
- <b>2번</b> : GET이면 `doGet()`, POST면 `doPost()`를 호출한다.

1번이 public인 것은 인터페이스의 메서드이기 때문이다.<br>
오버라이드할 때는 접근 범위를 좁힐 수 없다.

`doGet()`, `doPost()`, `doPut()`, `doDelete()`의 기본 구현은 405(지원하지 않는 메서드) 응답이다.<br>
하위 클래스는 필요한 것만 오버라이드하면 된다.<br>
`doHead()`, `doOptions()`, `doTrace()`는 예외로, 쓸 수 있는 기본 동작이 이미 들어 있다.

여기서 이상한 점이 하나 보인다.<br>
`HttpServlet`에는 추상 메서드가 하나도 없는데 클래스는 abstract이다.<br>
왜 그럴까?<br>
`doGet()`, `doPost()` 등이 모두 abstract라면 GET만 처리하는 서블릿도 전부 구현해야 한다.<br>
그래서 메서드에는 기본 동작을 두고, 클래스만 abstract로 만들어 그대로 쓰는 것을 막았다.

## 여기서부터 스프링이 끼어든다

지금까지는 서블릿 표준이고, 스프링은 아직 한 줄도 나오지 않았다.<br>
표준만 쓴다면 `HttpServlet`을 상속해 `doGet()`을 채우면 끝이다.<br>
스프링은 그 아래에 세 단계를 더 쌓았다.<br>
무엇이 더 필요했던 걸까?

### HttpServletBean: 스프링 빈이 아닌데 값을 넣어야 한다

첫 번째로 필요했던 것은 설정값 주입이다.<br>
`GenericServlet`이 config를 보관했다면, `HttpServletBean`은 그 config의 init-param 값을 자기 자신의 필드에 setter로 넣어 준다.

```java
// 단순화한 코드
public final void init() throws ServletException {
    // 1. init-param을 모두 꺼낸다
    PropertyValues pvs = new ServletConfigPropertyValues(getServletConfig(), this.requiredProperties);

    if (!pvs.isEmpty()) {
        // 2. 이름이 맞는 setter를 찾아 호출한다
        BeanWrapper bw = PropertyAccessorFactory.forBeanPropertyAccess(this);
        bw.setPropertyValues(pvs, true);
    }

    // 3. 나머지 초기화는 하위 클래스에 맡긴다
    initServletBean();
}
```

예를 들어 `web.xml`에 `contextConfigLocation`이라는 init-param을 적으면 `setContextConfigLocation()`이 호출된다.

값을 넣는 일은 스프링이 가장 잘하는 일인데 왜 스스로 하고 있을까?<br>
톰캣이 직접 만든 서블릿은 스프링 빈이 아니기 때문이다.<br>
스프링이 주입해 줄 수 없으므로 자신을 `BeanWrapper`로 감싸 직접 값을 넣는다.

- `init()`이 final이라 하위 클래스는 주입 과정을 건너뛸 수 없다. 대신 `initServletBean()`을 오버라이드한다.
- 스프링 부트에서는 보통 init-param이 없어 주입을 건너뛰고 바로 3번으로 간다.

### FrameworkServlet: 나눈 요청을 다시 모으다

설정값은 채웠지만, 컨트롤러가 들어 있는 스프링 컨테이너는 아직 연결되지 않았다.<br>
서블릿과 스프링 컨테이너를 이어 주는 것이 `FrameworkServlet`이다.<br>
초기화와 요청 처리 양쪽에서 중요한 일을 한다.

<b>초기화</b> : 앞 단계가 비워 둔 `initServletBean()`에서 사용할 `WebApplicationContext`(스프링 컨테이너)를 아래 순서로 준비한다.

1. 이미 주입받은 것이 있으면 사용한다. (스프링 부트)
2. 없으면 `ServletContext`에 등록된 것을 찾는다. 이때 찾을 이름은 `contextAttribute` 설정으로 지정하며, 지정하지 않으면 이 단계는 건너뛴다.
3. 그래도 없으면 직접 만든다. (부트를 쓰지 않는 보통의 방식)

준비가 끝나면 `onRefresh()`를 호출해 하위 클래스에 알린다.

<b>요청 처리</b> : 나뉘어 있던 `doGet()`, `doPost()` 등을 `processRequest()` 하나로 다시 모은다.

`HttpServlet`이 애써 나눈 것을 도로 합치고 있다.<br>
왜 이런 헛수고처럼 보이는 일을 할까?<br>
스프링에서는 `@GetMapping`, `@PostMapping`을 보고 `HandlerMapping`이 GET/POST를 구분하므로 서블릿에서 나눌 필요가 없다.<br>
서블릿 표준을 따르면서 스프링 방식으로 처리하려다 보니 나온 모양이다.

`processRequest()`는 현재 요청 정보를 `ThreadLocal`에 저장한 뒤 `doService()`를 호출하고, 끝나면 이전 값으로 되돌린다.<br>
덕분에 같은 스레드라면 어디서든 `RequestContextHolder`로 현재 요청을 꺼낼 수 있다.

### DispatcherServlet: 드디어 도착한 곳

이제 처음에 열어 봤던 클래스로 돌아왔다.<br>
`init()`도 `doGet()`도 위에서 이미 끝났으니, 여기에는 마지막 두 빈자리인 `onRefresh()`와 `doService()`만 남아 있다.

`DispatcherServlet`은 모든 요청을 받아 알맞은 컨트롤러에 전달하고, 결과를 응답으로 만든다.<br>
이렇게 앞단에서 요청을 한곳으로 받는 구조를 <b>프론트 컨트롤러 패턴</b>이라 한다.

<b>초기화</b> : `onRefresh()`에서 요청 처리에 쓸 담당 객체들을 준비한다.<br>
대표적인 것은 다음과 같다.

| 담당 객체 | 역할 |
| --- | --- |
| HandlerMapping | 요청을 처리할 핸들러(컨트롤러 메서드)를 찾는다 |
| HandlerAdapter | 찾은 핸들러를 실행한다 |
| HandlerExceptionResolver | 예외를 응답으로 바꾼다 (`@ExceptionHandler`) |
| ViewResolver | 뷰 이름으로 View 객체를 찾는다 |

<b>요청 처리</b> : `doService()`가 `doDispatch()`를 호출하고, `doDispatch()`가 아래 순서로 처리한다.

1. `HandlerMapping`으로 핸들러와 적용할 인터셉터를 찾는다.
2. 핸들러를 실행할 수 있는 `HandlerAdapter`를 찾는다.
3. 인터셉터의 `preHandle()`을 호출한다. false를 반환하면 중단한다.
4. `HandlerAdapter`가 컨트롤러를 실행한다.
5. 인터셉터의 `postHandle()`을 호출한다. 컨트롤러에서 예외가 나면 호출되지 않는다.
6. 예외를 처리하거나 뷰를 렌더링하고, 마지막에 `afterCompletion()`을 호출한다.

`@ResponseBody`는 4번에서 `HttpMessageConverter`가 JSON 등으로 응답을 바로 쓰므로 뷰 렌더링을 하지 않는다.<br>
응답이 이미 쓰인 뒤라서, `postHandle()`에서 헤더나 본문을 바꾸려 해도 늦다.

## 흩어진 조각을 한 줄로 이으면

처음 질문의 답이 나왔다.<br>
`init()`과 `doGet()`은 없는 것이 아니라 위쪽 클래스들이 나눠 맡고 있었다.<br>
누가 무엇을 채우고 무엇을 남겼는지 모으면 다음과 같다.

| 이름 | 맡는 역할 | 하위에 남긴 것 |
| --- | --- | --- |
| Servlet | 서블릿의 생명주기 메서드 정의 | 전체 구현 |
| ServletConfig | 서블릿 하나의 설정 조회 방법 정의 | 전체 구현 |
| GenericServlet | config 보관 등 반복 코드 구현 | `init()`, `service()` |
| HttpServlet | 요청을 HTTP 메서드별로 분기 | `doGet()`, `doPost()` 등 |
| HttpServletBean | init-param을 필드에 주입 | `initServletBean()` |
| FrameworkServlet | 스프링 컨테이너 준비, 요청을 하나로 통합 | `onRefresh()`, `doService()` |
| DispatcherServlet | 담당 객체 준비, 핸들러 찾기부터 응답까지 지휘 | 없음 (완성) |

초기화와 요청 처리는 모두 위에서 아래로 한 단계씩 내려간다.

```txt
[초기화]
GenericServlet.init(config)                     config 보관
 └─ HttpServletBean.init()                      init-param 주입
     └─ FrameworkServlet.initServletBean()      스프링 컨테이너 준비
         └─ DispatcherServlet.onRefresh()       HandlerMapping 등 준비

[요청]
HttpServlet.service()                           HTTP 메서드별 분기
 └─ FrameworkServlet.doGet() 등                 processRequest()로 통합
     └─ DispatcherServlet.doService()
         └─ doDispatch()                        핸들러 찾기 → 실행 → 결과 처리
```

## 정말 그런지, 요청 하나를 끝까지 따라가 보자

구조는 알았으니 실제로 움직이는 모습을 볼 차례다.<br>
스프링 부트에 아래 컨트롤러가 있을 때, 애플리케이션 시작부터 응답까지 어떤 일이 일어나는지 따라가 본다.

```java
@RestController
@RequiredArgsConstructor
public class UserController {
    private final UserService userService;

    @GetMapping("/users/{id}")
    public User getUser(@PathVariable Long id) {
        return userService.findById(id);
    }
}
```

### 애플리케이션을 시작할 때

그런데 부트를 쓰면서 `DispatcherServlet`을 등록한 기억은 없다.<br>
직접 등록하지 않아도 부트의 자동 설정이 빈으로 만들고 내장 톰캣에 등록해 준다.<br>
단순화하면 아래와 같다.

```java
@Bean
public DispatcherServlet dispatcherServlet() {
    return new DispatcherServlet();
}

@Bean
public DispatcherServletRegistrationBean registration(DispatcherServlet servlet) {
    return new DispatcherServletRegistrationBean(servlet, "/");
}
```

1. `SpringApplication.run()`이 스프링 컨테이너를 만든다.
2. `DispatcherServlet`이 빈으로 생성되고, 컨테이너가 자기 자신을 주입해 준다.
3. 내장 톰캣에 `DispatcherServlet`이 `/` 경로로 등록된다.
4. `UserController`, `HandlerMapping` 등도 빈으로 생성되고, `HandlerMapping`이 `GET /users/{id} → getUser()` 정보를 저장한다.

### 첫 요청이 들어왔을 때 (초기화, 1번만)

등록은 됐지만 초기화는 아직이다.<br>
기본 설정에서는 서블릿의 `init()`이 첫 요청 때 실행된다.<br>
앞에서 본 계층을 그대로 타고 내려간다.

1. 톰캣이 `init(config)`를 호출한다.
2. <b>GenericServlet</b> : config를 보관하고 인자 없는 `init()`을 호출한다.
3. <b>HttpServletBean</b> : init-param이 없으므로 주입을 건너뛰고 `initServletBean()`을 호출한다.
4. <b>FrameworkServlet</b> : 시작할 때 주입받은 스프링 컨테이너를 사용한다.
5. <b>DispatcherServlet</b> : `onRefresh()`에서 `HandlerMapping`, `HandlerAdapter` 등을 컨테이너에서 찾아 보관한다.

이때 아래 로그가 나오고, 이어서 그 요청을 처리한다.

```txt
Initializing Servlet 'dispatcherServlet'
Completed initialization in 1 ms
```

첫 요청이 초기화를 기다리는 것이 싫다면 `spring.mvc.servlet.load-on-startup`을 0 이상으로 설정한다.<br>
그러면 애플리케이션을 시작할 때 미리 초기화한다.

### GET /users/1 요청을 처리할 때 (요청마다)

초기화가 끝나면 이제 요청이 같은 계단을 내려간다.

1. 톰캣이 요청을 처리할 스레드를 배정하고, 필터를 거쳐 `service(req, res)`를 호출한다.
2. <b>HttpServlet</b> : HTTP 타입으로 형변환하고, GET이므로 `doGet()`을 호출한다.
3. <b>FrameworkServlet</b> : `processRequest()`에서 요청 정보를 `ThreadLocal`에 저장하고 `doService()`를 호출한다.
4. <b>DispatcherServlet</b> : `doDispatch()`를 실행한다.
   1. `HandlerMapping`이 `GET /users/1`에 맞는 `getUser()`를 찾는다.
   2. `getUser()`를 실행할 수 있는 `HandlerAdapter`를 찾는다.
   3. 인터셉터의 `preHandle()`을 호출한다.
   4. `HandlerAdapter`가 경로의 "1"을 Long으로 변환해 `getUser(1)`을 호출한다.
   5. 반환된 User를 `HttpMessageConverter`가 JSON으로 변환해 응답에 쓴다.
   6. 인터셉터의 `postHandle()`을 호출한다. JSON 응답이라 뷰 렌더링은 없다.
   7. 인터셉터의 `afterCompletion()`을 호출한다.
5. <b>FrameworkServlet</b> : `ThreadLocal`을 이전 값으로 되돌린다.
6. 필터를 거꾸로 빠져나와 톰캣이 클라이언트에 응답을 보낸다.

```json
{ "id": 1, "name": "홍길동" }
```

앞에서 톰캣이 인스턴스는 하나만 만들고 `service()`만 반복해 부른다고 했다.<br>
그 의미가 여기서 드러난다.<br>
`DispatcherServlet` 인스턴스 하나를 여러 스레드가 함께 사용한다.<br>
싱글톤 빈인 컨트롤러도 마찬가지이다.<br>
따라서 요청마다 달라지는 값은 서블릿이나 컨트롤러의 필드에 저장하면 안 된다.

## 따라오면서 눈에 띈 설계들

요청은 끝까지 도착했다.<br>
그런데 내려오는 길에 그냥 지나치기 아까운 코드가 여럿 있었다.<br>
왜 `init()`을 final로 막았는지, 왜 `ThreadLocal`을 지우지 않고 되돌리는지 하나씩 되짚어 보면, 업무 코드에도 가져다 쓸 만한 설계가 보인다.<br>
아래 코드는 모두 핵심만 단순화한 것이다.

### 순서는 고정하고 바뀌는 부분만 열어 둔다 (템플릿 메서드 패턴)

`HttpServletBean`의 `init()`은 final이다.<br>
하위 클래스가 `init()`을 덮어써서 주입 과정이 빠지는 것을 막고, 확장할 곳은 `initServletBean()`으로 따로 열어 두었다.

```java
public final void init() {
    // 프로퍼티 주입 (항상 실행)
    initServletBean();   // 하위 클래스가 채우는 부분
}
```

예를 들어 파일을 읽어 저장하는 기능을 만든다면, 순서는 같고 파일을 해석하는 방법만 다르다.

```java
public abstract class FileImporter {
    public final void run(String path) {
        String content = read(path);
        List<User> users = parse(content);   // 이 부분만 다름
        save(users);
    }

    protected abstract List<User> parse(String content);

    private String read(String path) { ... }
    private void save(List<User> users) { ... }
}

public class CsvImporter extends FileImporter {
    @Override
    protected List<User> parse(String content) { ... }
}
```

바꿔도 되는 곳과 안 되는 곳을 주석이 아니라 <b>코드로</b> 구분한다는 점이 핵심이다.

### super 호출을 잊어도 안전하게 만든다

`GenericServlet`에 인자 없는 `init()`이 없었다면, 하위 클래스는 매번 `super.init(config)`를 호출해야 한다.

```java
// 인자 없는 init()이 없었다면
public void init(ServletConfig config) throws ServletException {
    super.init(config);   // 빠뜨리면 config가 null
    loadData();
}

// 지금 구조
public void init() {
    loadData();           // config는 이미 보관되어 있음
}
```

"반드시 super를 호출하세요"라는 규칙이 필요하다면, 그 규칙이 필요 없는 구조로 바꿀 수 있는지 먼저 생각한다.

### 종류가 늘어도 기존 코드를 고치지 않는다 (어댑터 패턴)

핸들러는 종류마다 실행 방법이 다르다.<br>
`DispatcherServlet`은 종류를 직접 구분하지 않고, 각 어댑터에게 처리할 수 있는지 물어본다.

```java
for (HandlerAdapter adapter : this.handlerAdapters) {
    if (adapter.supports(handler)) {
        return adapter;
    }
}
```

콘센트 모양이 달라도 어댑터만 맞추면 같은 기기를 쓸 수 있는 것과 비슷하다.<br>
`supports()`로 담당을 찾는 방식은 결제 수단 처리에도 쓸 수 있다.

```java
public interface PaymentProcessor {
    boolean supports(PaymentType type);
    void pay(int amount);
}

@Component
public class CardProcessor implements PaymentProcessor {
    public boolean supports(PaymentType type) { return type == PaymentType.CARD; }
    public void pay(int amount) { ... }
}

@Service
@RequiredArgsConstructor
public class PaymentService {
    private final List<PaymentProcessor> processors;   // 구현체가 모두 주입됨

    public void pay(PaymentType type, int amount) {
        for (PaymentProcessor processor : processors) {
            if (processor.supports(type)) {
                processor.pay(amount);
                return;
            }
        }
        throw new IllegalArgumentException("지원하지 않는 결제 수단: " + type);
    }
}
```

계좌이체가 추가되면 `TransferProcessor`만 만들면 되고, `PaymentService`는 고치지 않는다.<br>
종류별 if-else가 계속 늘어난다면 이렇게 인터페이스로 분리할 때이다.

### 성공한 것만 거꾸로 정리한다

인터셉터의 `preHandle()`이 어디까지 성공했는지 기록해 둔다.<br>
중간에 막히면 성공한 것만 역순으로 `afterCompletion()`을 호출한다.

```java
for (int i = 0; i < interceptors.size(); i++) {
    if (!interceptors.get(i).preHandle(request, response, handler)) {
        triggerAfterCompletion(request, response, null);   // interceptorIndex부터 0까지 역순
        return false;
    }
    this.interceptorIndex = i;   // 여기까지 성공
}
```

예를 들어 인터셉터 A, B, C 중 C에서 막히면 아래와 같다.

```txt
A.preHandle()        성공
B.preHandle()        성공
C.preHandle()        false → 중단
B.afterCompletion()
A.afterCompletion()  (C는 호출되지 않음)
```

옷을 입은 순서의 반대로 벗는 것과 같다.<br>
나중에 시작한 것이 먼저 시작한 것에 의존할 수 있기 때문이다.<br>
여러 단계를 진행하다 실패했을 때 되돌리는 코드의 기본 형태이기도 하다.

### ThreadLocal은 지우지 않고 이전 값으로 되돌린다

`processRequest()`가 요청 정보를 다루는 방식은 아래와 같다.

```java
RequestAttributes previous = RequestContextHolder.getRequestAttributes();
try {
    RequestContextHolder.setRequestAttributes(current);
    doService(request, response);
} finally {
    RequestContextHolder.setRequestAttributes(previous);
}
```

요청 A를 처리하다가 forward로 B가 실행되는 경우를 보자.<br>
forward는 같은 스레드에서 `DispatcherServlet`을 한 번 더 거치므로 호출이 중첩된다.

| B가 끝난 뒤의 처리 | A에서 요청 정보를 꺼내면 |
| --- | --- |
| 그냥 지웠을 때 | 값이 없음 |
| 이전 값으로 되돌렸을 때 | A의 정보가 그대로 있음 |

`ThreadLocal`은 finally에서 정리하고, 중첩해서 호출될 수 있으면 이전 값으로 되돌린다.<br>
톰캣은 스레드를 재사용하므로, 정리하지 않으면 다음 요청이 앞 요청의 값을 볼 수도 있다.

### 그대로 따라 하지 말아야 할 점

프레임워크라서 택한 방식도 있다.<br>
아래 두 가지는 일반 업무 코드에서 피하는 편이 낫다.

- <b>깊은 상속</b> : `init()` 하나를 이해하려고 클래스 여러 개를 오가야 한다. 서블릿 표준을 상속해야 하는 프레임워크라서 택한 구조이다. 일반 업무 코드에서는 위의 결제 예시처럼 인터페이스로 나누는 편이 보통 낫다.
- <b>null에 의미 담기</b> : `HandlerAdapter.handle()`이 null을 반환하면 "응답을 이미 처리했으니 뷰를 렌더링하지 말라"는 뜻이다. 코드만 봐서는 알기 어려우므로, 직접 만들 때는 의미가 드러나는 타입이나 이름을 쓰는 것이 좋다.

## 아직 풀리지 않은 한 줄

`doGet()`이 어디 있는지에서 시작해, 톰캣의 `service()` 호출이 여러 클래스를 거쳐 `doDispatch()`까지 내려오는 길을 확인했다.

그런데 정작 가장 궁금한 부분은 한 줄로 넘어갔다.<br>
"`HandlerMapping`이 `GET /users/1`에 맞는 `getUser()`를 찾는다." 수많은 컨트롤러 중에서 어떻게 그 메서드를 찾고, "1"이라는 글자는 누가 Long으로 바꿔 넣어 줄까?<br>
다음 글에서는 `doDispatch()` 안으로 들어가 이 과정을 따라간다.

<!-- series:start -->

---

다음 글: [[DispatcherServlet] HandlerMapping · HandlerInterceptor · HandlerAdapter: 컨트롤러를 찾고 실행하는 과정](../[DispatcherServlet]%20HandlerMapping%20·%20HandlerInterceptor%20·%20HandlerAdapter%20-%20컨트롤러를%20찾고%20실행하는%20과정/)

<!-- series:end -->
