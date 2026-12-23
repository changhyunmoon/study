# QueryDSL Projection: 조회 결과를 DTO로 받는 fields와 bean 방식

## Projection이 필요한 이유

Projection은 쿼리 결과를 DTO, Bean, Map 같은 특정한 데이터 구조에 매핑해서 반환하는 방법이다.

Spring Data JPA의 기본 조회 메서드는 엔티티를 통째로 반환한다.<br>
하지만 화면이나 API에 필요한 값은 엔티티의 일부 컬럼이거나, 여러 테이블을 조인한 결과인 경우가 많다.

QueryDSL은 `select` 절에서 필요한 컬럼만 고르고, 그 결과를 바로 DTO로 받을 수 있게 해 준다.<br>
쓰지 않는 컬럼을 읽지 않아도 되고, 조회 후 엔티티를 DTO로 옮기는 코드도 줄어든다.

이 글에서는 팀과 팀원을 조인해 아래 DTO로 받는 예시를 쓴다.

```java
public class TeamMemberDto {
    private Long teamId;
    private String teamName;
    private Integer trophyCount;
    private Long memberId;
    private String memberName;
    private Integer memberAge;

    public TeamMemberDto() {
    }
}
```

## Projections.fields: 필드에 직접 주입

`Projections.fields(DTO.class, ...)`는 DTO의 필드에 직접 접근해 값을 넣는다.

```java
public List<TeamMemberDto> findTeamMember() {
    return queryFactory
        .select(Projections.fields(TeamMemberDto.class,
            team.id.as("teamId"),
            team.name.as("teamName"),
            team.trophyCount,
            member.id.as("memberId"),
            member.name.as("memberName"),
            member.age.as("memberAge")
        ))
        .from(team)
        .leftJoin(member).on(team.id.eq(member.teamId))
        .fetch();
}
```

동작 순서는 단순하다.

1. 기본 생성자로 DTO 인스턴스를 만든다.
2. 컬럼 이름(또는 `as`로 붙인 별칭)과 이름이 같은 필드를 찾는다.
3. 리플렉션으로 그 필드에 값을 넣는다.

이 방식의 특징은 다음과 같다.

- <b>세터가 필요 없다.</b> 리플렉션으로 필드에 직접 넣기 때문이다.
- <b>기본 생성자가 필요하다.</b> 인스턴스를 먼저 만들고 값을 채우는 방식이기 때문이다.
- <b>private 필드에도 값이 들어간다.</b> QueryDSL이 내부에서 `setAccessible(true)`로 접근 제한을 풀기 때문에 필드를 `public`이나 `protected`로 열 필요가 없다.

대신 클래스가 공개하지 않은 필드를 외부에서 바꾸는 셈이라, 캡슐화를 우회한다는 단점이 있다.<br>
세터에 넣어 둔 검증이나 변환 로직도 거치지 않는다.

`final` 필드가 있는 불변 DTO에는 맞지 않는다.<br>
`private final int age = 5`처럼 상수로 초기화한 필드는 값을 넣어도 읽을 때 원래 값이 나오고, `record`의 필드는 리플렉션으로 바꿀 수 없다.<br>
불변 DTO라면 뒤에서 볼 생성자 방식을 쓴다.

## Projections.bean: 세터로 주입

`Projections.bean(DTO.class, ...)`은 세터 메서드를 호출해 값을 넣는다.<br>
쿼리 모양은 `fields`와 같고 메서드 이름만 다르다.

```java
public List<TeamMemberDto> findTeamMember() {
    return queryFactory
        .select(Projections.bean(TeamMemberDto.class,
            team.id.as("teamId"),
            team.name.as("teamName"),
            team.trophyCount,
            member.id.as("memberId"),
            member.name.as("memberName"),
            member.age.as("memberAge")
        ))
        .from(team)
        .leftJoin(member).on(team.id.eq(member.teamId))
        .fetch();
}
```

- <b>필드를 private로 유지하면서 공개된 메서드로만 값을 넣는다.</b> 클래스가 정한 통로를 쓰므로 `fields`보다 캡슐화를 지키기 좋다.
- <b>기본 생성자와 세터가 모두 필요하다.</b> 세터가 없거나 만들고 싶지 않은 DTO에는 쓸 수 없다.
- <b>약간의 성능 오버헤드가 있을 수 있다.</b> 필드마다 세터를 호출하기 때문이다. 다만 DB 조회 시간에 비하면 작아서 선택 기준이 될 정도는 아니다.

세터를 열어 두면 조회 후에 누구나 값을 바꿀 수 있다는 점도 함께 고려해야 한다.

## 두 방식에서 함께 주의할 점

### 이름이 다르면 조용히 비어 있다

두 방식 모두 <b>이름</b>으로 값을 짝짓는다.<br>
엔티티의 필드 이름과 DTO의 필드 이름이 다르면 `as`로 별칭을 맞춰야 한다.

예시에서 `team.id.as("teamId")`는 별칭이 필요하지만, `team.trophyCount`는 이름이 같아서 그대로 쓴다.

별칭을 빠뜨리거나 오타를 내도 예외가 나지 않는다.<br>
짝을 찾지 못한 값은 버려지고 해당 필드는 비어 있는 채로 반환된다.<br>
`bean`에서 세터가 없는 경우도 마찬가지다.<br>
결과에 이유 없이 `null`이 보이면 이름부터 확인한다.

반대로 이름은 같은데 타입이 맞지 않으면 `IllegalArgumentException`이 발생한다.

### 조회한 값이 null이면 주입을 건너뛴다

예시는 `leftJoin`이라 팀원이 없는 팀도 조회된다.<br>
이때 `memberId`, `memberName`, `memberAge`는 `null`이다.

QueryDSL은 `null`인 값을 넣지 않고 건너뛴다.<br>
필드가 `int` 같은 기본형이면 `null` 대신 `0`이 남아서, 나이가 0인지 값이 없는 것인지 구분할 수 없다.<br>
외부 조인 결과를 받는 필드는 `Integer`, `Long` 같은 래퍼 타입으로 선언한다.

## 어떤 방식을 고를까

QueryDSL에는 두 방식 외에 생성자로 값을 넣는 방법도 있다.

| 방식 | 값을 넣는 방법 | DTO에 필요한 것 | 짝짓는 기준 |
| --- | --- | --- | --- |
| `Projections.fields` | 필드에 직접 | 기본 생성자 | 이름 |
| `Projections.bean` | 세터 호출 | 기본 생성자, 세터 | 이름 |
| `Projections.constructor` | 생성자 호출 | 인자 순서와 타입이 맞는 생성자 | 순서와 타입 |
| `@QueryProjection` | 생성자 호출 | 애너테이션을 붙인 생성자 | 순서와 타입 (컴파일 시점에 확인) |

- 세터 없이 간단하게 받고 싶으면 `fields`를 쓴다.
- 이미 세터가 있는 DTO이거나 세터의 로직을 거쳐야 하면 `bean`을 쓴다.
- `final` 필드나 `record`로 만든 불변 DTO면 `constructor`나 `@QueryProjection`을 쓴다.

`@QueryProjection`은 잘못된 인자를 컴파일 시점에 잡아 주는 대신, DTO가 QueryDSL에 의존하게 된다.
