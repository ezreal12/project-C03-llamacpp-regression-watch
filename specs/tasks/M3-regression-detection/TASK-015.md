### TASK-015: 커스텀 임계값/윈도우 설정 API

**Milestone:** M3 - 회귀 감지 & 원인 힌트
**Component:** Web App
**Estimate:** S

**Goal:**
사용자가 프로젝트별로 회귀 판정 임계값(하락률)과 윈도우 크기(N)를 설정할 수 있게 한다.

**Action Items:**
- [ ] `PUT /api/v1/projects/:id/settings`에 regression_threshold_pct, regression_window_n 필드 추가
- [ ] TASK-012의 판정 로직이 설정값을 읽어 기본값(10%, N=5) 대신 사용하도록 연결

**Dependencies:**
- Blocked by: TASK-005, TASK-012
- Blocks: TASK-018

**Acceptance Criteria:**
- 임계값을 5%로 변경 후 5~9% 하락에서도 RegressionAlert가 생성된다
- 설정하지 않은 프로젝트는 기본값(10%, N=5) 그대로 동작한다
- Tests pass

**Related Requirements:** PRD-REGD-REQ-005
**Related Decisions:** §5.2(Project 엔티티)

**Status:** Not Started
