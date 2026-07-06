### TASK-023: Cron 디스패처(발송+재시도+실패기록)

**Milestone:** M5 - 알림
**Component:** 알림 디스패처
**Estimate:** M

**Goal:**
pending_notifications를 읽어 Slack/이메일로 발송하는 공유 발송 함수를 구현하고, (a) TASK-022의 요청 내 즉시 호출과 (b) Vercel Cron 백스톱 두 경로에서 재사용한다. 실패 시 재시도·기록한다.

**Action Items:**
- [ ] 공유 발송 함수 구현: `pending_notifications`에서 발송 대기 행을 `SELECT ... FOR UPDATE SKIP LOCKED`(또는 `pending→processing→sent` 상태전이)로 원자적 클레임 후 발송 — Vercel Cron은 best-effort라 중복/겹침 호출이 가능하므로 이 클레임 없이는 중복 발송 위험(AR-006)
- [ ] `POST /api/cron/dispatch-notifications` 구현(위 공유 함수 호출), `CRON_SECRET` 환경변수로 요청 인증, Vercel Cron 설정(**10~15분 간격** — 1분 간격은 Neon scale-to-zero를 깨서 불필요한 컴퓨트 비용 발생, DR-006 참조. 즉시 드레인 경로가 대부분을 커버하므로 이 간격으로도 체감 지연은 낮음)
- [ ] Slack Webhook HTTP POST 발송 구현
- [ ] 이메일 발송 서비스(Resend 등) 연동
- [ ] 실패 시 attempt_count 증가·last_error 기록, 최대 N회 재시도
- [ ] 같은 RegressionAlert에 대해 사용자가 처리(TASK-017의 dismiss/mark-issue-filed)하기 전까지 최초 1회만 발송

**Dependencies:**
- Blocked by: TASK-022, TASK-017
- Blocks: None

**Acceptance Criteria:**
- Slack Webhook 등록 후 회귀 발생 시 알림이 정상 수신된다
- 이메일 등록 후에도 동일하게 동작한다
- 같은 회귀가 다음 벤치마크 실행에서도 지속되는 경우, 무시 전까지 중복 발송되지 않는다
- 발송 실패 시 대시보드에서 실패 상태를 확인할 수 있다(TASK-017과 연동)
- 즉시 드레인 호출과 크론 백스톱이 같은 알림에 대해 동시에 실행되어도(겹침·중복 호출 시뮬레이션) 같은 알림이 두 번 발송되지 않는다
- Tests pass

**Related Requirements:** PRD-ALRT-REQ-002, PRD-ALRT-REQ-003, PRD-ALRT-REQ-004
**Related Decisions:** DR-006, AR-006

**Status:** Not Started
