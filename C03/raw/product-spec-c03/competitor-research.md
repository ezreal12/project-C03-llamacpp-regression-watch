# C03 제품명세 — 경쟁사(Bencher/CodSpeed) 실제 기능·가격 조사 (raw 백업)

접근일: 2026-07-05. 도구: WebFetch(bencher.dev/pricing, bencher.dev, codspeed.io/pricing, codspeed.io).

---

## Bencher (bencher.dev)

### 가격 (WebFetch, bencher.dev/pricing/, 2026-07-05 확인 — 최신)
| 티어 | 가격 | 포함 |
|---|---|---|
| Free | $0/월 | Public 프로젝트만, 커뮤니티 지원, 동시 Bare Metal job 1개, job 타임아웃 5분, 표준 큐 우선순위, 65,535 메트릭/일 레이트리밋, public 메트릭 무제한 |
| Pro | $20/월 + 사용량 | $20 상당 포함 크레딧, Public&Private 프로젝트, 우선지원(영업일 1일 응답), 동시job 무제한, job 타임아웃 무제한, 우선큐, private 메트릭 $0.01/result, on-demand 러너 $1.00/hr, 1개월 무료 체험 |
| Enterprise | 커스텀 | SSO, 온프레미스 배포, 전담 온보딩, Slack 전담지원, dedicated/custom 러너 |

- 좌석(seat) 단위 과금 없음(전 티어 공통) — 이 점이 CodSpeed와 다름.

### 대시보드·기능 (WebFetch, bencher.dev, 2026-07-05)
- 벤치마크 결과의 시계열 그래프·히스토리 기록
- GitHub PR 코멘트에 벤치마크 결과+알림상태 삽입(예시: "Adapter::Json (Latency): 21.83 µs (+336.60%)" vs "Upper Boundary (15.00, 145.53%)")
- 회귀감지 방식: "state of the art, customizable analytics"라고만 서술 — 구체적 통계기법(표준편차/Z-score 등) 페이지에 명시 안 됨. 임계값(threshold) 기반으로 초과 시 alert 발생하는 구조로 보임.
- **알림 채널: GitHub PR 코멘트 + 대시보드 링크만 명시적으로 확인됨. Slack/이메일 등 별도 알림 채널은 페이지에 명시되지 않음(미확인).**
- **원인분석(root cause): 페이지에 근거 없음 — 회귀를 플래그(🚨 1 ALERT)하고 히스토리를 보여주는 데 집중, "왜" 느려졌는지는 설명하지 않는 것으로 보임.**

## CodSpeed (codspeed.io)

### 가격 (WebFetch, codspeed.io/pricing, 2026-07-05 확인 — 최신)
| 티어 | 가격 | 포함 |
|---|---|---|
| Free | $0/유저/월 | 무제한 실행·리포지토리, 최대 5인(오픈소스는 무제한), 3개월 히스토리, PR 리포트 CI연동, CPU시뮬레이션+wall time 계측, 매크로러너 600분/월 |
| Pro | $15/유저/월(좌석제) | Free 전체 + 무제한 히스토리, 우선지원, 애드온(매크로러너 초과 $0.032/분, DB계측, GPU계측), 무료체험(카드 불요) |
| Enterprise | 커스텀 | Pro 전체 + SSO/SAML, 역할관리, SOC2 Type2, 온프레미스 옵션, 커스텀 매크로러너(GPU/OS/아키텍처), Performance Data API, SLA지원, 베어메탈 매크로러너(16코어 ARM64, 32GB RAM) |

### 대시보드·기능 (WebFetch, codspeed.io, 2026-07-05)
- PR에 바로 통합되는 "instant performance report", GitHub checks로 노출
- 회귀감지: "benchmarking variance below 1%"를 달성하도록 격리된 측정 방식(재실행 불필요) — CPU 명령어 시뮬레이션 기반으로 추정(측정 안정성 확보 목적).
- **원인분석(root cause): "differential flamegraphs"로 "정확히 어느 코드 라인이 느려졌는지" 자동 표시 — Bencher와 달리 라인/함수 단위 원인 매핑을 실제로 제공.** 단, 이는 **일반 소프트웨어 코드(사용자 애플리케이션 함수 호출 스택)** 수준의 프로파일링이며, GGML 백엔드 내부(Metal 커널 선택·컴퓨트 버퍼 재할당·MoE 라우팅·ROCm 컴파일러 루프언롤링 등 하드웨어/커널 레벨 원인)를 해석해주는 도메인 특화 로직은 아님(페이지 어디에도 GGML/llama.cpp/커널 레벨 언급 없음 — 미확인, 일반 프로파일러로 추정).
- **알림 채널: 페이지에 GitHub PR 코멘트/체크 명시. "성능 게이팅"(execution speed 저하 시 머지 자동 차단) 기능 명시. GitHub/GitLab/Buildkite CI 연동 명시. Slack/이메일 알림은 페이지에 명시적으로 확인 안 됨(미확인).**

## 접근 실패/미확인 항목 (규칙1 체크리스트)
- [ ] Bencher/CodSpeed의 Slack/이메일 알림 채널 유무 — 조사목적: 우리 제품과의 알림채널 차별점 확인 — 실패사유: WebFetch로 홈페이지/가격페이지만 확인, 별도 통합(integrations) 문서 페이지 미조사 — 2026-07-05
- [ ] Bencher 회귀감지 통계기법 상세(표준편차/percentile 등) — 조사목적: 우리 제품 회귀감지 로직 설계 참고 — 실패사유: bencher.dev 홈페이지에 "customizable analytics"로만 서술, docs 하위페이지(bencher.dev/docs) 미조사 — 2026-07-05
- [ ] CodSpeed가 llama.cpp/GGML류 네이티브 커널 레벨 벤치마크를 실제로 지원하는지(언어/런타임 지원 범위) — 조사목적: 경쟁 커버리지 정밀 확인 — 실패사유: 가격/홈페이지 페이지에 언어별 지원목록 없음, 별도 docs 미조사 — 2026-07-05

(규칙2 재조사는 이번 작업 스코프상 보류 — 오케스트레이터 판단에 위임)
