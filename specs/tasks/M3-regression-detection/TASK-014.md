### TASK-014: GGML 파일패턴 매칭 & 의심파일 태깅

**Milestone:** M3 - 회귀 감지 & 원인 힌트
**Component:** Web App
**Estimate:** S

**Goal:**
회귀 구간 커밋들의 변경 파일을 고정된 GGML 백엔드 파일패턴과 매칭해 의심 파일 목록을 태깅한다.

**Action Items:**
- [ ] 고정 패턴 목록 정의(`ggml-metal.*`, `ggml-cuda/*`, `ggml-rocm/*`, `ggml-vulkan/*`, MoE 라우팅 관련 파일)
- [ ] 각 커밋의 변경 파일 목록(GitHub API)과 패턴 매칭
- [ ] RegressionAlert.suspect_files에 저장

**Dependencies:**
- Blocked by: TASK-013
- Blocks: None

**Acceptance Criteria:**
- Issue #21655(ggml-metal.m 변경 포함) 재현 시 의심 파일 목록에 해당 파일이 포함된다
- Tests pass

**Related Requirements:** PRD-REGD-REQ-004
**Related Decisions:** §4 원인 해석 로직(유일한 구조적 모트)

**Status:** Not Started
