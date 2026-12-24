# View와 CTE(WITH 절): 개념과 차이, 재귀 CTE, 뷰가 참조하는 컬럼 바꾸기

## 뷰란

같은 조인과 필터 조건을 여러 쿼리에서 반복해 쓰다 보면, 그 조회 로직에 이름을 붙여 테이블처럼 부르고 싶어진다.<br>
SQL에는 이를 위한 방법이 두 가지 있다.<br>
데이터베이스에 저장해 두고 여러 쿼리가 함께 쓰는 <b>뷰(View)</b>와, 쿼리 하나 안에서만 쓰는 <b>CTE</b>다.<br>
먼저 뷰부터 본다.

뷰는 테이블의 일부 컬럼이나 특정 조건으로 걸러낸 데이터만 보여 주는 <b>가상 테이블</b>이다.<br>
실제로 데이터를 저장하지 않는다.<br>
데이터베이스에는 조회 쿼리의 정의만 저장되고, 뷰를 조회할 때마다 그 정의를 기존 테이블에 실행해 결과를 돌려준다.

그래서 뷰를 쓰면 필요한 데이터 일부에만 집중할 수 있고, 복잡한 쿼리를 이름 하나로 간단하게 부를 수 있다.<br>
보안과 유지보수 면에서도 쓸모가 많다.

![](images/img-eb40e85d.png)

```sql
CREATE VIEW v_active_employee AS
SELECT e.emp_id, e.name, d.dept_name
FROM employee e
JOIN department d ON e.dept_id = d.dept_id
WHERE e.status = 'ACTIVE';

-- 테이블처럼 조회한다
SELECT * FROM v_active_employee WHERE dept_name = '개발';
```

## 뷰를 쓰는 것은 SQL을 직접 쓰는 것과 무엇이 다른가

뷰를 조회하는 것은 결국 뷰에 저장된 SQL을 실행하는 것이다.<br>
그러니 "SQL 문을 그대로 쓰는 것과 뷰를 쓰는 것 중 무엇이 더 이득인가"는 성능보다 <b>관리</b>의 문제에 가깝다.

### 뷰의 장점

- <b>간결성 · 가독성</b>: 복잡한 조인과 조건을 뷰 안에 감춰, 쓰는 쪽 쿼리가 단순하고 읽기 쉬워진다.
- <b>재사용성</b>: 한 번 만든 뷰를 다른 쿼리나 다른 뷰에서 다시 쓸 수 있어, 같은 로직을 여러 곳에 복사하지 않아도 된다.
- <b>통합성</b>: 여러 테이블에 흩어진 정보를 한 곳에 모아 보여 줄 수 있다.
- <b>유연성</b>: 같은 테이블을 목적에 따라 다른 모양(컬럼 조합, 필터)으로 보여 줄 수 있다.
- <b>보안</b>: 사용자에게 원본 테이블 대신 뷰에만 권한을 주면, 급여나 주민번호 같은 컬럼이나 특정 행을 숨길 수 있다.
- <b>유지보수성</b>: 테이블 구조가 바뀌어도 뷰 정의만 고쳐 같은 모양을 유지하면, 뷰를 쓰는 응용 프로그램은 고치지 않아도 된다.
- <b>표준화</b>: "활성 사용자", "이번 달 매출" 같은 정의를 뷰 하나로 정해 두면 팀 전체가 같은 기준으로 데이터를 본다.

뷰가 쿼리를 빠르게 만들어 주지는 않는다는 점에 주의한다.<br>
일반 뷰는 결과를 저장하지 않으므로, 옵티마이저는 뷰 정의를 본 쿼리에 풀어 넣어(view merging) 원래 SQL을 직접 쓴 것과 같은 실행 계획을 만든다.<br>
결과를 미리 계산해 디스크에 저장해 두어 조회가 빨라지는 것은 <b>구체화 뷰(Materialized View)</b>다.

### 뷰의 단점

- <b>성능 저하 가능성</b>: 뷰를 조회할 때마다 정의된 쿼리가 실행된다. 뷰가 복잡하거나 뷰 위에 뷰를 쌓으면, 실제로 필요하지 않은 조인까지 실행되거나 옵티마이저가 조건을 안쪽으로 밀어 넣지 못해 느려질 수 있다.
- <b>원본 구조 변경의 제약</b>: 뷰가 참조하는 테이블의 구조를 바꾸면 뷰도 함께 손봐야 한다. DBMS에 따라서는 뷰가 쓰는 컬럼을 아예 바꾸지 못하게 막는다 (글 끝의 PostgreSQL 사례).
- <b>제약 조건 · 인덱스를 따로 갖지 않는다</b>: 뷰에는 기본 키나 인덱스를 만들 수 없다. 뷰를 통해 데이터를 바꾸면 원본 테이블의 제약 조건이 적용되고, 뷰의 `WHERE` 조건을 벗어나는 값이 들어가지 않게 하려면 `WITH CHECK OPTION`을 따로 지정해야 한다.
- <b>수정 제한</b>: 모든 뷰를 통해 `INSERT` · `UPDATE` · `DELETE`를 할 수 있는 것은 아니다. 집계(`GROUP BY`), `DISTINCT`, `UNION` 등이 들어간 뷰는 결과 행이 원본의 어느 행인지 하나로 정해지지 않아 수정할 수 없다. PostgreSQL은 9.3부터 `FROM`에 테이블 하나만 있는 단순한 뷰를 자동으로 수정 가능하게 처리한다.

### 뷰의 성능은 조회 때마다 드는 비용으로 본다

뷰를 만드는 `CREATE VIEW` 자체는 정의만 저장하므로 가볍다.<br>
비용은 뷰를 <b>조회할 때마다</b> 든다.<br>
뷰를 자주 쓰거나 대용량 데이터를 다룰수록 이 비용이 커진다.

뷰는 내부에서 기본 테이블끼리 조인하는 경우가 많고, 조인은 데이터베이스 성능에 가장 크게 영향을 주는 작업 중 하나다.<br>
그래서 뷰를 많이 쓰는 쿼리는 실행 계획을 확인해, 조인 컬럼에 적절한 인덱스가 있는지 살펴야 한다.<br>
잘못된 조인이나 맞지 않는 인덱스는 뷰를 거치든 아니든 그대로 성능 저하로 이어진다.

일반 뷰는 원본 데이터가 바뀌어도 따로 갱신할 필요가 없다.<br>
조회할 때마다 원본을 읽으므로 항상 최신 데이터를 보여 준다.<br>
원본이 바뀔 때 갱신(refresh) 작업이 필요하고, 갱신 전까지 원본과 내용이 어긋날 수 있는 것은 결과를 저장해 두는 구체화 뷰 쪽이다.

## CTE란

뷰가 여러 쿼리에서 함께 쓰는 조회 로직에 이름을 붙인다면, CTE는 쿼리 하나 안의 중간 결과에 이름을 붙인다.<br>
쿼리가 복잡해지면 서브쿼리가 서브쿼리를 감싸고, 같은 서브쿼리가 여러 번 반복되기 시작한다.<br>
이런 쿼리는 안쪽부터 거꾸로 읽어야 해서 흐름을 따라가기 어렵다.

<b>CTE(Common Table Expression)</b>는 쿼리 안에서 쓸 <b>임시 결과 집합에 이름을 붙여 미리 정의</b>하는 기능이다.<br>
공통 테이블 표현식, 일반 테이블 표현식이라고도 부른다.<br>
`WITH` 절로 쿼리 맨 앞에서 한 번 정의하고, 뒤의 본 쿼리에서는 일반 테이블처럼 이름으로 여러 번 참조할 수 있다.

뽑아내고 싶은 중간 결과를 임시 테이블로 정의해 둔다고 생각하면 된다.<br>
그 덕에 복잡한 조인과 집계 로직을 단계별로 나눠 적을 수 있고, 위에서 아래로 읽히는 쿼리가 된다.

CTE는 두 종류로 나뉜다.

| 종류 | 하는 일 |
| --- | --- |
| 일반 CTE | 복잡한 쿼리를 단계별로 나눠 단순하게 만든다 |
| 재귀 CTE | CTE가 자기 자신을 참조하며 반복 실행된다. 조직도 · 카테고리 · 가계도 같은 <b>트리 구조(계층형) 데이터</b>를 조회할 때 많이 쓴다 |

## 기본 형식

CTE 여러 개를 쉼표로 이어 정의하고, 마지막 `SELECT`에서 정의한 임시 결과 집합을 조회한다.<br>
뒤에 정의한 CTE는 앞에서 정의한 CTE를 참조할 수 있다.

```sql
WITH
cte_name1 AS (
    subquery1
),
cte_name2 AS (
    subquery2          -- cte_name1을 참조해도 된다
)
SELECT *
FROM cte_name1, cte_name2;
```

예를 들어 "부서별 평균 급여보다 많이 받는 직원"을 구할 때, 부서별 평균을 먼저 CTE로 만들어 두면 본 쿼리가 단순해진다.

```sql
WITH dept_avg AS (
    SELECT dept_id, AVG(salary) AS avg_salary
    FROM employee
    GROUP BY dept_id
)
SELECT e.name, e.salary, d.avg_salary
FROM employee e
JOIN dept_avg d ON e.dept_id = d.dept_id
WHERE e.salary > d.avg_salary;
```

## 재귀 CTE

재귀 CTE는 `UNION ALL`로 이어진 두 부분으로 이뤄진다.

1. <b>앵커(anchor) 멤버</b>: 시작점이 되는 행을 만든다. 한 번만 실행된다.
2. <b>재귀 멤버</b>: CTE 자신을 참조해 바로 전 단계에서 나온 행으로 다음 행을 만든다.
3. 재귀 멤버가 더 이상 행을 만들지 못하면 반복이 끝나고, 지금까지 나온 모든 행이 결과가 된다.

가장 단순한 예는 1부터 10까지 숫자를 만드는 쿼리다.

```sql
WITH RECURSIVE numbers AS (
    SELECT 1 AS n          -- 앵커: 시작 숫자

    UNION ALL

    SELECT n + 1           -- 재귀: 다음 숫자
    FROM numbers
    WHERE n < 10           -- 이전 숫자가 10 미만일 때만 생성
)
SELECT *
FROM numbers
ORDER BY n;
```

재귀 멤버의 `WHERE n < 10`이 종료 조건이다.<br>
이 조건이 없거나 데이터에 순환(A의 부모가 B, B의 부모가 A)이 있으면 반복이 끝나지 않는다.<br>
그래서 DBMS마다 재귀 횟수 상한을 둔다.<br>
MySQL 8.0은 `cte_max_recursion_depth`(기본 1000)를 넘으면 오류를 낸다.

### 예시: 계층 데이터에서 세대 구하기

개체마다 `id`와 부모의 `parent_id`를 가진 테이블에서, 각 개체가 몇 세대인지 구해 보자.<br>
데이터의 관계를 그리면 다음과 같다.

```txt
1                  ← 1세대
├─ 2               ← 2세대
│  └─ 4            ← 3세대
│     └─ 6         ← 4세대
└─ 3               ← 2세대
   └─ 5            ← 3세대
```

부모가 없는 개체를 1세대로 두고(앵커), 이전 단계에서 찾은 개체를 부모로 가진 자식을 찾아 세대를 1씩 늘린다(재귀).

```sql
WITH RECURSIVE g AS (
    -- 앵커: 부모가 없는 개체를 1세대로 지정
    SELECT id, 1 AS g_level
    FROM ecoli_data
    WHERE parent_id IS NULL

    UNION ALL

    -- 재귀: 이전 세대의 자식 찾기
    SELECT child.id, parent.g_level + 1
    FROM ecoli_data child
    INNER JOIN g parent
        ON child.parent_id = parent.id
)
SELECT id, g_level
FROM g
ORDER BY g_level, id;
```

반복은 다음 순서로 진행된다.

| 단계 | 새로 나온 행 (id, g\_level) |
| --- | --- |
| 앵커 | (1, 1) |
| 재귀 1회 | (2, 2), (3, 2) |
| 재귀 2회 | (4, 3), (5, 3) |
| 재귀 3회 | (6, 4) |
| 재귀 4회 | 없음 → 종료 |

### DBMS별 문법 차이

`WITH RECURSIVE`는 표준 SQL 문법이고 MySQL 8.0 이상, PostgreSQL에서 그대로 쓴다.<br>
Oracle(11g R2 이상)과 SQL Server는 `RECURSIVE` 키워드 없이 `WITH`만 쓰고, 재귀 CTE의 컬럼 목록을 이름 뒤에 적어 준다.

```sql
-- Oracle
WITH g (id, g_level) AS (
    SELECT id, 1 FROM ecoli_data WHERE parent_id IS NULL
    UNION ALL
    SELECT c.id, p.g_level + 1
    FROM ecoli_data c JOIN g p ON c.parent_id = p.id
)
SELECT id, g_level FROM g ORDER BY g_level, id;
```

Oracle에는 계층 조회 전용 문법인 `START WITH ... CONNECT BY PRIOR`도 있어서, 기존 Oracle 코드에서는 재귀 CTE보다 이 문법을 더 자주 볼 수 있다.

## CTE와 View는 무엇이 다른가

지금까지 본 것처럼 CTE와 View는 "쿼리에 이름을 붙여 테이블처럼 쓴다"는 점이 같아서 자주 비교된다.<br>
가장 큰 차이는 <b>어디에 얼마나 오래 존재하느냐</b>다.

| 비교 | CTE | View |
| --- | --- | --- |
| 유효 범위 | 정의한 쿼리 하나 안. 쿼리가 실행되는 동안만 있고 끝나면 사라진다 | 데이터베이스에 객체로 저장된다. 지울 때까지 남는다 |
| 재사용 | 같은 쿼리 안에서만 여러 번 참조한다. 다른 쿼리에서 쓰려면 다시 정의해야 한다 | 한 번 만들면 다른 모든 쿼리에서 반복해 참조한다 |
| 만들 때 필요한 것 | 쿼리만 있으면 된다 | `CREATE VIEW` 권한, 스키마 변경 관리 |
| 재귀 | 가능 (재귀 CTE) | 뷰 정의 안에 재귀 CTE를 넣어야 한다 |
| 주된 쓰임 | 한 쿼리의 가독성, 계층 조회 | 자주 쓰는 조회 로직 공유, 컬럼 숨기기 같은 접근 제어 |

### 성능 관점

CTE도 View도 그 자체로 데이터를 저장해 두지 않는다.<br>
참조할 때마다 정의된 쿼리가 실행될 뿐, 이름을 붙였다고 빨라지지는 않는다.

CTE를 실제로 어떻게 처리할지는 DBMS 옵티마이저가 정한다.<br>
두 가지 방식이 있다.

- <b>인라인</b>: CTE를 본 쿼리에 풀어 넣어 서브쿼리를 직접 쓴 것과 같게 최적화한다. 본 쿼리의 조건이 CTE 안까지 밀려 들어가 인덱스를 쓸 수 있다.
- <b>실체화(materialize)</b>: CTE 결과를 임시 영역에 한 번 만들어 두고 재사용한다. 여러 번 참조하는 무거운 집계에는 이득이지만, 결과가 크면 임시 영역 비용이 들고 바깥 조건을 밀어 넣지 못한다.

PostgreSQL은 12부터 한 번만 참조하는 비재귀 CTE를 인라인하고, `AS MATERIALIZED` · `AS NOT MATERIALIZED`로 직접 정할 수 있다.<br>
Oracle은 옵티마이저가 인라인과 임시 테이블 변환 중에서 고르며, 여러 번 참조하는 CTE는 임시 테이블로 만드는 경우가 많다.<br>
그래서 CTE의 성능은 "항상 영향이 없다"가 아니라, 실행 계획을 보고 확인해야 한다.

재귀 CTE는 단계마다 조인을 반복하므로, 데이터가 크고 계층이 깊을수록 부담이 커진다.<br>
재귀 멤버의 조인 컬럼(위 예의 `parent_id`)에 인덱스가 있는지가 성능을 가른다.

View도 앞에서 본 것처럼 복잡하거나 중첩되면 성능에 영향을 준다.<br>
조회할 때마다 다시 계산하는 비용을 없애려면 CTE나 일반 뷰가 아니라 구체화 뷰를 쓴다.

정리하면, 한 쿼리 안에서만 쓰는 중간 결과나 계층 조회는 CTE로, 여러 쿼리가 함께 쓰는 조회 로직은 View로 둔다.

## PostgreSQL에서 뷰가 참조하는 컬럼의 형식 바꾸기

View는 데이터베이스에 객체로 남기 때문에, 쿼리와 함께 사라지는 CTE와 달리 원본 테이블을 바꿀 때 걸림돌이 되기도 한다.<br>
PostgreSQL에서 자주 겪는 경우를 본다.

### 뷰가 쓰는 컬럼은 형식을 바꿀 수 없다

PostgreSQL은 뷰가 읽는 컬럼의 데이터 형식 변경을 거부한다.<br>
`varchar(100)`을 `varchar(255)`로 늘리는 것처럼 기존 데이터에 아무 문제가 없는 변경도 마찬가지다.

```sql
ALTER TABLE vcenteralarm
    ALTER COLUMN vcenteralarmname TYPE varchar(255);
-- ERROR:  cannot alter type of a column used by a view or rule
-- DETAIL: rule _RETURN on view v_alarm depends on column "vcenteralarmname"
```

### 이유: 뷰는 저장된 쿼리 문자열이 아니다

PostgreSQL에서 뷰는 SQL 문자열 그대로 저장되지 않는다.<br>
뷰를 만들 때 쿼리를 파싱해 <b>재작성 규칙(rewrite rule, </b><b>`_RETURN`</b><b>)</b>으로 저장하고, 이 규칙은 어느 테이블의 어느 컬럼을 어떤 형식으로 읽는지 기록한다.<br>
데이터베이스는 뷰와 컬럼 사이의 의존 관계도 <b>컬럼 단위로</b> 추적한다 (`pg_depend`).

컬럼의 형식을 바꾸면 이 규칙은 더 이상 존재하지 않는 모양의 컬럼을 설명하게 된다.<br>
그래서 PostgreSQL은 변경을 거부한다.<br>
같은 이유로 뷰를 `SELECT *`로 만들어도 생성 시점의 컬럼 목록으로 펼쳐 저장되므로, 나중에 테이블에 추가한 컬럼은 뷰에 나타나지 않는다.

### 해결: 한 트랜잭션 안에서 뷰 삭제 → 형식 변경 → 뷰 재생성

유일한 방법은 해당 컬럼을 읽는 뷰를 모두 지우고, 형식을 바꾼 뒤, 뷰를 다시 만드는 것이다.<br>
PostgreSQL은 DDL도 트랜잭션 안에서 실행되므로 세 단계를 하나의 트랜잭션으로 묶는다.<br>
중간에 실패하면 전부 롤백되고, 다른 세션은 뷰가 사라진 순간을 보지 못한다.

1. 컬럼에 의존하는 뷰를 찾는다.
2. 지우기 전에 뷰 정의를 저장해 둔다.
3. 트랜잭션 안에서 삭제 → 변경 → 재생성한다.

```sql
-- 1. 이 컬럼을 쓰는 뷰 찾기
SELECT DISTINCT view_schema, view_name
FROM information_schema.view_column_usage
WHERE table_name = 'vcenteralarm'
  AND column_name = 'vcenteralarmname';

-- 2. 뷰 정의 백업
SELECT pg_get_viewdef('v_alarm'::regclass, true);

-- 3. 한 트랜잭션으로 적용
BEGIN;
DROP VIEW v_alarm;
ALTER TABLE vcenteralarm
    ALTER COLUMN vcenteralarmname TYPE varchar(255);
CREATE VIEW v_alarm AS
    ...;                      -- 2에서 백업한 정의
COMMIT;
```

적용할 때 주의할 점이 있다.

- 뷰 위에 다른 뷰가 쌓여 있으면 그 뷰도 같이 지웠다가 다시 만들어야 한다. `DROP VIEW ... CASCADE`는 의존하는 뷰까지 조용히 지우므로, 무엇이 지워지는지 먼저 확인한다.
- 뷰를 지우면 뷰에 준 권한(`GRANT`)과 코멘트도 사라진다. 재생성한 뒤 다시 부여한다.
- `ALTER TABLE`은 테이블에 가장 강한 잠금(ACCESS EXCLUSIVE)을 건다. 트랜잭션이 끝날 때까지 그 테이블을 읽는 쿼리도 기다리므로, 사용량이 적은 시간에 적용한다.
