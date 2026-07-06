### TASK-020: Free 등급 대시보드 표시 제한

**Milestone:** M4 - 대시보드
**Component:** Web App(대시보드)
**Estimate:** S

**Goal:**
Free 등급 프로젝트의 대시보드에서 30일 초과 히스토리와 2번째 이상 HardwareProfile을 표시하지 않는다.

**Action Items:**
- [ ] dashboard-data API에서 티어별 히스토리 기간·HardwareProfile 개수 필터링(조회 실패 시 에러 상태 처리 포함)
- [ ] 2번째 HardwareProfile 등록 시도 UI에 업그레이드 안내 표시(TASK-010과 연동), `role="status"` 등 스크린리더가 인지 가능한 영역에 배치

**Dependencies:**
- Blocked by: TASK-016, TASK-010
- Blocks: None

**Acceptance Criteria:**
- Free 등급 프로젝트에서 31일 이전 데이터가 그래프에 표시되지 않는다
- 티어 제한 조회 실패 시에도 사용자에게 에러 상태가 표시된다(제한이 조용히 무시되지 않는다)
- 업그레이드 안내는 명확한 텍스트로 표시되고 스크린리더가 인지 가능한 영역(`role="status"` 등)에 위치한다
- Tests pass

**Related Requirements:** PRD-DASH-REQ-006
**Related Decisions:** §2.2

**Status:** Not Started
