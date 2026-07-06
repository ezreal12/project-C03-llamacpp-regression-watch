### TASK-009: HardwareProfile/BenchmarkRun 스키마 + 수집 API

**Milestone:** M2 - 벤치마크 실행 & 업로드
**Component:** Web App / Data
**Estimate:** M

**Goal:**
HardwareProfile·BenchmarkRun 테이블과 2단계 REST 수집 API(등록/업로드)를 구현한다.

**Action Items:**
- [ ] HardwareProfile, BenchmarkRun 테이블 마이그레이션
- [ ] `POST /api/v1/hardware-profiles` 구현(동일성 판정: OS+GPU모델+빌드플래그)
- [ ] `POST /api/v1/benchmark-runs` 구현
- [ ] 동일 커밋 재실행 시 중복 없이 하나의 BenchmarkRun으로 upsert

**Dependencies:**
- Blocked by: TASK-004, TASK-005
- Blocks: TASK-006, TASK-007, TASK-010, TASK-012, TASK-016, TASK-026

**Acceptance Criteria:**
- 동일 OS+GPU+빌드플래그로 재요청 시 기존 HardwareProfile을 재사용한다(중복 생성 안 됨)
- 동일 커밋 재업로드 시 BenchmarkRun 1건으로 유지된다
- Typecheck passes
- Tests pass

**Related Requirements:** PRD-BENCH-REQ-001, PRD-BENCH-REQ-003
**Related Decisions:** DR-008(수집 API 형태), §5.2

**Status:** Not Started
