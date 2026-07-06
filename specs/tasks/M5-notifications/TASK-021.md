### TASK-021: NotificationChannel 등록 API + 암호화

**Milestone:** M5 - 알림
**Component:** Web App
**Estimate:** M

**Goal:**
유료 등급 프로젝트가 Slack Webhook URL/이메일 주소를 등록할 수 있게 하고, 저장 시 암호화한다.

**Action Items:**
- [ ] NotificationChannel 테이블 마이그레이션
- [ ] `POST /api/v1/notification-channels` 구현(유료 등급만 허용, Free는 403+업그레이드 안내)
- [ ] AES-256-GCM 암호화/복호화 유틸 구현, 키는 환경변수(플랫폼 시크릿)로 관리

**Dependencies:**
- Blocked by: TASK-005, TASK-004
- Blocks: TASK-022, TASK-023, TASK-024

**Acceptance Criteria:**
- 유료 등급에서 Slack Webhook URL 등록 시 DB에 암호화된 값으로 저장된다(평문 확인 불가)
- Free 등급에서 등록 시도 시 거부되고 업그레이드 안내가 표시된다
- Tests pass

**Related Requirements:** PRD-ALRT-REQ-001, PRD-ALRT-REQ-005, PRD NFR-Security
**Related Decisions:** DR-007

**Status:** Not Started
