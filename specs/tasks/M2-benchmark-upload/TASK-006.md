### TASK-006: rwatch CLI 스캐폴딩 + `rwatch init`

**Milestone:** M2 - 벤치마크 실행 & 업로드
**Component:** rwatch CLI
**Estimate:** L

**Goal:**
Go로 CLI 프로젝트를 스캐폴딩하고 `rwatch init` 커맨드가 OS·GPU·빌드플래그를 자동 감지해 HardwareProfile 등록 요청을 보낸다.

**Action Items:**
- [ ] Go 모듈 초기화(`CGO_ENABLED=0` 고정), GoReleaser v2(무료 OSS 티어) 설정으로 macOS(arm64/amd64)·Linux(amd64/arm64) 빌드
- [ ] OS/GPU/빌드플래그 감지 로직 구현 — **Go 네이티브 GPU 라이브러리(go-nvml/ghw) 채택 금지(DR-009)**, `exec.LookPath`로 존재 확인 후 벤더 CLI를 머신리더블 모드로 shell-out: `nvidia-smi --query-gpu=... --format=csv,noheader,nounits`(CUDA), `amd-smi ... --json`(ROCm, rocm-smi는 폴백), `system_profiler SPDisplaysDataType -json`+`sysctl`(macOS/Metal). 해당 CLI가 PATH에 없으면 에러가 아니라 "해당 벤더 GPU 없음"으로 처리
- [ ] `rwatch init` → 수집 API(TASK-009)로 HardwareProfile 등록 요청
- [ ] GoReleaser의 Homebrew tap 자동 생성 설정(별도 `homebrew-tap` 저장소에 푸시할 스코프 토큰 필요, 기본 `GITHUB_TOKEN`으로는 불가) + 별도 `curl | sh` 설치 스크립트 작성(`uname -m`의 `x86_64`/`aarch64`를 릴리스 자산명 `amd64`/`arm64`로 정규화, `uname -s`로 os 판별)

**Dependencies:**
- Blocked by: TASK-009
- Blocks: TASK-007

**Acceptance Criteria:**
- macOS(Metal), Linux(CUDA/ROCm) 환경에서 `rwatch init` 실행 시 정확한 HardwareProfile이 서버에 생성된다
- 벤더 CLI가 설치되지 않은 환경(예: GPU 없는 머신)에서도 에러 없이 "GPU 없음"으로 정상 완료된다
- 설치 스크립트로 1분 내 바이너리 설치가 완료되고, 4개 OS/arch 조합(macOS arm64/amd64, Linux amd64/arm64) 전부에서 정상 동작한다
- Tests pass

**Related Requirements:** PRD-BENCH-REQ-001
**Related Decisions:** DR-004, DR-009

**Status:** Not Started
