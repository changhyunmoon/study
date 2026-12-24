# [Java 직렬화] Serializable · serialVersionUID · 직렬화 프록시 패턴

## 직렬화와 역직렬화

자바에서 <b>직렬화(serialization)</b>란 자바 객체를 바이트 배열로 변환해 파일, 메모리, 데이터베이스 등에 저장하거나 네트워크로 보낼 수 있게 하는 과정이다.<br>
저장된 바이트를 다시 객체로 되돌리는 과정은 <b>역직렬화(deserialization)</b>라고 한다.

JVM 안의 객체는 힙 메모리에서 참조로 서로 얽혀 있어서 그대로는 JVM 밖으로 꺼낼 수 없다.<br>
그래서 객체의 상태(필드 값)를 정해진 형식의 바이트로 풀어 쓰고, 받는 쪽은 같은 형식을 읽어 객체를 다시 만든다.

JSON으로 바꾸는 것도 넓게는 직렬화지만, 이 글은 JDK가 제공하는 <b>Java 기본 직렬화</b>를 다룬다.<br>
실제로 바이트를 쓰는 클래스는 `ObjectOutputStream`, 읽는 클래스는 `ObjectInputStream`이다.

```java
// 직렬화
try (ObjectOutputStream oos = new ObjectOutputStream(new FileOutputStream("person.ser"))) {
    oos.writeObject(person);
}

// 역직렬화
try (ObjectInputStream ois = new ObjectInputStream(new FileInputStream("person.ser"))) {
    Person restored = (Person) ois.readObject();
}
```

## Serializable 인터페이스

`Serializable`은 메서드가 하나도 없는 표시용(marker) 인터페이스다.<br>
이 클래스는 직렬화해도 된다는 표시만 하고, 실제 변환은 `ObjectOutputStream` · `ObjectInputStream`이 맡는다.<br>
Javadoc의 설명을 정리하면 다음과 같다.

- <b>역할 표시</b>: `Serializable`을 구현한 클래스만 직렬화 · 역직렬화할 수 있다. 구현하지 않은 객체를 직렬화하려 하면 `NotSerializableException`이 발생한다.
- <b>상속 전파</b>: 부모 클래스가 `Serializable`이면 자식 클래스도 자동으로 직렬화할 수 있다.
- <b>부모가 Serializable이 아닐 때</b>: 자식 클래스가 직렬화되려면 부모 클래스에 자식이 접근할 수 있는 기본 생성자(인자 없는 생성자)가 있어야 한다. 역직렬화할 때 부모 쪽 상태는 이 생성자로 초기화하고, 자식 쪽 상태만 스트림에서 복원하기 때문이다. 없으면 런타임에 `InvalidClassException`(no valid constructor)이 난다.

## serialVersionUID

### 버전 번호 역할

직렬화할 때는 클래스의 `serialVersionUID`도 함께 기록된다.<br>
역직렬화할 때 스트림에 적힌 값과 지금 JVM에 있는 클래스의 값을 비교해, 보낸 쪽과 받는 쪽이 같은 버전의 클래스를 쓰는지 확인한다.<br>
값이 다르면 `InvalidClassException`이 발생한다.

### 직접 선언해야 하는 이유

선언하지 않으면 직렬화 런타임이 클래스 구조를 바탕으로 값을 자동으로 계산해 준다.<br>
그래서 굳이 선언하지 않아도 된다고 생각하기 쉽지만, 직접 선언하는 것이 강력히 권장된다.

자동 계산값은 클래스의 세부 사항을 매우 민감하게 반영한다.<br>
필드나 메서드 하나만 바뀌어도 값이 달라지고, 컴파일러가 만드는 합성 멤버에 따라 컴파일러 구현체마다 다른 값이 나올 수도 있다.<br>
그러면 역직렬화 과정에서 예상하지 못한 `InvalidClassException`이 난다.

따라서 서로 다른 자바 컴파일러 구현체 사이에서도 같은 값을 얻고, 클래스를 고친 뒤에도 예전 데이터를 읽으려면 명시적으로 선언해야 한다.

```java
private static final long serialVersionUID = 42L;
```

- <b>`static final long`</b>이어야 한다. 타입이 다르거나 `static` · `final`이 아니면 선언으로 인정되지 않고 자동 계산값이 쓰인다.
- 가능하면 <b>`private`</b>으로 선언한다. `ObjectStreamClass`는 `cl.getDeclaredField("serialVersionUID")`로 <b>그 클래스에 직접 선언된 필드만</b> 찾는다. 부모에 선언한 값은 자식의 UID로 쓰이지 않으므로, 상속되는 멤버로 쓸 이유가 없다.
- 배열 클래스는 직접 선언할 수 없다. 대신 역직렬화할 때 UID 일치 검사에서도 제외된다.

### UID를 찾거나 계산하는 순서

`ObjectStreamClass`는 대상 클래스의 `serialVersionUID`를 정할 때 먼저 위 조건에 맞는 명시적 필드가 있는지 확인한다.<br>
없으면 `computeDefaultSUID(cl)`를 호출해 값을 계산한다.

`computeDefaultSUID`는 아래 정보를 정해진 순서대로 `DataOutputStream`에 기록한다.<br>
그 바이트의 SHA-1 해시를 구한 뒤, 해시 앞 8바이트를 `long` 하나로 조합한다.

1. 클래스 이름
2. 클래스 접근 제어자 (`public`, `final`, `interface`, `abstract`)
3. 구현한 인터페이스 이름 (이름순 정렬)
4. 필드의 이름 · 제어자 · 타입 (이름순, `private static`과 `private transient` 필드는 제외)
5. 정적 초기화 블록이 있는지
6. `private`이 아닌 생성자의 제어자 · 시그니처
7. `private`이 아닌 메서드의 이름 · 제어자 · 시그니처

메서드 목록까지 들어가기 때문에, 직렬화되는 필드와 상관없는 public 메서드 하나만 추가해도 값이 바뀐다.<br>
자동 계산값에 기대면 안 되는 이유다.

## 직렬화 모범 사례

1. <b>Serializable은 신중하게 구현한다</b>: 필요한 클래스에만 구현한다. 모든 객체가 직렬화될 필요는 없다. 한 번 구현하면 바이트 형식이 클래스의 공개 API처럼 굳어져서, 나중에 필드 구조를 마음대로 바꾸기 어렵다.
2. <b>`transient`</b><b> 키워드를 쓴다</b>: 직렬화하지 않아야 하는 필드에 `transient`를 붙인다. 이 필드는 역직렬화 뒤 기본값(0 / false / null)이 된다.
3. <b>`serialVersionUID`</b><b>를 정의한다</b>: 역직렬화 때 버전 호환성을 보장하기 위해 항상 직접 선언한다.
4. <b>사용자 지정 직렬화 로직은 </b><b>`writeObject`</b><b> · </b><b>`readObject`</b><b>로 넣는다</b>: 아래 시그니처 그대로 private 메서드를 만들면 직렬화 · 역직렬화 과정을 바꿀 수 있다.
5. <b>민감한 데이터는 직렬화하지 않는다</b>: 직렬화된 바이트는 암호화되지 않아 누구나 읽을 수 있다. 비밀번호나 개인 키 같은 값은 `transient`로 빼거나 애초에 직렬화되는 객체에 두지 않는다.
6. <b>직렬화 프록시를 고려한다</b>: 직렬화 프록시 패턴을 쓰면 역직렬화도 생성자를 거치게 돼 보안과 안정성이 좋아진다 (아래 「직렬화 프록시 패턴」).
7. <b>외부 라이브러리를 고려한다</b>: 더 효율적인 직렬화가 필요하거나 다른 언어와 데이터를 주고받는다면 Google의 Protocol Buffers나 Apache Avro 같은 라이브러리를 쓴다 ([JSON과 Protocol Buffers 직렬화: Gson · Jackson ObjectMapper · ProtoBuf](https://app.notion.com/p/431c64b6af278105bab0f03b524b03eb)).

커스텀 직렬화 메서드는 다음처럼 쓴다.<br>
맨 앞에서 `defaultWriteObject()` · `defaultReadObject()`로 기본 필드를 처리하고, 추가로 쓴 값은 쓴 순서 그대로 읽는다.

```java
private void writeObject(ObjectOutputStream oos) throws IOException {
    oos.defaultWriteObject();
    // custom serialization logic
}

private void readObject(ObjectInputStream ois) throws IOException, ClassNotFoundException {
    ois.defaultReadObject();
    // custom deserialization logic
}
```

이 메서드들은 인터페이스 메서드가 아니라 이름과 시그니처로 찾아 호출된다.<br>
그래서 이름 · 접근 제어자 · 파라미터가 하나라도 다르면 오류 없이 무시된다.<br>
내부에서 어떻게 찾고 부르는지는 [[Java 직렬화] 직렬화 · 역직렬화 동작 원리: JDK 소스로 따라가기](https://app.notion.com/p/439c64b6af27815c841fcc5ca9d5002d)에서 JDK 소스로 따라간다.

## 직렬화 프록시 패턴: writeReplace와 readResolve

### 왜 필요한가

자바 기본 직렬화는 역직렬화할 때 <b>생성자를 거치지 않고</b> 필드에 값을 직접 채워 넣는다.<br>
그래서 생성자에 넣어 둔 검증이 실행되지 않고, 조작된 바이트 스트림으로 생성자로는 만들 수 없는 잘못된 객체가 생길 수 있다.

직렬화 프록시 패턴은 이 문제를 피하는 설계 기법이다.<br>
핵심은 <b>실제 클래스(</b><b>`User`</b><b>)를 직접 직렬화 · 역직렬화하지 않고, 내부에 대리인 역할을 하는 </b><b>`SerializationProxy`</b><b> 클래스를 두어 대신 직렬화 · 복원하게 만드는 것</b>이다.<br>
이때 `writeObject` · `readObject`처럼 이름과 시그니처로 찾아 호출되는 `writeReplace`와 `readResolve`를 쓴다.

### 구현

```java
public final class User implements Serializable {
    private static final long serialVersionUID = 1L;
    private final String username;

    public User(String username) {
        this.username = Objects.requireNonNull(username);   // 생성자 검증
        if (username.length() > 20) {
            throw new IllegalArgumentException("username too long");
        }
    }

    // 직렬화할 때 User 대신 프록시를 기록한다
    private Object writeReplace() {
        return new SerializationProxy(this);
    }

    // User를 직접 역직렬화하려는 시도(조작된 스트림)는 막는다
    private void readObject(ObjectInputStream ois) throws InvalidObjectException {
        throw new InvalidObjectException("Proxy required");
    }

    private static class SerializationProxy implements Serializable {
        private static final long serialVersionUID = 1L;
        private final String username;

        SerializationProxy(User user) {
            this.username = user.username;
        }

        // 복원이 끝나면 프록시 대신 진짜 User를 생성자로 만들어 반환한다
        private Object readResolve() {
            return new User(username);
        }
    }
}
```

프록시는 `User`의 논리적 상태(여기서는 `username`)만 담는 작은 private static 중첩 클래스다.<br>
`User`의 `readObject`는 예외만 던진다.<br>
공격자가 프록시를 거치지 않고 `User` 형태의 바이트를 직접 만들어 보내더라도 역직렬화가 실패하게 하기 위해서다.

### 코드가 돌아가는 순서

1. <b>직렬화 시점 (</b><b>`writeReplace`</b><b>)</b>
   - `User` 객체를 `ObjectOutputStream.writeObject(user)`에 넘기면, `User` 자신의 필드를 바이트로 쓰는 대신 `writeReplace()`가 먼저 호출된다.
   - 여기서 `new SerializationProxy(this)`를 반환하므로, <b>실제 스트림에는 </b><b>`User`</b><b>가 아니라 </b><b>`SerializationProxy`</b><b> 객체가 직렬화되어 기록</b>된다.
2. <b>역직렬화 시점 (</b><b>`readResolve`</b><b>)</b>
   - `ObjectInputStream.readObject()`를 호출하면 스트림에서 `SerializationProxy`가 먼저 복원된다.
   - 복원이 끝난 직후 `SerializationProxy`의 `readResolve()`가 호출된다. 여기서 <b>`new User(username)`</b><b>이라는 정상적인 생성자 경로로 실제 </b><b>`User`</b><b> 객체를 새로 만들어 반환</b>한다.
   - `readObject()`를 호출한 쪽은 프록시가 아니라 이 `User`를 받는다.

### 얻는 것: 보안과 안정성

복원이 항상 생성자를 거치게 되므로, 기본 직렬화의 함정을 깔끔하게 피할 수 있다.

- <b>생성자 불변식(invariant) 강제</b>: 일반 역직렬화는 `User` 생성자를 건너뛰므로, 조작된 스트림에서 `username`이 `null`이거나 형식이 잘못된 `User`가 만들어질 수 있다. 프록시는 마지막에 `new User(username)`을 호출하므로 `Objects.requireNonNull`, 길이 · 형식 체크 같은 생성자 검증이 그대로 동작한다.
- <b>필드를 </b><b>`final`</b><b>로 유지</b>: 일반 역직렬화에서 커스텀 `readObject`로 필드를 다시 설정하려면 `final`을 포기해야 하는 경우가 많다. 프록시를 쓰면 `User`의 필드도, 프록시의 필드도 생성자에서 초기화하는 `final`로 둘 수 있다.
- <b>가변 내부 상태 보호(방어적 복사)</b>: `User` 안에 가변 컨테이너나 배열이 있다면, 프록시 생성자나 `User` 생성자에서 방어적 복사를 적용해 외부 참조가 내부 상태를 바꾸는 것을 막기 쉽다.
- <b>바이트 스트림 조작 공격 방어</b>: 공격자가 `User`의 내부 필드 구조를 노려 스트림을 변조하더라도, 실제 객체 생성은 `SerializationProxy.readResolve()` → `new User(...)`라는 통제된 입구를 거친다.

### 언제 쓰고, 언제 못 쓰는가

불변식이 중요한 클래스, 특히 불변 클래스를 직렬화해야 할 때 가장 믿을 만한 방법이다.<br>
다만 한계도 있다.

- <b>상속해 쓰는 클래스에는 맞지 않는다</b>: `readResolve`가 항상 `User`를 만들기 때문에 하위 클래스 타입을 복원할 수 없다. 그래서 예제처럼 `final` 클래스에 쓴다.
- <b>순환 참조가 있는 객체 그래프에는 맞지 않는다</b>: 프록시가 복원되는 동안에는 진짜 `User`가 아직 없으므로, 그래프 안에서 자기 자신을 가리키는 참조를 올바르게 되살리지 못한다.
- <b>조금 느리다</b>: 객체를 한 번 더 만들고 생성자를 호출하므로 방어적 복사를 쓰는 방식보다 비용이 더 든다.

<!-- series:start -->

---

다음 글: [[Java 직렬화] 직렬화 · 역직렬화 동작 원리: JDK 소스로 따라가기](../[Java%20직렬화]%20직렬화%20·%20역직렬화%20동작%20원리%20-%20JDK%20소스로%20따라가기/)

<!-- series:end -->
