# EARS-based Product Requirements

**Doc status:** Draft 0.1
**Last updated:** 2026-07-06
**Owner:** [TBD]
**Audience:** Exec, Eng, Design, Data, QA, Sec, Legal

---

## 0) How we'll write requirements (EARS cheat sheet)
- **Ubiquitous form:** "When <trigger> then the system shall <response>."
- **Optional elements:** [when/while/until/as soon as] <trigger>, [the] system shall <response> [<object>].
- **Style:** Clear, atomic, testable, technology-agnostic.

---

## 1) Product context
- **Vision:** llama.cpp 기반 프로젝트(포크·다운스트림 바인딩 포함)를 운영하는 개발자가, 자신의 실제 타깃 하드웨어(Metal/CUDA/ROCm/Vulkan)에서 커밋별 성능 회귀를 자동으로 감지하고 알림받게 한다.
- **Target users / segments:** llama.cpp 기반 프로젝트를 유지보수하는 1인 개발자·소규모 팀, ollama/LM Studio 등 다운스트림 포크 유지관리자.
- **Key JTBDs:**
  - 내 정확한 하드웨어·빌드 조합에서 성능이 언제(어느 커밋에서) 나빠졌는지 자동으로 알고 싶다.
  - 왜 나빠졌는지(어느 파일/영역이 의심되는지) 힌트를 얻고 싶다.
  - 커밋 하나하나를 수동으로 체크아웃·빌드·벤치마크하며 회귀 구간을 좁히는 반복 작업을 줄이고 싶다.
- **North-star metrics** (근거: 시장검증 딥다이브 — `C03/candidates-SSOT.md`, 제품명세 초안 — `C03/raw/product-spec-c03/SPEC-DRAFT.md` §6):
  - 초기 트랙션(3개월): Public 리포 등록 20개 이상, 유료 전환 3~5건 이상
  - 알림 신뢰성: false positive율 <5%/월
  - 리텐션: 유료 고객 3개월 리텐션 ≥80%
- **Release strategy:**
  - v1.0 core — 회귀 감지 + 회귀 구간 표시(수동 bisection 가이드) + 원인 힌트 태깅 + 알림 + 다운스트림 포크 지원 + 무료/유료 티어
  - v1.1 fast-follow — 자동 bisection (3개월 초기 트랙션 기준 충족 시 착수)
  - v2 이후 — 원인 힌트 고도화(정적분석), 공개 리더보드, 백엔드별 전용 뷰, 타 추론엔진 확장 등

**참고**: 이 PRD는 시장기회 스코어링(54/100, HOLD 밴드 — `C03/candidates-SSOT.md`)과 적대적 검증을 거친 제품명세 초안(`C03/raw/product-spec-c03/SPEC-DRAFT.md`)을 기반으로 작성되었다. 가격·TAM·"사용자 자기 하드웨어" 아키텍처 우위 등 일부 전제는 여전히 ⚠️ 미검증 가정이며, SPEC-DRAFT.md §7/§8에 근거 대 가정 태깅과 반증 시나리오로 문서화되어 있다.

---

## 2) Non‑functional & cross‑cutting requirements
- **Isolation:** 프로젝트(리포) 단위로 데이터를 격리한다 — 각 사용자는 자신이 등록한 프로젝트의 BenchmarkRun·HardwareProfile·RegressionAlert만 조회·관리할 수 있다.
- **Identity:** 프로젝트 설정(HardwareProfile 등록, 알림 채널, 임계값) 변경은 해당 프로젝트 소유자만 가능하다.
- **Security:** Slack Webhook URL, 이메일 주소 등 알림 채널 설정값은 저장 시 암호화한다.
- **Privacy:** 벤치마크 결과(성능 수치·하드웨어 정보)는 기본적으로 비공개이며, 사용자가 명시적으로 옵트인한 경우에만 공개 리더보드에 공유된다.
- **Latency:** 실시간 응답 요구는 없다(벤치마크 실행은 비동기 CI 작업) — 대시보드 조회는 일반적인 웹 응답 수준이면 충분하다.
- **Scalability:** 초기 목표 규모(바텀업 TAM 추정)가 작아(수백~수천 프로젝트) 대규모 확장성 요구는 낮다.
- **Auditability:** 회귀 알림에 대한 사용자 조치(무시/이슈제기)는 이력으로 기록한다.
- **Compliance:** 특별한 규제 요구사항 없음(일반 SaaS 수준).

---

## 3) Feature list (living backlog)

### 3.1 BENCH — 벤치마크 실행 & 결과 업로드

**문제/목표**
사용자가 자신의 llama.cpp 프로젝트(또는 포크)에 벤치마크 자동화를 추가해서, 커밋마다 수동으로 벤치마크를 돌리지 않아도 되게 한다.

**포함 범위**
- GitHub Action(`regressionwatch-action`) 및 CLI(`rwatch`) 제공 — 둘 다 공식 `llama-bench`를 감싸서 실행(자체 벤치마크 엔진 개발 안 함)
- `rwatch init` — 실행 환경(OS, GPU 종류, llama.cpp 커밋 해시, 주요 빌드 플래그)을 자동 감지해 HardwareProfile 생성
- 벤치마크 결과(tok/s, 커밋 해시, 백엔드, HardwareProfile, 빌드 플래그)를 표준 JSON으로 수집 API에 업로드

**제외 범위**
- 벤치마크 엔진 자체 개발(항상 `llama-bench` 재사용)
- 자체 하드웨어 러너 대여/제공(항상 사용자 자신의 러너에서 실행)

**EARS 요구사항**
- `PRD-BENCH-REQ-001` When 사용자가 `rwatch init`을 실행하면, then 시스템은 OS·GPU 모델·주요 빌드 플래그를 자동 감지하여 HardwareProfile을 생성해야 한다.
- `PRD-BENCH-REQ-002` When 추적 브랜치에 push(sync)가 발생하거나 사용자의 PR이 생성되면, then 시스템은 GitHub Action을 트리거하여 사용자의 러너에서 `llama-bench`를 실행해야 한다.
- `PRD-BENCH-REQ-003` When `llama-bench` 실행이 완료되면, then 시스템은 결과(tok/s, 커밋 해시, 백엔드, HardwareProfile, 빌드 플래그)를 표준 JSON 포맷으로 수집 API에 업로드해야 한다.
- `PRD-BENCH-REQ-004` If 벤치마크 실행 또는 업로드가 실패하면, then 시스템은 실패 원인(빌드 실패/타임아웃/네트워크 오류)을 CI 로그에 기록하고 조용히 무시하지 않아야 한다.

**수용 기준**
- GitHub Action 설치 후 첫 벤치마크 결과가 수집 API에 정상 업로드되는 데 걸리는 시간 <1시간(단, self-hosted 러너가 이미 구성된 상태 기준)
- 동일 커밋에 대해 재실행해도 중복 없이 하나의 BenchmarkRun으로 기록됨

---

### 3.2 REGD — 회귀 감지 & 원인 힌트 태깅

**문제/목표**
벤치마크 결과가 쌓여도 사용자가 매번 눈으로 비교하지 않으면 회귀를 놓친다. 회귀를 자동으로 감지하고, "어디를 먼저 봐야 하는지" 힌트를 붙여준다.

**포함 범위**
- 동일 HardwareProfile 내에서 직전 5개 벤치마크 실행 이동평균 대비 10% 이상 하락 시 회귀로 판정(사용자가 임계값/윈도우 조정 가능)
- 회귀가 확인되면, 마지막으로 정상이었던 벤치마크 실행의 커밋과 회귀가 확인된 커밋 사이의 커밋 목록을 표시(회귀 구간 표시 — 자동 재실행은 v1.1로 연기)
- 위 커밋 목록 각각의 diff를 고정된 GGML 파일패턴(`ggml-metal.*`, `ggml-cuda/*`, `ggml-rocm/*`, `ggml-vulkan/*`, MoE 라우팅 관련 파일)과 매칭해 "의심 파일" 목록 태깅

**제외 범위**
- 자동 bisection(중간 커밋 자동 재실행) — v1.1
- 정적분석 기반 실제 코드 변경 유형 분류 — v2
- 파일패턴 목록의 사용자 커스터마이징 — v2 검토 대상

**EARS 요구사항**
- `PRD-REGD-REQ-001` When 새 BenchmarkRun이 업로드되면, then 시스템은 동일 HardwareProfile의 직전 5개 BenchmarkRun 이동평균과 비교해야 한다.
- `PRD-REGD-REQ-002` If 새 BenchmarkRun의 성능이 이동평균 대비 10%(또는 사용자 설정값) 이상 하락하면, then 시스템은 RegressionAlert를 생성해야 한다.
- `PRD-REGD-REQ-003` When RegressionAlert가 생성되면, then 시스템은 마지막 정상 BenchmarkRun의 커밋과 회귀 커밋 사이의 커밋 목록을 조회해 표시해야 한다.
- `PRD-REGD-REQ-004` When 회귀 구간의 커밋 목록이 표시되면, then 시스템은 각 커밋의 변경 파일을 고정된 GGML 백엔드 파일패턴과 매칭해 의심 파일 목록을 태깅해야 한다.
- `PRD-REGD-REQ-005` Where 사용자가 임계값(하락률)이나 윈도우 크기(N)를 별도로 설정한 경우, then 시스템은 기본값(10%, N=5) 대신 해당 설정값을 사용해야 한다.

**수용 기준**
- Issue #21655/#23752와 동일 유형의 인위적 회귀(테스트용 주입)에서 RegressionAlert가 생성됨
- false positive율(실제 회귀 아닌데 알림 발생) <5%/월
- 의심 파일 목록에 실제 변경된 GGML 백엔드 파일이 포함됨(태깅 자체는 확정적 원인규명이 아닌 휴리스틱임을 명시)

---

### 3.3 DASH — 시계열 대시보드

**문제/목표**
사용자가 프로젝트별 성능 추이를 시각적으로 확인하고, 회귀 알림에 대해 조치(무시/이슈제기)를 취할 수 있게 한다.

**포함 범위**
- 커밋별 tok/s 시계열 그래프, 백엔드·HardwareProfile 필터
- RegressionAlert 목록 표시, 각 알림에 "무시" 액션과 "이슈제기 링크"(GitHub Issue 새로 작성 페이지로 연결되는 딥링크) 제공
- TIER가 정의하는 등급별 제한(무료 티어의 HardwareProfile·히스토리 제한)을 화면에 반영

**제외 범위**
- GitHub Issue 제목/본문 자동 채움(템플릿 자동생성) — v2(v1.0은 링크만 제공, §2 v2이후 섹션과 일치하도록 확정)
- 공개 리더보드 — v2
- 백엔드별 전용 대시보드 뷰 — v2(MVP는 필터로만 구분되는 통합 뷰)

**EARS 요구사항**
- `PRD-DASH-REQ-001` When 사용자가 프로젝트 대시보드에 접속하면, then 시스템은 커밋별 tok/s 시계열 그래프를 표시해야 한다.
- `PRD-DASH-REQ-002` Where 사용자가 백엔드 또는 HardwareProfile 필터를 선택한 경우, then 시스템은 해당 필터에 맞는 BenchmarkRun만 그래프에 표시해야 한다.
- `PRD-DASH-REQ-003` When 대시보드에 RegressionAlert가 존재하면, then 시스템은 이를 목록으로 표시하고 "무시" 및 "이슈제기 링크" 액션을 제공해야 한다.
- `PRD-DASH-REQ-004` When 사용자가 RegressionAlert에 대해 "무시"를 선택하면, then 시스템은 해당 알림을 처리됨으로 표시하고 더 이상 재알림하지 않아야 한다.
- `PRD-DASH-REQ-005` When 사용자가 "이슈제기 링크"를 클릭하면, then 시스템은 대상 저장소(프로젝트 자신 또는 `PRD-FORK-REQ-003`에 따라 지정된 저장소)의 새 Issue 작성 페이지로 연결해야 한다(제목·본문 자동 채움 없이).
- `PRD-DASH-REQ-006` While `PRD-TIER-REQ-002`의 등급 제한이 적용되는 프로젝트인 동안, then 시스템은 대시보드에서 해당 제한(히스토리 기간, HardwareProfile 개수)을 초과하는 데이터를 표시하지 않아야 한다.

**수용 기준**
- 필터 변경 시 그래프가 즉시 갱신됨
- "무시" 처리된 알림은 목록에서 처리됨으로 구분 표시되고 재알림되지 않음
- 무료 티어 프로젝트에서 31일 이전 데이터는 표시되지 않고, 2번째 HardwareProfile 등록 시도 시 업그레이드 안내가 표시됨

---

### 3.4 ALRT — 알림 (Slack/이메일)

**문제/목표**
회귀가 발생했을 때 사용자가 대시보드를 직접 열어보지 않아도 즉시 알 수 있게 한다.

**포함 범위**
- 유료 등급 프로젝트에 한해 Slack Incoming Webhook URL, 이메일 주소를 프로젝트 설정에서 등록 가능(SPEC-DRAFT §5 가격표 — 알림은 Free 티어 포함 항목에 없고 Solo/Team에만 명시됨. 무료 등급은 대시보드 확인만 가능)
- RegressionAlert 생성 시 등록된 채널로 알림 발송 — 회귀 커밋 해시, 성능 하락 수치, 의심 파일 목록, 대시보드 링크 포함
- 재발송 정책: 사용자가 무시/이슈제기로 처리하기 전까지 동일 회귀에 대해 최초 1회만 발송

**제외 범위**
- Discord 알림 채널 — v2
- Slack 공식 앱(OAuth) 연동 — 미채택(Webhook URL 방식으로 확정)
- 재발송 주기 커스터마이징 — 이번 범위는 "최초 1회, 무시 전까지 재알림 없음"으로 고정

**EARS 요구사항**
- `PRD-ALRT-REQ-001` Where 프로젝트가 유료 등급이고 Slack Webhook URL 또는 이메일 주소가 등록된 경우, then 시스템은 RegressionAlert 생성 시 해당 채널로 알림을 발송해야 한다.
- `PRD-ALRT-REQ-002` When 알림이 발송되면, then 시스템은 회귀 커밋 해시, 성능 하락 수치, 의심 파일 목록, 대시보드 링크를 포함해야 한다.
- `PRD-ALRT-REQ-003` If 사용자가 아직 해당 RegressionAlert를 "무시" 또는 "이슈제기"로 처리하지 않았다면, then 시스템은 동일 회귀에 대해 최초 1회만 알림을 발송하고 재발송하지 않아야 한다.
- `PRD-ALRT-REQ-004` If Slack Webhook 또는 이메일 발송이 실패하면, then 시스템은 실패를 기록하고 대시보드에서 발송 실패 상태를 확인할 수 있게 해야 한다.
- `PRD-ALRT-REQ-005` If 프로젝트가 무료 등급인 경우, then 시스템은 외부 알림 채널(Slack/이메일) 등록을 허용하지 않고 회귀 알림은 대시보드(`PRD-DASH-REQ-003`)에서만 확인 가능하게 해야 한다.

**수용 기준**
- 유료 등급에서 Slack Webhook 등록 후 회귀 발생 시 알림이 정상 수신됨
- 유료 등급에서 이메일 등록 후 회귀 발생 시 알림이 정상 수신됨
- 같은 회귀가 다음 벤치마크 실행에서도 지속되는 경우, 사용자가 처리하기 전까지 알림이 중복 발송되지 않음
- 무료 등급 프로젝트는 알림 채널 등록 UI 자체가 노출되지 않거나 업그레이드 안내로 대체됨

---

### 3.5 FORK — 다운스트림 포크 지원

**문제/목표**
llama.cpp 원본뿐 아니라 이를 벤더링하는 다운스트림 프로젝트(ollama, LM Studio 등) 유지관리자도 자신의 실제 코드 기준으로 회귀를 추적할 수 있게 한다.

**포함 범위**
- 프로젝트 등록 시 llama.cpp 원본이든 다운스트림 포크든 동일하게 등록 가능
- 다운스트림 포크로 등록된 프로젝트도 BENCH·REGD·DASH의 모든 기능이 그 포크 자신의 git 커밋 히스토리를 기준으로 동일하게 동작
- 프로젝트 등록 시 "이슈 제기 대상 저장소"를 별도로 지정 가능(예: 포크 자신이 아니라 upstream llama.cpp를 지정)
- 한 계정에 여러 프로젝트(원본 + 여러 포크)를 독립적으로 등록·관리 가능

**제외 범위**
- 포크의 커밋을 upstream llama.cpp 커밋과 자동으로 매핑/대조하는 기능(예: "이 포크 커밋은 upstream의 어느 커밋에 대응하는지" 자동 추적) — 데스크 리서치로 확정 안 된 기술적 난이도가 있어 범위 밖, 필요시 별도 조사 후 v2 검토
- 여러 프로젝트를 한 화면에서 묶어보는 "팀 대시보드"(Team 티어 협업 기능) — 이번 PRD 패스 범위 밖(§1 범위 재검토 참조), 별도 기능으로 추후 추가

**EARS 요구사항**
- `PRD-FORK-REQ-001` When 사용자가 새 프로젝트를 등록하면, then 시스템은 해당 저장소가 llama.cpp 원본이든 다운스트림 포크든 관계없이 등록을 허용해야 한다.
- `PRD-FORK-REQ-002` While 등록된 프로젝트가 다운스트림 포크인 경우, then 시스템은 BENCH·REGD·DASH의 모든 기능을 해당 포크 자신의 git 커밋 히스토리를 기준으로 동작시켜야 한다.
- `PRD-FORK-REQ-003` Where 사용자가 프로젝트 등록 시 이슈 제기 대상 저장소를 별도로 지정한 경우, then 시스템은 `PRD-DASH-REQ-005`의 이슈제기 링크가 지정된 저장소를 가리키도록 해야 한다.
- `PRD-FORK-REQ-004` When 사용자가 한 계정에 여러 프로젝트를 등록하면, then 시스템은 각 프로젝트의 BenchmarkRun·HardwareProfile·RegressionAlert를 서로 격리하여 관리해야 한다.

**수용 기준**
- ollama 포크를 프로젝트로 등록해도 llama.cpp 원본 프로젝트와 동일하게 회귀감지·알림이 동작함
- 이슈 제기 대상을 upstream llama.cpp로 별도 지정한 경우, 이슈제기 링크가 llama.cpp 저장소로 연결됨
- 같은 계정에 등록된 여러 프로젝트의 데이터가 서로 섞이지 않음

---

### 3.6 TIER — 무료/유료 등급 접근 제어

**문제/목표**
Public 오픈소스 프로젝트는 무료로 채택 장벽을 낮추고, Private 리포·무제한 사용은 유료로 전환해 지속가능한 수익모델을 만든다(이번 PRD 패스는 등급 간 접근 제어까지만 다루며, 실제 결제/구독 처리는 범위 밖 — 아래 "제외 범위" 참조).

**포함 범위**
- 두 등급: Free(Public 리포 전용, HardwareProfile 1개, 히스토리 30일) / 유료(Private 리포 허용, HardwareProfile·히스토리 무제한)
- 프로젝트 등록 및 매 BenchmarkRun 업로드 시점마다 GitHub API로 리포지토리 가시성(Public/Private) 확인
- Public → Private 전환 감지 시 즉시 서비스 중단 + 업그레이드 안내

**제외 범위**
- 실제 결제/구독 처리(Stripe 등 빌링 연동), 정확한 가격 확정(⚠️ SPEC-DRAFT는 Solo $19/월·Team $29/월/시트를 미검증 가정으로 태깅함) — 별도 기능(예: BILL)으로 추후 추가
- Team 등급의 다중 시트·팀 대시보드 공유·우선지원, Enterprise 등급(온프레미스·SSO·Performance Data API) — 이번 PRD 패스 범위 밖, 별도 세션에서 추가

**EARS 요구사항**
- `PRD-TIER-REQ-001` When 프로젝트가 등록되면, then 시스템은 해당 저장소의 GitHub 가시성(Public/Private)을 확인해 Free 또는 유료 등급을 적용해야 한다.
- `PRD-TIER-REQ-002` If 프로젝트가 Free 등급인 경우, then 시스템은 HardwareProfile을 1개로, 히스토리 조회 기간을 30일로 제한해야 한다.
- `PRD-TIER-REQ-003` When 각 BenchmarkRun이 업로드되면, then 시스템은 해당 저장소의 현재 가시성을 GitHub API로 재확인해야 한다.
- `PRD-TIER-REQ-004` If Free 등급 프로젝트의 저장소가 Private로 전환된 것이 확인되면, then 시스템은 즉시 벤치마크 수집·회귀감지·알림 서비스를 중단하고 업그레이드 안내를 표시해야 한다.
- `PRD-TIER-REQ-005` If 유료 등급 프로젝트인 경우, then 시스템은 HardwareProfile 개수와 히스토리 기간 제한을 적용하지 않아야 한다.

**수용 기준**
- Public 리포 등록 시 자동으로 Free 등급이 적용됨
- Private 리포는 유료 등급에서만 정상 등록되고, Free 등급으로는 등록이 거부되며 업그레이드 안내가 표시됨
- Public→Private 전환 후 다음 벤치마크 업로드 시점에 서비스가 중단되고 업그레이드 안내가 표시됨
- 유료 등급에서는 HardwareProfile 2개 이상 등록이 제한 없이 가능함

---

## 4) Traceability
- Map each EARS requirement to subsystem owner (Eng, Sec, Data, Billing).
- Maintain traceability matrix linking PRD IDs → Jira tickets → Test cases.
- 담당(Owner)은 아직 미배정(TBD) — 팀 구성 후 채운다.
- 기능 코드 요약: `BENCH`(벤치마크 실행), `REGD`(회귀감지·원인힌트), `DASH`(대시보드), `ALRT`(알림), `FORK`(다운스트림 포크), `TIER`(무료/유료 접근제어).

---

## 5) Open questions log
<!-- Format: OQ-NNN [Question] -->
- OQ-001 Solo $19/월·Team $29/월/시트 가격은 SPEC-DRAFT.md §7에서 미검증 가정(⚠️)으로 태깅된 값이다. 이번 PRD는 Free/유료 2등급 접근 제어만 다루고, 실제 결제/구독(빌링) 연동과 정확한 가격 확정은 범위 밖으로 남겨두었다 — 별도 기능(예: `BILL`)으로 추후 추가 필요.
- OQ-002 Team 등급의 다중 시트, 팀 대시보드 공유, 우선지원 기능은 이번 PRD 패스(1인 사용자 핵심 워크플로우)에서 의도적으로 제외했다 — 별도 세션에서 기능 블록으로 추가 필요.
- OQ-003 "사용자 자신의 하드웨어(self-hosted 러너)에서 벤치마크 실행"이라는 핵심 아키텍처 선택이 벤더 제공 러너 방식보다 실제로 우월한지는 미검증이다(SPEC-DRAFT.md §8 반증 시나리오 1번). 아키텍처 설계 단계에서 이 전제를 다시 검토할 필요가 있다.
- OQ-004 `BENCH`의 수용기준(TTV<1시간)은 "self-hosted 러너가 이미 구성된 상태"를 전제로 하며, 러너를 처음부터 설정하는 시간은 별도 지표로 측정하기로 했으나 목표치는 미검증이다(SPEC-DRAFT.md §6).
- OQ-005 원인 힌트 태깅의 GGML 파일패턴 매칭은 v1.0에서 고정 목록으로 시작하기로 했다 — 실제 매칭 정확도(태깅된 파일이 실제 원인과 얼마나 자주 일치하는지)는 출시 후 실측이 필요하다.
