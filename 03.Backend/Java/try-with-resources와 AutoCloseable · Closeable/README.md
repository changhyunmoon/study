# try-with-resources와 AutoCloseable · Closeable

## 자원은 왜 직접 닫아야 할까

파일 스트림, 소켓, DB 커넥션처럼 자바 바깥의 자원을 잡고 있는 객체는 GC가 알아서 정리해 주지 않는다. 다 쓴 뒤 `close()`를 호출해 직접 돌려주지 않으면 파일 핸들이나 커넥션이 계속 잡혀 있게 되고, 이것이 쌓이면 결국 자원이 바닥난다.

Java 7 이전에는 이를 위해 try-catch-finally 안에서 직접 `close()`를 호출했다. Java 7에서 들어온 <b>try-with-resources</b>는 try 문에 선언한 자원을 블록이 끝날 때 자동으로 닫아 주는 문법이다. Java 6 방식의 코드를 먼저 보고, 같은 코드를 try-with-resources로 바꿔 보면서 무엇이 좋아지는지 살펴본다.

## 기존 방식: try-finally로 직접 닫기

파일을 열어 내용을 한 글자씩 출력하는 코드다.

```java
public class TraditionalResourceClose {

    public static void main(String[] args) throws IOException {

        FileInputStream is = null;
        BufferedInputStream bis = null;

        try {
            is = new FileInputStream("/Users/limjun-young/test.txt");
            bis = new BufferedInputStream(is);

            int n = -1;
            while ((n = bis.read()) != -1) {
                System.out.println((char) n);
            }
        } finally {
            if (bis != null) {
                bis.close();
            }
            if (is != null) {
                is.close();
            }
        }
    }
}
```

try 블록에서 스트림을 만들고 finally에서 닫는다. try 안에서 예외가 나면 그 뒤 코드는 실행되지 않기 때문에, 닫는 코드는 반드시 finally에 두어야 한다. 객체가 만들어지기 전에 예외가 날 수도 있으니 `null` 체크도 해야 하고, `close()` 자체가 던지는 예외까지 처리해야 한다. 감싼 스트림(`bis`)부터 닫고 안쪽 스트림(`is`)을 나중에 닫는 순서도 직접 챙겨야 한다. 자원 하나를 쓰는데 정작 핵심 로직보다 정리 코드가 더 길다.

문제는 길이만이 아니다. finally에서 `bis.close()`가 예외를 던지면 다음 줄의 `is.close()`는 실행되지 않아 자원이 새어 나간다. 또 try 블록에서 이미 예외가 난 상태에서 finally의 `close()`까지 예외를 던지면, 나중 예외가 원래 예외를 덮어써 진짜 원인이 사라진다. 이런 구멍까지 막으려면 finally 안에 try-catch를 또 중첩해야 해서 코드는 더 복잡해진다.

## try-with-resources로 바꾸기

같은 코드를 try-with-resources로 바꾸면 다음과 같다.

```java
public class TryWithResourcesExample {

    public static void main(String[] args) {

        // try ( ) 안에 선언한 자원은 블록이 끝나면 자동으로 close() 된다
        try (
            FileInputStream is = new FileInputStream("/Users/limjun-young/test.txt");
            BufferedInputStream bis = new BufferedInputStream(is)
        ) {
            int n = -1;
            while ((n = bis.read()) != -1) {
                System.out.println((char) n);
            }
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

`try ( )` 괄호 안에 선언한 객체는 try 블록이 끝나는 순간, 정상 종료든 예외든 상관없이 자동으로 `close()`가 호출된다. finally에서 직접 닫을 필요가 없고, `null` 체크나 `close()` 예외 처리 코드도 사라진다. 코드가 짧아지니 읽기 쉽고 유지보수도 쉬워진다.

자동으로 닫아 주는 방식도 앞에서 본 구멍을 모두 메워 준다. 자원은 선언한 순서의 <b>역순</b>으로 닫히므로 위 예제에서는 `bis` → `is` 순서가 되고, 하나를 닫다가 예외가 나도 나머지는 끝까지 닫힌다. try 블록과 `close()` 양쪽에서 예외가 나면 try 블록의 예외가 그대로 던져지고, `close()` 쪽 예외는 거기에 <b>억제된 예외(suppressed exception)</b>로 붙는다. `e.getSuppressed()`로 꺼내 볼 수 있어 원래 원인을 잃지 않는다.

몇 가지 더 알아두면 좋은 점이 있다. try-with-resources에 붙인 catch나 finally는 자원이 모두 닫힌 <b>뒤에</b> 실행된다. 자원은 예제처럼 하나씩 따로 선언하는 편이 안전하다. `new BufferedInputStream(new FileInputStream(...))`처럼 한 줄로 감싸면, 바깥 생성자에서 예외가 났을 때 안쪽 스트림은 변수로 잡혀 있지 않아 닫히지 않는다. 또 Java 9부터는 이미 선언된 effectively final 변수를 `try (is; bis) { ... }`처럼 다시 선언하지 않고 바로 쓸 수 있다.

## 어떤 객체가 자동으로 닫히나: AutoCloseable

try-with-resources가 모든 객체를 닫아 주는 것은 아니다. `AutoCloseable` 인터페이스를 구현한 객체만 `try ( )` 안에 선언할 수 있고, 그 객체의 `close()`만 자동으로 호출된다. 구현하지 않은 객체를 선언하면 컴파일 에러가 난다.

직접 만든 클래스도 `AutoCloseable`만 구현하면 똑같이 쓸 수 있다.

```java
public class MyResource implements AutoCloseable {
    @Override
    public void close() { // 던질 예외가 없으면 throws를 생략할 수 있다
        System.out.println("자원 해제");
    }
}

try (MyResource r = new MyResource()) {
    // 사용
} // 블록이 끝나면 "자원 해제"가 출력된다
```

`AutoCloseable.close()`는 `throws Exception`으로 선언되어 있지만, 구현하는 쪽에서는 위처럼 더 좁은 예외를 던지거나 아예 빼 버릴 수 있다. 쓸 수 있다면 이렇게 줄여 두는 편이 사용하는 쪽의 예외 처리 부담을 덜어 준다.

## Closeable과의 차이

그런데 비슷한 이름의 `Closeable`도 있다. 둘은 무엇이 다를까?

```java
public interface Closeable extends AutoCloseable {
    public void close() throws IOException;
}
```

`Closeable`은 스트림을 닫고 자원 사용을 끝내는 동작을 정의한 인터페이스다. `FileInputStream`, `FileOutputStream` 같은 I/O 클래스들이 이것을 구현한다. 위 선언처럼 `AutoCloseable`을 상속하기 때문에, `Closeable` 구현체도 try-with-resources에서 자동으로 닫힌다.

사실 `Closeable`(Java 5)이 먼저 있었다. Java 7에서 try-with-resources를 도입하면서 I/O가 아닌 자원(DB 커넥션, 락 등)까지 다루려면 더 넓은 상위 타입이 필요했고, 그래서 `AutoCloseable`을 새로 만든 뒤 기존 `Closeable`이 이를 상속하도록 바꿨다. 두 인터페이스의 차이를 정리하면 다음과 같다.

|  | `AutoCloseable` | `Closeable` |
| --- | --- | --- |
| 패키지 | `java.lang` | `java.io` |
| 도입 | Java 7 | Java 5 |
| `close()`가 던지는 예외 | `Exception` | `IOException` |
| 여러 번 호출 | 두 번째 호출부터 아무 일 없게 만드는 것을 권장 | 두 번 이상 호출해도 영향이 없어야 함 (규약) |
| 대상 | 모든 종류의 자원 | 스트림 같은 I/O 자원 |

그래서 자원 클래스를 직접 만들 때는, I/O 자원이면 `Closeable`을, 그 밖의 자원이면 `AutoCloseable`을 구현하면 된다.
