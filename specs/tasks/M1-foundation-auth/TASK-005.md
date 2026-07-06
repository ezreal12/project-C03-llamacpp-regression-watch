### TASK-005: 프로젝트 소유권 기반 API 접근제어 미들웨어

**Milestone:** M1 - 기반 인프라 & 프로젝트 등록
**Component:** Web App
**Estimate:** S

**Goal:**
모든 프로젝트 관련 API 요청에 대해 요청자가 해당 프로젝트의 소유자인지 검증하는 공통 미들웨어를 만든다.

**Action Items:**
- [ ] 세션 사용자 ↔ Project.owner_user_id 검증 미들웨어 구현
- [ ] 소유하지 않은 프로젝트 데이터 접근 시 403 반환 확인

**Dependencies:**
- Blocked by: TASK-003, TASK-004
- Blocks: TASK-009, TASK-015, TASK-016, TASK-017, TASK-021

**Acceptance Criteria:**
- 소유하지 않은 프로젝트의 설정 변경 API 호출 시 403이 반환된다
- Typecheck passes
- Tests pass

**Related Requirements:** PRD NFR-Identity, PRD NFR-Isolation, PRD-FORK-REQ-004
**Related Decisions:** §2.2(Quality Attributes)

**Status:** Not Started
