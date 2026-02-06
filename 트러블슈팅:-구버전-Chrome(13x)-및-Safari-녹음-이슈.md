- 관련 PR:
  - [#201](https://github.com/boostcampwm2025/web14-B4/pull/201) 참고
  - [#253](https://github.com/boostcampwm2025/web14-B4/pull/253) 참고

## 1️⃣ 오류 내용

### 1-1. 구버전 Chrome(13x)에서 STT 변환 실패

- 현상: 구버전 Chrome(13x)에서 녹음은 정상(재생도 가능)인데, STT 변환 요청시 CLOVA Speech가 `지원하지 않는 파일 포맷` 오류 반환
- 특이점: 문제 버전과 정상 버전 모두 mimeType이 동일하게 `audio/webm;codecs=opus`로 보임
- 상세 내용 및 로그는 관련 이슈 [#182](https://github.com/boostcampwm2025/web14-B4/issues/182) 참고

### 1-2. Safari에서 녹음 결과가 0바이트

- 현상: Safari에서 말하기 연습 답변 녹음 시 0바이트 파일 생성
- 특이점: Safari도 mimeType이 `audio/webm;codecs=opus` 로 보이는데도 0바이트 파일 생성
- 상세 내용 및 로그는 관련 이슈 [#200](https://github.com/boostcampwm2025/web14-B4/issues/200) 참고

---

## 2️⃣ 오류 원인

### 2-1. Chrome 13x: MediaRecorder WebM 컨테이너 메타데이터 누락 이슈
- 관련 링크: https://issues.chromium.org/issues/40482588
- MediaRecorder가 만든 WebM에 메타데이터가 누락될 수 있다는 이슈가 게시됨
- 이 경우에 브라우저에서 재생은 될 수 있어도 서버/외부 디코더(STT)가 컨테이너 파싱 단계에서 실패 → 지원하지 않는 포맷과 같은 오류를 낼 수 있음
- mimeType이 같아도 파일 내부 컨테이너 메타 정보가 다르면 STT가 디코딩 실패할 수 있음

### 2-2. Safari: MediaRecorder가 빈 Blob(0 size)을 반환하는 이슈
- 관련 링크: https://bugs.webkit.org/show_bug.cgi?id=212274
- empty blob을 반환하는 MediaRecorder 이슈가 게시됨

---

## 3️⃣ 해결 방안

### 3-1. 브라우저/버전별 녹음 엔진 분기 (RecordRTC 조건부 도입)
- Safari 또는 Chrome 139 미만: `RecordRTC`로 WAV 녹음
- 그 외 최신 Chrome/Edge: 기존 `MediaRecorder`로 WebM 유지
- 목적:
  - Safari 0바이트 생성 케이스를 프론트에서 원천 차단 후 정상 처리
  - Chrome 13x 파일 포맷 오류 해결
  - 정상 브라우저는 기존 방식 유지로 리스크 최소화

### 3-2. 업로드 파일 정보 단일화: `audioManifest` 도입
- 녹음 결과를 `{ blob, mimeType, extension, filename }` 형태로 관리하여 타입/확장자/파일명 불일치로 디코딩 실패할 여지 제거
- STT 변환 요청시 `audioManifest` 기반으로 `File` 생성하도록 통일

### 3-3. MediaRecorder 종료 타이밍 개선 (flush 보장)
- `stop()` 전에 `requestData()` 호출
- `onstop` 이후에 스트림 정리    
- 마지막 chunk/메타데이터가 덜 써진 상태로 파일이 생성되는 리스크를 낮춤

### 3-4. 백엔드 User-Agent 로깅 추가
- STT 변환 요청 처리시 브라우저/버전/mimeType 메타정보를 추가적으로 로깅하여 빠르게 오류 추적 가능

---

## 4️⃣ 결과
- 버그 유발 요소 제거하여 STT 변환 안정성 높임
- 13x Chrome 및 Safari 녹음 파일 STT 변환 정상 처리
- 세부 내용 및 상세 의사결정 방향은 관련 PR [#201](https://github.com/boostcampwm2025/web14-B4/pull/201) 참고
- 추후 네이버웨일, 파이어폭스 등 다른 브라우저도 테스트하여 대응 예정

---

## 5️⃣ 이후 변경사항(2026.02.05) - 녹음 포맷 WAV 통일

### 5-1. 의사 결정 배경
- 기존 WebM 기반 녹음 방식에서는 재생바에 녹음 시간이 정상적으로 표시되지 않는 문제 발생(WAV 파일은 정상 표시) (관련 이슈 [#223](https://github.com/boostcampwm2025/web14-B4/issues/223) 참고)
- 해당 현상은 MediaRecorder로 생성된 WebM 파일에 `duration` 등 메타데이터가 누락되거나 부정확하게 기록되는 버그로 추정됨
- 브라우저별 WebM 처리 차이를 개별적으로 보완하는 방식은 지속적인 유지보수 비용과 예외 처리를 증가시킬 가능성이 높다고 판단하여,
- 모든 브라우저에서 동일한 포맷으로 녹음 방식을 통일함

### 5-2. 적용 내용
- 녹음 포맷을 WAV (mono, 16kHz) 로 통일
- 모든 브라우저에서 RecordRTC 기반 WAV 녹음 사용
- 관련 PR [#253](https://github.com/boostcampwm2025/web14-B4/pull/253) 참고

### 5-3. 결정 근거
- WAV 포맷은 메타데이터 구조가 명확하여 재생 시간 표시가 안정적
- CLOVA Speech에서 공식적으로 지원하는 포맷
- 최대 녹음 시간(3분) 기준 파일 크기 증가가 서버 처리 가능 범위
- 브라우저/버전별 분기 제거로 입력 데이터 일관성 및 유지보수성 향상

### 5-4. 기타
- 최신 버전 edge, chrome(13x 버전 포함), safari, NAVER whale 브라우저 CLOVA speech 정상 처리 테스트 완료