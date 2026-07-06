### TASK-013: 커밋 구간 조회(프로젝트 자신 repo 기준)

**Milestone:** M3 - 회귀 감지 & 원인 힌트
**Component:** Web App
**Estimate:** M

**Goal:**
RegressionAlert 생성 시 마지막 정상 커밋과 회귀 커밋 사이의 커밋 목록을 등록된 프로젝트 자신의 저장소 기준으로 조회한다.

**Action Items:**
- [ ] GitHub API로 두 커밋 사이 커밋 목록 조회(compare API 등)
- [ ] 조회 대상 저장소를 항상 `Project.repo_full_name`으로 파라미터화(다운스트림 포크도 자기 자신 기준 조회, 하드코딩된 upstream 리포 조회 금지)
- [ ] RegressionAlert.commit_range에 저장

**Dependencies:**
- Blocked by: TASK-012
- Blocks: TASK-014

**Acceptance Criteria:**
- llama.cpp 원본 프로젝트와 ollama 포크 프로젝트 각각에서 회귀 발생 시, 각자 자신의 저장소 커밋 목록이 조회된다(교차 오염 없음)
- Tests pass

**Related Requirements:** PRD-REGD-REQ-003, PRD-FORK-REQ-002
**Related Decisions:** §4.1 Key Design Notes(FORK 처리 방식)

**Status:** Not Started
