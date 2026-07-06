### TASK-019: AlertActionLog 기록

**Milestone:** M4 - 대시보드
**Component:** Web App / Data
**Estimate:** S

**Goal:**
RegressionAlert 상태 변경(생성/무시/이슈제기)마다 AlertActionLog에 append-only로 기록한다.

**Action Items:**
- [ ] AlertActionLog 테이블 마이그레이션(id, alert_id, action, created_at)
- [ ] TASK-012(생성)·TASK-017(무시/이슈제기)에서 각각 로그 행 추가

**Dependencies:**
- Blocked by: TASK-012, TASK-017
- Blocks: None

**Acceptance Criteria:**
- 알림 생성→무시 흐름에서 AlertActionLog에 2개 행(created, dismissed)이 순서대로 쌓인다
- Tests pass

**Related Requirements:** PRD NFR-Auditability
**Related Decisions:** §2.2, §5.2

**Status:** Not Started
