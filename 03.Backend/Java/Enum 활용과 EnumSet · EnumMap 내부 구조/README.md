# Enum 활용과 EnumSet · EnumMap 내부 구조

## Enum을 쓰는 이유

프로젝트를 하다 보면 Enum은 한 번쯤 꼭 쓰게 된다.<br>
처음에는 단순히 값을 열거하고 타입 안정성을 얻는 용도로만 보기 쉽다.<br>
하지만 Enum은 관련된 값과 동작을 한곳에 모으는 도구이고, 자바는 Enum 전용 자료구조인 `EnumSet`과 `EnumMap`까지 제공한다.

문자열이나 정수 상수 대신 Enum을 쓰면 얻는 기본 장점은 다음과 같다.

- 문자열과 비교해 IDE의 지원을 적극적으로 받을 수 있다. 자동완성, 오타 검증, 이름 바꾸기 리팩터링이 모두 된다.
- 허용 가능한 값을 컴파일 시점에 제한할 수 있다. 메서드 인자가 `MessageType`이면 정의되지 않은 값은 아예 넘길 수 없다.
- 리팩터링할 때 변경 범위가 최소화된다. 값이 추가되거나 바뀌어도 Enum 한 곳만 고치면 된다.

### Enum이 나오기 전: 정수 상수와 비트 필드

자바 5에서 Enum이 생기기 전에는 클래스 안에 정수 상수를 두고 열거 타입처럼 썼다.

```java
public class Text {
    public static final int BOLD = 0;
    public static final int ITALIC = 1;
}
```

이 방식은 단점이 많다.

- 타입 안전성이 없다. `int`를 받는 자리에 아무 숫자나 넘겨도, 다른 그룹의 상수를 넘겨도 컴파일러가 막지 못한다.
- 출력하거나 디버깅할 때 `0`, `1` 같은 숫자만 보여 의미를 알기 어렵다.
- 상수 전체를 순회하거나 개수를 알 방법이 없다.
- 상수 값은 사용하는 쪽 코드에 컴파일 시점에 박힌다. 값이 바뀌면 사용하는 쪽도 다시 컴파일해야 한다.

여러 옵션을 한 번에 넘기고 싶을 때는 상수를 2의 거듭제곱으로 두고 비트 OR로 묶는 <b>비트 필드</b>를 썼다.

```java
public class Text {
    public static final int STYLE_BOLD      = 1 << 0; // 0b0001
    public static final int STYLE_ITALIC    = 1 << 1; // 0b0010
    public static final int STYLE_UNDERLINE = 1 << 2; // 0b0100

    public void applyStyles(int styles) { ... }
}

text.applyStyles(STYLE_BOLD | STYLE_ITALIC); // 0b0011
```

비트 연산이라 합집합 · 교집합이 빠르지만, 정수 상수의 단점을 그대로 가진다.<br>
비트 필드 값만 봐서는 어떤 옵션이 켜졌는지 해석하기도 어렵다.<br>
아래에서 볼 `EnumSet`은 이 비트 필드의 성능을 유지하면서 Enum의 타입 안전성을 함께 준다.

```java
public enum Style { BOLD, ITALIC, UNDERLINE }

public void applyStyles(Set<Style> styles) { ... }

text.applyStyles(EnumSet.of(Style.BOLD, Style.ITALIC));
```

### Enum에 값 응집시키기

Enum 상수는 필드와 메서드를 가질 수 있다.<br>
예를 들어 외부 시스템마다 같은 메시지 종류를 `"normal"`, `"NORMAL_MESSAGE"`, `"DEFAULT"`처럼 다른 코드로 보낸다면, 이 코드들을 각 상수에 모아 두고 변환 로직도 Enum 안에 둔다.

```java
public enum MessageType {
    NORMAL("normal", "NORMAL_MESSAGE", "DEFAULT"),
    KAKAO("KAKAO", "MOBILE");

    private final List<String> codes;

    MessageType(String... codes) {
        this.codes = List.of(codes);
    }

    public static MessageType fromCode(String code) {
        return Arrays.stream(values())
                .filter(type -> type.codes.contains(code))
                .findFirst()
                .orElseThrow(() -> new IllegalArgumentException("알 수 없는 코드: " + code));
    }
}
```

이렇게 하면 코드 문자열을 비교하는 `if` 분기가 여기저기 흩어지지 않는다.<br>
새 코드가 생기면 해당 상수의 생성자 인자만 늘리면 된다.

## EnumSet

`EnumSet`은 Enum 상수만 담는 `Set` 구현체다.<br>
특징은 다음과 같다.

- 내부를 <b>비트 벡터</b>로 구현해 시간 · 공간 효율이 매우 높다. 원소가 64개 이하면 `long` 변수 하나로 표현되어 비트 필드에 견줄 만한 성능을 낸다.
- 순회 순서는 Enum에 선언된 순서(`ordinal` 오름차순)다.
- `add`, `remove`, `contains`는 비트 연산 위주라 O(1)이다. 인자도 같은 타입의 `EnumSet`이면 `addAll`, `retainAll`, `removeAll`, `containsAll` 같은 집합 연산도 비트 연산 몇 번으로 끝난다.
- `null` 원소는 허용하지 않는다. `add(null)`은 `NullPointerException`을 던지지만, `contains(null)`과 `remove(null)`은 예외 없이 `false`를 돌려준다.
- 이터레이터는 <b>weakly consistent</b>다. 순회 중에 집합이 바뀌어도 `ConcurrentModificationException`을 던지지 않는다.
- 다른 컬렉션처럼 동기화되어 있지 않다. 여러 스레드가 함께 수정한다면 `Collections.synchronizedSet(EnumSet.noneOf(...))`으로 감싸는 등 별도 조치가 필요하다.

그래서 Enum 값의 집합을 다룰 때는 `HashSet` 대신 `EnumSet`을 쓰는 것이 기본이다.<br>
특히 한 번 만들어 두고 조회만 하는 집합이라면 동기화 걱정도 없어 그대로 쓰기 좋다.

### 클래스 구조

```java
public abstract class EnumSet<E extends Enum<E>> extends AbstractSet<E>
    implements Cloneable, java.io.Serializable
```

- `E extends Enum<E>`는 자바 제네릭의 <b>재귀적 타입 경계</b>다. 어떤 Enum 타입이든 올 수 있지만 Enum이 아닌 타입은 올 수 없다. 즉, 특정 Enum 타입만 담겠다는 제약이다.
- `extends AbstractSet<E>`: `AbstractSet`은 `Set<E>`을 구현한 골격 추상 클래스다. 집합이라면 타입과 관계없이 똑같이 동작해야 하는 `equals`, `hashCode`, `removeAll` 같은 메서드를 미리 구현해 둔다.
- `Cloneable`: `Object.clone()`으로 필드 단위 복제를 허용한다고 JVM에 알리는 마커 인터페이스다.
- `Serializable`: 인스턴스를 바이트 스트림으로 바꾸는 직렬화 · 역직렬화를 허용한다는 마커 인터페이스다.

상속 관계를 위에서부터 정리하면 다음과 같다.

| 단계 | 타입 | 역할 |
| --- | --- | --- |
| 인터페이스 | `Iterable<E>` → `Collection<E>` → `Set<E>` | 집합의 계약 |
| 추상 클래스 | `AbstractCollection<E>` → `AbstractSet<E>` | 공통 메서드 골격 구현 |
| 추상 클래스 | `EnumSet<E extends Enum<E>>` | 정적 팩토리 메서드와 공통 메타데이터(`elementType`, `universe`) 보관. 직렬화용 내부 클래스 `SerializationProxy`를 가진다 |
| 구현 클래스 (package-private) | `RegularEnumSet<E>` | 상수 64개 이하. `long` 하나로 표현 |
| 구현 클래스 (package-private) | `JumboEnumSet<E>` | 상수 64개 초과. `long[]` 배열로 표현 |

`EnumSet`은 추상 클래스라 `new`로 만들 수 없다.<br>
사용자는 항상 정적 팩토리 메서드를 호출하고, 어느 구현체가 나올지는 `EnumSet`이 상수 개수를 보고 정한다.

### 공통 필드

```java
final Class<E> elementType;
// EnumSet이 담을 수 있는 enum 타입의 Class 객체
// 예를 들어 EnumSet<Day>라면 Day.class가 들어간다.

/**
 * All of the values comprising T.  (Cached for performance.)
 */
final Enum<?>[] universe;
// 해당 enum에 선언된 모든 상수를 선언 순서대로 담아 둔 배열

private static Enum<?>[] ZERO_LENGTH_ENUM_ARRAY = new Enum<?>[0];
// SerializationProxy를 만들 때 빈 enum 배열이 필요하면
// 매번 새 빈 배열을 할당하지 않고 재사용하기 위한 상수 배열

EnumSet(Class<E> elementType, Enum<?>[] universe) {
    this.elementType = elementType;
    this.universe    = universe;
}
```

정리하면 `EnumSet`은 "어떤 Enum인가(`elementType`, 예: `Day.class`)"와 "그 Enum의 상수 전체(`universe`, 예: `[MON, TUE, …, SUN]`)"를 공통으로 들고 있다.<br>
실제로 어떤 상수가 들어 있는지는 하위 구현체의 비트 필드가 기록한다.

### 주요 메서드

가장 기본이 되는 것은 빈 집합을 만드는 `noneOf`다.<br>
다른 팩토리 메서드도 내부에서 먼저 `noneOf`로 빈 집합을 만든 뒤 원소를 채운다.

```java
public static <E extends Enum<E>> EnumSet<E> noneOf(Class<E> elementType) {
    Enum<?>[] universe = getUniverse(elementType);
    if (universe == null)
        throw new ClassCastException(elementType + " not an enum");

    if (universe.length <= 64)
        return new RegularEnumSet<>(elementType, universe);
    else
        return new JumboEnumSet<>(elementType, universe);
}
```

상수 개수가 64개 이하인지에 따라 구현체가 갈리는 것을 볼 수 있다.<br>
나머지 메서드는 역할별로 묶으면 다음과 같다.

| 분류 | 메서드 | 하는 일 |
| --- | --- | --- |
| 정적 팩토리 | `noneOf(Class)` | 빈 집합 |
|  | `allOf(Class)` | 모든 상수를 담은 집합 |
|  | `of(e1, e2, …)` | 지정한 상수들로 만든 집합 |
|  | `range(from, to)` | 선언 순서상 `from`부터 `to`까지(양 끝 포함) |
|  | `copyOf(Collection 또는 EnumSet)` | 다른 컬렉션을 복사 |
|  | `complementOf(EnumSet)` | 여집합 (지정한 집합에 없는 상수들) |
| 구현체가 채우는 내부 메서드 | `addAll()` · `addRange(from, to)` · `complement()` | 모든 비트 켜기 · 범위 비트 켜기 · 비트 뒤집기. `RegularEnumSet`과 `JumboEnumSet`이 각자 구현한다 |
| 공통 유틸리티 | `clone()` | 같은 내용의 새 집합 |
|  | `typeCheck(e)` | 원소가 `elementType`의 상수인지 검사 |
|  | `getUniverse(Class)` | Enum 상수 배열을 가져온다. JVM이 캐시한 배열을 공유한다 |
| 직렬화 | `writeReplace()` · `readObject()` · `SerializationProxy.readResolve()` | 구현체 대신 프록시를 직렬화하고, 역직렬화 때 다시 `EnumSet`을 만든다 |

직렬화를 프록시로 하는 이유는 `RegularEnumSet` · `JumboEnumSet` 같은 내부 구현체가 직렬화 형식에 드러나지 않게 하기 위해서다.<br>
그래서 나중에 구현이 바뀌어도 직렬화된 데이터와의 호환성이 유지된다.

## RegularEnumSet: long 하나로 집합 표현하기

`RegularEnumSet`은 상수가 64개 이하인 Enum을 위한 구현체다.<br>
핵심은 `long` 필드 하나뿐이다.

```java
private long elements = 0L;
```

`elements`의 k번째 비트가 1이면 `universe[k]`가 집합에 들어 있다는 뜻이다.<br>
상수의 `ordinal()`이 곧 비트 위치다.<br>
그래서 크기 · 비어 있는지 · 비우기 같은 연산이 모두 한 줄이다.

```java
public int size() {
    return Long.bitCount(elements); // 켜진 비트 수
}

public boolean isEmpty() {
    return elements == 0;
}

public void clear() {
    elements = 0;
}
```

`JumboEnumSet`도 원리는 같다.<br>
`long[] elements` 배열을 두고 `ordinal >>> 6`번째 `long`의 `ordinal % 64`번째 비트를 쓴다.

### 예제로 내부 동작 따라가기

다음 예제가 실행되는 동안 `universe`와 `elements`가 어떻게 변하는지 한 단계씩 본다.

```java
enum Role {
    GUEST,   // ordinal = 0
    USER,    // ordinal = 1
    MANAGER, // ordinal = 2
    ADMIN    // ordinal = 3
}

public class EnumSetTraceExample {
    public static void main(String[] args) {
        // 1) 빈 집합 생성
        EnumSet<Role> roles = EnumSet.noneOf(Role.class);

        // 2) 원소 추가
        roles.add(Role.USER);
        roles.add(Role.ADMIN);

        // 3) 포함 여부 확인
        boolean hasAdmin = roles.contains(Role.ADMIN);

        // 4) 여집합 생성
        EnumSet<Role> otherRoles = EnumSet.complementOf(roles);

        // 5) 순회하며 실제 객체 꺼내기
        for (Role r : roles) {
            System.out.println(r);
        }
    }
}
```

> <b>그림 보는 법</b> · 위 줄은 Enum 상수 배열 `universe`, 아래 줄은 그 상수가 집합에 있는지를 나타내는 `elements`의 비트다.<br>
> 비트 k는 `universe[k]` 바로 아래 칸에 맞춰 그렸다.<br>
> 파랑은 지금 만든 마스크나 이동 중인 값, 베이지는 비교 대상, 초록은 결과로 확정된 비트, 회색 점선과 취소선은 뒤집혀 사라진 비트다.<br>
> 굵은 화살표는 비트 위치로 `universe` 칸을 찾아가는 방향이다.

<b>Step 1 · 빈 집합 (</b><b>`noneOf`</b><b>)</b>

> `Role`의 상수는 4개(64개 이하) → `RegularEnumSet` 생성

`universe`에는 JVM이 `Role` 클래스를 로딩할 때 이미 만들어 둔 상수 배열 참조가 그대로 들어간다.<br>
아직 아무 원소도 없으므로 `elements`는 `0L`이다.

![](images/img-b1b71639.svg)

<b>Step 2 · USER 추가</b>

> 마스크 : `1L << USER.ordinal()` = `0b0010` → `elements |= 0b0010` → <b>0b0010</b>

`add(e)`는 `universe`를 건드리지 않는다.<br>
`e.ordinal()` 위치의 비트만 켠다.

![](images/img-db7d7cc7.svg)

<b>Step 3 · ADMIN 추가</b>

> 마스크 : `1L << ADMIN.ordinal()` = `0b1000` → `elements |= 0b1000` → <b>0b1010</b>

이제 1번 비트와 3번 비트만 켜져 있다.<br>
`universe`는 처음 그대로다.

![](images/img-6a2157f6.svg)

<b>Step 4 · ADMIN 포함 여부 확인</b>

> 비교 : `elements & 0b1000` = `0b1010 & 0b1000` = `0b1000` ≠ 0 → <b>true</b>

`universe` 배열을 돌며 하나씩 비교하지 않는다.<br>
마스크를 만들고 AND 한 번으로 끝난다.

![](images/img-c8c994f0.svg)

<b>Step 5 · 여집합 (</b><b>`complementOf`</b><b>)</b>

> `~0b1010` → 상위 비트 정리 `& (-1L >>> -4)` → <b>0b0101</b> (GUEST · MANAGER)

여기서 `universe.length`가 쓰인다.

1. `copyOf(roles)`로 `elements = 0b1010`인 복제본을 만든다.
2. `complement()`에서 `~elements`를 하면 64비트 전체가 뒤집혀 `0b1111…11110101`이 된다.
3. 존재하지 않는 상수 자리인 4번\~63번 비트까지 켜졌으므로 이를 꺼야 한다. 시프트 거리는 하위 6비트만 쓰므로 `-1L >>> -4`는 `-1L >>> 60`과 같고, 결과는 하위 4비트만 1인 `0b0000…1111`이다. 이 값과 AND 한다.
4. 결과 `otherRoles.elements`는 `0b0101`이다. 0번 `GUEST`와 2번 `MANAGER`만 켜진다.

![](images/img-249162c1.svg)

<b>Step 6 · 순회 (비트 → universe 인덱스)</b>

> 가장 낮은 켜진 비트 : bit 1 → `universe[1]` = <b>USER</b>, 다음 bit 3 → `universe[3]` = <b>ADMIN</b>

이터레이터(`EnumSetIterator`)는 생성될 때 `unseen = elements`(`0b1010`)를 복사해 둔다.

1. 첫 번째 `next()`
   1. 가장 낮은 켜진 비트를 뽑는다: `lastReturned = unseen & -unseen` = `0b0010`. 2의 보수에서 `-x`는 가장 낮은 1비트까지만 `x`와 같으므로, AND 하면 그 비트 하나만 남는다.
   2. `unseen`에서 뺀다: `unseen -= 0b0010` → `0b1000`
   3. 비트 위치를 인덱스로 바꾼다: `Long.numberOfTrailingZeros(0b0010)` = 1
   4. `universe[1]`, 즉 `Role.USER`를 돌려준다.
2. 두 번째 `next()`
   1. `0b1000 & -0b1000` = `0b1000`
   2. `unseen`은 `0`이 된다.
   3. `Long.numberOfTrailingZeros(0b1000)` = 3
   4. `universe[3]`, 즉 `Role.ADMIN`을 돌려준다.
3. 다음 `hasNext()`는 `unseen == 0`이라 `false`가 되고 반복이 끝난다.

![](images/img-11140751.svg)

<b>배열 변화 한눈에 보기</b>

![](images/img-41d2de4b.svg)

### 여러 EnumSet은 universe를 공유한다

같은 Enum으로 `EnumSet`을 여러 개 만들어도 공통 메타데이터(`universe`, `elementType`)는 하나를 함께 쓰고, 개별 데이터(`elements`)만 인스턴스마다 따로 가진다.<br>
리플렉션으로 내부 필드를 꺼내 확인할 수 있다.

```java
import java.lang.reflect.Field;
import java.util.EnumSet;

enum Role {
    GUEST,   // ordinal = 0
    USER,    // ordinal = 1
    MANAGER, // ordinal = 2
    ADMIN    // ordinal = 3
}

public class EnumSetMemorySharingExample {
    public static void main(String[] args) throws Exception {
        // 1. 두 개의 독립된 EnumSet 인스턴스 생성
        EnumSet<Role> setA = EnumSet.of(Role.USER);
        EnumSet<Role> setB = EnumSet.of(Role.ADMIN);

        // 2. 각 집합 수정 (서로 영향을 주지 않음)
        setA.add(Role.MANAGER);
        System.out.println("setA 원소: " + setA); // [USER, MANAGER]
        System.out.println("setB 원소: " + setB); // [ADMIN]

        // 3. 리플렉션으로 내부 필드(universe, elements) 실제 메모리 참조 비교
        Field universeField = EnumSet.class.getDeclaredField("universe");
        universeField.setAccessible(true);

        Object[] universeA = (Object[]) universeField.get(setA);
        Object[] universeB = (Object[]) universeField.get(setB);

        // RegularEnumSet 내부의 elements 필드 조회
        Field elementsField = setA.getClass().getDeclaredField("elements");
        elementsField.setAccessible(true);

        long elementsA = (long) elementsField.get(setA);
        long elementsB = (long) elementsField.get(setB);

        System.out.println("\n--- 내부 메모리 상태 검증 ---");
        System.out.println("setA == setB (인스턴스 자체): " + (setA == setB));
        System.out.println("universeA == universeB (배열 주소 공유): " + (universeA == universeB));
        System.out.println("setA.elements (2진수): " + Long.toBinaryString(elementsA));
        System.out.println("setB.elements (2진수): " + Long.toBinaryString(elementsB));
    }
}
```

```txt
setA 원소: [USER, MANAGER]
setB 원소: [ADMIN]

--- 내부 메모리 상태 검증 ---
setA == setB (인스턴스 자체): false
universeA == universeB (배열 주소 공유): true
setA.elements (2진수): 110
setB.elements (2진수): 1000
```

인스턴스는 다르지만 `universe` 배열은 같은 주소를 가리킨다.<br>
그래서 `EnumSet`을 많이 만들어도 인스턴스마다 늘어나는 메모리는 사실상 `long` 하나뿐이다.

JDK 16부터는 `java.base` 모듈의 내부 필드에 대한 리플렉션 접근이 기본으로 막혀 있다.<br>
위 예제를 그대로 실행하면 `setAccessible(true)`에서 `InaccessibleObjectException`이 난다.<br>
확인해 보려면 `--add-opens java.base/java.util=ALL-UNNAMED` 옵션을 붙여 실행한다.

## EnumMap

`EnumMap`은 키가 Enum인 `Map` 구현체다.

- <b>키</b>: 반드시 한 Enum 타입의 상수(예: `Role.ADMIN`, `OrderStatus.PAID`)만 넣을 수 있다. `null` 키는 `NullPointerException`을 던진다.
- <b>값</b>: `String`, `Integer`, `List`, 직접 만든 객체, 함수형 인터페이스 등 어떤 타입이든 넣을 수 있고 `null`도 허용한다.

해시 테이블이나 트리 대신 `ordinal()`을 인덱스로 쓰는 평평한 배열에 값을 바로 저장한다.<br>
그래서 해시 계산, 버킷 탐색, 충돌 처리, 리사이징이 전혀 없고 `put`, `get`, `remove`가 배열 인덱싱 수준의 O(1)이다.<br>
순회도 항상 키 Enum의 선언 순서대로 이루어진다.

### 클래스 구조

```java
public class EnumMap<K extends Enum<K>, V> extends AbstractMap<K, V>
    implements java.io.Serializable, Cloneable
```

- `K extends Enum<K>`: 키 타입은 반드시 특정 Enum 타입이다. 그래서 해시 함수 없이 `ordinal()`을 인덱스로 믿고 쓸 수 있다.
- `extends AbstractMap<K, V>`: `EnumSet`이 `AbstractSet`을 상속하듯, `equals`, `hashCode`, `isEmpty`, `toString` 같은 공통 맵 동작을 골격 클래스에서 물려받는다.
- `Serializable`, `Cloneable`: 직렬화와 복제를 지원한다. `clone()`은 <b>얕은 복제</b>라서 키와 값 객체 자체는 복사하지 않는다. 또 `EnumSet`과 달리 `EnumMap`은 추상 클래스가 아닌 단일 구체 클래스다. 그래서 하위 구현체나 직렬화 프록시 없이 자기 `writeObject` · `readObject`로 직접 직렬화한다.

### 내부 필드

`EnumMap`의 상태는 필드 4개가 전부다.

```java
private final Class<K> keyType;        // 키로 쓰이는 enum의 Class 객체 (예: Role.class)
private transient K[] keyUniverse;     // 키 enum의 모든 상수 배열 (공유 캐시)
private transient Object[] vals;       // 실제 값을 저장하는 배열 (길이는 keyUniverse.length)
private transient int size = 0;        // 현재 맵에 들어 있는 엔트리 개수
```

- <b>공유 영역</b> (`keyType`, `keyUniverse`): `EnumSet`의 `universe`와 마찬가지로, `EnumMap<Role, String>`을 여러 개 만들어도 `keyUniverse`는 새로 복제하지 않고 JVM이 캐시한 상수 배열 참조를 함께 쓴다. `Role.class`도 당연히 하나다.
- <b>독립 영역</b> (`vals`, `size`): 인스턴스마다 `new Object[keyUniverse.length]` 크기의 배열을 따로 할당받는다. 예를 들어 `mapA`의 `vals`가 `["손님", null, "매니저", null]`이고 `mapB`의 `vals`가 `[null, "일반", null, "관리자"]`여도, 두 맵의 `keyUniverse`는 같은 `[GUEST, USER, MANAGER, ADMIN]` 배열을 가리킨다.

### null 값과 비어 있는 칸 구분하기

`EnumMap`에서 가장 특이한 설계는 이 부분이다.<br>
값에 `null`을 허용하므로 `map.put(Role.USER, null)`이 가능하다.

그런데 `vals`는 `Object[]`라서 아무것도 넣지 않은 칸도 `null`이다.<br>
이대로면 "키가 없다"와 "키는 있는데 값이 `null`이다"를 구분할 수 없다.<br>
그래서 `EnumMap`은 내부에 <b>센티넬(sentinel) 객체</b> `NULL`을 하나 두고, 사용자가 넣은 `null`은 이 객체로 바꿔 저장한다.

```java
private static final Object NULL = new Object() {
    public int hashCode() { return 0; }
    public String toString() { return "java.util.EnumMap.NULL"; }
};

private Object maskNull(Object value) {
    return (value == null ? NULL : value);
}

private V unmaskNull(Object value) {
    return (V) (value == NULL ? null : value);
}
```

- 배열 칸이 진짜 `null`이면: 그 키가 맵에 없다(`containsKey == false`).
- 배열 칸에 `NULL` 센티넬이 있으면: 키는 맵에 있고 매핑된 값이 `null`이다(`containsKey == true`, `get == null`).

### 주요 메서드 동작

<b>생성자</b>

```java
public EnumMap(Class<K> keyType) {
    this.keyType = keyType;
    keyUniverse = getKeyUniverse(keyType);
    vals = new Object[keyUniverse.length];
}
```

생성할 때 `keyType`을 명시적으로 받아야 맵이 비어 있어도 `vals` 배열의 길이를 정할 수 있다.<br>
그래서 `new EnumMap<>(Role.class)`처럼 `Class`를 넘긴다.<br>
`EnumMap(Map<K, ? extends V>)` 생성자는 인자가 `EnumMap`이면 그 `keyType`을 그대로 쓰고, 일반 `Map`이면 첫 번째 키에서 타입을 알아낸다.<br>
일반 `Map`이 비어 있으면 타입을 알 수 없어 `IllegalArgumentException`을 던진다.

<b>저장: </b><b>`put(K key, V value)`</b>

```java
public V put(K key, V value) {
    typeCheck(key);

    int index = key.ordinal();
    Object oldValue = vals[index];
    vals[index] = maskNull(value);
    if (oldValue == null)
        size++;
    return unmaskNull(oldValue);
}
```

1. `typeCheck(key)`로 키가 `null`인지, `keyType`과 같은 타입인지 검사한다.
2. `key.ordinal()`로 배열 인덱스를 바로 얻는다. 해시 계산이나 버킷 탐색이 없다.
3. 원래 칸이 비어 있었다면(`oldValue == null`) 새 엔트리이므로 `size++` 한다.
4. 값은 `maskNull`로 감싸 저장하고, 이전 값은 `unmaskNull`로 풀어 돌려준다.

<b>조회: </b><b>`get`</b><b> · </b><b>`containsKey`</b>

```java
public V get(Object key) {
    return (isValidKey(key) ?
            unmaskNull(vals[((Enum<?>) key).ordinal()]) : null);
}

public boolean containsKey(Object key) {
    return isValidKey(key) && vals[((Enum<?>) key).ordinal()] != null;
}
```

`isValidKey(key)`가 `false`면(`null`이거나 다른 타입이면) 예외 없이 `null` · `false`를 돌려준다.<br>
유효한 키면 `vals[key.ordinal()]`를 한 번 읽는 것으로 끝난다.

<b>삭제: </b><b>`remove(Object key)`</b>

```java
public V remove(Object key) {
    if (!isValidKey(key))
        return null;
    int index = ((Enum<?>) key).ordinal();
    Object oldValue = vals[index];
    vals[index] = null;
    if (oldValue != null)
        size--;
    return unmaskNull(oldValue);
}
```

칸을 진짜 `null`로 비우고, 원래 값이 있었으면 `size--` 한다.

<b>순회: </b><b>`entrySet()`</b><b> · </b><b>`keySet()`</b><b> · </b><b>`values()`</b>

`vals`를 인덱스 `0`부터 `keyUniverse.length - 1`까지 차례로 훑으며 `vals[i] != null`인 칸만 돌려준다.<br>
그래서 항상 키 Enum의 선언 순서(`ordinal` 오름차순)로 순회한다.<br>
이터레이터는 `EnumSet`처럼 weakly consistent라 순회 중 맵이 바뀌어도 `ConcurrentModificationException`을 던지지 않는다.

### 예제로 vals 배열 따라가기

리플렉션으로 `vals` 배열을 직접 찍어 보면서 단계별 변화를 확인한다.<br>
앞의 `EnumSet` 예제처럼 JDK 16 이상에서는 `--add-opens java.base/java.util=ALL-UNNAMED`를 붙여 실행한다.

```java
import java.lang.reflect.Field;
import java.util.EnumMap;

enum Role {
    GUEST,   // ordinal = 0
    USER,    // ordinal = 1
    MANAGER, // ordinal = 2
    ADMIN    // ordinal = 3
}

public class EnumMapValsTraceExample {

    private static final String[] NAMES = {"GUEST(0)", "USER(1)", "MANAGER(2)", "ADMIN(3)"};

    public static void main(String[] args) throws Exception {
        EnumMap<Role, String> map = new EnumMap<>(Role.class);
        printVals("1. 초기 생성 (new EnumMap)", map);

        // 2. 일반 값 put
        map.put(Role.USER, "일반 사용자");
        map.put(Role.ADMIN, "시스템 관리자");
        printVals("2. USER, ADMIN 일반 값 put 후", map);

        // 3. null 값 put (비어 있는 칸이 아니라 NULL 마커가 들어감)
        map.put(Role.MANAGER, null);
        printVals("3. MANAGER에 null 값 put 후", map);

        // 4. get과 containsKey 비교
        System.out.println("\n[조회 결과]");
        System.out.println("get(USER)         = " + map.get(Role.USER)
                + ", containsKey(USER)    = " + map.containsKey(Role.USER));
        System.out.println("get(MANAGER)      = " + map.get(Role.MANAGER)
                + ", containsKey(MANAGER) = " + map.containsKey(Role.MANAGER));
        System.out.println("get(GUEST)        = " + map.get(Role.GUEST)
                + ", containsKey(GUEST)   = " + map.containsKey(Role.GUEST));

        // 5. 순회 (ordinal 0 -> 3 순서, vals[i] != null 인 항목만 순회)
        System.out.println("\n[순회 결과 (선언 순서)]");
        map.forEach((k, v) -> System.out.println("  " + k + " -> " + v));

        // 6. 기존 값 덮어쓰기 (size 변화 없음)
        map.put(Role.USER, "정회원");
        printVals("4. USER 값 덮어쓰기 후 (size 유지)", map);

        // 7. remove (실제 null로 되돌리고 size 감소)
        map.remove(Role.MANAGER);
        map.remove(Role.USER);
        printVals("5. MANAGER, USER remove 후", map);
    }

    private static void printVals(String step, EnumMap<Role, String> map) throws Exception {
        Field valsField = EnumMap.class.getDeclaredField("vals");
        valsField.setAccessible(true);
        Object[] vals = (Object[]) valsField.get(map);

        System.out.println("\n=== " + step + " | size = " + map.size() + " ===");
        for (int i = 0; i < vals.length; i++) {
            Object raw = vals[i];
            String desc;
            if (raw == null) {
                desc = "null (미등록)";
            } else if (raw.toString().equals("java.util.EnumMap.NULL")) {
                desc = "EnumMap.NULL 센티넬 (등록됨, 값은 null)";
            } else {
                desc = "\"" + raw + "\"";
            }
            System.out.println("  vals[" + i + "] " + NAMES[i] + " : " + desc);
        }
    }
}
```

> <b>그림 보는 법</b> · 위 줄은 공유되는 키 배열 `keyUniverse`, 아래 줄은 이 맵만의 값 배열 `vals`다.<br>
> 같은 인덱스끼리 키와 값이 짝을 이룬다.<br>
> 아주 연한 회색 칸은 진짜 `null`(미등록), 초록은 새로 저장된 값, 베이지는 `NULL` 센티넬, 파랑은 덮어쓴 값, 회색 점선과 취소선은 삭제되어 진짜 `null`로 비워진 칸이다.

<b>Step 1 · 빈 맵</b>

> `new EnumMap<>(Role.class)` → `vals = new Object[4]`, size 0

![](images/img-98dc73a7.svg)

<b>Step 2 · USER · ADMIN 저장</b>

> `vals[1]` = "일반 사용자", `vals[3]` = "시스템 관리자" → 빈 칸을 채웠으므로 <b>size 2</b>

![](images/img-263cb43d.svg)

<b>Step 3 · MANAGER에 null 저장</b>

> `maskNull(null)` → `vals[2]` = `NULL` 센티넬 → 칸이 채워졌으므로 <b>size 3</b>

이 시점의 조회 결과는 다음과 같다.

- `get(MANAGER)`는 `unmaskNull`을 거쳐 `null`이지만, `vals[2] != null`이므로 `containsKey(MANAGER)`는 `true`다.
- 아예 넣지 않은 `GUEST`는 `vals[0]`이 진짜 `null`이라 `containsKey(GUEST)`가 `false`다.
- 순회하면 `vals[0]`부터 차례로 보므로 `USER` → `MANAGER` → `ADMIN` 순서로 나온다.

![](images/img-8293a58b.svg)

<b>Step 4 · USER 값 덮어쓰기</b>

> `vals[1]` : "일반 사용자" → "정회원" · 원래 값이 있던 칸이라 <b>size 3 그대로</b>

![](images/img-96b874d1.svg)

<b>Step 5 · MANAGER · USER 삭제</b>

> `vals[2]`, `vals[1]`을 진짜 `null`로 비움 → 값이 있던 칸이라 각각 `size--` → <b>size 1</b>

![](images/img-78d0dbbb.svg)

<b>배열 변화 한눈에 보기</b>

![](images/img-77fc63f9.svg)

정리하면 `size`는 빈 칸을 채울 때만 늘고, 진짜 `null`로 비울 때만 준다.<br>
이미 값이 있는 칸을 덮어쓸 때는 변하지 않는다.

## 언제 무엇을 쓸까

|  | `EnumSet` | `EnumMap` |
| --- | --- | --- |
| 대신하는 것 | Enum을 담은 `HashSet`, 비트 필드 | Enum을 키로 쓴 `HashMap` |
| 내부 구조 | 비트 벡터 (`long` 하나 또는 `long[]`) | `ordinal`을 인덱스로 쓰는 `Object[]` |
| 공유하는 것 | `elementType`, `universe` | `keyType`, `keyUniverse` |
| 인스턴스마다 가지는 것 | `elements` | `vals`, `size` |
| `null` | 원소로 불가 | 키는 불가, 값은 가능 (`NULL` 센티넬) |
| 순회 순서 | 선언 순서 | 키의 선언 순서 |
| 만드는 방법 | 정적 팩토리 (`noneOf`, `of`, …) | 생성자 (`new EnumMap<>(Role.class)`) |

Enum 값의 집합이 필요하면 `EnumSet`, Enum별로 값을 매핑해야 하면 `EnumMap`을 기본으로 고른다.<br>
둘 다 순서가 보장되고 해시 기반 컬렉션보다 빠르고 작다.<br>
대신 동기화되어 있지 않다는 점은 같으므로, 여러 스레드가 수정한다면 `Collections.synchronizedSet` · `Collections.synchronizedMap`으로 감싸야 한다.
