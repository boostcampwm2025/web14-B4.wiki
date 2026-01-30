> "CS 뽁뽁"팀 서비스의 CI/CD 파이프라인과 운영 인프라(NCP) 아키텍처, 그리고 실제 트래픽 흐름을 설명하는 문서입니다. 

## 🧩 GitHub (CI/CD 프로세스)
GitHub Repo는 박스는 소스 코드 저장소이자 자동화 워크플로우가 실행되는 환경

**CI: Test & Build**  
- `ci.yml` 워크플로우로, main 또는 dev 브랜치에 코드가 푸시되면 실행된다.  
- 프론트엔드와 백엔드 코드를 각각 체크아웃하고, 의존성 설치(npm ci) 및 빌드 테스트(npm run build)를 수행하여 코드의 유효성을 검증한다. 
- 이를 통해 배포 이전 단계에서 빌드 오류 및 설정 문제를 사전에 차단한다.  

**Release Drafter**  
- `release.yml` 워크플로우로, PR에 지정된 라벨을 기반으로 릴리즈 노트를 자동으로 초안을 작성하고 버전을 관리한다.

**CD**    
- `deploy.yml` 워크플로우로 main 브랜치에 코드가 병합될 때만 실행된다.  
- Build & Push: Dockerfile을 기반으로 이미지를 빌드하고 외부 레지스트리(Docker Hub)로 전송한다.  
- SCP & SSH: 설정 파일(docker-compose.yml, nginx.conf)을 운영 서버로 전송(scp)하고, 원격 접속(ssh)하여 배포 명령을 실행한다.  

## 📦 Docker Hub
- 컨테이너 이미지를 저장하는 중앙 저장소  
- GitHub Actions에서 빌드된 client-app과 server-app 이미지를 저장하는 역할이다.  
- Push (GitHub → Docker Hub): CD 과정에서 생성된 최신 이미지가 업로드되는 경로이다.  
- Pull (Docker Hub → Web Server): 운영 서버가 배포 시점에 최신 이미지를 다운로드하는 경로이다.  

## ☁️ Naver Cloud Platform 
- 실제 서비스가 구동되는 운영 환경으로 보안을 위해 두 개의 서브넷(Subnet)으로 분리되어 있다.   
   
**A. 🔐 Public Subnet (공인 네트워크 영역)**
- 외부 인터넷과 통신이 가능한 영역으로 여기에 Web Server (Docker Host)가 위치한다.  
- Web Server (Docker Host): Docker Engine이 설치된 가상 서버. 내부에서 Docker Compose를 통해 여러 컨테이너를 실행한다.  
  - Nginx (80/443)  
     - Reverse Proxy 역할을 수행하며 외부의 HTTP(80), HTTPS(443) 요청을 수신한다.  
     - 요청 경로에 따라 내부의 Frontend(3000) 또는 Backend(8080) 컨테이너로 트래픽을 라우팅한다.  
  - Frontend (Next.js)
     - 3000번 포트에서 실행되는 프론트엔드 애플리케이션 컨테이너로 주로 UI를 제공한다.  
  - Backend (NestJS)  
     - 8080번 포트에서 실행되는 백엔드 애플리케이션 컨테이너로 주로 비즈니스 로직을 처리하고 DB와 통신한다.  

**B. 🗄️ Private Subnet (사설 네트워크 영역)**  
- 외부 인터넷에서의 직접 접근이 차단된 보안 영역이다.  
 - PostgreSQL (5432)  
   - 관계형 데이터베이스 시스템이다.
   - 오직 허용된 내부 네트워크(Public Subnet의 Backend 서버 등)에서만 5432 포트로 접속이 가능하다.  

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/b5eb3150-3643-4eae-99c3-a560427ffe68" />  

## 🔄 데이터 및 트래픽 흐름 
다이어그램에 표시된 선을 기준으로 한 실제 데이터 및 제어 흐름에 대한 설명  
- **Push**: GitHub Actions(CD)가 빌드한 이미지를 Docker Hub에 업로드하는 트래픽이다.
- **Pull**: Web Server가 Docker Hub에서 최신 이미지를 다운로드하는 트래픽이다.  
- **SCP & SSH**: GitHub Actions(CD)가 Web Server에 접속하여 설정 파일을 복사하고(scp), 쉘 명령(docker compose up)을 실행하는 제어 흐름이다.  
- **Nginx → Frontend/Backend**: Nginx가 외부 요청을 내부 컨테이너의 포트(3000, 8080)로 전달하는 프록시 트래픽이다.  
- **Frontend → Backend**: Frontend(Next.js) 서버가 데이터 처리를 위해 Backend(NestJS)의 API를 호출하는 내부 HTTP 요청이다. Docker 네트워크`(http://backend:8080)`를 통해 통신한다.  
- **Backend → DB**: Backend 서버가 데이터 조회/저장을 위해 Private Subnet에 있는 PostgreSQL에 TCP 연결을 맺는 흐름이다.  