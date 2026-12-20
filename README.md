# project-C03-llamacpp-regression-watch

llama.cpp 기반 프로젝트의 백엔드(Metal/CUDA/ROCm/Vulkan) 성능 회귀를 자동으로 감지·알림하는 도구 **RegressionWatch**(가칭)의 제품 기획·명세 저장소입니다. 애플리케이션 코드는 아직 없으며, 시장 조사·제품 요구사항·아키텍처·태스크 분해 문서만 들어 있습니다.

Last updated: 2026-12-20

## 주요 기능 / 용도 (v1.0 기획 범위)

`specs/product_specs.md`에 정의된 v1.0 core 범위는 다음과 같습니다.

- **BENCH** — GitHub Action(`regressionwatch-action`)과 CLI(`rwatch`)로 공식 `llama-bench`를 사용자 러너에서 실행하고 결과(JSON)를 수집 API에 업로드
- **REGD** — 동일 HardwareProfile의 직전 5개 벤치마크 이동평균 대비 10% 이상 하락 시 회귀 감지, 회귀 구간 커밋 목록 표시, GGML 백엔드 파일패턴 기반 의심 파일 태깅
- **DASH** — 커밋별 tok/s 시계열 그래프, 백엔드/HardwareProfile 필터, 회귀 알림 목록의 "무시"/"이슈제기 링크" 액션
- **ALRT** — 유료 등급 대상 Slack Incoming Webhook·이메일 알림
- **FORK** — llama.cpp 원본뿐 아니라 다운스트림 포크도 동일하게 등록·추적하고 이슈 제기 대상 저장소를 별도 지정
- **TIER** — Free(Public 리포 전용, HardwareProfile 1개, 히스토리 30일) / 유료 등급 접근 제어

`specs/tasks/_index.md` 기준으로 M1~M6, 27개 태스크로 분해되어 있으며, 모든 태스크 상태는 `Not Started`입니다.

## 사용법 / 실행 방법

이 저장소에는 실행 가능한 제품 코드가 없습니다. 문서 검토가 목적이라면 `specs/` 아래 파일을 읽으면 됩니다.

저장소에 포함된 Claude Code 플러그인 groundwork의 프로젝트 스코프 설치·검증 스크립트(`setup-groundwork.sh`)는 다음과 같이 실행합니다. Claude Code CLI가 설치되어 있어야 합니다.

```bash
./setup-groundwork.sh
```

이 스크립트는 마켓플레이스 등록, 플러그인 설치, `claude -p "/groundwork:groundwork-check"` 검증을 수행합니다. 전체 명령어와 옵션은 `GROUNDWORK-README.md`를 참고하십시오. groundwork 요구사항은 `GROUNDWORK-README.md`에 node, python3, git(필수), gh(선택)로 정리되어 있습니다.

## 저장소 구조

```
specs/
  product_specs.md           # EARS 기반 제품 요구사항(PRD, Draft 0.1)
  architecture.md            # 시스템 아키텍처 초안(Next.js + Neon, Go CLI 등)
  tasks/                     # 마일스톤 M1~M6, TASK-001~027 및 _index.md, parking-lot.md
research/                    # 회귀 감지, CI, self-hosted runner, 경쟁사, 상표, 비용 등 조사 노트
C03/
  README.md                  # C03 후보 요약(스코어 54/100 HOLD)
  candidates-SSOT.md         # 세션 후보 기록부(SSOT)
  raw/                       # 소싱·제품 명세 초안(SPEC-DRAFT.md)·Stage3 조사 원문
CLAUDE.md                    # Claude Code 작업 지침(한국어 설명 규칙)
GROUNDWORK-README.md         # groundwork 플러그인 사용 설명서
setup-groundwork.sh          # groundwork 설치·검증 스크립트
.claude/settings.json        # groundwork 프로젝트 스코프 선언
C03.zip                      # C03 자료 압축본
```

## 요구사항 / 주의사항

- 이 저장소는 **기획 단계**이며, 제품은 구현·배포되지 않았습니다. `rwatch`, `regressionwatch-action`, 대시보드, 수집 API 등은 명세와 태스크에 정의된 예정 범위입니다.
- 시장기회 스코어는 54/100(HOLD 밴드)이며, 가격·TAM·"사용자 자기 하드웨어" 아키텍처 우위 등 일부 전제는 `specs/product_specs.md`와 `C03/raw/product-spec-c03/SPEC-DRAFT.md`에서 미검증 가정으로 표시되어 있습니다.
- `specs/product_specs.md`·`specs/architecture.md`·`specs/tasks/_index.md`는 2026-07-06 기준 Draft 문서입니다.
- 실제 결제/구독 연동, Team 등급 다중 시트·팀 대시보드 공유, Enterprise 등급, v1.1 자동 bisection은 현재 문서 범위에서 제외되어 있습니다.
- `C03/README.md`의 원본 조사 자료 중 일부(`progress.md`, `raw/spec-verify/verify-*.md`)는 세션 전체 백업에만 있고 이 폴더에는 포함되어 있지 않습니다.
