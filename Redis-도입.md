> 작성자 : J129_박혜린  
## 1. 프로젝트에 Redis가 필요했던 이유  

<details><summary>왜 JWT를 선택했는가</summary>

인증 방식으로 세션 기반과 JWT 기반을 비교했다.  

**세션 기반 인증**은 서버가 세션 저장소(메모리, DB 등)에 로그인 상태를 저장하고, 매 요청마다 세션 ID로 조회한다. 구현이 직관적이지만, **모든 요청에서 서버 측 조회가 필수**다. 서버가 수평 확장되면 세션 동기화 문제도 생긴다.  

**JWT 기반 인증**은 토큰 자체에 사용자 정보(payload)가 담겨 있으므로, 서버가 토큰의 서명만 검증하면 된다. **별도 저장소 조회 없이 인증이 가능**하다는 것이 핵심 장점이다. 즉 stateless하게 인증을 처리할 수 있다.  

우리 서비스는 비로그인 사용자도 핵심 기능을 사용할 수 있어야 했고, `@Public()` 데코레이터로 인증이 선택적인 API가 많았다. 매 요청마다 세션 저장소를 조회하는 것보다, 토큰 서명 검증만으로 인증을 처리하는 JWT 방식이 이 구조에 적합했다.  

</details>  

<details><summary>블랙리스트 방식은 왜 도입하지 않았는가</summary>

JWT의 단점은 **한 번 발급한 토큰을 서버에서 강제로 무효화할 수 없다**는 것이다. 예를 들어 사용자가 로그아웃해도, AT가 만료되기 전까지는 여전히 유효하다.

이 문제를 해결하는 방법 중 하나가 **블랙리스트 방식**이다. 로그아웃된 토큰을 Redis에 저장해두고, 매 요청마다 "이 토큰이 블랙리스트에 있는지" 확인하는 것이다.  

팀 내에서 이 방식도 논의했지만 도입하지 않았다. **블랙리스트를 매 요청마다 조회하면, 세션 기반 인증과 다를 바가 없어진다.** JWT를 선택한 핵심 이유가 "저장소 조회 없이 인증 가능"이었는데, 블랙리스트를 도입하면 그 장점을 스스로 포기하는 셈이다.  

대신 AT의 만료 시간을 1시간으로 짧게 설정하고, 로그아웃 시에는 RT를 Redis에서 삭제하는 방식을 택했다. AT가 최대 1시간 동안 유효하게 남는 것은 허용하되, RT를 즉시 무효화해서 **토큰 갱신을 차단**하는 전략이다.  

</details>

### 1.1 문제: Refresh Token을 어디에 저장할 것인가

JWT 기반 인증에서 Access Token은 만료 시간을 짧게 가져가야 보안상 안전하다. 우리는 1시간으로 설정했는데, 사용자가 1시간 넘게 학습하면 AT가 만료된다.  
이때 재로그인 없이 토큰을 갱신하려면 Refresh Token(RT)이 필요하고, 이 RT를 서버 측에서 검증할 수 있어야 한다.  

핵심은 **RT를 서버 어디에 저장하느냐**이다.  

### 1.2 저장소 후보 

**후보 1: PostgreSQL(RDB)**  
- 장점: 이미 사용 중인 인프라, 별도 설정 불필요  
- 문제: RT 검증은 **모든 인증 요청마다** 발생한다. AT가 만료되면 미들웨어가 RT를 검증하는데, 이 과정에서 매번 DB 조회가 일어난다. 또한 RT가 만료되면 삭제해야 하는데, RDB에서 TTL(Time-To-Live) 기반 자동 삭제를 지원하지 않으므로 배치 작업이 필요하다.  

**후보 2: Redis (인메모리 저장소)**
- 장점: 키-값 조회가 O(1)이므로 빠르다. `EX` 옵션으로 TTL을 설정하면 만료된 데이터가 자동 삭제된다. RT의 생명주기(생성-조회-삭제)가 Redis의 사용 패턴과 정확히 일치한다.
- 비용: 별도 인프라 구성과 관리가 필요하다.  

### 1.3 Redis를 선택한 이유

RT 저장소에 필요한 요건을 정리하면 이렇다.

| 요건 | RDB | Redis |
|---|---|---|
| 빠른 키-값 조회 | 인덱스 필요, 디스크 I/O | 인메모리, O(1) |
| TTL 기반 자동 만료 | 지원 안 함 (배치 필요) | `SET key value EX 604800` |
| 단순 CRUD (저장/조회/삭제) | 오버스펙 (테이블, 스키마) | 키-값 구조와 정확히 일치 |
| 동시 요청 처리 | 커넥션 풀 관리 필요 | 싱글 스레드, 빠른 응답 |

RT의 데이터 구조는 단순하다. `RT:{uuid}` 키에 JWT 문자열을 저장하고, 7일 후 자동 삭제되면 된다. RDB의 테이블과 스키마는 이 용도에 오버스펙이다.  

```typescript
// 실제 사용 코드 - 이게 전부다
await this.redisClient.set(`RT:${uuid}`, refreshToken, 'EX', REFRESH_TOKEN_TTL); // 저장
await this.redisClient.get(`RT:${uuid}`);  // 조회
await this.redisClient.del(`RT:${uuid}`);  // 삭제 (로그아웃)
```

### 1.4 Redis가 CS뽁뽁에서 하는 일

Redis는 우리 프로젝트에서 **Refresh Token 저장소** 한 가지 역할만 한다. 하지만 이 한 가지가 여러 시나리오에서 쓰인다.  

| 시나리오 | Redis 연산 | 설명 |
|---|---|---|
| 로그인 (네이버 OAuth) | `SET RT:{uuid} {token} EX 604800` | RT 생성, 7일 TTL |
| AT 만료 시 갱신 (미들웨어) | `GET RT:{uuid}` | RT 유효성 확인 (AT만 재발급) |
| AT+RT 갱신 (fallback) | `GET` → `SET` | RT 확인 후 새 RT로 덮어쓰기 |
| 로그아웃 | `DEL RT:{uuid}` | RT 즉시 무효화 |
| 7일 경과 | 자동 삭제 (EX 옵션) | TTL 만료로 자동 정리 |

> 미들웨어의 RT 검증에서는 `GET`만 하고 `SET`은 하지 않는다. 미들웨어는 모든 요청마다 실행되기 때문에, RT까지 재발급하면 매 요청마다 Redis 쓰기가 발생한다. AT만 재발급하고 RT는 그대로 유지함으로써 Redis 부하를 최소화했다.  

### 1.5 단일 세션 정책  

Redis에 RT를 `RT:{uuid}` 키로 **하나만** 저장하는 구조에서 자연스럽게 단일 세션 정책이 만들어진다. 새로운 로그인이 발생하면 기존 RT가 덮어써지므로, 이전 세션에서는 더 이상 토큰 갱신이 불가능해진다. 토큰 탈취가 의심될 때 재로그인만으로 기존 세션을 무효화할 수 있다.  

---

## 2. 인프라 구성: 왜 Redis를 DB 서버에 배치했는가  

### 2.1 우리 인프라의 네트워크 구조  

NCP(네이버 클라우드 플랫폼) 기반으로 인프라를 구성했고, 서브넷은 두 개로 나뉘어 있다.

<img width="900" alt="image" src="https://github.com/user-attachments/assets/cf0847c6-c631-4851-961f-a2252cad6875" />

**Public Subnet**: 사용자가 직접 접근하는 웹 서버가 위치한다. Public IP가 할당되어 인터넷과 통신이 가능하다.  

**Private Subnet**: DB, 캐시 서버 등 내부 서비스가 위치한다. Public IP가 없으므로 인터넷에서 직접 접근이 불가능하다. 명시적으로 허용하지 않은 모든 트래픽이 차단된다.  

### 2.2 Redis를 Private Subnet에 배치한 이유

Redis는 인메모리 저장소이므로 데이터가 메모리에 상주한다. RT가 탈취되면 해당 사용자의 세션을 가로챌 수 있다. Redis를 Public Subnet에 두면 인터넷에서 직접 접근 시도가 가능해지므로 보안 리스크가 크다.  

Private Subnet에 배치하면:
- **인터넷에서 직접 접근이 불가능**하다. Public IP가 없으므로 외부에서 Redis 포트로 연결 자체가 안 된다.  
- **웹 서버에서만 접근 가능**하다. ACG(Access Control Group)에서 웹 서버의 Private IP만 허용하면 된다.  
- PostgreSQL과 같은 서버에 함께 두면 **인프라 관리가 단순**해진다. Private Subnet의 보안 정책을 공유할 수 있다.  

---

## 3. Redis 설치 및 설정 과정

### 3.1 DB 서버에 Redis 설치

웹 서버에서 DB 서버로 SSH 접속 후 설치를 진행했다. 인프라를 구성해주신 팀원이 `ssh db`만 입력하면 접속되도록 SSH config를 설정해두셔서 편하게 접근할 수 있었다.  

```bash
ssh db
sudo apt update
sudo apt install redis-server -y
```

### 3.2 Redis 설정 파일 수정  

```bash
sudo nano /etc/redis/redis.conf
```

수정한 설정은 세 가지다.  

**bind 설정 변경: `127.0.0.1` → `0.0.0.0`**

기본값인 `bind 127.0.0.1`은 로컬에서만 접속을 허용한다. DB 서버 내부에서만 Redis에 접근할 수 있다는 의미인데, 우리는 웹 서버(다른 서버)에서 접속해야 하므로 `0.0.0.0`으로 변경했다.  

```
# 변경 전: 같은 서버 내부에서만 접속 가능
bind 127.0.0.1 -::1

# 변경 후: 모든 네트워크 인터페이스에서 접속 허용
bind 0.0.0.0
```

`0.0.0.0`은 네트워크 레이어에서 모든 접속을 허용하므로, 반드시 비밀번호 설정과 ACG 방화벽이 함께 적용되어야 한다. Private Subnet에 있으므로 인터넷 직접 노출은 이미 차단된 상태지만, 같은 Private Subnet 내의 다른 서버로부터의 무단 접근도 막아야 한다.  

**requirepass 설정: 비밀번호 추가**

```
requirepass [비밀번호]
```

처음에는 특수문자 `$`가 포함된 비밀번호를 설정했는데, 연결 문자열에서 이스케이프 처리 문제가 발생했다. 환경 변수나 URL 연결 문자열에서 `$`는 변수 치환으로 해석될 수 있다. 특수문자를 제거한 비밀번호로 변경해서 해결했다.  

**maxmemory 설정: 메모리 제한**  

```
maxmemory 1gb
maxmemory-policy allkeys-lru
```

DB 서버의 총 메모리가 4GB였고, PostgreSQL과 공유하는 환경이므로 팀원들과 논의해서 Redis에 1GB까지만 허용하기로 했다. `allkeys-lru` 정책은 메모리가 가득 차면 가장 오랫동안 사용되지 않은 키부터 삭제하는 방식이다.  

우리 RT의 TTL이 7일이고, 활성 사용자 수를 고려하면 1GB로 충분하다. RT 하나의 크기는 JWT 문자열 기준 수백 바이트 수준이므로, 1GB면 수백만 개의 RT를 저장할 수 있다.  

### 3.3 Redis 재시작 및 네트워크 보안 설정  

```bash
sudo systemctl restart redis-server
```

설정 변경 후 재시작하고, NCP의 ACG에서 인바운드 규칙을 추가했다.  

| 프로토콜 | 접근 소스 | 허용 포트 |
|---|---|---|
| TCP | 웹 서버 Private IP | 6379 (Redis 기본 포트) |

Private Subnet은 **명시적으로 허용하지 않은 모든 트래픽을 차단**하므로, 이 규칙이 없으면 웹 서버에서 Redis로 연결이 되지 않는다.  

### 3.4 연결 테스트 및 기존 Redis 삭제  

웹 서버에서 연결 테스트:  

```bash
redis-cli -h [DB서버 Private IP] -a [비밀번호] ping
# PONG 응답 확인
```

정상 연결을 확인한 후, 실수로 웹 서버에 설치했던 Redis를 삭제했다.

```bash
sudo systemctl stop redis-server
sudo systemctl disable redis-server
sudo apt-get purge redis-server -y
sudo apt-get autoremove -y
```

마지막으로 환경 변수 파일과 GitHub Actions의 `ENV_SERVER`에서 `REDIS_HOST`와 `REDIS_PASSWORD`를 DB 서버 기준으로 업데이트했다.  

[관련 내용 블로그](https://insight33488.tistory.com/entry/DevOps-Redis%EB%A5%BC-%EC%9B%B9-%EC%84%9C%EB%B2%84%EC%97%90%EC%84%9C-DB-%EC%84%9C%EB%B2%84%EB%A1%9C-%EC%9D%B4%EC%A0%84%ED%95%98%EB%A9%B0-%EA%B2%AA%EC%9D%80-Docker-%EB%84%A4%ED%8A%B8%EC%9B%8C%ED%82%B9%EA%B3%BC-ACG-%EC%84%A4%EC%A0%95)  





