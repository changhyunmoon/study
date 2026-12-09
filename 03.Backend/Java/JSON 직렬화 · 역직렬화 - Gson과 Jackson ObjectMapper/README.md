# JSON 직렬화 · 역직렬화: Gson과 Jackson ObjectMapper

## 왜 JSON 라이브러리가 필요할까

HTTP API로 데이터를 주고받거나 설정 · 로그를 남길 때 가장 많이 쓰는 형식이 JSON이다.<br>
자바 객체를 JSON 문자열로 바꾸는 것을 <b>직렬화(serialization)</b>, JSON을 다시 자바 객체로 바꾸는 것을 <b>역직렬화(deserialization)</b>라고 한다.

이 변환을 직접 짜려면 필드마다 키를 붙이고, 따옴표와 이스케이프를 처리하고, 거꾸로 문자열을 파싱해 필드에 넣는 매핑 코드를 일일이 써야 한다.<br>
JSON 라이브러리는 리플렉션으로 객체의 필드를 읽어 이 일을 대신해 준다.<br>
자바에서 가장 많이 쓰는 두 가지가 Google의 <b>Gson</b>과 <b>Jackson</b>(`ObjectMapper`)이다.

아래 예제는 모두 다음 `Person` 클래스를 쓴다.

```java
public class Person {
    private String name;
    private int age;
    private String email;

    public Person() {}                       // 역직렬화용 기본 생성자
    public Person(String name) { this.name = name; }

    // getter · setter 생략

    @Override
    public String toString() {
        return "Person{name='" + name + "', age=" + age + ", email='" + email + "'}";
    }
}
```

## Gson

Gson은 Google이 만든 자바 라이브러리로, JSON과 자바 객체 사이의 직렬화 · 역직렬화를 처리한다.<br>
별도의 매핑 로직 없이 메서드 하나로 변환할 수 있어 가볍게 JSON을 다룰 때 많이 쓴다.

### Gson 객체 만들기

Gson은 기본 생성자로 만들거나, 옵션을 붙이고 싶을 때 `GsonBuilder`로 만든다.

```java
Gson gson = new Gson();
Gson gson = new GsonBuilder().create();

// 옵션 예시
Gson pretty = new GsonBuilder()
        .setPrettyPrinting()   // 줄바꿈 · 들여쓰기해서 출력
        .serializeNulls()      // null 필드도 "email": null 로 출력
        .create();
```

만든 `Gson` 객체는 스레드에 안전하므로, 호출할 때마다 새로 만들지 말고 한 번 만들어 재사용한다.

### toJson() · 객체를 JSON으로 직렬화

자바의 기본 타입, 컬렉션(`List`, `Map`), 사용자 정의 객체 등 대부분의 객체를 JSON으로 바꿀 수 있다.

```java
Gson gson = new Gson();
Person person = new Person("tmp");

String json = gson.toJson(person);
// {"name":"tmp","age":0}
```

결과에 `email`이 없는 것은 Gson이 기본적으로 `null`인 필드를 출력하지 않기 때문이다.<br>
포함하려면 위의 `serializeNulls()` 옵션을 쓴다.

### fromJson() · JSON을 객체로 역직렬화

JSON의 키와 이름이 같은 필드에 값을 넣어 준다.

```java
Gson gson = new Gson();
String json = "{\"name\":\"mh\", \"age\":30, \"email\":\"mh@example.com\"}";

// json key와 일치하는 이름을 가진 field에 값을 할당한다.
Person person = gson.fromJson(json, Person.class);
System.out.println(person);
// 출력: Person{name='mh', age=30, email='mh@example.com'}
```

Gson은 getter · setter가 아니라 <b>필드</b>를 직접 읽고 쓴다.<br>
JSON 키와 필드 이름이 다르면 필드에 `@SerializedName("user_name")`을 붙여 맞춘다.<br>
JSON에 클래스에 없는 키가 있으면 조용히 무시한다.

`List<Person>`처럼 제네릭 타입으로 받을 때는 `Person.class`만으로는 원소 타입을 알 수 없다.<br>
이때는 `TypeToken`으로 타입 정보를 넘긴다.

```java
Type listType = new TypeToken<List<Person>>() {}.getType();
List<Person> people = gson.fromJson(jsonArray, listType);
```

## Jackson ObjectMapper

`ObjectMapper`는 Jackson 라이브러리의 핵심 클래스로, 자바 객체와 JSON 사이의 변환을 담당한다.<br>
Spring Boot가 HTTP 요청 · 응답 본문을 변환할 때 기본으로 쓰는 것도 Jackson이라, 실무에서는 Gson보다 자주 만나게 된다.

### 기본 사용법

```java
ObjectMapper mapper = new ObjectMapper();

// 직렬화
String json = mapper.writeValueAsString(person);   // JSON 문자열
byte[] bytes = mapper.writeValueAsBytes(person);    // JSON 바이트 배열 (UTF-8)

// 역직렬화
Person p = mapper.readValue(json, Person.class);
List<Person> people = mapper.readValue(jsonArray, new TypeReference<List<Person>>() {});
```

`ObjectMapper`도 설정을 마친 뒤에는 스레드에 안전하다.<br>
만드는 비용이 커서 보통 하나를 만들어 공유하고, Spring에서는 빈으로 등록된 것을 주입받아 쓴다.

### 문자열로 받을까, 바이트 배열로 받을까

직렬화 결과는 용도에 따라 두 가지 형태로 받을 수 있다.

- <b>JSON 문자열</b> (`writeValueAsString`)
  - HTTP 응답, 로깅, 데이터 교환에 쓴다.
  - 사람이 읽기 쉬워 디버깅에 유리하다.
- <b>JSON 바이트 배열</b> (`writeValueAsBytes`)
  - 이진 데이터 전송, 파일 저장, 메모리 효율이 중요한 경우에 쓴다.
  - 네트워크 프로토콜이나 특정 저장 방식(메시지 큐, 캐시 등)에 유리하다. 어차피 바이트로 보낼 거라면 문자열을 거쳤다가 다시 인코딩하는 단계를 줄일 수 있다.

### Gson과 다른 점

Jackson은 기본적으로 <b>getter · setter와 public 필드</b>를 기준으로 프로퍼티를 찾고, 역직렬화할 때 기본 생성자로 객체를 만든 뒤 값을 채운다.<br>
그래서 기본 생성자가 없으면 `@JsonCreator`로 쓸 생성자를 알려 줘야 한다.<br>
이름이 다른 키는 `@JsonProperty("user_name")`으로 맞춘다.

또 JSON에 클래스에 없는 키가 있으면 기본적으로 `UnrecognizedPropertyException`을 던진다.<br>
외부 API 응답처럼 필드가 늘어날 수 있는 데이터를 받을 때는 다음 설정으로 무시하게 한다.<br>
Spring Boot가 만들어 주는 `ObjectMapper`는 이 옵션이 이미 꺼져 있다.

```java
mapper.configure(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES, false);
```

|  | Gson | Jackson (`ObjectMapper`) |
| --- | --- | --- |
| 직렬화 | `toJson(obj)` | `writeValueAsString(obj)` · `writeValueAsBytes(obj)` |
| 역직렬화 | `fromJson(json, Type)` | `readValue(json, Type)` |
| 제네릭 타입 | `TypeToken` | `TypeReference` |
| 접근 대상 | 필드 | getter · setter (· public 필드) |
| 이름 매핑 | `@SerializedName` | `@JsonProperty` |
| 모르는 키 | 무시 | 기본은 예외 (설정으로 무시) |
| `null` 필드 출력 | 기본은 생략 | 기본은 `null`로 출력 |

가벼운 유틸리티나 Android에서는 Gson이 간편하고, Spring 기반 서버에서는 이미 들어 있는 Jackson을 그대로 쓰는 것이 자연스럽다.
