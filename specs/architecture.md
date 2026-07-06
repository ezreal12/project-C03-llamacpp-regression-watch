# System Architecture

**Version:** 0.1
**Last updated:** 2026-07-06
**Status:** Draft
**Owner:** [TBD]

---

## 1) Executive Summary

RegressionWatch는 llama.cpp(및 다운스트림 포크)의 백엔드(Metal/CUDA/ROCm/Vulkan) 성능 회귀를 사용자 자신의 하드웨어에서 자동으로 감지·알림하는 SaaS다. 이번 아키텍처는 1인 개발자가 만들고 운영한다는 전제(비용·운영 부담 최소화가 최우선) 하에 설계되었으며, 다음을 핵심으로 한다:

- **모놀리스 + 매니지드 플랫폼**: TypeScript(Next.js) 풀스택 애플리케이션 하나를 Vercel에, 데이터는 Neon(매니지드 PostgreSQL)에 둔다. 서비스를 여러 개로 쪼개지 않아 배포·운영 단위가 하나뿐이다.
- **CLI는 별도 언어(Go)로 단일 바이너리 배포**: 사용자 러너에 설치되는 `rwatch` CLI는 런타임 의존성 없이 즉시 실행 가능해야 하므로, 백엔드와 다른 언어(Go)를 의도적으로 선택했다.
- **GitHub App 기반 인증**: TIER 기능(Private 전환 즉시 감지)이 리포지토리 가시성 웹훅을 필요로 하기 때문에, 단순 OAuth App이 아니라 GitHub App으로 처음부터 설계했다.
- **DB 기반 경량 비동기 큐**: 회귀감지·알림 발송은 업로드 요청과 분리된 백그라운드 처리로 두되, Kafka/RabbitMQ 같은 별도 인프라 없이 PostgreSQL 테이블 기반의 아웃박스 패턴으로 충분하다고 판단했다.

이 설계는 시장검증 스코어(54/100, HOLD)와 얇은 초기 TAM을 감안해, 트래픽이 커지기 전까지는 인프라 비용과 운영 복잡도를 의도적으로 억제하고, 트래픽이 실제로 늘어날 때 어디를 먼저 분리할지(회귀감지/알림 워커) 미리 표시해두는 방향으로 만들어졌다.

---

## 2) Architectural Drivers

### 2.1 Business Drivers
- 1인 개발자가 만들고 운영 가능해야 한다(시장검증의 "1인개발적합성 8/10" 근거와 정합).
- 시장검증 스코어가 54/100(HOLD)이고 바텀업 TAM이 얇으므로, 초기 인프라 비용을 최소화하고 트래픽 증가에 따라 점진적으로 확장 가능해야 한다.
- 3개월 내 초기 트랙션(Public 리포 20개+, 유료전환 3~5건) 검증이 목적이므로, 빠르게 출시할 수 있어야 한다(TTV<1시간 목표, PRD `PRD-BENCH-REQ-*` 수용기준).

### 2.2 Quality Attributes (PRD NFR 기준)
| Attribute | Requirement | Architecture Response |
|-----------|-------------|----------------------|
| Isolation | 프로젝트 단위 데이터 격리 | 모든 테이블에 `project_id` FK + 애플리케이션 레벨 쿼리 스코핑, 행 단위 접근제어(RLS 또는 서비스 레이어 강제) |
| Identity | 프로젝트 소유자만 설정 변경 | GitHub App 설치자 = 프로젝트 소유자로 매핑, 세션 인증 시 소유권 검증 |
| Security | 알림 채널 값 암호화 저장 | 애플리케이션 레벨 AES-256-GCM 암호화, 키는 플랫폼 시크릿 스토어 보관 (DR-007) |
| Privacy | 벤치마크 결과 기본 비공개, 옵트인 시에만 공개 | Project 테이블에 `leaderboard_opt_in` 플래그, 기본값 false |
| Latency | 실시간 요구 없음 | 업로드는 동기 응답(수백ms), 회귀감지·알림은 비동기 처리(DR-006) |
| Scalability | 초기 수백~수천 프로젝트 | 서버리스 컴퓨트 + 매니지드 DB로 자동 스케일, 별도 용량 계획 불필요 |
| Auditability | 알림 액션(무시/이슈제기) 이력 기록 | 별도 `AlertActionLog`(append-only) 테이블에 상태 변경마다 행 추가(§5.2) |
| Compliance | 특별 규제 없음 | 해당 없음 |

### 2.3 Constraints
- 팀 구성: 1인 개발.
- 예산: 초기 비용 최소화가 최우선(사용량 기반 매니지드 서비스 선호).
- 기술 스택 사전 선호 없음 — 이번 세션에서 신규 결정.
- 대상 사용자(llama.cpp 개발자)는 GitHub 기반 워크플로우에 이미 익숙함 — GitHub 중심 인증·연동이 자연스러움.

---

## 3) System Overview

### 3.1 High-Level Architecture Diagram

```
[사용자 러너] ── rwatch CLI(Go) / regressionwatch-action ──┐
                (rwatch init → HardwareProfile 등록)        │
                (llama-bench 실행 → 결과 JSON 변환)         │
                                                             ▼
                                          [Next.js App — Vercel]
                                          ├─ /api/v1/hardware-profiles   (등록)
                                          ├─ /api/v1/benchmark-runs      (업로드)
                                          ├─ /api/webhooks/github        (App 웹훅: 가시성 변경 등)
                                          ├─ 회귀감지 로직(업로드 트랜잭션 내 이동평균 비교)
                                          ├─ pending_notifications 테이블 적재(아웃박스) + 같은 요청 안에서 즉시 드레인 시도
                                          ├─ /api/cron/dispatch-notifications (10~15분 백스톱, 놓친 항목만 처리)
                                          └─ 대시보드(React, 시계열 그래프/필터/알림 목록)
                                                             │
                                                             ▼
                                          [Neon PostgreSQL] — Project/HardwareProfile/
                                          BenchmarkRun/RegressionAlert/NotificationChannel/
                                          NotificationLog

                                          외부 연동:
                                          - GitHub API/App (리포 가시성, 이슈 링크, 웹훅)
                                          - Slack Incoming Webhook (HTTP POST)
                                          - 이메일 발송 서비스(Resend 등, HTTP API)
```

### 3.2 Component Summary

| Component | Responsibility | Technology |
|-----------|---------------|------------|
| `rwatch` CLI | HardwareProfile 자동감지, `llama-bench` 실행, 결과 변환·업로드 | Go (단일 정적 바이너리) |
| `regressionwatch-action` | GitHub Action 트리거(push/PR) → CLI 실행 래퍼 | 셸 스크립트 + `rwatch` 바이너리 |
| Web App (API + 대시보드) | 수집 API, 회귀감지, 알림 발송, 대시보드 UI, 티어 접근제어 | Next.js(TypeScript), Vercel |
| 데이터 저장소 | 모든 영속 데이터(관계형 + 시계열) | PostgreSQL(Neon) |
| 알림 디스패처 | 큐에 쌓인 알림을 Slack/이메일로 발송 | Vercel Cron → Next.js API Route |
| GitHub App | 인증, 리포 가시성/웹훅, 이슈 링크 대상 확인 | GitHub App(Octokit) |

---

## 4) Component Details

### 4.1 Web App (API + 대시보드)

**Responsibility:** 벤치마크 결과 수집, 회귀감지, 알림 발송 트리거, 대시보드 제공, 티어 접근제어를 모두 담당하는 단일 배포 단위.

**Technology:** Next.js(TypeScript) — API Route Handlers + React 대시보드, Vercel에 배포.

**Interfaces:**
- Exposes: `POST /api/v1/hardware-profiles`, `POST /api/v1/benchmark-runs`, `GET /api/v1/projects/:id/dashboard-data`, `PUT /api/v1/projects/:id/settings`(issue_target_repo, regression_threshold_pct, regression_window_n, leaderboard_opt_in 설정), `POST /api/v1/notification-channels`(Slack/이메일 등록), `POST /api/v1/alerts/:id/dismiss`, `POST /api/v1/alerts/:id/mark-issue-filed`, `POST /api/webhooks/github`, `POST /api/cron/dispatch-notifications`
- Consumes: PostgreSQL(Neon), GitHub API, Slack Webhook URL, 이메일 발송 서비스 API

**Key Design Notes:**
- 회귀감지(REGD)는 `benchmark-runs` 업로드 트랜잭션 내에서 동기적으로 "판정"까지만 수행(가벼운 이동평균 비교라 수십 ms 내 완료) — 하지만 "알림 발송"은 별도 큐로 넘겨 외부 서비스 장애가 업로드 응답에 영향을 주지 않게 한다(DR-006). 같은 요청 안에서 DB가 이미 깨어있는 김에 `pending_notifications` 즉시 드레인도 함께 시도한다(§4.3 참조, DR-006 하이브리드 설계).
- 회귀 판정 시 `Project.regression_threshold_pct`/`regression_window_n`이 설정되어 있으면 그 값을, 없으면 기본값(10%, N=5)을 사용한다(PRD-REGD-REQ-005).
- 티어 접근제어(TIER)는 미들웨어 레벨에서 모든 API 요청에 공통 적용.
- Neon 연결은 pooled 연결 문자열(`-pooler`)과 `@neondatabase/serverless` 드라이버를 사용한다(서버리스 동시 요청 시 connection exhaustion 방지, 2026-07-06 리서치 확인).
- **다운스트림 포크 지원(FORK)은 별도 컴포넌트가 아니라 이 Web App이 프로젝트를 다루는 방식 자체로 satisfy된다**: `POST /api/v1/hardware-profiles`·`benchmark-runs` 등록은 `repo_full_name`이 llama.cpp 원본이든 포크든 동일하게 허용한다(PRD-FORK-REQ-001). 회귀 구간 커밋 목록·diff 조회(§5.3 3단계)는 항상 **등록된 프로젝트 자신의 `repo_full_name`**을 기준으로 GitHub API를 호출한다 — 하드코딩된 upstream 리포를 조회하지 않는다(PRD-FORK-REQ-002). 이슈제기 링크(`PRD-DASH-REQ-005`)는 `Project.issue_target_repo`가 설정되어 있으면 그 값을, 없으면 프로젝트 자신의 `repo_full_name`을 사용한다(PRD-FORK-REQ-003, 설정은 위 `PUT /settings`). 프로젝트별 데이터 격리는 §5.4 참조(PRD-FORK-REQ-004).

**Related Requirements:** PRD-BENCH-REQ-001~004, PRD-REGD-REQ-001~005, PRD-DASH-REQ-001~006, PRD-TIER-REQ-001~005, PRD-FORK-REQ-001~004, PRD-ALRT-REQ-001, PRD-ALRT-REQ-005

### 4.2 `rwatch` CLI / GitHub Action

**Responsibility:** 사용자 러너에서 `llama-bench`를 실행하고, 표준화된 JSON으로 결과를 변환해 Web App에 업로드.

**Technology:** Go(단일 정적 바이너리), macOS/Linux(Metal/CUDA/ROCm/Vulkan) 크로스 컴파일.

**Interfaces:**
- Exposes: `rwatch init`, `rwatch run`(내부적으로 GitHub Action이 호출) CLI 커맨드
- Consumes: 로컬 `llama-bench` 실행파일, Web App 수집 API(HTTPS)

**Key Design Notes:**
- `llama-bench`의 raw 출력을 텍스트로 스크레이핑하지 않고, `llama-bench -o json`(머신리더블 출력모드)을 파싱해 표준 필드로 변환한다 — `llama-bench` 텍스트 표 포맷이 upstream에서 바뀌어도 안정적이다(§ Design It Twice, DR-008 참조, 2026-07-06 리서치로 `-o json` 옵션 확인).
- GPU/드라이버 감지는 CGO 없이 벤더 공식 CLI(nvidia-smi/amd-smi/system_profiler)를 shell-out으로 호출한다 — go-nvml/ghw 같은 라이브러리는 채택하지 않는다(DR-009).
- 서브프로세스(벤더 CLI, `llama-bench`) 실행은 `exec.CommandContext`+`Cmd.WaitDelay`(Go 1.20+)로 타임아웃과 비정상 종료를 구분한다(DR-009 Consequences).
- 배포는 GoReleaser v2(무료 OSS 티어)로 GitHub Releases + Homebrew tap 포뮬러를 자동 생성하고, 별도로 `curl | sh` 설치 스크립트를 두어 self-hosted 러너 등 Homebrew가 없는 환경도 지원한다. 설치 스크립트는 `uname -m`(x86_64/aarch64)을 릴리스 자산 이름(amd64/arm64)으로 정규화해야 한다(2026-07-06 리서치 확인).

**Related Requirements:** PRD-BENCH-REQ-001~004

### 4.3 알림 디스패처

**Responsibility:** `pending_notifications` 테이블(아웃박스)에 쌓인 항목을 Slack/이메일로 발송. 두 가지 트리거로 동작: (a) BenchmarkRun 업로드 요청 안에서의 즉시 드레인 시도(§4.1), (b) Vercel Cron 백스톱(놓친 항목 복구용).

**Technology:** 드레인 로직 자체는 Next.js API Route 내 공유 함수(§4.1에서도 호출) + Vercel Cron(10~15분 간격, `POST /api/cron/dispatch-notifications`).

**Interfaces:**
- Exposes: `POST /api/cron/dispatch-notifications`(Vercel Cron 전용, `CRON_SECRET` 환경변수로 인증)
- Consumes: PostgreSQL, Slack Webhook URL(HTTP POST), 이메일 발송 서비스 API

**Key Design Notes:** 발송 실패 시 `pending_notifications`에 실패 사유를 기록하고 재시도(최대 N회) — `PRD-ALRT-REQ-004`(발송 실패 기록) 충족. 알림 채널 등록·무료등급 외부채널 차단(PRD-ALRT-REQ-001/005)은 이 컴포넌트가 아니라 §4.1 Web App의 등록 API+티어 미들웨어가 담당한다(디스패처는 이미 등록된 채널만 읽어 발송함). **Vercel Cron은 best-effort라 실행 누락·중복 호출이 있을 수 있으므로(2026-07-06 리서치 확인, AR-006), `pending_notifications` 행을 `SELECT ... FOR UPDATE SKIP LOCKED` 또는 `pending→processing→sent` 상태전이로 원자적으로 클레임해 중복 발송을 방지한다.** 크론 간격을 10~15분으로 잡은 이유는 Neon의 scale-to-zero(5분 유휴 후 컴퓨트 정지)를 살리기 위함이다(DR-006) — 즉시 드레인 경로가 대부분의 알림을 커버하므로 이 정도 백스톱 간격으로도 체감 지연은 낮다.

**Related Requirements:** PRD-ALRT-REQ-002~004

---

## 5) Data Architecture

### 5.1 Data Stores

| Store | Type | Purpose | Scaling Strategy |
|-------|------|---------|------------------|
| Neon PostgreSQL | SQL | 모든 영속 데이터(관계형 + 시계열 성격의 BenchmarkRun) | 매니지드 오토스케일(서버리스 컴퓨트 유닛), 초기 규모에서 샤딩/전용 TSDB 불필요(YAGNI) |

### 5.2 핵심 엔티티

| 엔티티 | 주요 컬럼 | 비고 |
|---|---|---|
| `Project` | id, repo_full_name, github_installation_id, tier, issue_target_repo, regression_threshold_pct(nullable), regression_window_n(nullable), leaderboard_opt_in, owner_user_id | `repo_full_name`은 llama.cpp 원본·다운스트림 포크를 구분하지 않고 동일하게 저장한다 — **의도적으로 fork 여부 플래그를 두지 않음**: 모든 기능이 이 필드 하나만으로 동일하게 동작하는 것 자체가 PRD-FORK-REQ-002("포크도 원본과 동일하게 동작")를 구조적으로 만족시키는 방식이다. `issue_target_repo`는 PRD-FORK-REQ-003, `regression_threshold_pct`/`regression_window_n`은 PRD-REGD-REQ-005(미설정 시 기본값 10%/N=5 사용), `tier`는 PRD-TIER-REQ-001. 계정당 여러 `Project` 행을 격리해서 소유(owner_user_id FK)하는 것이 PRD-FORK-REQ-004(다중 프로젝트 격리)를 만족한다. |
| `HardwareProfile` | id, project_id, os, gpu_model, build_flags | PRD-BENCH-REQ-001, 동일성 기준 = OS+GPU모델+빌드플래그 |
| `BenchmarkRun` | id, project_id, hardware_profile_id, commit_hash, backend, metric_tok_s, created_at | PRD-BENCH-REQ-003, PRD-REGD-REQ-001 이동평균 계산 대상 |
| `RegressionAlert` | id, project_id, hardware_profile_id, baseline_run_id, regression_run_id, drop_pct, commit_range(json), suspect_files(json), status[open/dismissed/issue_filed] | PRD-REGD-REQ-002~004, PRD-DASH-REQ-003~004 |
| `AlertActionLog` | id, alert_id, action[created/dismissed/issue_filed], created_at | Append-only 감사 로그 — NFR-Auditability. `RegressionAlert.status`가 바뀔 때마다 한 행 추가(수정·삭제 없음), 최신 행의 `created_at`이 곧 최근 상태변경 시각이다 |
| `NotificationChannel` | id, project_id, type[slack/email], encrypted_value | PRD-ALRT-REQ-001(유료 등급만 생성 가능, §4.1 등록 API에서 티어 검증), DR-007 암호화 대상 |
| `pending_notifications` | id, alert_id, channel_id, status, attempt_count, last_error, created_at | DR-006 아웃박스 큐 |

### 5.3 Data Flow

1. `rwatch init` → `POST /api/v1/hardware-profiles` → HardwareProfile 생성
2. push/PR 트리거 → GitHub Action → `rwatch run` → `llama-bench` 실행 → `POST /api/v1/benchmark-runs`
3. 업로드 트랜잭션 내에서: 동일 HardwareProfile의 직전 N개(기본 5, `Project.regression_window_n` 설정 시 그 값) BenchmarkRun과 비교 → 임계값(기본 10%, `Project.regression_threshold_pct` 설정 시 그 값) 이상 하락 시 RegressionAlert 생성(+ `AlertActionLog`에 `created` 행 기록) + 커밋 구간 조회(GitHub API, 항상 **해당 Project 자신의 `repo_full_name`** 기준 — 다운스트림 포크라도 포크 자신의 히스토리를 조회) + 파일패턴 매칭 → `pending_notifications`에 알림 적재
4. 3단계와 같은 요청 안에서 `pending_notifications` 즉시 드레인을 시도(DB가 이미 깨어있는 시점) — 성공하면 대부분 여기서 끝남. 드레인 대상은 유료 등급 + `NotificationChannel` 등록된 경우만(Slack/이메일 발송, 성공/실패 기록). 이 경로에서 실패했거나 트리거 자체가 없었던 항목은 10~15분 간격 Vercel Cron 백스톱이 `SELECT ... FOR UPDATE SKIP LOCKED`로 원자적 클레임 후 재처리(DR-006, AR-006)
5. 사용자가 대시보드에서 "무시"/"이슈제기" 클릭 → `POST /alerts/:id/dismiss` 또는 `/mark-issue-filed` → RegressionAlert.status 갱신 + `AlertActionLog`에 해당 action 행 기록 → 이후 재알림 안 함

### 5.4 Multi-tenancy Strategy

프로젝트(리포) 단위 격리(PRD NFR-Isolation). 모든 쿼리는 서비스 레이어에서 `project_id` + 요청자의 소유권을 함께 검증한다. 초기 규모에서는 스키마/DB 단위 분리(별도 테넌트 DB)까지는 필요 없다고 판단(YAGNI) — 행 단위 격리로 충분.

---

## 6) Integration Architecture

### 6.1 External Integrations

| System | Protocol | Purpose | Failure Handling |
|--------|----------|---------|------------------|
| GitHub API/App | REST(Octokit), Webhook | 리포 가시성 확인·재확인(TIER), 이슈 작성 페이지 딥링크(DASH), 설치 인증 | 웹훅 유실 대비 BenchmarkRun 업로드 시점에도 가시성 재확인(폴백, PRD-TIER-REQ-003) |
| Slack Incoming Webhook | HTTP POST | 회귀 알림 발송 | 실패 시 `pending_notifications`에 기록, 재시도 후 포기하면 대시보드에 실패 표시 |
| 이메일 발송 서비스(예: Resend) | HTTP API | 회귀 알림 이메일 발송 | 동일(재시도 + 실패 기록) |

### 6.2 Internal Communication

업로드(BENCH) → 회귀판정(REGD)까지는 **동기**(같은 요청/트랜잭션 안에서 완결). 회귀판정 → 알림발송(ALRT)은 **비동기**(DB 아웃박스 + 크론 폴링). 두 처리를 분리한 이유는 DR-006 참조.

---

## 7) Security Architecture

### 7.1 Authentication & Authorization
GitHub App 설치를 통해 프로젝트를 등록(DR-005). 대시보드 로그인은 GitHub OAuth(App 설치자 계정)로 처리. CLI/Action은 프로젝트별로 발급되는 업로드 토큰(GitHub App 설치 시 함께 생성, GitHub Actions Secrets에 저장하도록 안내)으로 인증한다. 프로젝트 설정 변경은 소유자(설치자)만 가능(PRD NFR-Identity).

### 7.2 Data Protection
Slack Webhook URL·이메일 주소는 저장 전 애플리케이션 레벨에서 AES-256-GCM으로 암호화한다(DR-007). 암호화 키는 Vercel 환경변수(프로덕션 시크릿)로 관리한다. 전송 구간은 전부 HTTPS.

### 7.3 Network Security
매니지드 서버리스 플랫폼(Vercel/Neon) 사용으로 별도 VPC/방화벽 구성이 필요 없다 — 플랫폼이 제공하는 기본 네트워크 격리에 위임한다(이 규모에서 자체 네트워크 인프라 구축은 과설계).

---

## 8) Infrastructure & Deployment

### 8.1 Environments
| Environment | Purpose | Parity with Prod |
|-------------|---------|------------------|
| Preview | PR별 Vercel Preview 배포로 변경사항 검증 | Neon의 branch DB 기능으로 프로덕션과 동일 스키마 사용 |
| Production | 실서비스 | - |

별도 Staging 환경은 두지 않는다 — 1인 개발 규모에서 Preview 환경(PR마다 자동 생성)으로 충분(YAGNI).

### 8.2 CI/CD Pipeline
GitHub 저장소 push/PR → Vercel이 자동으로 Preview/Production 빌드·배포. 별도 CI 파이프라인 구축 불필요(Vercel Git 연동에 위임).

### 8.3 Infrastructure as Code
초기 규모에서는 별도 IaC 도구(Terraform 등) 도입을 보류한다 — 리소스가 Vercel 프로젝트 설정 + Neon DB 하나뿐이라 콘솔/CLI 설정으로 충분하다(YAGNI). 리소스 종류가 늘어나면(예: 별도 워커, 큐 서비스) 그때 IaC 도입을 재검토한다.

---

## 9) Observability

### 9.1 Logging
Vercel 기본 함수 로그 사용. 벤치마크 업로드 실패, 회귀감지 판정, 알림 발송 성공/실패는 구조화 로그(JSON)로 남긴다(PRD-BENCH-REQ-004, PRD-ALRT-REQ-004 근거).

### 9.2 Metrics
초기에는 별도 매트릭 대시보드 없이, 위 로그와 DB 쿼리(예: 최근 24시간 실패한 알림 수)로 대체한다 — 트래픽이 늘면 Vercel Analytics 또는 경량 APM(예: Sentry) 도입 재검토(Open Question 참조).

### 9.3 Tracing
불필요(단일 모놀리스, 분산 트레이싱 대상 없음).

### 9.4 Alerting
서비스 자체 장애(예: 알림 발송 연속 실패)에 대한 운영자(1인 개발자 본인) 알림은 이번 범위에 포함하지 않음 — Open Question으로 기록.

---

## 10) Cost Model

(2026-07-06 `groundwork:researcher` 리서치로 검증·갱신 — 이전 버전의 "⚠️ 가격 재확인 필요"를 해소)

| Component | Pricing Model | Estimated Monthly Cost |
|-----------|---------------|----------------------|
| Vercel Pro(상용 서비스는 Hobby 불가 — Fair Use 정책상 결제·광고 등 영리목적 배포는 Pro 필수, 확인됨) | $20/월/시트(사용량 크레딧 $20 포함) | ~$20 |
| Neon PostgreSQL | 순수 사용량 기반(2025-12부터 월 최소요금 없음, 확인됨) — **DR-006의 "요청 내 즉시 드레인+10~15분 크론 백스톱" 하이브리드로 scale-to-zero를 유지하는 것을 전제로 함.** 이 전제가 깨지면(예: 크론을 1분 간격으로 되돌리면) DB가 상시 깨어있어 월 ~$19 추가 발생(확인됨) | $0~19(하이브리드 설계 유지 시 Free 티어 근접 기대, ⚠️ 실측 필요) |
| 이메일 발송(Resend 등) | 월 발송량 기반, 무료 티어 존재 | $0 |
| 도메인 | 연간 | ~$1/월 환산 |
| **Total** | | **약 $20~40/월(하이브리드 알림 파이프라인 설계 유지 시 하단에 가까울 것으로 기대 — 첫 달 실측으로 검증 필요, AR-002)** |

---

## 11) Decision Records

### DR-001: 전체 아키텍처 스타일

**Status:** Accepted
**Date:** 2026-07-06
**Context:** 1인 개발자가 만들고 운영해야 하며, 초기 트래픽이 작다(수백~수천 프로젝트). 파이프라인 자체도 업로드→회귀판정→알림의 단순 선형 흐름이다.

**Options Considered:**
1. **모놀리스** — 수집 API·회귀감지·알림·대시보드를 하나의 배포 단위로.
   - Pros: 배포·관측성·인증 로직이 하나뿐, 1인 운영에 최적, 초기 개발 속도 최대
   - Cons: 향후 특정 컴포넌트(예: 자동 bisection 큐잉)만 다르게 스케일해야 할 때 분리 작업 필요
2. **마이크로서비스** — 수집 API/회귀감지/알림/대시보드를 별도 서비스로.
   - Pros: 컴포넌트별 독립 배포·스케일링
   - Cons: 1인 개발자에게 배포·서비스 디스커버리·관측성 오버헤드만 가중, 이 규모에 걸맞지 않음(YAGNI 위반)

**Decision:** 모놀리스.

**Rationale:** 시장검증 자체가 "1인개발적합성"을 핵심 근거로 삼고 있고(PRD Vision), 초기 스케일이 작다. 마이크로서비스가 주는 이점(독립 스케일링)을 지금 활용할 트래픽이 없다.

**Consequences:** v1.1(자동 bisection)에서 무거운 작업이 추가되면 해당 부분만 별도 워커로 분리하는 리팩터링이 필요할 수 있다 — 지금 그 가능성을 열어두기 위해 회귀감지/알림 로직을 서비스 레이어로 분리해두었다(§4.1).

---

### DR-002: 백엔드·대시보드·DB 스택

**Status:** Accepted
**Date:** 2026-07-06
**Context:** 기술스택 사전 선호가 없어 이번 세션에서 결정. 1인 개발 생산성과 비용 최소화가 최우선 기준.

**Options Considered:**
1. **Next.js(TypeScript) 풀스택 + PostgreSQL**
   - Pros: 대시보드(React)와 API를 한 코드베이스·한 배포 단위로 개발, 프론트-백 타입 공유, Vercel과 궁합 최적, React 차트 생태계(Recharts 등) 풍부
   - Cons: 서버리스 함수 실행시간 제약(장시간 작업에는 부적합 — 단 이번 범위의 회귀감지는 가벼운 연산이라 문제 없음)
2. **Python(FastAPI) 백엔드 + 별도 React 프론트엔드 + PostgreSQL**
   - Pros: 데이터분석·통계 라이브러리 생태계(향후 통계적 회귀판정 고도화 시 유리)
   - Cons: 프론트/백 저장소·배포 단위가 분리되어 1인 개발자에게 운영 부담 증가
3. **Go 백엔드(API 전용) + 별도 React 프론트엔드 + PostgreSQL**
   - Pros: 성능, CLI(Go)와 언어 통일 가능
   - Cons: 이 규모에서 성능 이점이 불필요, 프론트엔드 분리로 인한 배포 단위 증가는 동일하게 발생

**Decision:** Next.js(TypeScript) 풀스택 + PostgreSQL(Neon).

**Rationale:** 대시보드와 API를 하나로 묶는 게 1인 개발 생산성에 가장 직접적으로 기여하고, 이 프로젝트의 회귀감지 연산이 가벼워(이동평균 비교) 서버리스 함수 실행시간 제약이 실질적 문제가 되지 않는다. 시계열 데이터도 규모가 작아 전용 TSDB 없이 PostgreSQL 인덱스로 충분(YAGNI).

**Consequences:** CLI(Go, DR-004)와 백엔드(TypeScript)가 언어가 달라, 둘 사이의 계약(JSON 스키마)을 명시적으로 고정해야 한다(§4.2 Key Design Notes).

---

### DR-003: 호스팅 플랫폼

**Status:** Accepted
**Date:** 2026-07-06
**Context:** 비용 최소화가 최우선이며, DR-002에서 Next.js를 선택했다.

**Options Considered:**
1. **Vercel + Neon** — Pros: Next.js 배포에 가장 매끄러움, Preview 배포 자동화, Neon의 DB 브랜치 기능이 Preview와 잘 맞음, 사용량 기반 저비용 시작 / Cons: 서버리스 함수 실행시간 제약
2. **Railway(올인원)** — Pros: 컨테이너+DB를 한 플랫폼에서 관리, 장시간 작업 제약 적음 / Cons: Next.js 특화 최적화(Preview, 엣지 캐싱)는 Vercel보다 약함
3. **Render** — Pros: 웹서비스+매니지드 Postgres 지원 / Cons: 콜드스타트, Next.js 특화 기능 부족

**Decision:** Vercel + Neon.

**Rationale:** DR-002(Next.js)와의 궁합, PR별 Preview+DB 브랜치 조합이 품질 검증에 유리, 비용 최소화 요건에 부합하는 사용량 기반 요금제.

**Consequences:** 자동 bisection(v1.1)처럼 장시간 실행이 필요한 작업이 생기면 별도 워커(Railway/Render 등)를 추가로 도입해야 할 수 있다 — Open Question으로 기록.

---

### DR-004: `rwatch` CLI 구현 언어

**Status:** Accepted
**Date:** 2026-07-06
**Context:** CLI는 사용자의 실제 하드웨어(러너)에 설치되어야 하며, PRD의 TTV<1시간 목표상 설치 마찰이 낮아야 한다.

**Options Considered:**
1. **Go** — Pros: 단일 정적 바이너리, 런타임 의존성 없음, 크로스 컴파일(macOS/Linux) 용이, `curl | sh` 설치 스크립트로 배포 간단 / Cons: 백엔드(TypeScript)와 언어 상이
2. **Python** — Pros: 개발 친숙도 / Cons: 사용자 머신의 Python 버전·의존성 충돌 위험, 설치 마찰 증가
3. **Rust** — Pros: 성능·안전성 / Cons: 1인 개발자에게 Go 대비 상대적으로 높은 학습·개발 곡선, 이 CLI의 요구사항(HW 감지, 프로세스 실행, HTTP 업로드) 대비 과함

**Decision:** Go.

**Rationale:** 설치 마찰 최소화가 TTV 목표에 직결되고, HardwareProfile 자동감지·`llama-bench` 실행·결과 업로드라는 CLI의 책임이 Go의 강점(시스템 프로그래밍, 단일 바이너리 배포)과 정확히 맞는다.

**Consequences:** 백엔드와 CLI 간 계약은 OpenAPI 스펙 등으로 명시적으로 고정해 두 언어 간 스키마 드리프트를 방지해야 한다.

---

### DR-005: 인증 & 프로젝트 등록

**Status:** Accepted
**Date:** 2026-07-06
**Context:** TIER 기능(PRD-TIER-REQ-003/004)이 리포지토리 가시성을 지속적으로, 가능하면 실시간에 가깝게 재확인해야 한다.

**Options Considered:**
1. **GitHub App** — Pros: 리포 단위 세밀한 권한, 가시성 변경 등 웹훅 공식 지원(TIER-REQ-004를 웹훅으로 즉시 처리 가능), 설치 흐름이 사용자에게 익숙함 / Cons: OAuth App보다 초기 구현(권한 스코프, 웹훅 핸들러) 복잡도 높음
2. **GitHub OAuth App** — Pros: 구현 단순 / Cons: 리포 가시성 변경을 실시간으로 알 방법이 없어 매 업로드 시점 폴링에만 의존해야 함(TIER-REQ-004 대응이 느려짐)
3. **순수 API 토큰 발급(GitHub 계정 연동 없음)** — Pros: 가장 단순 / Cons: 리포 가시성 확인 자체를 사용자가 수동으로 알려줘야 함(TIER 요구사항을 자동화할 방법이 없음), 이슈제기 링크(DASH-REQ-005) 대상도 자동 확인 불가

**Decision:** GitHub App.

**Rationale:** TIER의 핵심 요구사항(Private 전환 즉시 감지)이 웹훅 없이는 자동화되기 어렵다. 처음부터 App으로 시작하면 이후(OAuth App→App 마이그레이션 같은) 재작업을 피할 수 있다(hard-to-reverse 판단 근거).

**Consequences:** GitHub App 등록·권한 심사(Public 배포 시) 절차를 초기에 준비해야 한다.

---

### DR-006: 회귀감지·알림 처리 파이프라인

**Status:** Accepted
**Date:** 2026-07-06
**Context:** 알림 발송(Slack/이메일)은 외부 서비스 호출이라 실패할 수 있고(PRD-ALRT-REQ-004), 업로드 API의 응답성이 이 실패에 영향받아서는 안 된다.

**Options Considered:**
1. **완전 동기 처리** — 업로드 요청 안에서 회귀판정+알림 발송까지 모두 처리
   - Pros: 구현 단순
   - Cons: Slack/이메일 서비스 장애 시 업로드 API 응답 지연·실패로 이어짐, PRD-BENCH의 "조용히 무시하지 않는다"는 요구와 별개로 업로드 자체의 안정성이 외부 서비스에 결합됨
2. **DB 아웃박스 + 경량 폴링(크론)** — 회귀판정까지는 동기, 알림 발송은 `pending_notifications` 테이블에 적재 후 별도 크론이 처리
   - Pros: 업로드 API는 외부 서비스 장애와 분리, 재시도 로직 구현이 간단(테이블 상태 컬럼), 별도 인프라 불필요
   - Cons: 알림이 크론 주기만큼 지연될 수 있음, **크론 주기를 짧게 잡으면 Neon 비용에 직접 영향**(아래 리서치 반영 참조)
3. **전용 메시지 큐(SQS/RabbitMQ 등)**
   - Pros: 처리량이 커져도 견고
   - Cons: 이 규모(초기 수백~수천 프로젝트)에 필요한 인프라가 아님, 1인 개발자의 운영 부담 증가(YAGNI)

**Decision:** DB 아웃박스 + "요청 내 즉시 드레인 시도 + 경량 크론 백스톱" 하이브리드(옵션 2의 개선판, 2026-07-06 `groundwork:researcher` 리서치 반영).

**Rationale:** PRD NFR-Latency가 실시간성을 요구하지 않으므로 약간의 지연은 문제가 되지 않는다. 반면 업로드 API의 안정성(외부 서비스 장애와 분리)은 실질적 요구사항이다. 전용 큐 인프라는 현재 트래픽 규모에 걸맞지 않다. **당초 "1분 간격 크론"으로 설계했으나, 리서치 결과 Neon은 5분간 쿼리가 없어야 컴퓨트를 0으로 스케일하는데, 1분마다 폴링하면 DB가 사실상 24시간 깨어있는 상태가 되어 Free 티어 한도(100 CU-h/월)를 초과하고 유료 티어에서도 월 ~$19의 불필요한 컴퓨트 비용이 발생한다는 것이 확인됐다(Neon 공식 스케일-투-제로 문서 기준).** 이를 피하기 위해 (a) BenchmarkRun 업로드 요청 안에서 RegressionAlert 생성 직후 — 어차피 DB가 깨어있는 시점 — pending_notifications를 즉시 드레인 시도하고, (b) 크론은 10~15분 간격의 백스톱(요청 경로에서 실패했거나 트리거 자체가 없었던 항목 복구용)으로만 둔다. 이렇게 하면 대부분의 알림은 즉시(수초 내) 발송되면서도 Neon이 요청 사이사이 실제로 유휴 상태가 되어 스케일-투-제로 이점을 유지한다.
- Vercel Cron은 "best-effort"라 재시도가 없고 중복 호출·실행 겹침이 발생할 수 있음(Vercel 공식 문서 확인) — `pending_notifications`를 `SELECT ... FOR UPDATE SKIP LOCKED` 또는 `pending→processing→sent` 상태 전이로 원자적으로 클레임해서 중복 발송을 방지해야 한다(TASK-023 반영).
- Neon 연결은 반드시 pooled 연결 문자열(`-pooler`)과 `@neondatabase/serverless` 드라이버를 사용한다 — unpooled 연결은 서버리스 동시성 하에서 "too many connections" 오류를 유발한다(리서치 확인, `@vercel/postgres`는 2025년에 deprecated되어 사용하지 않음).

**Consequences:** 트래픽이 크게 늘면(예: 알림 지연이 문제되는 규모) 전용 큐 서비스 도입을 재검토해야 한다 — Open Question으로 기록. 첫 달 실제 Neon CU-hour 사용량을 모니터링해 이 하이브리드 설계가 실제로 비용을 절감하는지 검증 필요(AR-002 갱신).

---

### DR-007: 시크릿 관리

**Status:** Accepted
**Date:** 2026-07-06
**Context:** PRD NFR-Security가 Slack Webhook URL·이메일 주소의 저장 시 암호화를 요구한다.

**Options Considered:**
1. **애플리케이션 레벨 암호화(AES-256-GCM) + 플랫폼 환경변수 키 관리**
   - Pros: 구현 간단, 추가 인프라 없음, 요구사항 충족
   - Cons: 키 로테이션은 수동
2. **플랫폼 시크릿 스토어만 사용(DB 컬럼은 평문)**
   - Pros: 더 단순
   - Cons: PRD NFR("저장 시 암호화")을 충족하지 못함 — DB 자체가 유출되면 평문 노출
3. **별도 시크릿 관리 서비스(HashiCorp Vault 등)**
   - Pros: 엔터프라이즈급 키 관리
   - Cons: 이 규모의 1인 프로젝트에 명백히 과설계(YAGNI)

**Decision:** 애플리케이션 레벨 암호화(옵션 1).

**Rationale:** PRD 요구사항을 충족하는 가장 단순한 방법이며, 별도 인프라 없이 지금 바로 구현 가능하다.

**Consequences:** 키 로테이션 절차를 문서화해야 한다(Open Question).

---

### DR-008: 수집 API 형태 (Design It Twice 적용)

**Status:** Accepted
**Date:** 2026-07-06
**Context:** CLI/GitHub Action이 벤치마크 결과를 서버에 업로드하는 API는 많은 사용자 설치본이 의존하게 될 공개 계약이라(Hyrum's Law), 처음부터 신중히 설계해야 한다. 이 API가 직접 구현하는 요구사항은 `PRD-BENCH-REQ-003`("결과를... 표준 JSON 포맷으로 수집 API에 업로드해야 한다")이다.

**Options Considered (Design It Twice):**
1. **단일 엔드포인트** (`POST /api/v1/benchmark-runs`에 등록+업로드 정보를 한 번에) — 가장 적은 진입점이지만, "최초 1회성 등록"(HardwareProfile)과 "반복 업로드"(BenchmarkRun)라는 서로 다른 수명주기를 가진 두 동작이 한 엔드포인트에 섞인다.
2. **2단계 REST 리소스** (`POST /hardware-profiles` 최초 등록 → `POST /benchmark-runs` 반복 업로드, HardwareProfile은 리소스로 모델링) — 관심사가 분리되고 실제 호출 패턴(`rwatch init` 1회 vs 매 실행마다 업로드)과 정확히 대응한다.
3. **raw 패스스루** (CLI가 `llama-bench`의 원본 출력을 그대로 업로드, 서버가 파싱) — CLI는 가장 얇아지지만, `llama-bench` 출력 포맷이 upstream에서 바뀔 때마다 서버가 따라가야 해 외부 프로젝트 변경에 서버가 결합된다.

**비교(Depth/Locality/Seam):**
- Depth: 2안이 가장 깊다 — 클라이언트는 "무엇을(등록/업로드)"만 알면 되고 서버는 저장·판정 로직을 완전히 숨긴다.
- Locality: 2안은 실제 사용 패턴(등록은 드묾, 업로드는 잦음)과 리소스 모델이 정확히 대응해 향후 변경이 한 곳(HardwareProfile 리소스 또는 BenchmarkRun 리소스)에 국한된다.
- Seam: 3안은 `llama-bench` 출력 포맷이라는 외부 변덕이 서버까지 침투하는 나쁜 seam이다. 1안·2안처럼 CLI가 표준 필드로 변환하는 편이 seam이 CLI 안에 머문다.

**Decision:** 2안(2단계 REST 리소스) + CLI가 `llama-bench` 출력을 표준 필드로 변환해서 전송.

**Rationale:** 1안과 3안의 장점(적은 진입점, 얇은 서버)을 취하면서도 등록/업로드의 서로 다른 수명주기를 리소스로 정확히 표현하고, 외부 포맷 변경의 seam을 CLI 안에 가둔다.

**Consequences:** API 스키마(OpenAPI)를 문서화해 CLI(Go)와 백엔드(TypeScript) 간 계약을 명시적으로 고정해야 한다.

---

### DR-009: 하드웨어 감지 방식 (CGO 미사용 + 벤더 CLI shell-out)

**Status:** Accepted
**Date:** 2026-07-06
**Context:** `rwatch init`이 GPU/드라이버 정보를 감지해야 한다(PRD-BENCH-REQ-001). Go에서 이를 구현하는 방식에 따라 DR-004에서 선택한 "단일 정적 바이너리·크로스컴파일" 이점이 깨질 수 있다는 것이 리서치(`groundwork:researcher`, 2026-07-06)로 확인됐다.

**Options Considered:**
1. **Go 네이티브 GPU 라이브러리(NVIDIA/go-nvml, jaypipes/ghw)** — Pros: 파싱 없이 프로세스 내에서 직접 값 획득 / Cons: go-nvml은 Linux 전용+CGO 필수(런타임에 libnvidia-ml.so 필요)이고, ghw는 macOS GPU 지원이 사실상 없음(공식 README에 "partial support for MacOSX"로 명시) — 둘 다 채택 시 CGO_ENABLED=0 크로스컴파일이 깨져 macOS(Metal) 빌드 자체가 곤란해진다
2. **CGO_ENABLED=0 유지 + 벤더 공식 CLI shell-out**(각 CLI의 머신리더블 모드 사용: `nvidia-smi --query-gpu=... --format=csv,noheader,nounits`, `amd-smi ... --json`(ROCm, 구 rocm-smi 후속), `system_profiler SPDisplaysDataType -json`+`sysctl`(macOS)) — Pros: 단일 정적 바이너리·크로스컴파일 유지(DR-004와 정합), 벤더 공식 인터페이스라 안정적 / Cons: 서브프로세스 실행·파싱 코드가 필요, 해당 CLI가 PATH에 없으면(드라이버 미설치 등) 감지 실패를 별도 처리해야 함

**Decision:** 2안(CGO 미사용 + 벤더 CLI shell-out, 각 CLI의 JSON/CSV 출력모드만 파싱).

**Rationale:** DR-004에서 Go를 선택한 핵심 이유가 "단일 정적 바이너리·크로스컴파일 용이"였는데, go-nvml/ghw 채택은 이 이점을 직접 무너뜨린다(go-nvml은 Linux+CGO 전용이라 macOS Metal 빌드 자체가 불가능해짐). 벤더 CLI는 GPU 드라이버 설치 시 이미 함께 깔려 있을 가능성이 높고 공식 지원되는 안정적 인터페이스다.

**Consequences:** `exec.LookPath`로 각 벤더 CLI 존재 여부를 먼저 확인하고 없으면 "해당 벤더 GPU 없음"으로 처리한다(에러 아님). 서브프로세스 실행은 `exec.CommandContext`+`Cmd.WaitDelay`(Go 1.20+)로 구현해 타임아웃과 비정상 종료를 명확히 구분한다(`cmd.Output()`은 컨텍스트 취소 후에도 자식이 파이프를 잡고 있으면 블로킹될 수 있다는 Go 이슈가 확인됨 — golang/go#57129). `llama-bench`도 동일 패턴으로 감싸되, 텍스트 테이블이 아니라 `-o json` 출력모드를 파싱한다(TASK-006/007 반영).

---

## 12) Open Questions & Risks

| ID | Question/Risk | Impact | Mitigation | Owner |
|----|---------------|--------|------------|-------|
| AR-001 | 서버리스 함수 실행시간 제약이 v1.1 자동 bisection(가중평균 72분 소요) 처리에 부적합할 것 — 지금 설계는 v1.0 범위만 다룸 | H(v1.1 시점) | v1.1 착수 시 별도 장시간 워커(예: 사용자 러너 자체에서 자동 bisection을 실행하고 결과만 업로드하는 방식)로 재설계 필요 | TBD |
| AR-002 | Neon 실제 CU-hour 사용량이 DR-006의 하이브리드 드레인 설계로 정말 scale-to-zero를 유지하는지 미실측(리서치는 이론적 계산, 2026-07-06) | M | 출시 첫 달 Neon 대시보드에서 실제 CU-hour 추이 모니터링, 상시 깨어있는 패턴이 관측되면 크론 간격을 더 늘리거나 드레인 로직 재검토 | TBD |
| AR-003 | 서비스 자체 장애(알림 연속 발송 실패 등)에 대한 운영자 알림 체계가 설계에 없음 | M | 최소 요건으로 Sentry 무료 티어 등 도입 검토 | TBD |
| AR-004 | GitHub App의 Public 배포 심사·권한 스코프 승인 절차 소요 시간 미확인 | M | 초기 개발 착수와 병행해 GitHub App 등록 절차를 미리 진행 | TBD |
| AR-005 | 키 로테이션(DR-007 암호화 키) 절차가 아직 문서화되지 않음 | L | 운영 문서화 필요, 초기 출시를 막는 이슈는 아님 | TBD |
| AR-006 | Vercel Cron은 best-effort라 실행 누락·중복 호출이 발생할 수 있음(공식 문서 확인, 2026-07-06 리서치) | M | `pending_notifications`를 `SELECT ... FOR UPDATE SKIP LOCKED` 또는 상태전이로 원자적 클레임해 중복발송 방지(TASK-023 반영) | TBD |
| AR-007 | Go CLI에서 GPU 감지 시 go-nvml/ghw 같은 라이브러리를 무심코 채택하면 CGO 강제로 크로스컴파일이 깨질 위험(2026-07-06 리서치로 확인, DR-009로 선제 대응) | L | DR-009 결정(벤더 CLI shell-out) 준수 확인, 코드리뷰 체크리스트에 반영 | TBD |

---

## 13) Appendices

### A. Glossary
- **Project**: 사용자가 등록한 llama.cpp 원본 또는 다운스트림 포크 저장소 단위. 원본/포크를 구분하는 플래그를 의도적으로 두지 않는다 — `repo_full_name` 하나로 모든 기능(BENCH/REGD/DASH)이 동일하게 동작하는 것 자체가 설계 의도다(§5.2 참조).
- **HardwareProfile**: OS+GPU모델+빌드플래그로 정의되는 하드웨어 조합
- **BenchmarkRun**: 특정 커밋·HardwareProfile에서의 벤치마크 실행 결과 1건
- **RegressionAlert**: 회귀 감지 시 생성되는 알림 엔티티
- **AlertActionLog**: RegressionAlert의 상태 변경(생성/무시/이슈제기)마다 쌓이는 append-only 감사 로그

### B. References
- PRD: `specs/product_specs.md`
- 시장검증/제품기획 원자료: `C03/candidates-SSOT.md`, `C03/raw/product-spec-c03/SPEC-DRAFT.md`, `C03/raw/stage3-c03/bisection-feasibility-analysis.md`
