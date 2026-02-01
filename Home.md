## 외우는 CS 공부는 이제 그만
“진짜 내 지식”으로 만드는 CS 개념 학습 서비스, **CS 뽁뽁**

<img width="1600" height="400" alt="image" src="https://github.com/user-attachments/assets/9e7cf827-352d-4dc9-afe0-06f5791c6022" />


### CS 뽁뽁이 뭔가요?

**CS 뽁뽁**은 암기 중심의 CS 학습에서 벗어나, 
**생각하고 설명하며 성장하는** CS 학습 경험을 제공하는 서비스입니다.
**CS 뽁뽁은 단순히 문제와 정답을 제공하는 서비스가 아닙니다.**

대신 사용자가

- **자신의 언어**로 개념을 꺼내 말하고,
- 체크리스트와 자가 진단을 통해 **논리의 빈틈을 점검**하며,
- 핵심 키워드 분석과 사고를 확장하는 **AI 피드백**을 통해 학습을 이어가도록 설계되었습니다.

**CS 뽁뽁**은 

“표면적인 이해에 머문 지식”을 **“설명할 수 있는 지식”으로 바꾸는 학습 경험**을 제공합니다.

---

## 🎯 주요 기능 소개

| 기능 | 설명 | 핵심 목적 |
| --- | --- | --- |
| 🗣 말하기 연습 | CS 퀴즈에 대해 음성 답변하고, 이에 대한 AI 피드백 제공 | 개념을 자신의 언어로 구조화 |
| ✅ 체크리스트 자가진단 | 자신이 답한 내용을 스스로 점검 | 자신을 돌아보며 빈틈을 발견 |
| 🤖 AI 피드백 | 누락 개념 강조, 연관 개념 및 꼬리 질문 생성 | 답변 보완 및 사고 확장 유도 |
| 🔥 몸풀기 퀴즈 (객관식) | 말하기 전 관련 개념을 빠르게 점검 | 사전 개념 활성화 |
| 📊 학습 리포트 | 취약 분야 분석, 활동 기록 시각화, 복습 대상 정리 | 학습 기록 정리 |

---

## ☁ Infra Architecture

<img width="1257" height="837" alt="infra-architecture" src="https://github.com/user-attachments/assets/7e71c949-b867-4503-9848-bfa1cfa77396" />


---

## 🚀 Run (Dev Environment)

### 1. env 파일 생성

**frontend/.env**

```
API_BASE_URL=http://localhost:8080/api
NEXT_PUBLIC_API_BASE_URL=http://localhost:8080/api
```

**backend/.env**

```
# =========================
# STT & AI
# =========================
GEMINI_API_KEY=Google_Gemini_Key
NAVER_CLOVA_CLIENT_ID=your_clova_id
NAVER_CLOVA_CLIENT_SECRET=your_clova_secret

# =========================
# DATABASE (docker-compose.dev 기준)
# =========================
DB_HOST=postgres
DB_PORT=5432
DB_USERNAME=postgres
DB_PASSWORD=root
DB_DATABASE=csbokbok_db

# =========================
# LOGGER
# =========================
LOG_LEVEL=debug
LOG_DIR=/app/logs
LOG_TO_FILE=false
```

### 2. 개발용 컨테이너 실행

```
docker compose -f docker-compose.dev.yml up --build
```

### 3. 접속

- Frontend → http://localhost:3000
- Backend → http://localhost:8080
- PostgreSQL → localhost:5432

### 4. 종료

```
docker compose -f docker-compose.dev.yml down
```

---

## 🧑‍🤝‍🧑 팀원 구성

|                          류지수                          |                           박혜린                            |                            정석찬                             |                         지은미                          |
| :------------------------------------------------------: | :---------------------------------------------------------: | :-----------------------------------------------------------: | :-----------------------------------------------------: |
| <img src="https://github.com/sw-dev-j.png" width="120"/> | <img src="https://github.com/mangoooooo1.png" width="120"/> | <img src="https://github.com/Standard-Chan.png" width="120"/> | <img src="https://github.com/jum0624.png" width="120"/> |
|         [@sw-dev-j](https://github.com/sw-dev-j)         |       [@mangoooooo1](https://github.com/mangoooooo1)        |      [@Standard-Chan](https://github.com/Standard-Chan)       |         [@jum0624](https://github.com/jum0624)          |