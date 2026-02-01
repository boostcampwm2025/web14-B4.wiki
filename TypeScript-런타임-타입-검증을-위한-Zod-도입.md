# TypeScript 런타임 타입 검증을 위한 Zod 도입

> 활용한 템플릿은 [해당 문서](https://github.com/joelparkerhenderson/architecture-decision-record/tree/main/locales/en/templates/decision-record-template-by-michael-nygard)를 참고했습니다.

## Status
`Accepted`

## Context
- TypeScript를 사용한 NestJS 프로젝트 개발 중, DB 쿼리 결과에 대한 타입 불일치 문제가 발견되었다.
- 통계 API를 개발하는 과정에서 구현한 API의 Response 데이터를 확인하는데 다음과 같은 결과가 나타나는 것을 확인
<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/09281d54-80b6-430a-8978-89f6cfa87ee0" />

### 원인 분석
```ts
export class ComprehensionStatistics {
  category: string;
  totalSolved: number;
  high: number;
  normal: number;
  low: number;
  comprehensionScore: number;
}
```

```ts
async getComprehensionStatistics(): Promise<ComprehensionStatistics[]> {
  const rawResults = await this.dataSource.query(`SELECT ...`);
  return rawResults;  // 타입은 ComprehensionStatistics[]라고 했지만... 여기서부터 타입 불일치 발생(모두 문자열로 반환되는 현상)
}
```

- TypeScript가 `Promise<ComprehensionStatistics[]>`로 선언해도 실제 런타임에서는 검증하지 않음
- DB에서 `totalSolved: "123"` (문자열)이 와도 TypeScript는 이를 감지하지 못함
- 런타임에 타입 불일치가 발생하여 number 대신 string이 반환됨

결론적으로, 문제는 다음과 같이 정의할 수 있습니다.

- TypeScript가 Promise<ComprehensionStatistics[]>로 선언해도 실제 런타임에서는 검증하지 않음
- DB에서 totalSolved: "123" (문자열)이 와도 TypeScript는 이를 감지하지 못함
- 런타임에 타입 불일치가 발생하여 number 대신 string이 반환됨

## 문제 해결 과정

- TypeScript의 타입 시스템은 **컴파일 타임에만 존재**하며, 런타임에는 완전히 사라진다.
- 즉, 런타임에서는 타입 검증을 진행하지 않는다.

**TypeScript 실행 과정:**
```
TypeScript 코드 (.ts)
      ↓
컴파일/트랜스파일 (타입 체크!)
      ↓
JavaScript 코드 (.js) - 타입 정보 제거됨
      ↓
실행 (브라우저/Node.js) - 타입 검증 없음
```

- TypeScript는 정적 타입 검사기(static type checker)로서 컴파일 타임에만 동작
- 컴파일 후 생성된 JavaScript 코드에는 타입 정보가 포함되지 않음

➡️ 해결 방향성 : **외부 데이터(DB 쿼리, API 응답 등)에 대한 런타임 검증이 별도로 필요**

## Decision
- `Zod`를 도입하여 DB 로우 쿼리 결과에 대한 런타임 타입 검증을 수행한다.

### 고려한 대안

방식 | 장점 | 단점
-- | -- | --
class-validator | - NestJS와 통합 우수<br/>- Controller DTO 검증에 적합 | - 주 용도가 Controller DTO 검증<br/> - 비동기 검증으로 성능 저하<br/> - 루프 안에서 await 필요
Zod (결정) | - 간결한 스키마 정의<br/> - 동기 처리로 빠른 검증<br/> - 레포지토리/외부 API 검증에 적합<br/> - parse() 메서드로 간단한 사용 | - 추가 라이브러리 의존성


### 선택 이유

- Repository 계층에 적합: DB 쿼리 결과 검증이라는 사용 목적에 부합
- 성능: 동기 처리 방식으로 빠른 검증 가능
- 간결성: 스키마 정의와 타입 추론을 한 번에 처리
- 유지보수성: 타입 변경 시 스키마만 수정하면 됨


## Consequences
### Positive

- 런타임 타입 안정성 확보: DB에서 잘못된 타입이 반환되어도 즉시 감지
- 타입 정의와 검증 통합: z.infer로 TypeScript 타입 자동 생성
- 코드 간결성: 별도 타입 파일 없이 스키마에서 재사용 가능
- 명확한 에러 메시지: 어떤 필드가 잘못되었는지 상세하게 알 수 있음

### Negative

- 쿼리 작성 시 타입 명시 필요: PostgreSQL에서 타입 캐스팅(::INTEGER) 필요 -> 명시하지 않을 경우 기본적으로 문자열로 값이 넘어오면서 오류 발생
- 추가 의존성: 프로젝트에 Zod 라이브러리 추가

> 코드 예시

```ts
// 스키마 정의
const ComprehensionStatisticsSchema = z
  .object({
    category: z.string(),
    totalSolved: z.number().int().nonnegative(),
    high: z.number().int().nonnegative(),
    normal: z.number().int().nonnegative(),
    low: z.number().int().nonnegative(),
    comprehensionScore: z.number().min(0).max(5),
  })
  .strict();

// 타입 추론
export type ComprehensionStatistics = z.infer<typeof ComprehensionStatisticsSchema>;

// 사용
async getComprehensionStatistics(
  userId: number,
): Promise<ComprehensionStatistics[]> {
  const query = `...`;
  
  try {
    const rawResults = await this.dataSource.query(query, [userId]);
    return z.array(ComprehensionStatisticsSchema).parse(rawResults);
  } catch (error: unknown) {
    // 타입 검증 실패 처리
  }
}
```

## 추가 학습 사항

- PostgreSQL 타입 캐스팅: ::INTEGER, ::DECIMAL 등 간결한 문법 활용
- PostgreSQL 고급 기능: DISTINCT ON 등을 활용한 복잡한 통계 쿼리 최적화

## Notes

- TypeScript는 컴파일 타임 안정성을 제공하지만, 런타임 안정성은 개발자가 별도로 구현해야 함
- 외부 데이터 소스(DB, API, 파일 등)와의 경계에서는 항상 런타임 검증이 필요
- class-validator는 Controller 계층, Zod는 Repository/Service 계층에서 사용하는 것이 적합

## References

- [Zod 공식문서](https://zod.dev/)
- [자바스크립트의 런타임과 타입스크립트의 컴파일](https://young-taek.tistory.com/283)
- [TypeScript의 한계를 뛰어넘는 Zod, 런타임 안정성으로 가는 여정](https://medium.com/@1004wipi/typescript%EC%9D%98-%ED%95%9C%EA%B3%84%EB%A5%BC-%EB%9B%B0%EC%96%B4%EB%84%98%EB%8A%94-zod-%EB%9F%B0%ED%83%80%EC%9E%84-%EC%95%88%EC%A0%95%EC%84%B1%EC%9C%BC%EB%A1%9C-%EA%B0%80%EB%8A%94-%EC%97%AC%EC%A0%95-5d6954c444c2)
