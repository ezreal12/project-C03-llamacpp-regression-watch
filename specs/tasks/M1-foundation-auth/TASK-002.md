### TASK-002: GitHub App 매니페스트 & 설치 플로우

**Milestone:** M1 - 기반 인프라 & 프로젝트 등록
**Component:** Web App (GitHub App 연동)
**Estimate:** M

**Goal:**
GitHub App을 등록하고, 사용자가 자신의 리포에 설치할 수 있는 플로우를 구현한다.

**Action Items:**
- [ ] GitHub App 매니페스트 작성(권한 스코프: repository metadata read, webhook)
- [ ] 설치(installation) 콜백 엔드포인트 구현
- [ ] installation_id 수신·전달 흐름 구현(TASK-004의 Project 생성과 연계)

**Dependencies:**
- Blocked by: TASK-001
- Blocks: TASK-003, TASK-004, TASK-025

**Acceptance Criteria:**
- 테스트 GitHub 계정으로 App 설치 시 콜백이 installation_id를 정상 수신한다
- Typecheck passes

**Related Requirements:** PRD-TIER-REQ-001(가시성 확인의 전제), PRD-FORK-REQ-001(원본/포크 무관 설치 허용)
**Related Decisions:** DR-005

**Status:** Not Started
