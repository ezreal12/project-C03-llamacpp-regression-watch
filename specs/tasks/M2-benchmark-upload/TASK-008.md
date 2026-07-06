### TASK-008: regressionwatch-action(GitHub Action)

**Milestone:** M2 - 벤치마크 실행 & 업로드
**Component:** GitHub Action
**Estimate:** M

**Goal:**
push/PR 발생 시 자동으로 `rwatch run`을 실행하는 GitHub Action을 만든다.

**Action Items:**
- [ ] action.yml 작성(추적 브랜치 push, PR 생성 트리거)
- [ ] self-hosted 러너에서 rwatch 바이너리 다운로드(인증된 `gh release download` 또는 고정 자산 URL 사용 — 비인증 GitHub API 호출은 시간당 요청 제한에 걸릴 수 있음) 후 GoReleaser의 checksums.txt로 무결성 검증·실행
- [ ] 설치·사용 가이드 문서 작성

**Dependencies:**
- Blocked by: TASK-007
- Blocks: None

**Acceptance Criteria:**
- 테스트 리포에서 추적 브랜치에 push 시 Action이 트리거되어 벤치마크가 실행된다
- PR 생성 시에도 동일하게 트리거된다
- Typecheck passes

**Related Requirements:** PRD-BENCH-REQ-002
**Related Decisions:** (실행 트리거 = push/PR, PRD 확정사항)

**Status:** Not Started
