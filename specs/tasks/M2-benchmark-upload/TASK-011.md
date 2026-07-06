### TASK-011: 업로드 실패 처리 & CI 로그 기록

**Milestone:** M2 - 벤치마크 실행 & 업로드
**Component:** rwatch CLI / GitHub Action
**Estimate:** S

**Goal:**
벤치마크 실행 또는 업로드 실패 시 원인을 CI 로그에 남기고 조용히 무시하지 않는다.

**Action Items:**
- [ ] 빌드 실패/타임아웃/네트워크 오류를 구분해 에러 메시지 출력(TASK-007의 타임아웃 vs 비정상종료 구분 로직 재사용)
- [ ] GitHub Action 로그에 실패 사유가 표시되도록 exit code·stderr 정리

**Dependencies:**
- Blocked by: TASK-007
- Blocks: None

**Acceptance Criteria:**
- 네트워크 오류로 업로드 실패 시 CI 로그에 명확한 원인이 남고 Action이 실패 상태로 표시된다
- Tests pass

**Related Requirements:** PRD-BENCH-REQ-004
**Related Decisions:** None

**Status:** Not Started
