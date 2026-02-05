> 작성자: J129 박혜린  

## 1. Next.js를 왜 썼는가?

### 1.1 기술 선택의 배경

프론트엔드 프레임워크를 선정할 때 React SPA와 Next.js를 비교했다. Next.js가 제공하는 **Server Component, Middleware, SSR/CSR 하이브리드 렌더링** 등의 기능을 분석했을 때, 우리 서비스에는 브라우저가 아닌 **서버에서 처리해야 하는 일**이 명확히 존재했다.

- 학습 리포트, 퀴즈 상세, AI 피드백 결과 등 **개인화된 데이터를 서버에서 준비**할 필요가 있는 페이지가 존재했다.
- 비로그인/로그인 사용자의 **접근 제어를 페이지 렌더링 전에** 처리해야 했다.

이 문서는 그 판단의 구체적 근거를 정리한 것이다.

---

## 2. Server Component: 데이터를 서버에서 준비해야 하는 페이지들

<details><summary>2.1 학습 리포트 페이지</summary>

사용자의 학습 리포트 페이지(`/user`)는 로그인한 사용자의 **개인화된 통계 데이터**를 보여준다.  
이 페이지의 특성을 살펴보자.

```typescript
// frontend/src/app/user/page.tsx
export const dynamic = 'force-dynamic';
import { cookies } from 'next/headers';
import { getUserComprehensions, getUserSolvedStatistics } from '@/services/apis/usersApi';

export default async function Page() {
  const cookieStore = await cookies();
  const username = cookieStore.get('username')?.value || '사용자';

  const [comprehensionResponse, solvedQuizResponse] = await Promise.all([
    getUserComprehensions(),
    getUserSolvedStatistics(),
  ]);

  return (
    <div className="min-h-screen flex justify-center">
      <MyProfile user={{ name: username }} />
      <QuizStatisticsSection
        comprehensionData={comprehensionResponse.comprehensionData}
        solvedData={solvedQuizResponse.solvedData}
      />
      <ImportanceBoard />
    </div>
  );
}
```

이 페이지는 `async function`이다. **React SPA에서는 컴포넌트가 async일 수 없다.** Next.js의 Server Component이기 때문에 가능한 코드다.

#### React SPA로 같은 기능을 구현했다면

```tsx
// React SPA 방식 (예시)
export default function Page() {
  const [comprehension, setComprehension] = useState(null);
  const [solved, setSolved] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    Promise.all([getUserComprehensions(), getUserSolvedStatistics()])
      .then(([comp, sol]) => {
        setComprehension(comp);
        setSolved(sol);
      })
      .finally(() => setLoading(false));
  }, []);

  if (loading) return <Spinner />;

  return (/* ... */);
}
```

**차이점:**

| 항목          | Next.js Server Component             | React SPA                             |
| ------------- | ------------------------------------ | ------------------------------------- |
| 데이터 로딩   | 서버에서 완료 후 HTML 전달           | 빈 HTML → JS 로드 → API 호출 → 렌더링 |
| 초기 화면     | **데이터가 포함된 완성된 페이지**    | 로딩 스피너 → 콘텐츠                  |
| API 호출 위치 | 서버 → 백엔드 (같은 네트워크)        | 브라우저 → 백엔드 (외부 네트워크)     |
| 번들 크기     | 서버 코드는 클라이언트 번들에 미포함 | 모든 코드가 클라이언트 번들에 포함    |

학습 리포트는 **개인 데이터를 서버에서 가져와 렌더링하는 것이 자연스러운 페이지**다. 사용자에게 빈 화면 대신 완성된 화면을 먼저 보여줄 수 있다.

</details>

<details><summary>2.2 퀴즈 상세 페이지</summary>

```typescript
// frontend/src/app/main-quiz/[id]/page.tsx
export default async function MainQuizPage({ params }: PageProps) {
  const { id } = await params;
  const quizId = Number(id);
  const quiz = await fetchQuiz(quizId);

  return (
    <main className="pb-10">
      <QuizInfoBadge
        quizCategoryName={quiz.quizCategory.name}
        difficultyLevel={quiz.difficultyLevel}
      />
      <h1>{quiz.content}</h1>
      <AnswerModeSection quizId={quizId} />
    </main>
  );
}
```

퀴즈의 **문제 내용, 카테고리, 난이도**는 서버에서 가져오고(Server Component), 사용자의 **답변 녹음, STT 변환, 체크리스트 조작**은 브라우저에서 처리한다(Client Component인 `AnswerModeSection`).

이 **서버/클라이언트 경계를 컴포넌트 단위로 나누는 것**이 Next.js App Router의 핵심이다. React SPA에서는 이 구분 자체가 불가능하다.

</details>

<details><summary>2.3 AI 피드백 결과 페이지</summary>

```typescript
// frontend/src/app/feedback/main-quiz/[mainQuizId]/solved-quiz/[solvedQuizId]/page.tsx
export default async function FeedbackPage({ params }: Props) {
  const { solvedQuizId } = await params;

  const cookieStore = await cookies();
  const username = cookieStore.get('username')?.value;

  let data;
  try {
    data = await fetchAIFeedbackResult(Number(solvedQuizId));
  } catch (error) {
    if (error instanceof ApiError && error.status === 403) {
      redirect('/quizzes?error=access_denied');
    }
    redirect('/quizzes?error=not_found');
  }

  const { solvedQuizDetail, aiFeedbackResult } = data;

  const mergedKeywords = solvedQuizDetail.keywords.map((k) => ({
    text: k.keyword,
    description: k.description,
    isIncluded: aiFeedbackResult.includedKeywords.some(
      (ik) => ik.keyword === k.keyword && ik.isIncluded,
    ),
  }));

  return (
    <main>
      <FeedbackHeader ... />
      <FeedbackKeywords keywords={mergedKeywords} ... />
      <FeedbackComplements items={aiFeedbackResult.complementsFeedback} />
      <FeedbackQuestions questions={aiFeedbackResult.followUpQuestions} />
      <ImportanceCheck ... />
    </main>
  );
}
```

이 페이지에서 주목할 점은 **에러 처리가 서버에서 이루어진다**는 것이다. 403이면 `redirect('/quizzes?error=access_denied')`로 서버에서 바로 리다이렉트한다. React SPA에서는 API 호출 결과를 받은 후 클라이언트에서 `navigate()`를 호출해야 하고, 그 사이에 잠깐 빈 화면이 노출된다.

또한 `mergedKeywords` 같은 **데이터 가공 로직이 서버에서 실행**되므로, 이 로직의 코드가 클라이언트 번들에 포함되지 않는다.

</details>

---

## 3. 퀴즈 목록 페이지: SSR + 클라이언트 하이브리드

```typescript
// frontend/src/app/quizzes/page.tsx
export default async function Page({ searchParams }: PageProps) {
  const params = await searchParams;
  const { category, difficulty } = params;

  const cookieStore = await cookies();
  const usernameCookie = cookieStore.get('username')?.value;
  const username = usernameCookie ? decodeURIComponent(usernameCookie) : '게스트';

  // 초기 데이터만 서버에서 로드 (첫 페이지)
  const initialData = await fetchQuizzes({});

  return (
    <Suspense fallback={null}>
      <QuizPageClient
        initialData={initialData}
        filters={{ category, difficulty }}
        username={username}
      />
    </Suspense>
  );
}
```

**첫 페이지 데이터는 서버에서**, **이후 무한 스크롤은 클라이언트에서** 처리한다. 이 패턴은 Next.js App Router의 Server/Client Component 조합으로만 자연스럽게 구현할 수 있다.

React SPA에서 같은 경험을 주려면 SSR 프레임워크 없이는 **첫 화면이 항상 빈 화면 + 로딩 스피너**가 된다.

---

## 4. Middleware: 인증 라우팅 엣지에서 처리

### 4.1 우리 서비스의 접근 제어

CS뽁뽁은 **비로그인 사용자도 핵심 기능(퀴즈 풀이, AI 피드백)을 사용할 수 있어야** 했다. 하지만 학습 리포트(`/user`)는 로그인한 사용자만 접근할 수 있다. 이 라우팅 로직을 어디서 처리할 것인가?

```typescript
// frontend/src/middleware.ts
import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';

export function middleware(request: NextRequest) {
  const token = request.cookies.get('accessToken')?.value;
  const isLoginPage = request.nextUrl.pathname === '/';
  const isAuthenticated = Boolean(token);

  // 인증된 사용자가 로그인 페이지 접근 시 → 퀴즈 목록으로 리다이렉트
  if (isAuthenticated && isLoginPage) {
    return NextResponse.redirect(new URL('/quizzes', request.url));
  }

  // 미인증 사용자가 리포트 페이지 접근 시 → 로그인 페이지로 리다이렉트
  if (!isAuthenticated && request.nextUrl.pathname.startsWith('/user')) {
    return NextResponse.redirect(new URL('/?error=auth_required', request.url));
  }

  return NextResponse.next();
}

export const config = {
  matcher: ['/', '/user'],
};
```

### 4.2 React SPA에서의 접근 제어와 비교

**React SPA 방식 (클라이언트 라우트 가드):**

```tsx
// React SPA 방식 (가상 코드)
function ProtectedRoute({ children }) {
  const token = getCookie('accessToken');
  if (!token) {
    return <Navigate to="/?error=auth_required" />;
  }
  return children;
}
```

| 항목        | Next.js Middleware                        | React SPA Route Guard                       |
| ----------- | ----------------------------------------- | ------------------------------------------- |
| 실행 시점   | **페이지 로드 전** (서버/엣지)            | 페이지 로드 후 (JS 실행 후)                 |
| 사용자 경험 | 보호된 페이지의 HTML 자체가 전달되지 않음 | 잠깐 페이지가 보였다가 리다이렉트 (깜빡임)  |
| 보안        | 서버에서 차단                             | 클라이언트에서 차단 (JS 비활성화 시 무력화) |
| 번들 영향   | 없음 (별도 실행)                          | 가드 코드가 번들에 포함                     |

핵심 차이는 **실행 시점**이다. Middleware는 페이지의 HTML이 생성되기도 전에 실행된다. 미인증 사용자가 `/user`에 접근하면, 리포트 페이지의 컴포넌트가 렌더링되지 않고 바로 리다이렉트된다. 불필요한 API 호출도, 불필요한 렌더링도 없다.

---

## 5. 서버/클라이언트 경계를 활용한 API 레이어

### 5.1 apiFetch: 하나의 함수로 SSR과 CSR을 모두 처리

```typescript
// frontend/src/services/http/apiFetch.ts
export async function apiFetch<T>(
  path: string,
  init?: ExtendedRequestInit,
): Promise<T> {
  const isNextServer = typeof window === 'undefined';

  // 서버에서 실행 중이면 내부 네트워크 URL, 클라이언트면 공개 URL
  const baseUrl = isNextServer
    ? process.env.API_BASE_URL // 예: http://backend:8080
    : process.env.NEXT_PUBLIC_API_BASE_URL; // 예: https://api.example.com

  // SSR 환경에서는 next/headers의 cookies()로 쿠키를 직접 전달
  let cookieHeader: string | undefined;
  if (!isClient) {
    const { cookies } = await import('next/headers');
    const cookieStore = await cookies();
    cookieHeader = cookieStore.toString();
  }

  const res = await fetch(`${baseUrl}${path}`, {
    ...fetchInit,
    credentials: 'include',
    headers: {
      ...fetchInit?.headers,
      ...(cookieHeader && { Cookie: cookieHeader }),
    },
  });

  // ... 401 토큰 갱신, 에러 처리 등
}
```

이 코드가 가능한 이유는 Next.js가 **같은 코드를 서버와 클라이언트 양쪽에서 실행할 수 있는 환경**을 제공하기 때문이다.

**서버에서 실행될 때:**

- `typeof window === 'undefined'` → true
- `process.env.API_BASE_URL` (서버 전용 환경 변수)로 **내부 네트워크를 통해** 백엔드 호출
- `next/headers`의 `cookies()`로 요청의 쿠키를 읽어서 백엔드에 전달

**클라이언트에서 실행될 때:**

- `typeof window === 'undefined'` → false
- `process.env.NEXT_PUBLIC_API_BASE_URL` (공개 환경 변수)로 **외부 네트워크를 통해** 백엔드 호출
- 브라우저가 자동으로 쿠키를 포함 (`credentials: 'include'`)

React SPA에서는 모든 API 호출이 브라우저에서만 발생하므로, 이 구분 자체가 불필요하다. 하지만 그만큼 **모든 요청이 외부 네트워크를 경유**하고, **서버 전용 환경 변수(시크릿 키 등)에 접근할 수 없다.**

---

## 6. Next.js 도입의 트레이드오프와 대응

### 6.1 "S3에 정적 파일만 올리면 되는데, 왜 서버를 띄우는가?"

React SPA는 빌드 결과물이 정적 파일이므로 S3 + CloudFront만으로 운영할 수 있다. Next.js는 Node.js 런타임이 필요하다. 이 비용을 왜 감수하는가?

React SPA로 구현해서 S3에 배포하는 것도 가능하다. `document.cookie` + `useEffect`로 클라이언트에서 데이터를 가져오면 된다. **Next.js가 아니면 불가능한 기능은 없다.**

다만 Node.js 서버를 유지하는 비용 대비, 2~5장에서 설명한 이점들의 **합산**이 더 크다고 판단했다.

- 리포트, 퀴즈, 피드백 페이지에서 **로딩 스피너 없이 완성된 화면**을 먼저 보여줄 수 있다  
- 퀴즈 목록의 **첫 페이지를 서버에서 준비**하여 초기 로딩을 줄인다  
- 인증 라우팅을 **페이지 렌더링 전에 처리**하여 깜빡임이 없다  
- 서버에서 **내부 네트워크로 백엔드를 호출**하여 응답 속도가 빠르다  

반면 **SSR이 의미 없는 페이지도 존재한다.** 랜딩 페이지(`/`)는 `'use client'`이고, 음성 녹음/STT/체크리스트 조작은 전부 브라우저 API 기반이다. 이 부분은 React SPA와 차이가 없다.

**운영 부담 최소화:** `standalone` 빌드 + 멀티스테이지 Dockerfile로 이미지를 경량화했다. `node_modules` 없이 `server.js` 하나로 실행되므로, 이미지 크기와 배포 속도를 최소화할 수 있었다.

### 6.2 "하이드레이션 오류는 어떻게 해결했는가?"

서버에서 렌더링한 HTML과 클라이언트에서 렌더링한 결과가 다르면 하이드레이션 오류가 발생한다. 세 가지 패턴으로 대응했다.

**(1) `'use client'` 디렉티브로 경계를 명확히 분리**

프로젝트 전체에서 **47개 파일**에 `'use client'`를 선언하여, 서버에서 실행되는 코드와 클라이언트에서 실행되는 코드의 경계를 명확히 구분했다.

**(2) `typeof window` 체크로 서버 안전한 분기 처리**

```typescript
// frontend/src/services/http/apiFetch.ts
const isNextServer = typeof window === 'undefined';
const isClient = typeof window !== 'undefined';

// 서버에서만 실행
if (!isClient) {
  const { cookies } = await import('next/headers');
  const cookieStore = await cookies();
  cookieHeader = cookieStore.toString();
}

// 클라이언트에서만 실행 (토큰 갱신)
if (res.status === 401 && !init?.skipAuth && isClient) {
  await refreshAccessToken();
}
```

```typescript
// frontend/src/hooks/mainQuiz/window/useWindowSize.ts
const [windowSize, setWindowSize] = useState({
  width: typeof window !== 'undefined' ? window.innerWidth : 0, // 서버에서는 0
});

useEffect(() => {
  // 클라이언트에서만 실제 크기로 업데이트
  const handleResize = () => setWindowSize({ width: window.innerWidth });
  window.addEventListener('resize', handleResize);
  return () => window.removeEventListener('resize', handleResize);
}, []);
```

**(3) `Suspense` 경계로 클라이언트 전용 컴포넌트 격리**

`useSearchParams()` 등 클라이언트 전용 API를 사용하는 컴포넌트는 `Suspense`로 감싸서 하이드레이션 불일치를 방지했다.

```typescript
// frontend/src/app/layout.tsx
<Suspense fallback={null}>
  <ErrorToast />  {/* useSearchParams() 사용 */}
</Suspense>

// frontend/src/app/quizzes/page.tsx
<Suspense fallback={null}>
  <QuizPageClient initialData={initialData} ... />
</Suspense>

// frontend/src/app/auth/callback/naver/page.tsx
<Suspense fallback={<Loader message="로딩 중..." />}>
  <NaverLoginContent />  {/* useSearchParams() 사용 */}
</Suspense>
```

### 6.3 "서버 컴포넌트의 부하를 방어하기 위한 캐싱 전략은?"

서버 컴포넌트가 매 요청마다 백엔드를 호출하면 부하가 커진다. **데이터 특성에 따라 캐싱 전략을 구분**했다.

**서버 측 (fetch 캐시):**

```typescript
// 자주 바뀌지 않는 전체 퀴즈 목록 → 1시간 ISR 캐시
// frontend/src/services/apis/quizApi.ts
await apiFetch('/quizzes', { method: 'GET', next: { revalidate: 3600 } });

// 사용자별 필터링/개인 데이터 → 캐시 없음
await apiFetch(`/quizzes?cursor=...`, { method: 'GET', cache: 'no-store' });
await apiFetch(`/quizzes/${id}`, { method: 'GET', cache: 'no-store' });
```

**클라이언트 측 (TanStack Query):**

```typescript
// frontend/src/app/providers/QueryProvider.tsx
new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 60 * 1000, // 기본 1분간 fresh
      gcTime: 5 * 60 * 1000, // 5분간 메모리 유지
      refetchOnWindowFocus: false,
    },
  },
});

// frontend/src/hooks/quizzes/useQuizCategoryFiler.ts
// 카테고리 목록은 거의 바뀌지 않으므로 영구 캐시
useQuery({
  queryKey: ['all-categories'],
  queryFn: () => fetchQuizCategory(),
  staleTime: Infinity,
  gcTime: 1000 * 60 * 60 * 24, // 24시간
});

// 집계 데이터는 10분 캐시
useQuery({
  queryKey: ['quiz-aggregations', filters.category, filters.difficulty],
  queryFn: () => fetchAggregations(filters),
  staleTime: 10 * 60 * 1000,
  gcTime: 30 * 60 * 1000,
});
```

정리하면:

| 계층                  | 데이터             | 전략                         | TTL   |
| --------------------- | ------------------ | ---------------------------- | ----- |
| **Server fetch**      | 전체 퀴즈 목록     | `next: { revalidate: 3600 }` | 1시간 |
| **Server fetch**      | 개인화/필터 데이터 | `cache: 'no-store'`          | 없음  |
| **Client (TanStack)** | 카테고리 목록      | `staleTime: Infinity`        | 영구  |
| **Client (TanStack)** | 집계 데이터        | `staleTime: 10분`            | 10분  |
| **Client (TanStack)** | 기본값             | `staleTime: 1분`             | 1분   |

---

## 7. 향후 개선 방향: Next.js를 더 활용할 수 있는 부분

Next.js가 제공하지만 아직 도입하지 않은 기능으로 **향후 개선할 수 있는 명확한 방향**이기도 하다.

| 미활용 기능                               | 설명                                         | 활용 가능했던 시나리오                                                    |
| ----------------------------------------- | -------------------------------------------- | ------------------------------------------------------------------------- |
| **Server Actions**                        | 서버 함수를 클라이언트에서 직접 호출         | 체크리스트 저장, 중요도 업데이트 등에서 별도 API 라우트 없이 처리 가능    |
| **ISR** (Incremental Static Regeneration) | 정적 생성 + 주기적 재검증                    | 퀴즈 목록은 자주 바뀌지 않으므로, 60초 간격으로 재생성하면 서버 부하 감소 |
| **Parallel Routes**                       | 같은 URL에서 여러 컴포넌트를 독립적으로 로딩 | 리포트 페이지에서 통계/중요도 보드를 병렬로 로딩                          |
| **Route Handlers**                        | Next.js 자체 API 라우트                      | BFF(Backend for Frontend) 패턴으로 프론트엔드 전용 API 레이어 구성        |

---

## 8. 결론

| 기능                         | 우리 서비스에서의 용도                                                 | React SPA 대안                           |
| ---------------------------- | ---------------------------------------------------------------------- | ---------------------------------------- |
| **Server Component**         | 리포트, 퀴즈, 피드백 페이지의 데이터를 서버에서 준비                   | useEffect + useState + 로딩 스피너       |
| **Middleware**               | 인증 여부에 따른 라우팅을 페이지 렌더링 전에 처리                      | 클라이언트 라우트 가드 (깜빡임, JS 의존) |
| **SSR/CSR 하이브리드**       | 초기 데이터는 서버에서, 무한 스크롤은 클라이언트에서                   | 모든 데이터를 클라이언트에서 로드        |
| **서버/클라이언트 API 분기** | 서버에서는 내부 네트워크, 클라이언트에서는 외부 네트워크로 백엔드 호출 | 모든 요청이 외부 네트워크 경유           |
