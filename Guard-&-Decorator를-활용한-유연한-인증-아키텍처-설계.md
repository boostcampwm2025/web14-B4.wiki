> 작성자 : J129_박혜린  

## 1. 문제 정의: "회원가입 없이도 쓸 수 있어야 한다"

### 1.1 서비스의 핵심 전제

사용자가 퀴즈를 보고, 음성으로 답변하고, AI 피드백을 받는 것이 핵심 플로우인데, "회원가입 없이도 핵심 학습 기능을 체험할 수 있어야 한다."는 결론을 내렸다.
유저 피드백에서 서비스의 핵심 플로우를 경험해야 하는데 처음부터 로그인을 해야지만 서비스 체험이 가능하면 융통성이 없다. 유저 피드백까지 생각하지 않아도 사용자가 처음 들어왔을 때 회원가입부터 요구하면 서비스의 가치를 경험하기도 전에 이탈할 가능성이 높을 것이다. 먼저 우리 서비스의 가치를 체험하게 하고, 그 가치를 지속하고 싶을 때 로그인을 유도하는 것이 전략이었다. 그래서 풀었던 CS 퀴즈들을 다시 보고 통계를 볼 수 있는 '리포트' 기능은 로그인한 사용자만 사용이 가능하도록 기획했다.  


### 1.2 기능별 접근 권한 설계

이 전략을 기능 단위로 정리하면 다음과 같다.

| 기능 | 비로그인 (게스트) | 로그인 |
|---|:---:|:---:|
| 퀴즈 조회 | O | O |
| 음성 녹음 & STT | O | O |
| 텍스트 답변 작성 | O | O |
| AI 피드백 생성/조회 | O | O |
| 체크리스트 저장 | O | O |
| **학습 리포트 조회** | **X** | **O** |
| **이해도/통계 분석** | **X** | **O** |
| **중요도별 분류** | **X** | **O** |

핵심 학습 기능은 완전 개방하되, 데이터 분석과 리포트처럼 **"지속적인 학습 가치"를 제공하는 기능은 로그인을 요구**한다.  

### 1.3 이 요구사항이 백엔드에 던진 질문

처음에는 인증 시스템은 **"로그인한 사용자 vs 미인증 사용자"**로 나누어 API 설계하면 되겠다고 생각했었다. 여기서 기술적 문제가 시작된다. 대부분의 인증 시스템은 **"인증 필요 vs 불필요"** 이분법으로 API를 나눈다. 그런데 우리 서비스의 API는 세 가지 유형으로 나뉘어야 했다.  

1. **로그인 필수 API** - JWT 토큰이 없으면 401, 로그인 사용자만 접근 가능 (통계, 리포트)  
2. **게스트 허용 API** - 로그인/비로그인 모두 접근 가능, 비로그인이면 게스트로 데이터를 저장해야 함 (퀴즈, 답변, 피드백)  
3. **인증 불필요 API** - 사용자 식별 자체가 필요 없는 API (로그인, 토큰 갱신)  

이 세 가지 API 유형에 대해, 각각 인증 로직을 따로 작성하지 않으면서도 깔끔하게 분기할 수 있는 구조가 필요했다.  

---

## 2. 게스트 유저 식별: 쿠키만으로는 부족하다

### 2.1 첫 번째 고민 - 비로그인 사용자의 데이터를 어디에 저장할 것인가

비로그인 사용자가 퀴즈를 풀고 답변을 저장하면, 그 데이터는 어딘가에 연결되어야 한다. 후보가 두 가지 있었다.

**방안 1: 클라이언트(쿠키/로컬스토리지)에만 저장**
- 장점: 서버 부담 없음
- 문제: 쿠키는 4KB 제한이 있고, 브라우저 데이터 삭제 시 모든 학습 기록이 사라진다. 무엇보다 **답변 텍스트, AI 피드백 같은 데이터를 클라이언트에 저장하면 로그인 사용자와 비로그인 사용자의 데이터 처리 로직이 완전히 분리**되어야 한다.  

**방안 2: DB에 게스트 유저를 생성하고, 쿠키에는 식별자만 저장**  
- 장점: 로그인/비로그인 사용자의 데이터 처리 로직을 통합할 수 있다. 같은 User 테이블, 같은 쿼리를 쓸 수 있다.  
- 장점: 나중에 게스트 → 로그인 계정으로 데이터 마이그레이션이 가능하다.  
- 비용: 게스트 유저가 DB에 쌓인다. 쿠키는 24시간 만료로 설정했지만, DB에 남은 게스트 레코드를 정리하는 배치 로직은 아직 구현하지 못했다. 게스트 전용 테이블 분리와 배치 삭제 로직이 필요한데, 남은 개발 일정을 고려해 수료 후 리팩토링 단계에서 구현하기로 팀 내 합의했다.  

방안 2를 선택했다. 결정적인 이유는 **"로그인 사용자와 동일한 서비스 레이어를 태울 수 있다"**는 점이었다. 컨트롤러에서 `userId`만 넘기면 되기 때문에 서비스/레포지토리 계층에서는 게스트인지 로그인 사용자인지 알 필요가 없다.

### 2.2 설계 결과: 쿠키(식별) + DB(저장) 조합

```
비로그인 사용자 첫 접속
    ↓
게스트 User 레코드 생성 (DB)
    ├─ uuid: 고유 식별자
    ├─ username: guest_XXXXX
    └─ provider: GUEST
    ↓
쿠키에 UUID만 저장 (httpOnly, 24시간 만료)
    ↓
이후 요청마다 → 쿠키의 UUID로 DB 조회 → 해당 User의 데이터로 처리
```

---

## 3. 인증 아키텍처 설계: NestJS Guard를 선택한 이유  

### 3.1 왜 미들웨어가 아니라 Guard인가  

NestJS에서 요청 전처리를 할 수 있는 계층은 여러 개 있다. 인증 로직을 어디에 둘지 고민했다.

**Middleware?**
- Express 미들웨어로 인증을 처리하면 모든 요청에 대해 직접 분기 처리해야 한다.
- 특정 라우트만 예외로 두려면 URL 패턴 매칭을 수동으로 해야 한다.
- NestJS의 DI(의존성 주입)를 활용할 수 없다.

**Guard?**
- NestJS의 `ExecutionContext`를 통해 **현재 실행될 핸들러의 메타데이터를 읽을 수 있다.** 이게 핵심이다.
- 데코레이터 기반으로 라우트별 인증 정책을 선언적으로 관리할 수 있다.
- DI 컨테이너에 속하므로 Reflector, Repository 등을 주입받을 수 있다.

Guard를 선택한 결정적 이유는 **"메타데이터 기반의 선언적 인증 제어"**가 가능하다는 점이다. `@Public()`이라는 데코레이터 하나로 해당 라우트의 인증 정책을 바꿀 수 있다.

### 3.2 NestJS 요청 흐름에서 Guard의 위치

Guard가 왜 이 위치에서 실행되는지 이해하면 설계가 명확해진다.

<details><summary>NestJS 요청 라이프 사이클</summary>

 - [관련 내용 공식 문서](https://docs.nestjs.com/faq/request-lifecycle)  

 - <img width="900" alt="image" src="https://github.com/user-attachments/assets/a6ff041f-3bf2-4538-a0c2-5e90dcbd1e27" />  
</details>

```
[HTTP 요청]
    ↓
1. Middleware     ← cookie-parser가 req.cookies를 파싱
    ↓
2. Guard ★       ← 쿠키에서 JWT를 꺼내 검증, req.user 설정
    ↓
3. Interceptor   ← 요청 로깅 등 전처리
    ↓
4. Pipe           ← DTO 검증, 파라미터 변환
    ↓
5. Controller     ← @CurrentUser()로 req.user를 파라미터에 주입
    ↓
6. Interceptor   ← 응답 래핑 (ApiResponseInterceptor)
    ↓
[HTTP 응답]
```

Guard가 **Middleware 이후**인 이유: JWT를 쿠키에서 꺼내려면 `cookie-parser` 미들웨어가 먼저 `req.cookies`를 파싱해야 한다.

Guard가 **Controller 이전**인 이유: 인증이 실패하면 비즈니스 로직이 아예 실행되면 안 된다. `@CurrentUser()`가 `req.user`에서 사용자를 꺼내려면 Guard가 먼저 그 값을 설정해둬야 한다.

### 3.3 글로벌 Guard 등록: 화이트리스트 방식

인증 가드를 적용하는 방식에는 두 가지가 있다.

- **블랙리스트 방식**: 기본은 공개, 보호가 필요한 곳에 `@UseGuards()`를 붙인다.
- **화이트리스트 방식**: 기본은 보호, 공개가 필요한 곳에 `@Public()`을 붙인다.

우리는 **화이트리스트 방식**을 선택했다. 보안적인 부분에서는 **"기본을 막고, 필요한 것만 여는"** 것이 더 안전하다고 판단했다. 새 엔드포인트를 만들 때 `@UseGuards()`를 깜빡하면 보호되지 않은 API가 노출되지만, `@Public()`을 안 붙이면 그냥 인증이 필요한 API가 될 뿐이다. 실수의 방향이 안전한 쪽으로 향한다.

```typescript
// app.module.ts - 글로벌 가드 등록
@Module({
  providers: [
    { provide: APP_GUARD, useClass: JwtAuthGuard },
  ],
})
export class AppModule {}
```

이렇게 등록하면 모든 라우트에 `JwtAuthGuard`가 자동 적용된다. 개별 `@UseGuards()` 없이, 예외만 `@Public()`으로 선언하면 된다.  

---

## 4. 구현: JwtAuthGuard의 이중 동작 모드

### 4.1 핵심 설계 - "같은 Guard가 두 가지로 동작한다"

가장 고민했던 부분이다. 우리에겐 세 가지 엔드포인트 유형이 있다.

| 패턴 | 설명 | 비로그인 | 로그인 |
|---|---|---|---|
| **A. 게스트 허용** | `@Public()` + `@OptionalCurrentUser()` | 접근 O (게스트 처리) | 접근 O |
| **B. 로그인 필수** | 데코레이터 없음 + `@CurrentUser()` | 401 Unauthorized | 접근 O |
| **C. 인증 불필요** | `@Public()` (사용자 정보 불필요) | 접근 O | 접근 O |

이걸 **하나의 Guard**로 처리해야 했다. 핵심은 `@Public()` 메타데이터의 존재 여부에 따라 Guard의 동작 모드를 분기하는 것이다.

<details><summary>JwtAuthGuard 구현</summary>

```typescript
// backend/src/modules/auth/guard/jwt-auth.guard.ts

@Injectable()
export class JwtAuthGuard extends AuthGuard('jwt') {
  constructor(private reflector: Reflector) {
    super();
  }

  async canActivate(context: ExecutionContext): Promise<boolean> {
    // 현재 핸들러 또는 클래스에 @Public() 메타데이터가 있는지 확인
    const isPublic = this.reflector.getAllAndOverride<boolean>(IS_PUBLIC_KEY, [
      context.getHandler(),
      context.getClass(),
    ]);

    try {
      // 토큰이 있으면 검증하여 req.user에 유저 정보를 설정
      return (await super.canActivate(context)) as boolean;
    } catch (err) {
      // @Public()이면 토큰 검증 실패를 무시하고 통과
      if (isPublic) return true;
      // @Public()이 아니면 그대로 에러 전파 → 401
      throw err;
    }
  }

  handleRequest<TUser = unknown>(
    err: unknown,
    user: TUser,
    info: unknown,
    context: ExecutionContext,
  ): TUser {
    const isPublic = this.reflector.getAllAndOverride<boolean>(IS_PUBLIC_KEY, [
      context.getHandler(),
      context.getClass(),
    ]);

    if (err || !user) {
      // @Public()이면 user를 null로 넘겨서 컨트롤러에서 처리하도록 함
      if (isPublic) return null as TUser;
      // @Public()이 아니면 인증 실패
      throw new BusinessException(ERROR_MESSAGES.ACCESS_DENIED);
    }
    return user;
  }
}
```

동작을 정리하면 이렇다.

```
요청 진입
    ↓
canActivate() 실행
    ├─ JWT 토큰 검증 시도 (super.canActivate)
    │
    ├─ [성공] → handleRequest()에서 User 반환 → req.user = User
    │
    └─ [실패]
         ├─ @Public() O → 에러 무시, handleRequest()에서 null 반환 → req.user = null
         └─ @Public() X → 에러 전파 → 401 응답
```

`@Public()` 라우트에서 토큰 검증이 실패하면 **에러를 던지는 대신 null을 반환**한다. 이렇게 하면 **로그인한 사용자가 @Public() 라우트에 접근하면 토큰이 검증되어 req.user가 설정**되고, **비로그인 사용자는 req.user가 null인 상태로 컨트롤러까지 도달**한다. 하나의 Guard가 두 가지 시나리오를 모두 커버한다.

</details>

<details><summary>JwtStrategy - 쿠키 기반 토큰 추출</summary>

```typescript
// backend/src/modules/auth/strategies/jwt.strategy.ts

@Injectable()
export class JwtStrategy extends PassportStrategy(Strategy) {
  constructor(
    configService: ConfigService,
    private readonly userRepository: UserRepository,
  ) {
    super({
      jwtFromRequest: (req: Request) => {
        if (!req || !req.cookies) return null;
        return req.cookies['accessToken'] as string;
      },
      ignoreExpiration: false,
      secretOrKey: configService.get<string>('JWT_SECRET') ?? 'no-secret',
    });
  }

  async validate(payload: JwtPayload) {
    const user = await this.userRepository.findByUuid(payload.sub);
    if (!user) {
      throw new BusinessException(ERROR_MESSAGES.ACCESS_DENIED);
    }
    return user; // 이 값이 req.user에 저장됨
  }
}
```

Authorization 헤더 방식은 프론트엔드에서 매 요청마다 토큰을 직접 붙여야 하고, 토큰을 localStorage에 저장하면 XSS 공격에 노출된다. httpOnly 쿠키에 저장하면 **JavaScript에서 접근이 불가능**하므로 XSS로부터 안전하고, 브라우저가 자동으로 쿠키를 전송하므로 프론트엔드 코드도 깔끔해진다. 때문에 토큰 추출 방식으로 **쿠키**를 선택했다.  

</details>  

---

## 5. 커스텀 데코레이터

### 5.1 왜 커스텀 데코레이터가 필요했는가

Guard에서 `req.user`를 설정하면, 컨트롤러에서는 이 값을 꺼내 써야 한다. NestJS 기본 방식으로는 이렇게 된다.

```typescript
// 매번 이렇게 꺼내야 한다
@Get('/my-report')
async getMyReport(@Req() req: Request) {
  const user = req.user as User;
  return this.service.getReport(user.userId);
}
```

이 방식의 문제는 **코드만 보고는 이 엔드포인트가 인증을 요구하는지, 비로그인도 허용하는지 알 수 없다**는 것이다.  
`req.user`를 캐스팅해서 쓰면 타입 안전성도 보장되지 않는다.  

### 5.2 두 가지 데코레이터로 의도를 표현하다

컨트롤러 시그니처만 보고 해당 엔드포인트의 인증 정책을 파악할 수 있도록, 두 개의 파라미터 데코레이터를 만들었다.  

**`@CurrentUser()` - "이 엔드포인트는 로그인이 필수다"**

```typescript
// backend/src/modules/auth/decorator/current-user.decorator.ts

export const CurrentUser = createParamDecorator(
  (data: unknown, ctx: ExecutionContext): User => {
    const request = ctx.switchToHttp().getRequest<RequestWithUser>();
    return request.user;
  },
);
```

반환 타입이 `User`다. 이 데코레이터를 쓴 엔드포인트는 `@Public()`이 없으므로 Guard에서 이미 인증을 강제한다. user가 null일 수 없다.

**`@OptionalCurrentUser()` - "이 엔드포인트는 비로그인도 허용한다"**

```typescript
// backend/src/modules/auth/decorator/optional-current-user.decorator.ts

export const OptionalCurrentUser = createParamDecorator(
  (data: unknown, ctx: ExecutionContext): User | undefined => {
    const request = ctx.switchToHttp().getRequest<RequestWithUser>();
    return request.user;
  },
);
```

반환 타입이 `User | undefined`다. `@Public()`과 함께 사용되며, 비로그인 시 undefined가 들어온다.  
컨트롤러에서 분기 처리가 필요하다는 것이 **타입 레벨에서 강제**된다.  

### 5.3 코드가 의도를 말하게 된다

이 설계의 효과를 보자.

```typescript
// 이 엔드포인트는 로그인 필수라는 것이 시그니처만으로 명확하다
@Get('/solved-quizzes/statistics')
async getUserSolvedStatistics(@CurrentUser() user: User) {
  return this.usersService.getUserSolvedStatistics(user.userId);
}

// 이 엔드포인트는 비로그인도 허용한다는 것이 시그니처만으로 명확하다
@Public()
@Post('solved-quizzes')
async saveChecklistProgress(
  @OptionalCurrentUser() user: User | undefined,
  @Req() req: Request,
  @Res({ passthrough: true }) res: Response,
  @Body() dto: SaveSolvedQuizRequestDto,
) {
  const userId = await getOrCreateGuestUserId(user, req, res, this.authService);
  return this.usersService.saveSolvedQuiz(userId, dto);
}
```

코드를 봤을 때, `@CurrentUser() user: User`면 로그인이 필수인 것, `@OptionalCurrentUser() user: User | undefined`면 비로그인도 허용되는 것을 파악할 수 있다.  
**데코레이터가 문서 역할을 하는 셈**이다.  

---

## 6. 게스트 유저 처리: getOrCreateGuestUserId  

### 6.1 컨트롤러 레벨에서 분기를 끝내는 유틸리티

비로그인 사용자의 데이터를 저장하려면 게스트 유저 레코드가 필요하다. 이 로직이 여러 컨트롤러에서 반복되므로 유틸리티 함수로 추출했다.  

```typescript
// backend/src/modules/auth/utils/guest-user.util.ts

export async function getOrCreateGuestUserId(
  user: User | undefined,
  req: Request,
  res: Response,
  authService: AuthService,
): Promise<number> {
  // 1. 로그인 사용자면 바로 반환
  if (user) return user.userId;

  // 2. 쿠키에서 게스트 UUID 확인 → DB 조회
  const guestUuidFromCookie = req.cookies[GUEST_USER_COOKIE_NAME];
  if (guestUuidFromCookie) {
    const existingGuest = await authService.findUserByUuid(guestUuidFromCookie);
    if (existingGuest) return existingGuest.userId;
  }

  // 3. 신규 게스트 생성 → 쿠키에 UUID 저장
  const guestUser = await authService.createGuestUser();
  res.cookie(GUEST_USER_COOKIE_NAME, guestUser.uuid, {
    httpOnly: true,
    secure: process.env.NODE_ENV === 'production',
    sameSite: 'lax',
    maxAge: 24 * 60 * 60 * 1000, // 24시간
  });
  return guestUser.userId;
}
```

이 함수의 반환값은 항상 `number` (userId)다. **로그인이든 게스트든 동일한 userId를 반환**하므로, 이후 서비스 호출은 완전히 동일하다.

```
getOrCreateGuestUserId(user, req, res, authService)
    │
    ├─ user 존재? → user.userId 반환
    │
    ├─ 쿠키에 게스트 UUID? → DB 조회 → 존재하면 userId 반환
    │
    └─ 둘 다 없음 → 새 게스트 생성 → 쿠키 설정 → userId 반환
```

### 6.2 이 설계가 서비스 계층에 주는 이점

서비스 레이어에서는 이런 코드가 된다.

```typescript
// 서비스는 userId만 받는다. 게스트인지 로그인인지 모른다.
async saveSolvedQuiz(userId: number, dto: SaveSolvedQuizRequestDto) {
  // 동일한 로직으로 처리
}
```

인증/게스트 분기가 컨트롤러에서 끝나고, 서비스 이하 계층에는 전파되지 않는다.  

---

## 7. 실제 적용: 엔드포인트별 패턴

### 7.1 프로젝트 전체 엔드포인트 분류

| 모듈 | 엔드포인트 | 패턴 | 사용 데코레이터 |
|---|---|:---:|---|
| **Auth** | POST /auth/login/naver | C | `@Public()` |
| | POST /auth/refresh | C | `@Public()` |
| | POST /auth/logout | C | `@Public()` |
| **Quizzes** | GET /quizzes | A | `@Public()` + `@OptionalCurrentUser()` |
| | GET /quizzes/:id | A | `@Public()` + `@OptionalCurrentUser()` |
| **Speeches** | POST /speeches/stt | A | `@Public()` + `@OptionalCurrentUser()` |
| | PATCH /speeches/:id | A | `@Public()` + `@OptionalCurrentUser()` |
| | GET /speeches/:id | A | `@Public()` + `@OptionalCurrentUser()` |
| **Feedback** | GET /feedback/:id | A | `@Public()` + `@OptionalCurrentUser()` |
| | GET /feedback/:id/speech-text | A | `@Public()` + `@OptionalCurrentUser()` |
| **Users** | POST /users/solved-quizzes | A | `@Public()` + `@OptionalCurrentUser()` |
| | POST /users/importance | A | `@Public()` + `@OptionalCurrentUser()` |
| | GET /users/.../statistics | **B** | `@CurrentUser()` |
| | GET /users/.../importance | **B** | `@CurrentUser()` |

패턴을 보면, **핵심 학습 플로우(퀴즈 → 답변 → 피드백)는 전부 패턴 A(게스트 허용)**이고, **분석/통계 기능만 패턴 B(로그인 필수)**인 것을 확인할 수 있다.  
처음에 설계한 기능별 접근 권한 정책이 코드 레벨까지 일관되게 반영되어 있다.  

### 7.2 실제 컨트롤러 코드 예시

**패턴 A - 게스트 허용 (SpeechesController)**

```typescript
@Public()
@Controller('speeches')
export class SpeechesController {
  @Post('stt')
  async clovaLongStt(
    @OptionalCurrentUser() user: User | undefined,
    @Req() req: Request,
    @Res({ passthrough: true }) res: Response,
    @UploadedFile() recordFile: Express.Multer.File,
    @Body('mainQuizId', ParseIntPipe) mainQuizId: number,
  ) {
    const userId = await getOrCreateGuestUserId(user, req, res, this.authService);
    return this.speechesService.clovaSpeechLongStt(recordFile, mainQuizId, userId);
  }
}
```

**패턴 B - 로그인 필수 (UsersController)**

```typescript
@Controller('users')
export class UsersController {
  @Get('/solved-quizzes/statistics')
  async getUserSolvedStatistics(@CurrentUser() user: User) {
    return this.usersService.getUserSolvedStatistics(user.userId);
  }
}
```

패턴 B의 간결함을 보자. `@Public()`이 없으므로 글로벌 Guard가 인증을 강제하고, `@CurrentUser()`가 검증된 User를 주입한다. null 체크 같은 방어 코드가 필요 없다.

---

## 8. 정리

### 8.1 설계 결정 요약

| 고민 | 결정 | 이유 |
|---|---|---|
| 게스트 데이터 저장 위치 | 쿠키(식별) + DB(저장) | 로그인 사용자와 동일한 서비스 로직 재사용 |
| 인증 처리 계층 | Guard (Middleware X) | 메타데이터 기반 선언적 제어, DI 활용 가능 |
| Guard 적용 방식 | 글로벌 + 화이트리스트 | 실수의 방향을 안전한 쪽으로 |
| 사용자 주입 방식 | 커스텀 파라미터 데코레이터 | 시그니처만으로 인증 정책 파악 가능 |
| 게스트/로그인 분기 위치 | 컨트롤러 레벨 유틸리티 | 서비스 계층은 userId만 알면 됨 |

### 8.2 이 아키텍처가 달성한 것

1. **하나의 Guard로 세 가지 인증 패턴을 처리** - @Public() 메타데이터 하나로 Guard의 동작 모드가 전환된다.
2. **타입 시스템으로 인증 정책을 강제** - `User`인지 `User | undefined`인지가 컴파일 타임에 결정된다.
3. **서비스 계층의 인증 무관성** - userId 하나로 추상화되어 게스트/로그인 분기가 서비스에 침투하지 않는다.
4. **안전한 기본값** - 새 엔드포인트는 기본적으로 인증 필수, 의도적으로 열어야만 공개된다.

### 8.3 관련 파일 위치

| 파일 | 경로 |
|---|---|
| JwtAuthGuard | `backend/src/modules/auth/guard/jwt-auth.guard.ts` |
| JwtStrategy | `backend/src/modules/auth/strategies/jwt.strategy.ts` |
| @Public | `backend/src/modules/auth/decorator/public.decorator.ts` |
| @CurrentUser | `backend/src/modules/auth/decorator/current-user.decorator.ts` |
| @OptionalCurrentUser | `backend/src/modules/auth/decorator/optional-current-user.decorator.ts` |
| 게스트 유틸 | `backend/src/modules/auth/utils/guest-user.util.ts` |
| 글로벌 가드 등록 | `backend/src/app.module.ts` |
