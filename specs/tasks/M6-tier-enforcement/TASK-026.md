### TASK-026: 업로드 시점 가시성 재확인 폴백

**Milestone:** M6 - 티어 접근제어 완성
**Component:** Web App
**Estimate:** S

**Goal:**
웹훅 유실에 대비해 매 BenchmarkRun 업로드 시점에도 리포 가시성을 재확인한다.

**Action Items:**
- [ ] `POST /benchmark-runs` 처리 흐름에 가시성 재확인 단계 추가(GitHub API)
- [ ] 재확인 결과가 기존 tier와 다르면 TASK-027의 처리 로직 트리거

**Dependencies:**
- Blocked by: TASK-009
- Blocks: TASK-027

**Acceptance Criteria:**
- 웹훅이 도착하지 않아도, 다음 벤치마크 업로드 시점에 Private 전환이 감지된다
- Tests pass

**Related Requirements:** PRD-TIER-REQ-003
**Related Decisions:** §6.1(웹훅 유실 대비 폴백)

**Status:** Not Started
