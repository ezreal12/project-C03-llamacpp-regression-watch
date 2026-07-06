### TASK-010: Free 등급 HardwareProfile 1개 제한

**Milestone:** M2 - 벤치마크 실행 & 업로드
**Component:** Web App
**Estimate:** S

**Goal:**
Free 등급 프로젝트는 HardwareProfile을 1개까지만 등록할 수 있게 한다.

**Action Items:**
- [ ] `POST /hardware-profiles`에 티어 검증 추가(2번째 등록 시도 시 거부)
- [ ] 거부 응답에 업그레이드 안내 메시지 포함

**Dependencies:**
- Blocked by: TASK-009
- Blocks: TASK-020

**Acceptance Criteria:**
- Free 등급에서 2번째 HardwareProfile 등록 시도 시 거부되고 업그레이드 안내가 표시된다
- 유료 등급에서는 제한 없이 등록된다
- Tests pass

**Related Requirements:** PRD-TIER-REQ-002, PRD-TIER-REQ-005
**Related Decisions:** §5.2

**Status:** Not Started
