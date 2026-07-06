### TASK-024: Free 등급 알림채널 차단 확인(E2E)

**Milestone:** M5 - 알림
**Component:** Web App
**Estimate:** S

**Goal:**
Free 등급 프로젝트는 외부 알림 채널을 등록할 수 없고 대시보드에서만 회귀를 확인할 수 있음을 E2E로 보장한다.

**Action Items:**
- [ ] Free 등급 UI에서 알림 채널 등록 화면을 업그레이드 안내로 대체
- [ ] TASK-021의 API 레벨 차단과 UI 레벨 안내가 일치하는지 통합 테스트

**Dependencies:**
- Blocked by: TASK-021
- Blocks: None

**Acceptance Criteria:**
- Free 등급 계정으로 알림 설정 화면 접근 시 등록 폼 대신 업그레이드 안내가 표시된다
- Tests pass

**Related Requirements:** PRD-ALRT-REQ-005
**Related Decisions:** None

**Status:** Not Started
