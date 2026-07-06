### TASK-004: 설치 웹훅으로 Project 생성 + 티어 자동배정

**Milestone:** M1 - 기반 인프라 & 프로젝트 등록
**Component:** Web App / Data
**Estimate:** M

**Goal:**
GitHub App 설치 시 Project 레코드를 생성하고 리포지토리 가시성에 따라 Free/유료 등급을 자동 배정한다.

**Action Items:**
- [ ] Project 테이블 스키마 생성(repo_full_name, github_installation_id, tier, issue_target_repo, regression_threshold_pct, regression_window_n, leaderboard_opt_in, owner_user_id)
- [ ] 설치 웹훅 수신 시 GitHub API로 리포 가시성 조회
- [ ] Public이면 Free 등급 자동 배정, Private면 유료 가입 여부 확인 후 미가입 시 등록 거부 + 안내

**Dependencies:**
- Blocked by: TASK-002
- Blocks: TASK-005, TASK-009, TASK-021, TASK-025

**Acceptance Criteria:**
- Public 리포로 설치 시 Free 등급 Project가 생성된다
- Private 리포는 유료 등급 가입 없이 등록 시도 시 거부되고 업그레이드 안내가 표시된다
- Typecheck passes
- Tests pass

**Related Requirements:** PRD-TIER-REQ-001, PRD-FORK-REQ-001
**Related Decisions:** DR-005, §5.2(Project 엔티티)

**Status:** Not Started
