# Java 직렬화: Serializable과 serialVersionUID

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
6. <b>직렬화 프록시를 고려한다</b>: 직렬화 프록시 패턴을 쓰면 역직렬화도 생성자를 거치게 돼 보안과 안정성이 좋아진다 ([직렬화 프록시 패턴: writeReplace와 readResolve](https://app.notion.com/p/439c64b6af27819aaf00c4529d9cb172)).
7. <b>외부 라이브러리를 고려한다</b>: 더 효율적인 직렬화가 필요하거나 다른 언어와 데이터를 주고받는다면 Google의 Protocol Buffers나 Apache Avro 같은 라이브러리를 쓴다 ([Protocol Buffers: JSON보다 작고 빠른 바이너리 직렬화](https://app.notion.com/p/439c64b6af2781bc8817f7a651a2744e)).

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
내부에서 어떻게 찾고 부르는지는 [Java 직렬화 · 역직렬화 동작 원리: JDK 소스로 따라가기](https://app.notion.com/p/439c64b6af27815c841fcc5ca9d5002d)에서 JDK 소스로 따라간다.

<!-- series:start -->

---

다음 글: [Java 직렬화 · 역직렬화 동작 원리: JDK 소스로 따라가기](../Java%20직렬화%20·%20역직렬화%20동작%20원리%20-%20JDK%20소스로%20따라가기/)

<!-- series:end -->
