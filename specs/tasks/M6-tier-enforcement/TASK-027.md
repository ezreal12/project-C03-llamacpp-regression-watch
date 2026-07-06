### TASK-027: Private 전환 시 서비스 중단 + 업그레이드 안내

**Milestone:** M6 - 티어 접근제어 완성
**Component:** Web App
**Estimate:** S

**Goal:**
Free 등급 프로젝트의 저장소가 Private로 전환되면 즉시 벤치마크 수집·회귀감지·알림을 중단하고 업그레이드 안내를 표시한다.

**Action Items:**
- [ ] Project.tier를 "suspended" 등으로 전환하는 상태 처리
- [ ] 이후 업로드 API가 suspended 상태 프로젝트 요청을 거부하고 업그레이드 안내 응답
- [ ] 대시보드에 업그레이드 안내 배너 표시

**Dependencies:**
- Blocked by: TASK-025, TASK-026
- Blocks: None

**Acceptance Criteria:**
- Public→Private 전환 후 다음 벤치마크 업로드가 거부되고 업그레이드 안내가 표시된다
- 유료로 업그레이드하면 정상 재개된다
- Tests pass

**Related Requirements:** PRD-TIER-REQ-004
**Related Decisions:** None

**Status:** Not Started
