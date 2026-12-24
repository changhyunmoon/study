# 직렬화 프록시 패턴: writeReplace와 readResolve

## 왜 필요한가

자바 기본 직렬화는 역직렬화할 때 <b>생성자를 거치지 않고</b> 필드에 값을 직접 채워 넣는다.<br>
그래서 생성자에 넣어 둔 검증이 실행되지 않고, 조작된 바이트 스트림으로 생성자로는 만들 수 없는 잘못된 객체가 생길 수 있다.

직렬화 프록시 패턴은 이 문제를 피하는 설계 기법이다.<br>
핵심은 <b>실제 클래스(</b><b>`User`</b><b>)를 직접 직렬화 · 역직렬화하지 않고, 내부에 대리인 역할을 하는 </b><b>`SerializationProxy`</b><b> 클래스를 두어 대신 직렬화 · 복원하게 만드는 것</b>이다.

## 구현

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

## 코드가 돌아가는 순서

1. <b>직렬화 시점 (</b><b>`writeReplace`</b><b>)</b>
   - `User` 객체를 `ObjectOutputStream.writeObject(user)`에 넘기면, `User` 자신의 필드를 바이트로 쓰는 대신 `writeReplace()`가 먼저 호출된다.
   - 여기서 `new SerializationProxy(this)`를 반환하므로, <b>실제 스트림에는 </b><b>`User`</b><b>가 아니라 </b><b>`SerializationProxy`</b><b> 객체가 직렬화되어 기록</b>된다.
2. <b>역직렬화 시점 (</b><b>`readResolve`</b><b>)</b>
   - `ObjectInputStream.readObject()`를 호출하면 스트림에서 `SerializationProxy`가 먼저 복원된다.
   - 복원이 끝난 직후 `SerializationProxy`의 `readResolve()`가 호출된다. 여기서 <b>`new User(username)`</b><b>이라는 정상적인 생성자 경로로 실제 </b><b>`User`</b><b> 객체를 새로 만들어 반환</b>한다.
   - `readObject()`를 호출한 쪽은 프록시가 아니라 이 `User`를 받는다.

## 얻는 것: 보안과 안정성

복원이 항상 생성자를 거치게 되므로, 기본 직렬화의 함정을 깔끔하게 피할 수 있다.

- <b>생성자 불변식(invariant) 강제</b>: 일반 역직렬화는 `User` 생성자를 건너뛰므로, 조작된 스트림에서 `username`이 `null`이거나 형식이 잘못된 `User`가 만들어질 수 있다. 프록시는 마지막에 `new User(username)`을 호출하므로 `Objects.requireNonNull`, 길이 · 형식 체크 같은 생성자 검증이 그대로 동작한다.
- <b>필드를 </b><b>`final`</b><b>로 유지</b>: 일반 역직렬화에서 커스텀 `readObject`로 필드를 다시 설정하려면 `final`을 포기해야 하는 경우가 많다. 프록시를 쓰면 `User`의 필드도, 프록시의 필드도 생성자에서 초기화하는 `final`로 둘 수 있다.
- <b>가변 내부 상태 보호(방어적 복사)</b>: `User` 안에 가변 컨테이너나 배열이 있다면, 프록시 생성자나 `User` 생성자에서 방어적 복사를 적용해 외부 참조가 내부 상태를 바꾸는 것을 막기 쉽다.
- <b>바이트 스트림 조작 공격 방어</b>: 공격자가 `User`의 내부 필드 구조를 노려 스트림을 변조하더라도, 실제 객체 생성은 `SerializationProxy.readResolve()` → `new User(...)`라는 통제된 입구를 거친다.

## 언제 쓰고, 언제 못 쓰는가

불변식이 중요한 클래스, 특히 불변 클래스를 직렬화해야 할 때 가장 믿을 만한 방법이다.<br>
다만 한계도 있다.

- <b>상속해 쓰는 클래스에는 맞지 않는다</b>: `readResolve`가 항상 `User`를 만들기 때문에 하위 클래스 타입을 복원할 수 없다. 그래서 예제처럼 `final` 클래스에 쓴다.
- <b>순환 참조가 있는 객체 그래프에는 맞지 않는다</b>: 프록시가 복원되는 동안에는 진짜 `User`가 아직 없으므로, 그래프 안에서 자기 자신을 가리키는 참조를 올바르게 되살리지 못한다.
- <b>조금 느리다</b>: 객체를 한 번 더 만들고 생성자를 호출하므로 방어적 복사를 쓰는 방식보다 비용이 더 든다.

<!-- series:start -->

---

이전 글: [Java 직렬화 · 역직렬화 동작 원리: JDK 소스로 따라가기](../Java%20직렬화%20·%20역직렬화%20동작%20원리%20-%20JDK%20소스로%20따라가기/)

<!-- series:end -->
