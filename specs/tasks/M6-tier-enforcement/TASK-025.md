### TASK-025: GitHub 웹훅(가시성 변경) 리시버

**Milestone:** M6 - 티어 접근제어 완성
**Component:** Web App
**Estimate:** M

**Goal:**
리포지토리 가시성이 변경되면 GitHub 웹훅을 통해 즉시 감지한다.

**Action Items:**
- [ ] `POST /api/webhooks/github`에 `repository` 이벤트(visibility 변경) 핸들러 추가
- [ ] 웹훅 서명 검증 구현(보안)
- [ ] Public→Private 전환 감지 시 Project.tier 재평가 트리거

**Dependencies:**
- Blocked by: TASK-002, TASK-004
- Blocks: TASK-027

**Acceptance Criteria:**
- 테스트 리포를 Private로 전환하면 웹훅이 수신되고 서버가 이를 인지한다
- 웹훅 서명이 유효하지 않으면 거부된다
- Tests pass

**Related Requirements:** PRD-TIER-REQ-004
**Related Decisions:** DR-005

**Status:** Not Started
