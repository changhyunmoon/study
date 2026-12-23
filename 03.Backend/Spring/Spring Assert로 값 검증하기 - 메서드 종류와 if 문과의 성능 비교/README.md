# Spring Assert로 값 검증하기: 메서드 종류와 if 문과의 성능 비교

## 검증 코드가 반복될 때

메서드에 들어온 값이 올바른지 확인하는 코드는 보통 `if` 문으로 쓴다.

```java
if (user == null) {
    throw new IllegalArgumentException("사용자 정보가 존재하지 않는다");
}
```

한 번이면 문제없지만, 검증할 값이 늘어날수록 같은 모양의 세 줄이 계속 쌓인다.<br>
정작 중요한 로직은 그 아래로 밀려난다.

Spring의 `Assert`(`org.springframework.util.Assert`)는 이 과정을 메서드 호출 한 줄로 줄여 준다.<br>
인수를 검증하고, 조건에 맞지 않으면 예외를 던진다.

```java
Assert.notNull(user, "사용자 정보가 존재하지 않는다");
```

이름이 비슷한 자바의 `assert` 키워드와는 다르다.<br>
`assert` 키워드는 JVM을 `-ea` 옵션으로 실행해야 동작하지만, Spring의 `Assert`는 일반 메서드라서 항상 실행된다.

## 메서드 종류

모든 메서드는 조건을 만족하면 아무 일도 하지 않고, 만족하지 않으면 예외를 던진다.

| 메서드 | 통과 조건 |
| --- | --- |
| `isNull` | 값이 null이다 |
| `notNull` | 값이 null이 아니다 |
| `hasLength` | 문자열이 null이 아니고 빈 문자열(`""`)도 아니다 |
| `hasText` | 문자열이 null이 아니고, 공백이 아닌 문자가 하나 이상 있다 |
| `doesNotContain` | 문자열 안에 지정한 부분 문자열이 없다 |
| `notEmpty` | 배열 · 컬렉션 · Map이 null이 아니고 요소가 하나 이상 있다 |
| `noNullElements` | 배열 · 컬렉션 안에 null 요소가 없다 |
| `isTrue` | 조건식이 참이다 |
| `state` | 조건식이 참이다 (실패하면 `IllegalStateException`) |

헷갈리기 쉬운 것은 다음과 같다.

- <b>hasLength와 hasText</b> : 공백만 있는 `"   "`은 `hasLength`는 통과하지만 `hasText`는 통과하지 못한다. 사용자 입력을 검사할 때는 보통 `hasText`가 맞다.
- <b>notNull과 notEmpty</b> : 객체 하나가 있는지 볼 때는 `notNull`을 쓴다. `notEmpty`는 배열 · 컬렉션 · Map 전용이다.
- <b>isTrue와 state</b> : 둘 다 조건식을 받지만 예외가 다르다. 넘어온 인수가 잘못됐으면 `isTrue`(`IllegalArgumentException`)를, 객체의 현재 상태가 그 동작을 할 수 없는 상태이면 `state`(`IllegalStateException`)를 쓴다.

표에서 `state`를 뺀 나머지는 모두 `IllegalArgumentException`을 던진다.

## 프로젝트 공통 규칙으로 쓰기

`Assert`는 단순히 `if` 문을 줄이는 역할만 하는 것이 아니다.<br>
프로젝트 규칙을 적용하고 공통 코드를 재사용한다는 데 더 큰 의미가 있다.

값을 검증하는 방법은 여러 형태로 만들 수 있고, 던질 수 있는 예외도 다양하다.<br>
개발자마다 다르게 쓰면 같은 상황에서도 예외가 제각각이 된다.<br>
그래서 프로젝트를 하다 보면 검증 방법을 통합하거나 예외의 사용을 제한할 필요가 생긴다.

이때 `Assert`를 상속한 프로젝트 전용 클래스를 두면 된다.

```java
public abstract class MchAssert extends Assert {

    // 프로젝트 규칙에 맞는 검증을 추가한다
    public static void positive(long value, String message) {
        if (value <= 0) {
            throw new IllegalArgumentException(message);
        }
    }
}
```

`Assert`의 static 메서드를 그대로 물려받으므로 `MchAssert.notNull(...)`처럼 기존 검증도 같은 이름으로 쓸 수 있다.<br>
여기에 프로젝트에만 필요한 검증을 더하고, 필요하면 프로젝트 공통 예외를 던지게 만든다.

복잡한 기술이 필요하지 않고 누구나 쉽게 쓸 수 있다.<br>
그래서 초기 공통 개발 때 꼭 고려할 만한 항목이다.

## Assert는 if 문보다 느릴까

`if` 문으로 직접 검사하면 될 것을 메서드를 한 번 거쳐서 검사하니, 그만큼 느려지는 것은 아닌지 궁금할 수 있다.<br>
실무에서 여기저기 써도 괜찮은지 직접 측정해 봤다.

### 무엇을 측정할까

`Assert.notNull`도 내부를 보면 결국 `if` 문으로 null인지 확인하고 예외를 던진다.<br>
그래서 검사 자체뿐 아니라 메시지를 만드는 비용과 예외가 발생할 때의 비용도 같이 봐야 한다.<br>
실험은 세 가지로 나눴다.

1. 검사 자체 : `if` 문 vs `Assert` + 고정 메시지
2. 메시지 생성 : 문자열 조합 vs 람다
3. 검사 실패 : 예외가 발생했을 때

### 테스트 코드

환경은 Java 25, spring-core 6.2.19이다.<br>
비교한 코드만 간략하게 보면 다음과 같다.

```java
// 1. if 문
if (user == null) {
    throw new IllegalArgumentException("사용자 없음");
}

// 1. Assert + 고정 메시지
Assert.notNull(user, "사용자 없음");

// 2. Assert + 문자열 조합
Assert.notNull(user, "사용자 없음 id: " + i);

// 2. Assert + 람다
Assert.notNull(user, () -> "사용자 없음 id: " + id);

// 3. 실패해서 예외 발생
try {
    Assert.notNull(null, "사용자 없음");
} catch (IllegalArgumentException e) {
    sink += e.getMessage().length();
}
```

각 코드를 여러 번 반복한 시간을 재고, 반복 횟수로 나눠 1회당 시간을 구했다.<br>
검사를 통과하는 경우는 1,000만 번, 예외가 발생하는 경우는 10만 번 반복했다.

```java
long start = System.nanoTime();
experiment.run(count);
long elapsed = System.nanoTime() - start;
// 1회당 시간 = elapsed / count
```

이것을 총 5회차 돌리고 1회차는 결과에서 뺐다.<br>
자바는 자주 실행되는 코드를 실행 중에 최적화하기 때문에 처음에는 느리게 나온다.<br>
실제로 `if` 문도 1회차에는 2.23ns였는데 2회차에는 1.12ns로 줄었다.

### 결과

2\~5회차의 결과이고, 단위는 1회당 ns(10억분의 1초)이다.

| 실험 | 평균 | 범위 |
| --- | --- | --- |
| 1. if 문 | 0.92 | 0.71 \~ 1.12 |
| 1. Assert + 고정 메시지 | 1.18 | 0.74 \~ 1.83 |
| 2. Assert + 문자열 조합 | <b>19.25</b> | 18.29 \~ 20.36 |
| 2. Assert + 람다 | 1.52 | 0.97 \~ 1.82 |
| 3. 실패해서 예외 발생 | <b>916.18</b> | 823.03 \~ 1,049.58 |

<b>검사 자체는 차이가 거의 없다.</b> `if` 문과 `Assert`의 차이는 평균 0.26ns였다.<br>
같은 `if` 문도 회차에 따라 0.4ns 정도 흔들리므로, `Assert`가 더 느리다고 말하기는 어렵다.

<b>차이는 메시지에서 났다.</b> 문자열을 조합하면 고정 메시지보다 약 18ns, 16배 정도 느렸다.<br>
검사를 통과하면 메시지는 쓰이지도 않는데, `Assert`를 호출하기 전에 문자열부터 매번 만들기 때문이다.<br>
람다로 바꾸면 검사에 실패했을 때만 문자열을 만들어 이 비용이 거의 사라진다.

<b>가장 비싼 것은 예외였다.</b> 통과할 때보다 약 800배 느렸다.<br>
예외 객체를 만들 때 호출 경로(스택 트레이스)를 모으는 비용이 큰 것으로 보인다.<br>
다만 이것은 예외를 던지는 비용이므로 `if` 문에서 예외를 던져도 마찬가지다.

이 테스트는 `System.nanoTime()`으로 간단하게 측정한 것이라 1\~2ns 정도의 차이는 정확하다고 볼 수 없다.<br>
더 정확하게 재려면 JMH라는 벤치마크 도구를 써야 한다.<br>
그래도 `Assert`를 써도 되는지 판단하기에는 충분하다.

## 실무에서 쓰는 기준

배수로 보면 커 보이지만 실제 시간은 아주 작다.<br>
DB 조회 한 번을 1ms라고 가정하면, 문자열 조합에 더 드는 18ns는 그것의 약 5만분의 1이다.<br>
요청 하나에 `Assert`를 10번 써도 티가 나지 않는다.

- `Assert`는 성능 걱정 없이 써도 된다. `if` 문과 `Assert` 중 무엇을 쓸지는 가독성과 프로젝트 규칙으로 정한다.
- 메시지에 변수가 들어가고 아주 많이 반복되는 코드라면 람다를 쓴다.
- 예외는 정말 잘못된 상황에만 쓰고, 평범한 분기 처리는 `if` 문으로 한다.
