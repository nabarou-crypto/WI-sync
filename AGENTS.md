# WI-sync 식통 개발 규칙

## 시작 전 확인

1. [ARCHITECTURE](docs/ARCHITECTURE.md), [TEAM_HANDOFF](docs/TEAM_HANDOFF.md), [PRD](docs/PRD.md), 관련 역할 README를 읽는다.
2. `git status`, `git branch --show-current`로 재재 작업과 담당 브랜치를 확인한다. 최신 식통 변경은 main의 PR 병합 이후 반영한다.
3. PM의 확정 요구사항은 기획발표용 12월 17일 문서 기준이며, 식개 저장소에는 기업 원본·사진·개인정보·비밀정보를 넣지 않는다.

## 1차 MVP

- 승인 텍스트형 PDF 등록·정규화, 원문 대조와 규칙 검수, 담당자 승인, 승인 사진의 작업점 수동 지정, 음성 해설 웹 강좌·퀴즈, 사내 평가와 결과 기록을 우선한다.
- 근거 누락·상충·구판은 게시·출제를 보류한다. 식통 안전교육과 단계별 위험 사례는 기업이 승인한 범위에서 적용한다.
- 개발 8주차에 실제 작업자 시범교육과 사전·사후 평가를 수행한다. 미완료이면 인수를 보류한다. 정규화 합격률 등은 기업 협의 항목이다.
- HTML·CSS·JavaScript, Python·FastAPI, 사내 로컬 Ollama, 로컬 TTS·Whisper. 재재 교육 시제품은 SQLite를 사용한다. PostgreSQL 연동은 DB 담당자와 별도 확정이 필요하다.
- YOLO·OCR·물리 장비·신규 infra는 후속. 기존 마이그레이션 SQL은 교육 DB 실행에 필수다. 미니게임은 기업 협의.

## 폴더별 수정 규칙

| 영역 | 담당 브랜치 / 수정 기준 |
| --- | --- |
| frontend/ | feature/frontend. 화면·식용 UI·API 연결. 기존 dashboard/prototype와 styles 경로 유지, API 변경 시 WEB_API.md 대조 |
| backend/ | feature/backend. 업무 로직·권한·API, 다른 영역에서 DB 직접 접속 금지. API와 schemas 및 관련 검증 함께 확인 |
| ai/ | feature/ai. 프롬프트·모델·교육 초안. 출력 변경 시 승인 근거·예외 검사·평가셋 확인. 직접 게시 또는 장비 제어 금지 |
| backend/app/db/, infra/migrations/ | feature/database. 스키마와 쿼리·트랜잭션·버전 변경 관리, 기존 SQL 경로 및 데이터 보존 |
| contracts/, physical/ | 장비 도입 시 담당 확정. 식통 메시지 계약을 사용하고 서버 코드를 장비에 직접 import하지 않는다. 백엔드 명령 검증 및 장비 자체 비상 정지·연결 장애 안전 상태 구재 |
| docs/, .agents/ | feature/docs. PM 정리·기준 문서·역할별 인계. 확정 요구사항과 실측 상태 구분 |
| tests/ | 해당 기능 담당 및 QA. 기존 테스트 유지, 결과 기록 |
| scripts/, .github/ | 개발 환경·자동화. 기존 설치·실행 절차 유지, 신규 구성은 승인 범위에서 반영 |

실장비 명령·펌웨어 업로드·시리얼 쓰기는 승인된 장비·작업 범위에서만 실시한다. `main`은 PR 필수이며 강제 푸시를 금지한다. 팀원 브랜치의 변경은 식유 경로에 영향을 주는 경우 담당자와 조율한다.

## 채점 및 검증 명령

저장소 루트에서 실행한다. 재재 Python 테스트는 unittest 기반이다. Windows에서는 프로젝트 가상환경 Python을 사용할 수 있다. 설치 순서는 [scripts/README](scripts/README.md), [통합 검증 안내](docs/BACKEND_INTEGRATION_PROGRESS.md)를 따른다.

| 영역 | 실행 및 확인 |
| --- | --- |
| 단위·AI | `python -m unittest discover -s tests/unit -v` |
| API·DB·통합 | `python -m unittest discover -s tests/integration -v` |
| 웹 브라우저 | 로컬 대시보드 서버·Playwright 준비 후 `python tests/integration/browser_smoke.py` |
| JS 구문 | 필요한 JS 파일에 `node --check <파일 경로>` (ES 모듈은 모듈 컨텍스트에서 검사) |
| 문서·뼈대 | `git diff --check`, `git status --short` |
| 펌웨어·SIL·HIL | 장비·Mock 구재 후 해당 테스트를 구성한다. 실장비 없는 초기에는 계획 상태로 관리 |
| CI/CD | 워크플로우 도입 후 실제 검증 명령 연결 |

실행한 명령, 통과·실패·건너뜀과 원인을 기록한다. 특히 정규화는 값·단위·조건 모두 일치한 필드의 비율로 판정하고, 화면·음성·시범교육 기준은 PRD의 확정 및 협의 항목을 따른다.
