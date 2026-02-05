> 작성자: J129 박혜린  

## 1. "왜PostgreSQL인가?"

### 1.1 기술 선택의 배경

DB를 선정할 때 MySQL과 PostgreSQL을 비교했다. PostgreSQL이 제공하는 **JSONB, 네이티브 ENUM, 고급 집계 함수(DISTINCT ON, FILTER)** 등의 기능을 분석했을 때, AI 피드백을 구조화된 JSON으로 저장하고 복잡한 학습 통계를 집계해야 하는 우리 서비스의 데이터 특성에 적합하다고 판단했다.  

이 문서는 그 판단의 구체적 근거를 정리한 것이다.  

### 1.2 CS뽁뽁의 데이터 특성

CS뽁뽁은 사용자가 CS 개념을 **말로 설명**하고, AI가 그 답변을 **구조화된 JSON으로 분석**해주는 서비스다. 여기서 발생하는 데이터의 특성은 다음과 같다.

| 데이터 | 특성 |
|---|---|
| AI 피드백 결과 | 키워드 분석, 보완 피드백, 꼬리 질문 등 **구조화된 JSON** |
| 퀴즈 상태 | NOT_STARTED → IN_PROGRESS → COMPLETED → FAILED 같은 **열거형** |
| 학습 통계 | 카테고리별 이해도 점수, 풀이율 등 **복잡한 집계 쿼리** |
| 사용자 식별 | 소셜 로그인 연동을 위한 **UUID** |

이 네 가지 특성이 PostgreSQL을 선택하게 된 구체적 근거다. 하나씩 살펴보자.

---

## 2. JSONB: AI 피드백을 저장하는 가장 자연스러운 방법

### 2.1 AI 피드백의 구조

Gemini API가 반환하는 AI 피드백은 다음과 같은 구조를 가진다.

```json
{
  "includedKeywords": [
    { "keyword": "DNS", "isIncluded": true },
    { "keyword": "IP 주소", "isIncluded": false }
  ],
  "keywordsFeedback": "DNS 개념을 정확히 이해하고 설명했으나, IP 주소와의 관계 설명이 부족합니다.",
  "complementsFeedback": [
    { "title": "DNS 동작 과정 보완", "content": "재귀적 질의와 반복적 질의의 차이를..." },
    { "title": "실무 관점 추가", "content": "CDN과 DNS의 관계를 함께 설명하면..." }
  ],
  "followUpQuestions": [
    "DNS 캐싱은 어떤 계층에서 이루어지나요?",
    "DNS over HTTPS는 왜 등장했나요?",
    "로컬 DNS 서버와 권한 있는 DNS 서버의 차이는?"
  ]
}
```

이 데이터를 데이터베이스에 저장해야 한다. 선택지는 두 가지다.

### 2.2 선택지 비교: 정규화 vs JSONB

**방법 1: 정규화 (MySQL 친화적)**

```
tb_ai_feedback (feedback_id, solved_quiz_id, keywords_feedback)
tb_included_keyword (keyword_id, feedback_id, keyword, is_included)
tb_complement_feedback (complement_id, feedback_id, title, content)
tb_follow_up_question (question_id, feedback_id, question_text, order)
```

AI 피드백 하나를 저장하기 위해 **4개의 테이블**과 **다수의 INSERT 쿼리**가 필요하다. 조회할 때도 4번의 JOIN이 필요하다.

**방법 2: PostgreSQL JSONB**

```typescript
// tb-solved-quiz.entity.ts
@Column('jsonb', { name: 'ai_feedback', nullable: true })
aiFeedback: unknown;
```

단일 컬럼에 구조화된 데이터를 **그대로** 저장한다. INSERT 한 번, SELECT 한 번이면 끝난다.  

- 정규화된 구조는 추후에 "사용자들이 많이 놓치는 핵심 키워드 Top 10"과 같은 전역적인 통계 쿼리를 실행할 때 유리하다.  
- 하지만 짧은 프로젝트 기간 내에 서비스의 초기로 해당 기능까지 확장은 할 수 없었고, AI 피드백의 응답 구조가 빈번하게 변경될 수 있는데 JSONB는 스키마 변경 없이도 유연하게 대응이 가능하다.  
- CS 뽁뽁은 특정 키워드를 검색하는 빈도보다 사용자가 자신의 전체 피드백을 조회하는 경우가 훨씬 많기 때문에 단일 조회가 성능의 핵심인 상황이었다. 이러한 상황이라면 JSONB를 선택하며 조인 오버헤드를 제거하는 것이 최적의 선택이라고 판단했다.  

### 2.3 MySQL의 JSON은 왜 부족한가

MySQL 5.7부터 JSON 타입을 지원한다. 그러면 MySQL의 JSON으로도 충분하지 않을까?

| 기능 | PostgreSQL JSONB | MySQL JSON |
|---|---|---|
| 저장 형식 | **바이너리** (파싱 완료 상태로 저장) | **텍스트** (조회할 때마다 파싱) |
| 인덱싱 | GIN 인덱스로 내부 키/값 검색 가능 | 가상 컬럼(Virtual Column) 생성 후 인덱스 필요 |
| 부분 업데이트 | 지원 (jsonb_set) | MySQL 8.0에서 부분 지원 |
| 연산자 | `@>`, `?`, `?|`, `?&` 등 풍부한 JSON 연산자 | `->`, `->>` 정도 |

핵심 차이는 **바이너리 저장**이다. JSONB는 데이터를 파싱된 바이너리 형태로 저장하기 때문에, 조회할 때마다 JSON 문자열을 파싱하는 오버헤드가 없다. AI 피드백처럼 **쓰기는 한 번, 읽기는 여러 번**인 데이터에 최적화된 방식이다.

### 2.4 우리 코드에서의 활용

```typescript
// feedback.service.ts - AI 피드백 저장
await this.solvedQuizRepository.updateAiFeedback(solvedQuizId, aiFeedback);

// tb-solved-quiz.repository.ts - 단일 컬럼 업데이트
async updateAiFeedback(
  solvedQuizId: number,
  aiFeedback: Record<string, unknown>,
): Promise<boolean> {
  const result = await this.repository.update(
    { solvedQuizId },
    { aiFeedback },  // JSONB 컬럼에 객체 그대로 저장
  );
  return result.affected > 0;
}
```

만약 정규화했다면, 키워드 배열을 순회하며 각각 INSERT하고, 보완 피드백도 순회하며 INSERT하고, 꼬리 질문도 순회하며 INSERT해야 했다. 트랜잭션 범위도 넓어지고, 코드 복잡도도 올라간다.

---

## 3. 네이티브 ENUM: 상태 관리의 타입 안전성

### 3.1 우리 서비스의 열거형 데이터

CS뽁뽁에는 상태를 관리해야 하는 컬럼이 많다.

```typescript
// 풀이 상태: 시작 전 → 진행 중 → 완료 / 실패
export enum SolvedState {
  NOT_STARTED = 'NOT_STARTED',
  IN_PROGRESS = 'IN_PROGRESS',
  COMPLETED = 'COMPLETED',
  FAILED = 'FAILED',
}

// 이해도 수준
export enum ComprehensionLevel {
  HIGH = 'HIGH',
  NORMAL = 'NORMAL',
  LOW = 'LOW',
}

// 중요도
export enum Importance {
  HIGH = 'HIGH',
  NORMAL = 'NORMAL',
  LOW = 'LOW',
}

// 난이도
export enum DifficultyLevel {
  HARD = '상',
  MEDIUM = '중',
  EASY = '하',
}

// 소셜 로그인 제공자
export enum Provider {
  KAKAO = 'KAKAO',
  NAVER = 'NAVER',
  GOOGLE = 'GOOGLE',
  GUEST = 'GUEST',
}
```

5개의 ENUM, 총 19개의 상수 값이 서비스 전반에 걸쳐 사용된다.

### 3.2 PostgreSQL vs MySQL의 ENUM 처리

**PostgreSQL: 네이티브 ENUM 타입**

```sql
CREATE TYPE "public"."tb_solved_quiz_solved_state_enum"
  AS ENUM('NOT_STARTED', 'IN_PROGRESS', 'COMPLETED', 'FAILED');

ALTER TABLE tb_solved_quiz
  ADD COLUMN solved_state tb_solved_quiz_solved_state_enum
  NOT NULL DEFAULT 'NOT_STARTED';
```

- 데이터베이스 레벨에서 **허용되지 않은 값의 삽입을 차단**한다.
- 내부적으로 **정수로 저장**되어 VARCHAR보다 공간 효율적이다.
- 새로운 값 추가 시 `ALTER TYPE ... ADD VALUE`로 간단히 확장할 수 있다.

**MySQL: ENUM은 있지만 구현 방식이 다르다**

MySQL에도 ENUM이 존재하지만, **컬럼 정의에 직접 값을 나열**하는 방식이다.

```sql
ALTER TABLE tb_solved_quiz
  ADD COLUMN solved_state ENUM('NOT_STARTED', 'IN_PROGRESS', 'COMPLETED', 'FAILED')
  NOT NULL DEFAULT 'NOT_STARTED';
```

문제는 **값을 추가하거나 변경할 때 테이블 전체를 재구성(ALTER TABLE)해야 한다**는 것이다. MySQL의 ENUM은 컬럼 메타데이터에 종속되어 있어서, 값을 변경하면 해당 컬럼의 스키마가 바뀌고, 대량의 데이터가 있는 테이블에서는 락(Lock)이 발생할 수 있다.

PostgreSQL의 ENUM은 **독립적인 타입 객체**로 존재하므로, 값을 추가할 때 테이블 락이 없다.

> MySQL ENUM의 테이블 락 문제는 8.0 이상에서 어느정도 해결된 문제? 
- MySQL 8.0 이상에서는 `Instant ADD COLUMN` 기능을 통해 ENUM 값 추가 시의 락 문제가 개선되었다. 그럼에도 불구하고 PostgreSQL의 ENUM이 '독립적인 타입 객체'라는 점이 큰 장점이라고 판단했다.  
- PostgreSQL은 한 번 정의한 ENUM 타입을 여러 테이블의 컬럼에서 공유할 수 있습니다. 예를 들어 DifficultyLevel 타입을 퀴즈 테이블과 학습 리포트 테이블 모두에서 동일하게 참조하므로 데이터 정합성 관리가 훨씬 용이하다.  
- 시스템 전반에서 쓰이는 공통 상태 값을 데이터베이스 레벨에서 하나의 객체로 관리함으로써, 애플리케이션의 enum 정의와 DB 스키마 간의 일관성을 더 견고하게 유지할 수 있다고 판단했다.  

### 3.3 TypeORM에서의 활용

```typescript
// tb-solved-quiz.entity.ts
@Column({
  name: 'solved_state',
  type: 'enum',
  enum: SolvedState,
  nullable: false,
  default: SolvedState.NOT_STARTED,
})
solvedState: SolvedState;
```

TypeORM이 PostgreSQL의 네이티브 ENUM 타입을 자동으로 생성해주기 때문에, TypeScript의 enum 정의만으로 **애플리케이션 레벨과 데이터베이스 레벨 양쪽에서 타입 안전성**이 보장된다.

---

## 4. 고급 집계 쿼리: 학습 리포트의 핵심

### 4.1 학습 리포트가 필요로 하는 쿼리

사용자의 학습 리포트 페이지에서는 **카테고리별 이해도 통계**를 보여준다. 이 통계를 계산하는 쿼리는 다음 조건을 만족해야 한다.

1. 같은 퀴즈를 여러 번 풀었다면 **가장 최근 풀이만** 집계한다
2. 완료된 풀이(`COMPLETED`)만 대상으로 한다
3. 카테고리별로 이해도(HIGH/NORMAL/LOW)의 **가중 평균 점수**를 계산한다

### 4.2 PostgreSQL로 작성한 쿼리

```typescript
// tb-solved-quiz.repository.ts
async getComprehensionStatistics(userId: number): Promise<ComprehensionStatistics[]> {
  const query = `
    WITH latest_solves AS (
      SELECT DISTINCT ON (main_quiz_id)
            main_quiz_id,
            solved_quiz_id,
            comprehension_level
      FROM tb_solved_quiz
      WHERE user_id = $1
        AND solved_state = 'COMPLETED'
        AND comprehension_level IS NOT NULL
      ORDER BY main_quiz_id, created_at DESC
    )
    SELECT
        COALESCE(tqc.name, '기타') AS category,
        COUNT(ls.solved_quiz_id)::INTEGER AS "totalSolved",
        COUNT(*) FILTER (WHERE ls.comprehension_level = 'HIGH')::INTEGER AS "high",
        COUNT(*) FILTER (WHERE ls.comprehension_level = 'NORMAL')::INTEGER AS "normal",
        COUNT(*) FILTER (WHERE ls.comprehension_level = 'LOW')::INTEGER AS "low",
        ROUND(
            (
              COUNT(*) FILTER (WHERE ls.comprehension_level = 'HIGH')::INTEGER * 5.0 +
              COUNT(*) FILTER (WHERE ls.comprehension_level = 'NORMAL')::INTEGER * 3.0 +
              COUNT(*) FILTER (WHERE ls.comprehension_level = 'LOW')::INTEGER * 1.0
            ) / NULLIF(COUNT(ls.solved_quiz_id)::INTEGER, 0),
            2
        )::FLOAT AS "comprehensionScore"
    FROM tb_main_quiz tmq
    INNER JOIN tb_quiz_category tqc
        ON tmq.quiz_category_id = tqc.quiz_category_id
    INNER JOIN latest_solves ls
        ON tmq.main_quiz_id = ls.main_quiz_id
    GROUP BY tqc.name
    ORDER BY "comprehensionScore" DESC NULLS LAST
  `;

  const rawResults = await this.dataSource.query(query, [userId]);
  return z.array(ComprehensionStatisticsSchema).parse(rawResults);
}
```

### 4.3 PostgreSQL 전용 문법 3가지

이 쿼리에는 **MySQL에서 직접 사용할 수 없는 PostgreSQL 전용 문법**이 3가지 포함되어 있다.

#### (1) `DISTINCT ON` — 그룹 내 최신 행 추출

```sql
SELECT DISTINCT ON (main_quiz_id)
       main_quiz_id, solved_quiz_id, comprehension_level
FROM tb_solved_quiz
WHERE user_id = $1 AND solved_state = 'COMPLETED'
ORDER BY main_quiz_id, created_at DESC
```

`DISTINCT ON (main_quiz_id)`는 **각 main_quiz_id 그룹에서 첫 번째 행만** 가져온다. `ORDER BY created_at DESC`와 결합하면, 각 퀴즈의 **가장 최근 풀이**를 한 줄의 SQL로 추출한다.

**MySQL에서 같은 결과를 얻으려면:**

```sql
SELECT sq.*
FROM tb_solved_quiz sq
INNER JOIN (
    SELECT main_quiz_id, MAX(created_at) AS max_created_at
    FROM tb_solved_quiz
    WHERE user_id = ? AND solved_state = 'COMPLETED'
    GROUP BY main_quiz_id
) latest ON sq.main_quiz_id = latest.main_quiz_id
        AND sq.created_at = latest.max_created_at
WHERE sq.user_id = ?
```

서브쿼리와 셀프 조인이 필요하다. 가독성이 떨어지고, `created_at`이 중복되는 경우에도 안전하지 않다.

#### (2) `COUNT(*) FILTER (WHERE ...)` — 조건부 집계

```sql
COUNT(*) FILTER (WHERE ls.comprehension_level = 'HIGH')::INTEGER AS "high",
COUNT(*) FILTER (WHERE ls.comprehension_level = 'NORMAL')::INTEGER AS "normal",
COUNT(*) FILTER (WHERE ls.comprehension_level = 'LOW')::INTEGER AS "low",
```

SQL 표준(SQL:2003)에 포함된 `FILTER` 절이다. 하나의 GROUP BY 안에서 **서로 다른 조건의 집계를 동시에** 수행한다.

**MySQL에서 같은 결과를 얻으려면:**

```sql
SUM(CASE WHEN ls.comprehension_level = 'HIGH' THEN 1 ELSE 0 END) AS high,
SUM(CASE WHEN ls.comprehension_level = 'NORMAL' THEN 1 ELSE 0 END) AS normal,
SUM(CASE WHEN ls.comprehension_level = 'LOW' THEN 1 ELSE 0 END) AS low,
```

`CASE WHEN` 패턴으로 우회 가능하지만, 의도가 덜 명확하고 코드가 장황해진다.

#### (3) `::` 타입 캐스팅

```sql
COUNT(ls.solved_quiz_id)::INTEGER AS "totalSolved"
ROUND(...)::FLOAT AS "comprehensionScore"
```

PostgreSQL의 `::` 문법은 타입 캐스팅을 간결하게 표현한다. MySQL에서는 `CAST(... AS SIGNED)`처럼 작성해야 하며, FLOAT으로의 캐스팅은 `CAST(... AS DECIMAL(10,2))`처럼 정밀도를 명시해야 한다.

### 4.4 중요도별 퀴즈 조회에서도 `DISTINCT ON` 활용

```typescript
// tb-solved-quiz.repository.ts
async getImportanceByUserId(userId: number): Promise<SolvedQuiz[]> {
  return this.repository
    .createQueryBuilder('sq')
    .innerJoinAndSelect('sq.mainQuiz', 'mq')
    .innerJoinAndSelect('mq.quizCategory', 'qc')
    .where('sq.user_id = :userId', { userId })
    .andWhere('sq.solved_state = :solvedState', {
      solvedState: SolvedState.COMPLETED,
    })
    .andWhere('sq.importance IS NOT NULL')
    .distinctOn(['sq.main_quiz_id'])
    .orderBy('sq.main_quiz_id')
    .addOrderBy('sq.created_at', 'DESC')
    .getMany();
}
```

TypeORM의 QueryBuilder에서도 `.distinctOn()`을 그대로 사용한다. 이 메서드는 **PostgreSQL 전용**이며, MySQL 드라이버에서는 지원되지 않는다.

---

## 5. 네이티브 UUID 타입

### 5.1 사용자 식별에 UUID가 필요한 이유

CS뽁뽁은 소셜 로그인(네이버, 카카오, 구글)과 게스트 모드를 지원한다. 게스트 사용자에게도 고유 식별자를 부여해야 했고, 외부에 노출되는 식별자로 auto-increment ID를 그대로 사용하면 **사용자 수가 추정 가능해지는 보안 이슈**가 있었다.

```typescript
// tb-user.entity.ts
@Column({ name: 'uuid', type: 'uuid', unique: true })
uuid: string;
```

### 5.2 PostgreSQL vs MySQL의 UUID 처리

| 항목 | PostgreSQL | MySQL |
|---|---|---|
| 타입 | **네이티브 UUID 타입** (16바이트 바이너리) | VARCHAR(36) 또는 BINARY(16) |
| 유효성 검증 | 삽입 시 자동으로 UUID 형식 검증 | 없음 (아무 문자열이나 들어갈 수 있음) |
| 인덱스 효율 | 16바이트 고정 크기로 B-tree 효율적 | VARCHAR(36)은 36바이트, BINARY(16)은 수동 변환 필요 |
| 생성 함수 | `gen_random_uuid()` 내장 | MySQL 8.0에서 `UUID()` 지원하지만 텍스트 반환 |

PostgreSQL은 UUID를 **일급 시민(first-class citizen)**으로 취급한다. 별도 변환 없이 UUID 타입의 컬럼에 값을 넣고 비교하면 된다.

---

## 6. 결론


| 기능 | 우리 서비스에서의 용도 | MySQL 대안 | 차이 |
|---|---|---|---|
| **JSONB** | AI 피드백 구조화 저장 | JSON 텍스트 또는 4개 테이블 정규화 | 바이너리 저장 + GIN 인덱스 가능 |
| **네이티브 ENUM** | 5개 상태/수준 관리 | 컬럼 종속 ENUM | 독립 타입 객체, ALTER TABLE 없이 확장 |
| **DISTINCT ON** | 최신 풀이 추출 (리포트, 중요도) | 서브쿼리 + 셀프 조인 | 한 줄 vs 8줄 |
| **FILTER 절** | 조건부 집계 (이해도 통계) | CASE WHEN + SUM | SQL 표준 준수, 의도 명확 |
| **UUID 타입** | 사용자 식별 | VARCHAR(36) | 네이티브 검증 + 16바이트 저장 |

**JSONB로 AI 피드백을 저장하고, DISTINCT ON으로 최신 풀이를 추출하고, FILTER로 조건부 집계를 수행하는 과정에서**, 초기 판단이 실제 개발에서도 유효했음을 확인했다.

물론 MySQL로도 구현 자체는 가능하다. 하지만 **4개 테이블로 정규화하거나, 서브쿼리로 우회하거나, CASE WHEN으로 대체하는 것은** "같은 결과를 낼 수 있다"는 것이지, "같은 비용으로 할 수 있다"는 것이 아니다. 코드 복잡도, 가독성, 유지보수 비용에서 차이가 난다.  
