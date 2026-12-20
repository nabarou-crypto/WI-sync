# 팀원·AI 작업 인계

2026-12-20 원격 상태 확인 기준. 현재 기능을 유지하며 공통 구조와 문서를 보완했다.

## 작업 시작

- 본인 브랜치를 최신 상태로 확인한다. README의 GitHub 협업 절차를 따른다.
- AI에게 이 문서, 루트 AGENTS.md, docs/ARCHITECTURE.md, docs/PRD.md, 해당 영역 README 및 docs/WEB_API.md를 함께 제공한다.
- 작업 전 현재 브랜치와 최신 커밋, 변경 파일을 확인한다. 이후 작업은 할당받은 역할·요구사항과 관련된 파일을 수정하고 테스트 결과를 기록한다.
- 현재 동작하는 진입점은 교육 대시보드 `backend.app.main:app`과 SQL 없이 동작하는 로컬 AI 검수용 `backend.app.llm_api:app`이다. Windows 실행 명령은 docs/BACKEND_INTEGRATION_PROGRESS.md 및 scripts/README.md에 있다.

## 역할별 현황과 다음 작업

| 영역 / 브랜치 | 이번 조사에서 확인한 내용 | 다음 작업 |
| --- | --- | --- |
| PM / feature/docs | 공통 문서, 확정 기획 범위, 구조 및 역할 인계 | 기능별 요구사항과 인수 기준 유지, 변경 사항 리뷰 |
| Frontend / feature/frontend | 05a515d까지 IBM 스타일 13화면 시제품, main에는 대시보드 API 연동 화면 | 시제품·실제 API 연동의 차이 확인, 관리자 검수·작업점·강좌·시험 화면 연결 |
| Backend / feature/backend | cb98863의 문서/검수/인증/교육 API, main에 대시보드 연동 포함 | API 계약, 승인·권한·구판 차단 및 HTML 강좌 흐름 검증 |
| AI / feature/ai | a0e38d9까지 Ollama 공용 클라이언트·FastAPI 미리보기·게임/퀴즈/영상 초안, main에 반영 | 원문 근거 추적·정규화 규칙 및 로컬 음성 동기화, 승인 데이터 기반 강좌·퀴즈 검증 |
| DB / feature/database | 2ea8120까지 SQLite 교육 스키마·마이그레이션·개정 이력, main에서 SQL 사용 | 기존 데이터 보존, 승인·학습 기록과 계정 연동 조건 확인. 공식 PostgreSQL 전환 계획·데이터 이전 및 계정 연결 검증 |
| QA | main에 unittest 및 Playwright 브라우저 검증이 있음 | 정규화·승인 차단·강좌 재생·8주차 실자료 시범교육의 증거 확인 |

main의 확인 기준 커밋은 095a04c이다. 별도 브랜치 feature/backend-api-contract에는 API 명세 변경, feature/dashboard-backend-integration에는 병합된 대시보드 연동, feature/frontend-prototype에는 이전 시제품, feature/wi-sync-prototype-docs에는 시제품 문서가 확인됐다.

## 이번에 확인할 주요 차이

- PM이 공식 데이터베이스를 PostgreSQL로 확인했다. 12월 17일 기획서와 현재 교육 시제품 코드에는 SQLite가 남아 있다. DB 및 백엔드 담당자가 PostgreSQL 연동, 데이터 이전, 계정·역할 매핑을 계획하고 검증해야 한다.
- 현재 MP4·미니게임 관련 코드는 시제품에 존재한다. 확정 MVP는 음성 해설 웹 모션 강좌, 승인 단일 HTML 재생, 사내 웹 평가다. 기존 시제품 기능 상태와 MVP 인수 기준을 구분한다.
- main의 대시보드와 frontend 최신 시제품은 서로 다른 진행 상태다. 통합 시 기존 경로와 API 계약을 확인한다.
- 기존 DB 코드가 infra/migrations/를 읽는다. 신규 infra 확장은 후속이며 현재 SQL 경로는 반드시 보존한다.
- 실제 기업 자료, 최종 로컬 모델 성능, 평가 합격률 및 안전 시나리오의 범위는 확정된 실측 자료와 담당자 승인 기준으로 기록한다.

## 검증 현황

기존 통합 진행 문서의 기록은 합성 자료로 HTTP 23개 계약, unittest 12건 통과·Ollama 1건 건너뜀, Chromium 브라우저 테스트 통과다. 이번 구조 정리 작업의 검수는 변경 파일과 Git diff 및 폴더 추적 상태를 확인한다. 기존 결과를 최신 브랜치에서 재실행한 결과로 사용하지 않는다.
