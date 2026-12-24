# JSON과 Protocol Buffers 직렬화: Gson · Jackson ObjectMapper · ProtoBuf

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

## JSON으로 부족할 때: Protocol Buffers

JSON은 사람이 읽기 쉽지만, 데이터가 커질수록 크기가 커지고 텍스트를 파싱하는 비용이 높아 성능이 떨어진다.<br>
키 이름을 메시지마다 매번 문자열로 써야 하고, 숫자도 글자로 적기 때문이다.<br>
Gson과 Jackson 중 무엇을 쓰든 형식이 JSON인 이상 이 비용은 남는다.

<b>Protocol Buffers(ProtoBuf)</b>는 Google이 만든 <b>데이터 직렬화 포맷</b>이다.<br>
데이터를 효율적으로 저장하고 주고받기 위한 가벼운 직렬화 기술로, gRPC의 기본 메시지 형식이기도 하다.<br>
JSON · XML 같은 텍스트 대신 <b>바이너리 포맷</b>으로 압축해 기록하므로 크기가 작고 파싱이 빠르다.

그래서 서버 사이 통신량이 많거나 모바일 · IoT처럼 네트워크 환경이 제한된 곳에서도 효율적으로 쓸 수 있다.

### 핵심 특징

- <b>작고 빠르다</b>: 바이너리로 직렬화해서 텍스트 기반(JSON, XML)보다 크기가 작고 파싱이 빠르다. 네트워크 전송에 유리하다.
- <b>언어 · 플랫폼 독립적</b>: Java, Python, Go, C++ 등 여러 언어를 지원한다. Java로 보낸 메시지를 Go 서버가 그대로 읽을 수 있다.
- <b>트래픽 절감</b>: 크기가 작으니 네트워크 트래픽이 줄고, 같은 시간에 더 많은 데이터를 처리할 수 있다.
- <b>코드 자동 생성</b>: 데이터 구조를 `.proto` 파일(IDL, 인터페이스 정의 언어)에 한 번 정의하면, 컴파일러(`protoc`)가 언어별 클래스를 만들어 준다.

### 스키마 정의와 Java에서 쓰기

자바 클래스를 그대로 변환하는 JSON 라이브러리와 달리, ProtoBuf는 주고받을 데이터의 구조를 먼저 `.proto` 파일에 정의한다.<br>
필드마다 붙이는 숫자(`= 1`, `= 2` …)가 <b>필드 번호</b>이고, 실제 바이트에는 필드 이름 대신 이 번호가 기록된다.

```proto
syntax = "proto3";

message Person {
  int32 id = 1;
  string name = 2;
  string email = 3;
}
```

`protoc`로 Java 클래스를 생성하면 빌더로 객체를 만들고, 바이트 배열로 바꾸거나 되돌릴 수 있다.<br>
아래의 `Person`은 앞의 예제 클래스가 아니라 이렇게 생성된 클래스다.

```java
Person person = Person.newBuilder()
        .setId(1)
        .setName("Alice")
        .setEmail("alice@example.com")
        .build();

byte[] bytes = person.toByteArray();        // 직렬화
Person restored = Person.parseFrom(bytes);  // 역직렬화
```

### JSON과 ProtoBuf 직렬화 비교

같은 데이터를 두 방식으로 직렬화해 보면 차이가 바로 보인다.

<b>JSON (텍스트 기반 직렬화)</b>

```json
{
  "id": 1,
  "name": "Alice",
  "email": "alice@example.com"
}
```

- 사람이 직접 읽을 수 있다.
- 데이터 크기가 크고, 네트워크 대역폭을 많이 쓴다.
- 파싱 속도가 느리다.

<b>ProtoBuf (바이너리 직렬화)</b>

```txt
\x08\x01\x12\x05Alice\x1A\x11alice@example.com
```

- 크기가 작고 빠르게 처리할 수 있다.
- 네트워크 트래픽이 줄어든다.
- 사람이 직접 읽기 어렵다.

바이트를 하나씩 보면 왜 작은지 알 수 있다.<br>
각 값 앞에는 "필드 번호와 값의 종류"를 합친 1바이트 태그가 붙는다.

| 바이트 | 의미 |
| --- | --- |
| `08` `01` | 필드 1(id), 정수(varint) → 값 1 |
| `12` `05` `Alice` | 필드 2(name), 길이 있는 값 → 길이 5, "Alice" |
| `1A` `11` `alice@example.com` | 필드 3(email), 길이 있는 값 → 길이 17, `"alice@example.com"` |

`"name"`, `"email"` 같은 키 이름, 따옴표, 중괄호가 전혀 들어가지 않는다.<br>
숫자도 작은 값은 1바이트로 줄여 쓴다(varint).<br>
이 예시에서 공백을 뺀 JSON은 51바이트, ProtoBuf는 28바이트다.<br>
줄어드는 정도는 데이터에 따라 다르지만, 키 이름이 반복되는 큰 데이터일수록 차이가 커진다.

### 주의할 점과 선택 기준

- <b>양쪽에 같은 스키마가 필요하다</b>: 바이트에 필드 이름이 없으므로 `.proto` 정의가 있어야 해석할 수 있다. 디버깅할 때도 도구로 디코딩해야 내용을 볼 수 있다.
- <b>필드 번호는 바꾸지 않는다</b>: 번호가 곧 필드의 정체다. 새 필드는 새 번호로 추가하고, 지운 필드의 번호는 `reserved`로 막아 다시 쓰지 않는다. 이 규칙만 지키면 구버전 · 신버전이 서로의 메시지를 읽을 수 있다.
- <b>사람이 보는 데이터에는 맞지 않는다</b>: 브라우저와 주고받는 공개 API처럼 가독성과 범용성이 중요한 곳에서는 여전히 JSON이 편하다. ProtoBuf는 서버 사이 내부 통신처럼 성능이 중요한 곳에서 빛난다.
