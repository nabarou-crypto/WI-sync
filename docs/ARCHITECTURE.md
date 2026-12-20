# WI-sync 아키텍처

2026-12-20 팀 공통 구조 확정. 12월 17일 기획발표용 기획서·요구사항·분석정의서를 기준으로 MVP를 설계한다. 현재 구현과 예정 파일을 함께 표시한다. 신규 기능 파일은 담당자 구현 시 추가한다.

- HTML·CSS·JavaScript, Python·FastAPI, 사내 로컬 Ollama, 로컬 TTS·Whisper, 공식 데이터베이스는 PostgreSQL이다.
- 2026-12-20 PM이 공식 DB를 PostgreSQL로 확정했다. 12월 17일 제출 기획서는 SQLite로 작성됐으며, 현재 GitHub 교육 시제품도 SQLite로 동작한다. DB 담당자는 기존 데이터와 스키마를 보존하면서 PostgreSQL 전환 및 계정 연결을 검증한다.
- 물리 장비는 미정이다. 후속 도입 후보는 ESP32, 버튼·상태 LED, Wi-Fi·MQTT, PlatformIO·Arduino C++, Python Mock이다.
- 인프라 신규 구성은 후속 단계로 보류한다. 기존 `infra/migrations/` SQL은 현재 교육 DB 실행에 필수이므로 유지한다.

## 확정 폴더 트리

```text
WI-sync/
|-- frontend/                     # 프론트엔드 | 웹 화면·공용 UI·백엔드 연결
|   |-- README.md                 # 안내 | 교육 화면 역할 및 연동 경로
|   |-- pages/                    # 화면 | 페이지별 HTML·JavaScript
|   |   |-- admin/                # 관리자 | 지침서 등록·검수·게시 (예정)
|   |   |-- training/             # 교육 | 공정별 강좌 및 안전교육 (예정)
|   |   |-- assessment/           # 평가 | 퀴즈·점수·오답·학습 결과 (예정)
|   |   |-- devices/              # 장비 | 상태 확인·원격 제어 (후속)
|   |   |-- dashboard/            # 대시보드 | 현재 FastAPI 연동 화면
|   |   `-- prototype/            # 시제품 | 화면 흐름과 디자인 시연
|   |-- components/               # UI | 버튼·표·카드 등 공용 구성 요소
|   |-- assets/                   # 리소스 | 새 공용 이미지·아이콘 등
|   |-- styles/                   # 스타일 | 기존 CSS·테마·폰트 경로
|   |-- services/                 # API | 서버 요청·응답 및 오류 처리
|   |-- types/                    # 데이터 형식 | 공용 JS 데이터 계약
|   |-- videos/                   # 콘텐츠 | 강좌·영상 재생 역할 안내
|   |-- quizzes/                  # 콘텐츠 | 문항·점수 조회 역할 안내
|   `-- games/                    # 콘텐츠 | 미니게임 (기업 협의)
|-- backend/                      # 백엔드 | API·업무 로직·데이터베이스
|   |-- README.md                 # 안내 | 로컬 AI API 및 백엔드 연동
|   |-- requirements.txt          # 의존성 | 현재 Python 실행 환경
|   |-- app/                      # 서버 | FastAPI 애플리케이션
|   |   |-- main.py               # 실행 | 교육 API와 대시보드 진입점
|   |   |-- llm_api.py            # 실행 | 개발 전용 로컬 AI API
|   |   |-- api/                  # API | 기존 교육·인증 라우트 유지
|   |   |-- auth/                 # 인증 | 역할 및 접근 제어 전용 공간
|   |   |-- documents/            # 문서 | PDF 추출·원본 관리
|   |   |-- reviews/              # 검수 | 오류·모순·누락 및 승인 처리
|   |   |-- training/             # 교육 | 강좌·문항 생성·게시 처리
|   |   |-- assessments/          # 평가 | 평가 업무 분리 시 사용
|   |   |-- routers/              # 라우터 | 기존 로컬 LLM HTTP 연결
|   |   |-- services/             # 서비스 | 업무 처리 조율
|   |   |-- workers/              # 작업 | 장시간 생성 처리
|   |   |-- devices/              # 장비 | 등록·상태·명령 관리 (후속)
|   |   |-- messaging/            # 통신 | MQTT 송수신 (후속)
|   |   `-- db/                   # DB | DB 연결·트랜잭션·기록 (PostgreSQL 전환 예정)
|   `-- schemas/                  # 스키마 | API 요청·응답 및 검증
|-- ai/                           # AI | 문서 분석 및 교육 초안
|   |-- README.md                 # 안내 | 모델 및 역할별 사용 방법
|   |-- models/                   # 모델 | 모델 저장 위치 안내, 실파일 Git 제외
|   |-- prompts/                  # 프롬프트 | 역할별 입력·출력 기준
|   |-- llm/                      # 호출 | 기존 Ollama 공용 클라이언트
|   |-- agents/                   # 에이전트 | 교육 콘텐츠 생성 단계
|   |-- document/                 # 추출 | 기존 PDF 처리 코드
|   |-- validators/               # 검증 | 승인 데이터·근거·출력 규칙
|   |-- audio/                    # 음성 | TTS·Whisper 공용 기능
|   |-- tts/                      # 음성 | 기존 음성 역할 안내
|   |-- perception/               # 인식 | 비전·센서 판단 (후속)
|   |-- vision/                   # 비전 | 기존 사진 인식 역할 안내
|   `-- evaluations/              # 평가 | 합성 예제·기대값·검증 기준
|-- physical/                     # 피지컬 | 장비별 펌웨어·통신·안전 (뼈대)
|   |-- common/                   # 공통 | 장비 재사용 가능한 기능
|   |   |-- drivers/              # 드라이버 | 센서·액추에이터 제어
|   |   |-- communication/        # 통신 | MQTT 클라이언트
|   |   `-- safety/               # 안전 | 비상 정지·명령 재검증·연결 장애 대응
|   |-- devices/                  # 장비 | 장비별 독립 구현
|   |   `-- feedback-button/      # 후보 | 만족도 버튼 장비
|   |       |-- firmware/         # 펌웨어 | 버튼 입력·LED 동작
|   |       |-- config/           # 설정 | 보드·GPIO·통신 설정
|   |       `-- hardware/         # 하드웨어 | 회로·배선·부품 사양
|   `-- simulator/                # 모의 장비 | 실제 장비 없이 개발·검증
|       `-- wokwi/                # 모의 회로 | 회로 시뮬레이션 후보
|-- contracts/                    # 공용 계약 | 서버·AI·펌웨어 메시지 스키마
|   `-- devices/                  # 장비 계약 | 등록·상태·센서·명령·결과 규격 (후속)
|-- infra/                        # 인프라 | 기존 마이그레이션 유지, 신규 확장 후속
|   |-- migrations/               # DB | 현재 SQLite 초기 생성·개정 SQL
|   |-- docker/                   # 배포 | 기존 빈 폴더
|   `-- mqtt/                     # 통신 | 기존 빈 폴더
|-- scripts/                      # 개발 환경 | 기존 Windows 설치·실행 도구
|-- .github/                      # GitHub | 팀 협업·자동 검사 자리
|   `-- workflows/                # CI/CD | 자동 테스트·빌드·배포 (예정)
|-- docs/                         # 문서 | 제품 요구사항·연동·진행 기준
|   |-- PRD.md                    # 요구사항 | 확정 MVP 및 인수 조건
|   |-- ARCHITECTURE.md           # 구조 | 현재 문서
|   |-- TEAM_HANDOFF.md           # 인계 | 담당자·AI 작업 시작 기준 및 현황
|   |-- PROGRESS.md               # 진행 | 이전 작업과 검증 기록
|   |-- WEB_API.md                # 연동 | 현재 웹 API 계약
|   |-- BACKEND_INTEGRATION_PROGRESS.md # 연동 | 대시보드 통합 검증 및 실행 방법
|   |-- HARDWARE.md               # 장비 | 구성도·부품·회로 사양
|   |-- PROTOCOL.md               # 통신 | 장비 메시지·연결 방법
|   `-- SAFETY.md                 # 안전 | 장비 제어·비상 정지 기준
|-- .agents/                      # 에이전트 | 역할별 작업 지원
|   |-- agents/                   # 역할 | 영역별 에이전트 규칙
|   |-- skills/                   # 스킬 | 반복 작업 절차
|   |-- hooks/                    # 훅 | 변경 시 검사 규칙
|   `-- mcp/                      # MCP | 개발 도구 연결·접근 권한
|-- tests/                        # 검증 | 실행 결과 및 회귀 검사
|   |-- unit/                     # 단위 | 개별 기능·AI 호출
|   |-- integration/              # 통합 | API·DB·AI와 대시보드 브라우저 연동
|   |-- e2e/                      # 사용자 흐름 | 전체 화면 및 강좌 재생
|   |-- firmware/                 # 펌웨어 | 장비 코드 단위 테스트 (후속)
|   |-- sil/                      # 모의 장비 | 통신·명령·장애 시험 (후속)
|   `-- hil/                      # 실장비 | 하드웨어 안전 및 연동 (후속)
|-- AGENTS.md                     # 공통 | 수정 범위·검증 명령
|-- README.md                     # 안내 | 시작 방법 및 협업 절차
|-- .env.example                  # 환경 | 공개 가능한 변수 이름 예시
`-- .gitignore                    # Git | 비밀정보·기업 자료·빌드 파일 제외
```

빈 폴더에는 .gitkeep 또는 역할 안내 README.md를 둔다. 현재 실제 구현이 있는 dashboard, prototype, styles, api/auth.py, api/training.py, ai/agents/video 등의 경로를 사용한다. 향후 역할별 폴더 이동은 참조·테스트를 함께 변경하는 별도 작업이다.

## 데이터 흐름

1. 관리자 등록 → FastAPI → 페이지별 PDF 추출 → 로컬 LLM 정규화 → 규칙 검사·원문 검수 → 승인 데이터·사진 작업점 → 강좌·퀴즈 초안 → 담당자 승인 → 사내 웹 수강·평가 → DB(PostgreSQL 목표, 현재 시제품 SQLite).
2. 승인 강좌는 오프라인 단일 HTML로 재생한다. 시험과 DB 기록은 사내 웹에서 처리한다.
3. 후속 장비는 센서 → 디바이스 → MQTT → backend → AI(필요시) → frontend 순서로 연결한다. 제어는 frontend → backend 권한·값·만료 검증 → MQTT → 펌웨어 검증 → 장비로 연결한다. 비상 정지와 통신 장애 시 안전 상태 복귀는 장비 자체에서 처리한다.

## 확장 순서

현재 MVP는 등록·정규화·검수, 수동 작업점, 강좌·문항 승인·게시와 교육 평가를 우선한다. 개발 8주차에 실제 시범교육을 실시한다. 공통 안전교육과 시범 범위의 단계별 경고·위험 사례는 기업 승인 범위에서 적용한다. YOLO, 스캔 PDF OCR, 미니게임, 자동 장비 제어, 장비 스키마 구현은 후속으로 검토한다. 신규 Docker, MQTT 브로커, n8n, 장비 프로비저닝, OTA 구성은 infra 도입 단계에서 추가한다. 모델·사진·작업자료는 기업 승인 범위로 사용한다.
