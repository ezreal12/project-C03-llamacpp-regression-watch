### TASK-017: RegressionAlert 목록 + 무시/이슈제기 액션

**Milestone:** M4 - 대시보드
**Component:** Web App(대시보드)
**Estimate:** M

**Goal:**
대시보드에 RegressionAlert 목록을 표시하고 "무시"/"이슈제기 링크" 액션을 제공한다.

**Action Items:**
- [ ] RegressionAlert 목록 UI 구현(로딩/빈 상태/에러 상태 포함)
- [ ] `POST /api/v1/alerts/:id/dismiss` 구현(status → dismissed, 이후 재알림 중단) — 무시는 재알림을 영구 중단시키는 사실상 되돌리기 어려운 조작이므로 클릭 전 확인 단계 또는 처리 직후 짧은 시간 동안의 취소(undo) 동선을 둔다
- [ ] `POST /api/v1/alerts/:id/mark-issue-filed` 구현
- [ ] 무시/이슈제기 버튼을 키보드로 조작 가능한 `<button>` 요소로 구현하고, 각 버튼에 어떤 알림에 대한 액션인지 스크린리더가 식별 가능한 접근성 이름(aria-label 또는 텍스트)을 부여
- [ ] API 호출 성공/실패를 `aria-live` 영역으로 알리는 토스트/인라인 상태 표시 구현

**Dependencies:**
- Blocked by: TASK-012, TASK-005
- Blocks: TASK-018, TASK-019, TASK-023

**Acceptance Criteria:**
- "무시" 클릭 시 알림이 처리됨으로 표시되고 이후 재알림되지 않는다(TASK-023 연동 검증)
- 무시는 확인 단계 또는 처리 후 짧은 시간 내 취소(undo) 중 하나를 통해 실수로 인한 영구 손실을 방지한다
- dismiss/mark-issue-filed API 호출 실패 시 사용자에게 실패가 표시되고 알림 상태가 원상태로 남는다
- 무시/이슈제기 버튼은 키보드(Tab/Enter/Space)로 조작 가능하며 시각적 포커스 표시를 가진다
- 각 버튼은 스크린리더가 어떤 알림에 대한 액션인지 식별 가능한 접근성 이름을 가진다
- RegressionAlert가 없는 프로젝트는 목록에 "회귀 없음" 등 빈 상태 메시지를 표시한다
- 목록 조회 실패 시 재시도 가능한 에러 메시지를 표시한다
- Typecheck passes
- Tests pass

**Related Requirements:** PRD-DASH-REQ-003, PRD-DASH-REQ-004
**Related Decisions:** None

**Status:** Not Started
