# Java 21의 새로운 기능: 가상 스레드 · 순차 컬렉션 · 레코드 패턴 · switch 패턴 매칭 · 세대별 ZGC

## Java 21에서 달라진 것

Java 8은 람다와 스트림으로 함수형 프로그래밍의 문을 열었고, Java 17까지 오면서 레코드와 봉인 클래스(sealed class)가 더해졌다.<br>
Java 21은 그 위에 동시성과 생산성을 함께 끌어올린 LTS(장기 지원) 버전이다.

이 글에서 다루는 기능과 각각이 풀려는 문제는 다음과 같다.

| 기능 | 풀려는 문제 |
| --- | --- |
| 가상 스레드 | 스레드 수가 동시 처리량의 한계가 된다 |
| 순차 컬렉션 | 처음과 끝 요소를 다루는 방법이 컬렉션마다 다르다 |
| 레코드 패턴 | 타입을 확인한 뒤 값을 하나씩 다시 꺼내야 한다 |
| switch 패턴 매칭 | 타입에 따라 나누려면 `if`와 `instanceof`를 길게 이어 써야 한다 |
| 세대별 ZGC | 금방 사라질 객체와 오래 남을 객체를 똑같이 다룬다 |

## 가상 스레드가 필요했던 이유

### 커널 수준 스레드와 사용자 수준 스레드

스레드는 누가 관리하느냐에 따라 둘로 나뉜다.

- <b>커널 수준 스레드</b>: OS 커널이 관리한다. 여러 CPU 코어에 나눠 실행하기 좋지만, 생성과 컨텍스트 스위칭 비용이 크다.
- <b>사용자 수준 스레드</b>: 사용자 영역의 라이브러리나 런타임이 관리한다. 생성과 전환이 빠르지만, I/O처럼 커널이 필요한 작업에서는 커널의 도움을 받아야 한다.

### 기존 자바 스레드의 동작과 한계

기존 자바 스레드는 <b>플랫폼 스레드</b>라고 부른다.<br>
`Thread`를 시작하면 JVM이 네이티브 코드를 통해 OS 스레드를 만들고, 둘을 1:1로 연결한다.<br>
언제 어떤 CPU에서 실행할지는 OS 스케줄러가 정한다.

CPU 코어 수는 한정되어 있으므로 스레드가 많아지면 OS는 빠르게 번갈아 가며 실행한다.<br>
이때 실행 중이던 스레드의 상태를 저장하고 다음 스레드의 상태를 불러오는 컨텍스트 스위칭 비용이 든다.

이 구조에는 세 가지 한계가 있다.

1. <b>생성 비용</b>: 생성과 종료가 커널을 거친다. 그래서 보통 `ExecutorService`로 스레드 풀을 만들어 재사용한다.
2. <b>메모리</b>: 스레드마다 스택 공간을 따로 잡는다. 흔히 쓰는 64비트 Linux에서는 기본 최대 크기가 1MB다.
3. <b>블로킹</b>: I/O를 만나면 응답이 올 때까지 스레드가 멈춘다. CPU는 다른 스레드에 넘겨주지만, 풀에서는 계속 한 자리를 차지한다.

요청마다 스레드를 하나씩 쓰는 서버에서는 결국 스레드 수가 동시 처리량의 한계가 된다.<br>
예를 들어 스레드가 200개인데 요청마다 외부 응답을 1초씩 기다린다면, CPU가 놀고 있어도 1초에 약 200건밖에 처리하지 못한다.

이 한계를 넘으려면 코드가 복잡해지는 비동기 프로그래밍을 써야 했다.

## 가상 스레드의 동작과 사용법

가상 스레드는 OS가 아니라 <b>JVM이 관리하는 가벼운 스레드</b>다.<br>
적은 수의 OS 스레드 위에서 많은 가상 스레드가 번갈아 실행된다.<br>
가상 스레드를 실제로 실행하는 플랫폼 스레드를 <b>캐리어 스레드</b>라고 하며, 기본 개수는 CPU 코어 수와 같다.

1. JVM 스케줄러가 가상 스레드를 캐리어 스레드에 올린다(mount).
2. 가상 스레드가 I/O를 만나면 캐리어 스레드에서 내려오고(unmount), 실행 상태는 힙에 보관된다.
3. 비어 있는 캐리어 스레드는 다른 가상 스레드를 실행한다.
4. I/O가 끝나면 가상 스레드는 다시 캐리어 스레드에 올라가 이어서 실행된다. 처음과 다른 캐리어 스레드일 수도 있다.

작업마다 가상 스레드를 하나씩 만들어 주는 `ExecutorService`를 쓰면 기존 코드와 거의 같은 모양으로 사용할 수 있다.

```java
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    executor.submit(() -> callExternalApi());
    executor.submit(() -> queryDatabase());
}
```

`ExecutorService`는 Java 19부터 `AutoCloseable`이라 `try` 블록이 끝날 때 `close()`가 호출되고, 제출한 작업이 모두 끝날 때까지 기다린다.<br>
이 문법의 동작은 [try-with-resources와 AutoCloseable · Closeable](../try-with-resources와%20AutoCloseable%20·%20Closeable/)에 정리되어 있다.

즉, 블로킹 방식의 읽기 쉬운 코드를 유지하면서도 기다리는 동안 OS 스레드를 놓아줄 수 있다.

### 언제 쓰고, 무엇을 조심해야 할까

- <b>I/O 대기가 많은 작업에 맞다.</b> 코드 실행 자체가 빨라지는 것은 아니므로 CPU 계산이 대부분인 작업에는 효과가 거의 없다.
- <b>풀에 담아 재사용하지 않는다.</b> 만드는 비용이 작으므로 작업마다 새로 만든다.
- <b>뒤쪽 자원의 한계는 그대로다.</b> DB 커넥션이 10개면 동시에 실행되는 쿼리도 10개다. 외부 호출 수도 `Semaphore` 등으로 따로 제한해야 한다.
- <b>Java 21에서는 고정(pinning)을 조심한다.</b> `synchronized` 안에서 블로킹되면 캐리어 스레드에서 내려오지 못한다. 자주 실행되고 오래 걸리는 구간은 `ReentrantLock`으로 바꾸는 방법이 있다. 이 제약은 Java 24에서 대부분 풀렸다.

아래처럼 바꾸면 `callExternalApi()`를 기다리는 동안에도 캐리어 스레드를 놓아줄 수 있다.

```java
private final ReentrantLock lock = new ReentrantLock();

void refresh() {
    lock.lock();
    try {
        callExternalApi();
    } finally {
        lock.unlock();
    }
}
```

## 순차 컬렉션: 처음과 끝을 다루는 공통 방법

가상 스레드가 실행 방식을 바꾼 기능이라면, 순차 컬렉션부터는 매일 쓰는 코드를 간결하게 만드는 기능이다.

### 왜 필요했을까

컬렉션은 여러 요소를 하나로 묶은 객체이고, 컬렉션 프레임워크는 이를 일관되게 다루기 위한 구조다.<br>
그런데 순서가 있는 컬렉션에서 처음과 끝 요소를 다루는 방법은 제각각이었다.

| 타입 | 처음 요소 | 끝 요소 |
| --- | --- | --- |
| `List` | `get(0)` | `get(size() - 1)` |
| `Deque` | `getFirst()` | `getLast()` |
| `SortedSet` | `first()` | `last()` |

Java 21은 순서가 있는 컬렉션의 공통 동작을 새 인터페이스로 묶었다.<br>
여기서 순서는 값의 크기로 정렬했다는 뜻이 아니라, <b>요소를 꺼내는 순서가 정해져 있다</b>는 뜻이다.

- `SequencedCollection`: `List`, `Deque`가 상속한다.
- `SequencedSet`: `SortedSet`이 상속하고 `LinkedHashSet`이 구현한다.
- `SequencedMap`: `SortedMap`이 상속하고 `LinkedHashMap`이 구현한다. `firstEntry()`, `lastEntry()`처럼 맵에 맞는 메서드를 쓴다.

`HashSet`과 `HashMap`은 꺼내는 순서가 정해져 있지 않으므로 여기에 들어가지 않는다.

### 어떻게 사용할까

`SequencedCollection`에서는 다음 메서드를 공통으로 쓴다.

- 조회: `getFirst()`, `getLast()`
- 추가: `addFirst()`, `addLast()`
- 삭제: `removeFirst()`, `removeLast()`
- 뒤집기: `reversed()`

기존에도 `Deque`를 쓰면 큐와 스택을 모두 표현할 수 있었다.

```java
// 큐: 먼저 넣은 것을 먼저 꺼낸다
Deque<String> queue = new ArrayDeque<>();
queue.addLast("A");
queue.removeFirst();

// 스택: 나중에 넣은 것을 먼저 꺼낸다
Deque<String> stack = new ArrayDeque<>();
stack.addLast("A");
stack.removeLast();
```

이제는 같은 메서드를 `List`를 포함한 여러 컬렉션에 쓸 수 있다.

```java
SequencedCollection<String> items = new ArrayList<>();

// 큐처럼 사용
items.addLast("A");
String first = items.removeFirst();

// 스택처럼 사용
items.addLast("B");
String last = items.removeLast();
```

### 주의할 점

- 인터페이스가 통일된 것이지 <b>성능이 좋아진 것은 아니다.</b> `ArrayList`의 `removeFirst()`는 뒤의 요소를 모두 당겨야 하므로, 큐로 쓸 때는 `ArrayDeque`가 알맞다.
- `reversed()`는 복사본이 아니라 <b>역순 뷰</b>다. 호출해도 원본 순서는 그대로지만, 수정할 수 있는 컬렉션이라면 뷰를 통해 바꾼 내용이 원본에도 반영된다.
- `List.of()`처럼 수정할 수 없는 컬렉션에 추가나 삭제를 하면 `UnsupportedOperationException`이 발생한다.
- `TreeSet` 같은 `SortedSet`은 비교 기준이 위치를 정하므로 `addFirst()`와 `addLast()`를 지원하지 않는다. 호출하면 역시 `UnsupportedOperationException`이 발생한다.

## 레코드와 레코드 패턴

### 레코드: 데이터를 담는 객체를 짧게 선언하기

레코드 패턴을 이해하려면 먼저 레코드를 알아야 한다.<br>
레코드는 데이터를 담는 객체를 짧게 선언하는 문법이다.<br>
Java 14에서 미리보기로 나왔고 Java 16에서 정식 기능이 되었다.

기존에는 값 두 개를 담는 클래스에도 많은 코드가 필요했다.

```java
class Person {
    private final String name;
    private final int age;

    public Person(String name, int age) {
        this.name = name;
        this.age = age;
    }

    public String getName() { return name; }
    public int getAge() { return age; }

    @Override
    public boolean equals(Object obj) { /* 비교 로직 */ }

    @Override
    public int hashCode() { /* 해시코드 로직 */ }

    @Override
    public String toString() { /* 문자열 변환 로직 */ }
}
```

레코드로는 한 줄이면 된다.

```java
record Person(String name, int age) {}
```

컴파일러가 다음을 자동으로 만든다.

- 모든 값을 받는 생성자
- 값을 읽는 접근자 메서드. 이름은 `getName()`이 아니라 `name()`이다.
- `equals()`, `hashCode()`, `toString()`

필드는 `final`이라 다시 대입할 수 없다.<br>
다만 필드가 가리키는 `List` 같은 객체의 내용까지 막아 주지는 않는다.<br>
내용도 바뀌지 않게 하려면 생성자에서 `List.copyOf()`로 복사해 둔다.

```java
record Team(String name, List<String> members) {
    Team {
        members = List.copyOf(members);
    }
}
```

### 레코드 패턴: 타입 확인과 값 추출을 한 번에

Java 21에서 정식 기능이 된 레코드 패턴은 레코드를 분해해 안의 값을 바로 꺼낸다.<br>
예전에는 타입을 확인한 뒤 접근자를 다시 호출해야 했다.

```java
record Point(int x, int y) {}

// 기존 방식
void printLegacy(Object obj) {
    if (obj instanceof Point p) {
        int x = p.x();
        int y = p.y();
        System.out.println(x + ", " + y);
    }
}

// 레코드 패턴
void printRecordPattern(Object obj) {
    if (obj instanceof Point(int x, int y)) {
        System.out.println(x + ", " + y);
    }
}
```

`Point(int x, int y)` 한 곳에서 <b>타입 확인과 값 추출이 함께</b> 일어난다.<br>
레코드 안에 레코드가 있으면 패턴도 겹쳐 써서 안쪽 값까지 한 번에 꺼낼 수 있다.

```java
record Line(Point start, Point end) {}

if (obj instanceof Line(Point(int x1, int y1), Point(int x2, int y2))) {
    System.out.println((x2 - x1) + ", " + (y2 - y1));
}
```

## switch 패턴 매칭: 타입으로 나누기

레코드 패턴은 `switch`와 함께 쓸 때 더 유용하다.<br>
예전 `switch`는 정수, 문자열, enum 같은 값만 비교했다.<br>
Java 21부터는 <b>객체의 타입</b>으로도 나눌 수 있고, 레코드 패턴도 함께 쓸 수 있다.

```java
sealed interface Shape permits Circle, Rectangle {}
record Circle(double radius) implements Shape {}
record Rectangle(double width, double height) implements Shape {}

String describe(Shape shape) {
    return switch (shape) {
        case Circle(double r) when r > 100 -> "큰 원";
        case Circle(double r) -> "원, 반지름 " + r;
        case Rectangle(double w, double h) -> "사각형, 넓이 " + (w * h);
    };
}
```

- `when`으로 추가 조건을 붙일 수 있다.
- 봉인 인터페이스는 구현 타입이 정해져 있어 모든 경우를 처리하면 `default`가 필요 없다. 새 타입을 추가하고 처리를 빠뜨리면 다시 컴파일할 때 오류로 알 수 있다.
- `case null`로 `null`도 처리할 수 있다. 없으면 기존처럼 `NullPointerException`이 발생한다.
- 조건은 위에서부터 확인하므로 좁은 조건을 먼저 적는다. 위 코드에서 조건 없는 `Circle`을 먼저 적으면 `when`이 붙은 줄에 도달할 수 없어 컴파일 오류가 난다.

## 세대별 ZGC: 금방 사라지는 객체부터 치우기

마지막은 코드가 아니라 JVM 쪽의 변화다.<br>
ZGC는 큰 힙에서도 애플리케이션이 멈추는 시간을 짧게 유지하는 가비지 컬렉터다.<br>
기존 ZGC는 객체를 세대로 나누지 않고 모두 함께 관리했다.

하지만 대부분의 객체는 만들어진 직후 사라진다.<br>
세대별 ZGC는 <b>금방 사라지는 객체와 오래 남는 객체를 나누고</b>, 젊은 객체를 더 자주 회수한다.<br>
적은 작업으로 많은 메모리를 되찾으므로 GC에 드는 CPU와 메모리 부담을 줄일 수 있다.

Java 21로 올린다고 자동으로 켜지지는 않는다.<br>
다음 옵션을 직접 지정해야 한다.

```bash
java -XX:+UseZGC -XX:+ZGenerational -jar app.jar
```

Java 21에서 두 번째 옵션을 빼면 세대를 나누지 않는 ZGC가 실행된다.<br>
Java 23부터는 `-XX:+UseZGC`만 지정해도 세대별 ZGC가 기본으로 쓰인다.

짧은 멈춤 시간이 중요한 서비스에 어울리며, 실제 효과는 부하를 주고 기존 GC와 비교해 판단한다.
