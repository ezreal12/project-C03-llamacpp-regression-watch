### TASK-003: GitHub OAuth 로그인 + 세션

**Milestone:** M1 - 기반 인프라 & 프로젝트 등록
**Component:** Web App
**Estimate:** M

**Goal:**
사용자가 GitHub 계정으로 로그인해 대시보드에 접근할 수 있게 한다.

**Action Items:**
- [ ] GitHub OAuth 로그인 플로우 구현
- [ ] 세션 관리(쿠키/JWT) 구현
- [ ] 로그인 사용자와 GitHub App 설치자 매핑

**Dependencies:**
- Blocked by: TASK-001
- Blocks: TASK-005

**Acceptance Criteria:**
- 로그인 후 세션이 유지되고, 로그아웃 시 세션이 만료된다
- 미로그인 상태에서 대시보드 접근 시 로그인 페이지로 리다이렉트된다
- Typecheck passes

**Related Requirements:** PRD NFR-Identity
**Related Decisions:** DR-005

**Status:** Not Started
