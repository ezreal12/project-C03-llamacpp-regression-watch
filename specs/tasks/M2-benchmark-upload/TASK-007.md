### TASK-007: llama-bench 실행 래퍼 + JSON 변환 (`rwatch run`)

**Milestone:** M2 - 벤치마크 실행 & 업로드
**Component:** rwatch CLI
**Estimate:** M

**Goal:**
`rwatch run`이 로컬 `llama-bench`를 실행하고 결과를 표준 JSON으로 변환해 업로드한다.

**Action Items:**
- [ ] `llama-bench`를 `exec.CommandContext`+`Cmd.WaitDelay`(Go 1.20+)로 실행하고 stdout/stderr를 별도 버퍼로 캡처(`cmd.Output()`은 컨텍스트 취소 후에도 블로킹될 수 있어 사용 안 함, golang/go#57129)
- [ ] `llama-bench -o json`(머신리더블 출력모드)로 실행해 JSON을 파싱 — 텍스트 표 스크레이핑 금지. tok/s(avg_ts), 커밋 해시, 백엔드, 빌드플래그 등 표준 필드로 변환
- [ ] 수집 API(TASK-009)로 BenchmarkRun 업로드
- [ ] 타임아웃(`ctx.Err() == context.DeadlineExceeded`)과 비정상 종료(`*exec.ExitError.ExitCode()`)를 구분해 서로 다른 에러 메시지로 non-zero exit 출력

**Dependencies:**
- Blocked by: TASK-006, TASK-009
- Blocks: TASK-008, TASK-011

**Acceptance Criteria:**
- 실제 llama.cpp 빌드에서 `rwatch run` 실행 시 BenchmarkRun이 서버에 정상 업로드된다
- `llama-bench` 실행 실패(비정상 종료) 시와 타임아웃 시 서로 다른, 명확한 에러 메시지와 함께 non-zero exit로 종료된다
- Tests pass

**Related Requirements:** PRD-BENCH-REQ-002, PRD-BENCH-REQ-003, PRD-BENCH-REQ-004
**Related Decisions:** DR-004, DR-008(수집 API 형태)

**Status:** Not Started
