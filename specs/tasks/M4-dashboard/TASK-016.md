### TASK-016: 시계열 그래프 + 필터 UI

**Milestone:** M4 - 대시보드
**Component:** Web App(대시보드)
**Estimate:** L

**Goal:**
프로젝트 대시보드에서 커밋별 tok/s 시계열 그래프를 보고 백엔드·HardwareProfile로 필터링할 수 있게 한다.

**Action Items:**
- [ ] `GET /api/v1/projects/:id/dashboard-data` 구현
- [ ] 차트 라이브러리(Recharts 등)로 시계열 그래프 렌더링, 로딩/빈 상태/에러 상태 처리
- [ ] 백엔드/HardwareProfile 필터 드롭다운 구현(네이티브 `<select>` + `<label>` 연결)
- [ ] 차트의 스크린리더 대체 수단 구현(접근 가능한 데이터 테이블 또는 텍스트 요약) + 차트 컨테이너에 접근 가능한 이름/설명 부여

**Dependencies:**
- Blocked by: TASK-009, TASK-005
- Blocks: TASK-020

**Acceptance Criteria:**
- 필터 변경 시 그래프가 즉시 갱신된다
- 데이터 로딩 중에는 로딩 인디케이터가 표시된다
- BenchmarkRun이 아직 없는 프로젝트(온보딩 직후)는 그래프 대신 "첫 벤치마크를 업로드하세요" 같은 빈 상태 안내를 표시한다
- `dashboard-data` 조회 실패 시 재시도 가능한 에러 메시지를 표시한다
- 차트 내용을 스크린리더로도 확인할 수 있는 대체 수단(데이터 테이블 또는 텍스트 요약)이 제공된다
- 필터 드롭다운은 레이블이 연결된 네이티브 select 또는 동등한 ARIA 패턴을 사용한다
- 이 화면은 데스크톱 뷰포트를 기준으로 설계한다(내부 개발자 도구 성격상 모바일 대응은 이번 범위에 포함하지 않음 — 명시적 결정)
- Typecheck passes

**Related Requirements:** PRD-DASH-REQ-001, PRD-DASH-REQ-002
**Related Decisions:** DR-002

**Status:** Not Started
