# ERD 설계

<img width="1482" alt="cs뽁뽁-ERD" src="https://github.com/user-attachments/assets/daad9404-6ae5-49f6-9db8-2f94c79db41c" />


# 1. 명명 규칙 (Naming Convention)
## 1.1 기본 키(Primary Key) 정책
<ul>
<li><strong>모든 테이블의 PK는 <code>id</code>로 통일</strong></li>
<li>일관성 있는 식별자 관리를 위해 통일된 필드명 사용</li>
<li>예시: <code>USER_ID</code>, <code>QUIZ_CATEGORY_ID</code>, <code>MAIN_QUIZ_ID</code></li>
</ul>


## 1.2 테이블 명명 규칙
<ul>
<li><strong>테이블명: <code>UPPER_SNAKE_CASE</code></strong>, 테이블명은 테이블의 약자인 <strong><code>TB_</code></strong>로 시작한다.</li>
<li>예시:
<ul>
<li><code>TB_USER</code></li>
<li><code>TB_MAIN_QUIZ</code></li>
</ul>
</li>
</ul>
<hr>

# 2. 도메인 설계 구조
## 테이블 개요

### 전체 테이블 목록

| 번호 | 테이블명 | 설명 | 주요 용도 |
|------|----------|------|----------|
| 1 | TB_MAIN_QUIZ | 메인 퀴즈 | 말하기 퀴즈 문제 관리 |
| 2 | TB_QUIZ_CATEGORY | 퀴즈 카테고리 | 말하기 퀴즈 카테고리 |
| 3 | TB_MULTIPLE_CHOICE | 객관식 퀴즈 | 객관식 문제 |
| 4 | TB_MULTIPLE_CHOICE_OPTION | 객관식 선택지 | 객관식 문제의 보기 |
| 5 | TB_QUIZ_KEYWORDS | 퀴즈 키워드 | 핵심 개념 키워드 |
| 6 | TB_CHECKLIST_ITEM | 체크리스트 항목 | 퀴즈 체크리스트 문항 |
| 7 | TB_USER | 사용자 | 사용자 정보 관리 |
| 8 | TB_SOLVED_QUIZ | 해결한 퀴즈 | 사용자 퀴즈 풀이 기록 |
| 9 | TB_USER_CHECKLIST_PROGRESS | 사용자 체크 진행상황 | 체크리스트 완료 현황 |

### 테이블 분류

#### 퀴즈 관련 테이블
- TB_MAIN_QUIZ (메인 퀴즈)
- TB_QUIZ_CATEGORY (카테고리)
- TB_MULTIPLE_CHOICE (객관식)
- TB_MULTIPLE_CHOICE_OPTION (객관식 선택지)
- TB_QUIZ_KEYWORDS (키워드)
- TB_CHECKLIST_ITEM (체크리스트)

#### 사용자 관련 테이블
- TB_USER (사용자)
- TB_SOLVED_QUIZ (풀이 기록)
- TB_USER_CHECKLIST_PROGRESS (체크리스트 진행)


# 3. 설계 고민과정 및 결정사항
## 3.1 퀴즈 카테고리 관련 테이블 분리 vs Enum 컬럼 사용

구분 | 테이블 분리 | Enum 사용
-- | -- | --
장점 | • 재배포 불필요<br>• 유연한 확장성 | • JOIN 불필요<br>• 성능 우수
단점 | • JOIN 오버헤드 | • 카테고리 변경 시 재배포 필요<br>• 확장성 제한

### 결론
- 카테고리 목록의 변경이 자주 있고, 재배포 및 확장성을 고려하여 테이블을 분리하는 방식으로 설계

## 3.2 tb_solved_quiz 테이블에 solvedState 컬럼 추가
- 관련 내용은 [해당문서](https://github.com/boostcampwm2025/web14-B4/wiki/tb_solved_quiz-%ED%85%8C%EC%9D%B4%EB%B8%94%EC%97%90-solvedState-%EC%BB%AC%EB%9F%BC-%EC%B6%94%EA%B0%80)를 참고해주세요.

## 3.3 테이블 분리 근거

### TB_QUIZ_KEYWORDS 분리
**분리한 이유**  
- AI가 사용자 답변에서 키워드 언급 여부를 피드백하는 흐름에서, 키워드마다 개념 설명(`DESCRIPTION`)이 필요했으나 퀴즈 테이블에 컬럼을 추가하면 퀴즈 원본 행을 직접 수정해야 함  
- 동일한 키워드(예: `스레드`)가 여러 퀴즈에 중복 저장되는 비효율 발생  
- 키워드 수정 시 해당 키워드를 참조하는 모든 퀴즈 행을 찾아 수정해야 하는 문제  

**`TB_MAIN_QUIZ` ←(1:N)→ `TB_QUIZ_KEYWORDS`**

키워드 테이블을 분리해 키워드별 개념 설명을 독립적으로 관리하고, 키워드 수정이 퀴즈 원본에 영향을 주지 않는 구조로 변경  

---

### TB_CHECKLIST_ITEM / TB_USER_CHECKLIST_PROGRESS 분리

**분리한 이유**  
- 체크리스트 항목이 늘어날 때마다 `CHECKLIST_N`, `CHECKLIST_N_CHECKED` 컬럼이 계속 추가되는 비효율적인 구조가 될 것  
- 풀이 기록 1개에 체크리스트 항목 여러 개가 대응되는 1:N 관계임에도 하나의 테이블에 저장  
- AI 피드백 페이지에서 체크 현황만 표시하면 되는데, `SPEECH_TEXT`, `AI_FEEDBACK` 등 풀이 기록 전체를 함께 조회해야함  

**`TB_MAIN_QUIZ ←(1:N)→ TB_CHECKLIST_ITEM ←(1:N)→ TB_USER_CHECKLIST_PROGRESS`**

- `TB_CHECKLIST_ITEM`: 퀴즈별 체크리스트 항목 정의
- `TB_USER_CHECKLIST_PROGRESS`: 사용자별 항목 체크 상태
- 체크리스트 항목(`TB_CHECKLIST_ITEM`)과 체크 상태(`TB_USER_CHECKLIST_PROGRESS`)를 분리해 항목 추가·변경이 풀이 기록에 영향을 주지 않고, 체크 현황만 독립적으로 조회할 수 있는 구조로 관리  