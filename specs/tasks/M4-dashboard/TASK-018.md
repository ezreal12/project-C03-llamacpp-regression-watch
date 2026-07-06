### TASK-018: 이슈제기 딥링크 + issue_target_repo 설정 API

**Milestone:** M4 - 대시보드
**Component:** Web App(대시보드)
**Estimate:** S

**Goal:**
"이슈제기 링크"가 프로젝트의 issue_target_repo(설정 시) 또는 프로젝트 자신의 저장소로 연결되게 한다.

**Action Items:**
- [ ] `PUT /projects/:id/settings`에 issue_target_repo 필드 추가(TASK-015의 settings API 확장)
- [ ] 이슈제기 링크 URL 생성 로직(issue_target_repo 우선, 없으면 프로젝트 자기 저장소)
- [ ] 이슈제기 링크에 스크린리더가 식별 가능한 텍스트 또는 aria-label 부여, 외부 저장소로 이동한다는 사실을 표시(예: "새 창에서 이슈 작성 페이지로 이동")

**Dependencies:**
- Blocked by: TASK-017, TASK-015
- Blocks: None

**Acceptance Criteria:**
- issue_target_repo를 upstream llama.cpp로 지정한 포크 프로젝트에서 이슈제기 링크가 llama.cpp 저장소로 연결된다
- 미지정 시 프로젝트 자신의 저장소로 연결된다
- 이슈제기 링크는 텍스트 또는 aria-label로 목적이 식별 가능하고, 외부 저장소로 이동함을 표시한다
- Tests pass

**Related Requirements:** PRD-DASH-REQ-005, PRD-FORK-REQ-003
**Related Decisions:** §4.1 Key Design Notes

**Status:** Not Started
