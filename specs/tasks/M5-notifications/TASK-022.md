### TASK-022: pending_notifications 아웃박스 적재

**Milestone:** M5 - 알림
**Component:** Web App
**Estimate:** S

**Goal:**
RegressionAlert 생성 시 등록된 채널 각각에 대해 pending_notifications에 발송 대기 항목을 적재한다.

**Action Items:**
- [ ] pending_notifications 테이블 마이그레이션(id, alert_id, channel_id, status, attempt_count, last_error, created_at)
- [ ] TASK-012의 RegressionAlert 생성 로직에서 프로젝트의 NotificationChannel 목록을 조회해 적재
- [ ] 적재 직후 같은 요청 안에서 TASK-023의 발송 함수를 즉시 1회 호출(드레인 시도) — DB가 이미 깨어있는 시점을 활용해 Neon scale-to-zero를 지키면서도 대부분의 알림을 즉시 발송(DR-006 하이브리드 설계)

**Dependencies:**
- Blocked by: TASK-012, TASK-021
- Blocks: TASK-023

**Acceptance Criteria:**
- RegressionAlert 생성 시 등록된 채널 수만큼 pending_notifications 행이 생성된다
- Tests pass

**Related Requirements:** PRD-ALRT-REQ-002
**Related Decisions:** DR-006

**Status:** Not Started
