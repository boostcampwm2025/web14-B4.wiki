## 인증 흐름  
현재 **CS 뽁뽁**에서 네이버 OAuth 로그인이 실제로 동작하는 전체 흐름을 나타내는 시퀀스 다이어그램이다.  
<img width="1000" alt="Oauth" src="https://github.com/user-attachments/assets/b8dee7c3-1b53-4701-977e-8a62db349138" />

### 1. 로그인 시작 (사용자와 프론트엔드)  
사# 인증 흐름  
현재 **CS 뽁뽁**에서 네이버 OAuth 로그인이 실제로 동작하는 전체 흐름을 나타내는 시퀀스 다이어그램이다.  
<img width="1000" alt="Oauth" src="https://github.com/user-attachments/assets/b8dee7c3-1b53-4701-977e-8a62db349138" />

### 1. 로그인 시작 (사용자와 프론트엔드)  
사용자가 메인페이지에서 "네이버 로그인" 버튼을 클릭하면, OAuth 인증 흐름이 시작된다.
OAuth 인증의 시작점이 브라우저이기 때문에 외부 OAuth 서버를 거쳐 다시 돌아오는 Redirect 요청의 신뢰성을 검증하기 위해 다음과 같은 처리를 수행한다.  
- CSRF 공격 방지를 위한 state 값이 생성된다. 
- 이후 Redirect 시의 검증을 위해 sessionStorage에 state를 저장한다.  

### 2. 네이버 인증(외부 OAuth Provider)
프론트엔드는 네이버 OAuth 인증 서버로 인가 코드 요청을 보내며 CS 뽁뽁 서버는 이 과정에 직접 관여하지 않는다. 사용자 인증과 자격을 증명 및 관리는 전적으로 네이버 OAuth 서버의 책임이다.  
이 과정에서 사용자는 네이버 로그인 및 정보 제공 동의 화면을 거치게 된다. 

### 3. Redirect 이후 (프론트엔드 → 백엔드) 
사용자가 인증을 완료하면 네이버는 인가 코드를 포함해 사전에 등록된 Redirect URI로 다시 프론트엔드를 호출한다.  
프론트엔드는 이 시점에서 아래와 같은 역할을 수행한다.  
- 네이버로부터 전달받은 code
- 초기 로그인 시 생성한 state  
이 두 값을 함께 백엔드의 `/auth/login/naver`엔드 포인트로 전달한다.  
이렇게 함으로써 Client Secret이 필요한 토큰 교환 로직은 서버에만 존재하며, 프론트엔드는 민감한 인증 정보를 다루지 않는다.  

### 4. 토큰 교환 및 사용자 식별 (백엔드)
백엔드는 전달받은 인가 코드를 사용해 네이버 OAuth 서버에 Access Token을 요청한다. 이 과정에서 Client Secret이 사용되며 이는 서버 환경 변수로만 관리된다. 
Access Token을 획득한 이후에 백엔드는 다음 순서로 동작한다. 
- 네이버 API를 통해 사용자 프로필 조회  
- 기존 가입 유저 여부 확인  
- 신규 유저인 경우 UUID 기반 식별자 생성 및 DB 저장  

### 5. 서비스 토큰 발급 (인증의 내부화)  
사용자 식별이 완료되면 백엔드는 서비스 전용 인증 수단인 JWT Access Token / Refresh Token을 발급한다.  
- Access Token: API 인증용  
- Refresh Token: 재발급용 (Redis 저장)  
Refresh Token을 Redis에 저장함으로써 로그아웃 또는 탈취 상황에서 즉시 무효화할 수 있는 구조를 갖는다.  

### 6.로그인 완료 (인증 상태 전달)  
최종적으로 백엔드는 토큰을 HTTP-Only 쿠키로 프론트엔드에 전달한다. 
이를 통해 브라우저에서 토큰을 직접 접근할 수 없도록 하여 보안을 강화했다.  
프론트엔드는 인증 완료 상태를 기준으로 사용자를 메인 페이지(`/quizzes`)로 이동시키며 로그인 흐름이 종료된다.  

## 주요 엔드포인트

기능 | 엔드포인트 | 설명
-- | -- | --
로그인 요청 | POST /auth/login/naver | Naver 인가 코드를 받아 토큰 및 유저 정보 처리
토큰 갱신 | POST /auth/refresh  | Refresh Token으로 새로운 AT/RT 발급
로그아웃 | POST /auth/logout  | 쿠키 삭제 및 Redis 내 RT 무효화
테스트 로그인 | POST /auth/login/test  | 개발 환경 전용 테스트 계정 로그인

## 토큰 저장 관리 방식 (JWT + Redis)
우리 서비스는 보안과 성능을 모두 고려하여 JWT를 사용하며 서버 측 저장소로 Redis를 도입했습니다.  
- 보안을 위해 쿠키의 httpOnly를 true로, secure을 프로덕션 환경에서는 HTTPS 연결에서만 쿠키를 전송으로 설정   
- Access Token: 유효기간 1시간, 브라우저의 HTTP-Only 쿠키에 저장되어 XSS 공격으로부터 토큰 탈취 방지  
- Refresh Token: 유효기간 7일, 보안을 위해 브라우저의 HTTP-Only 쿠키에 저장됨과 동시에 Redis에도 저장  
  - 사용자가 토큰 갱신(`/auth/refresh`)을 요청하면 쿠키에 담긴 RT와 Redis에 저장된 RT를 대조하여 일치할 때만 새로운 토큰을 발급  
  - 로그아웃 시에 Redis에서 해당 유저의 RT를 삭제하여 더 이상 해당 토큰으로 접근할 수 없도록 차단  

## 로그인 유저와 비로그인 유저 관리 방식  
### 로그인 유저  
- 네이버로부터 받은 providerId와 서비스 내부에서 생성한 고유 uuid로 식별  
- `tb_user` 테이블에 정보가 저장되면 provider 컬럼에 'NAVER'로 기록  
- 모든 요청 시에 JwtStrategy가 쿠키의 accessToken을 검증하여 req.user에 유저 정보를 담아줌  

### 비로그인 유저  
- 사용자가 로그인 없이 서비스를 이용하려 할 때, 서버는 즉석에서 guest_ 접두사가 붙은 임시 계정 생성  
- 로그인 유저와 동일하게 `tb_user` 테이블에 저장되지만 provider 컬럼에 'GUEST'로 기록  
- 게스트 유저가 나중에 OAuth 로그인을 진행하면 기존 게스트용 쿠키를 명시적으로 삭제  



