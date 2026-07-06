### TASK-012: 이동평균 비교 + RegressionAlert 생성

**Milestone:** M3 - 회귀 감지 & 원인 힌트
**Component:** Web App
**Estimate:** M

**Goal:**
BenchmarkRun 업로드 시 동일 HardwareProfile의 직전 5개(또는 설정값) 이동평균과 비교해 회귀를 판정하고 RegressionAlert를 생성한다.

**Action Items:**
- [ ] RegressionAlert 테이블 마이그레이션(status enum: open/dismissed/issue_filed 포함)
- [ ] 업로드 트랜잭션 내 이동평균 계산 로직 구현
- [ ] 임계값(기본 10%) 이상 하락 시 RegressionAlert 생성
- [ ] AlertActionLog에 `created` 행 기록(TASK-019와 연계)

**Dependencies:**
- Blocked by: TASK-009
- Blocks: TASK-013, TASK-014, TASK-015, TASK-017, TASK-019, TASK-022

**Acceptance Criteria:**
- Issue #21655/#23752와 동일 유형의 인위적 회귀(테스트 데이터 주입) 시 RegressionAlert가 생성된다
- 정상 범위 등락(10% 미만)에서는 생성되지 않는다
- Tests pass

**Related Requirements:** PRD-REGD-REQ-001, PRD-REGD-REQ-002
**Related Decisions:** §5.2, §5.3(Data Flow)

**Status:** Not Started
