# C03 Stage 3 딥다이브 — raw WebSearch/WebFetch 근거 백업

접근일: 2026-07-04. 도구: WebSearch/WebFetch만 사용(browsermcp/Playwright 미사용, 사용자 지시).

---

## 1. llama.cpp 커뮤니티 규모
- 검색: "llama.cpp GitHub stars 2026 Discord community size r/LocalLLaMA members"
- GitHub 스타: **109,000+**(2026-05 기준), 2026-03에 10만 스타 돌파 — PyTorch(~7년)·TensorFlow(~8년)보다 빠름. 출처: aithinkerlab.com/llama-cpp-100k-github-stars-2026 (날짜 2026, 최신)
- llama.cpp 프로젝트 자체 공식 Discord는 **없음**(GitHub Discussions #250에서 확인 — 공식 채널은 GitHub Discussions/Issues 중심). 비공식 Discord(discord.gg/wnRNyrMJ6j) 존재하나 규모 미상.
- r/LocalLLaMA: **약 68.6만~76.6만 명**(subredditstats.com, gummysearch.com 간 수치 편차 있으나 둘 다 수십만 규모로 일치) — §4A "1만명+ 커뮤니티" 기준을 압도적으로 충족.
- 출처: [llama.cpp 100K GitHub Stars 2026](https://aithinkerlab.com/llama-cpp-100k-github-stars-2026/), [discord server? · Discussion #250](https://github.com/ggml-org/llama.cpp/discussions/250), [r/LocalLLaMA Subreddit Stats](https://subredditstats.com/r/LocalLLaMA), [gummysearch r/LocalLLaMA](https://gummysearch.com/r/LocalLLaMA/)

## 2. 유사 카테고리(범용 LLM observability, 범용 CI 벤치마킹) 가격 — WTP 근접치
- **범용 LLM observability(품질/비용 드리프트, 이 니치와는 다름)**: Galileo 무료~$240/mo(10만 스팬), Helicone 무료~$79/mo, W&B Weave 무료~$100/mo. 시장 자체는 2026년 $26.9억 → 2030년 $92.6억(CAGR 36.2%, Gartner/업계추정). 출처: [Braintrust](https://www.braintrust.dev/articles/best-tools-tracking-llm-costs-2026), [getmaxim.ai](https://www.getmaxim.ai/articles/best-llm-cost-tracking-tools-in-2026/)
- **범용 CI 연속 벤치마킹(직접 유사 카테고리, C03과 메커니즘은 같으나 대상은 일반 코드)**:
  - Bencher: Free(OSS)/Pro **$20/mo + 사용량**(private metrics $0.01/result, on-demand runner $1/hr)/Enterprise 커스텀. 출처: [bencher.dev/pricing](https://bencher.dev/pricing/)
  - CodSpeed: Free(OSS, 5인 이하)/Pro **$15/user/mo**(무제한 히스토리)/Enterprise 커스텀, 러너분당 $0.032 초과사용. 출처: [codspeed.io/pricing](https://codspeed.io/pricing)
  - → **결론(WTP 근접치)**: "연속 벤치마킹+회귀알림"이라는 메커니즘 자체는 $15~20/월(시트당) 또는 $20/월+사용량 구간에서 이미 실제로 결제가 발생하는 카테고리다(Bencher/CodSpeed 둘 다 유료 고객 확보한 실제 SaaS). C03이 이 가격대(1인개발 솔로 이코노믹스 §4D 기준 ≥$49~99/월에는 못 미치는 개인/소규모팀向 $15~30/월)를 참고 앵커로 삼을 수 있음.

## 3. 구인공고/직무 수요
- 검색: "llama.cpp job posting optimization hiring edge deployment 2026" — 직접적인 "llama.cpp 백엔드 회귀 벤치마킹 전담 채용공고"는 발견 안 됨. 대신 llama.cpp/LLaMA 엣지배포 전문 프리랜서/에이전시(Viston 등)의 "Hire LLaMa Developers" 페이지가 존재 — 수요는 확인되나 이는 채용공고라기보다 에이전시 마케팅 페이지라 §6 "구인공고=예산배정" 신호로는 약함(간접 신호로만 인정).
- 출처: [Hire LLaMa Developers | Viston](https://viston.tech/hire-llama-developers/)

## 4. 다크퍼널/독립DP — 백엔드 회귀 반복 패턴 (Metal 외 확장)
Method D 단계에서 이미 확보된 Metal 회귀 2건(#21655, #23752) 외에 이번 조사에서 **타 백엔드(ROCm/Vulkan)에서도 동일 패턴의 독립 이슈 다수 확인** — "회귀가 Metal에 국한되지 않고 백엔드 전반에 반복되는 구조적 문제"라는 근거가 강화됨:
- Issue #20934 (ggml-org/llama.cpp) — RX 7900 XTX에서 ROCm이 Vulkan 대비 유의미하게 느림, 2026-03 여러 커밋 간 비교.
- Issue #19984 (ggml-org/llama.cpp) — Linux ROCm 7.2 바이너리 언더퍼포먼스, 컴파일러 루프 언롤링 회귀로 확인(우회패치로 해결).
- Issue #4868, #4883 (ROCm/ROCm 저장소) — ROCm 6.4 회귀, Vulkan이 ROCm보다 최대 50% 빠른 역전 현상.
- Discussion #10879, #15021, #15013 — Vulkan/ROCm/CUDA 성능 벤치마크 스레드(커뮤니티 자체 계측 문화 확인 — 사용자들이 자발적으로 백엔드별 성능을 비교/공유하는 스레드가 상시 존재).
- 블로그: OmniForge — Gemma 3 모델의 Q8_0 KV캐시 양자화가 GPU 사용률 20~30%로 급락시키는 회귀(설정플래그 이슈지만 "왜 갑자기 느려졌는지 사용자가 스스로 원인 못 찾음" 패턴과 동일).
- 독립 DP 카운트: 서로 다른 스레드/이슈/시점 6건 이상(Metal 2 + ROCm/Vulkan 4 + 블로그 1) — 벤더 자기홍보 없음(전부 실사용자 재현 리포트), §4-2-5 독립성 기준 충족.
- 출처: [Issue #20934](https://github.com/ggml-org/llama.cpp/issues/20934), [Issue #19984](https://github.com/ggml-org/llama.cpp/issues/19984), [ROCm Issue #4868](https://github.com/ROCm/ROCm/issues/4868), [ROCm Issue #4883](https://github.com/ROCm/ROCm/issues/4883), [Discussion #10879](https://github.com/ggml-org/llama.cpp/discussions/10879)

## 5. §5D 리스크게이트 핵심 — llama.cpp 자체 CI 벤치마크 인프라 (Method D 단계에서 이미 확보, 재확인)
- johannesgaessler.github.io/llamacpp_performance — 메인테이너 개인 페이지, 스레드 구성별 성능결과. **CI 자동화 여부·커버리지 범위(어떤 백엔드/모델을 얼마나 자주 트래킹하는지) 불명확** — 개인 페이지 성격상 정기 자동갱신이라기보다 수동 업데이트로 추정(⚠️가정, 날짜 미상).
- llama-bench(공식 CLI, ggml-org/llama.cpp 내장) — 빌드커밋·CPU/GPU정보·백엔드·모델 등을 표준 포맷(MD/CSV/JSON/SQL)으로 출력하는 벤치마크 **측정 도구**. 그러나 이것은 "한 번 실행해서 숫자를 뽑는" 도구이지 **CI 통합 자동 알림/회귀추적 서비스가 아님** — 사용자가 직접 여러 커밋에서 반복 실행하고 비교해야 함.
- llama-benchy(서드파티 OSS, eugr) — llama-bench 스타일을 vLLM/SGLang 등 타 백엔드로 확장한 도구. 역시 수동 실행형 CLI, 알림/모니터링 서비스 아님.
- → **결론**: llama.cpp 코어가 "측정 도구"(llama-bench)와 "메인테이너 개인 대시보드"는 갖고 있지만, **"자동 CI 회귀감지 + 소비자 대상 알림(예: Slack/이메일 알림, 자기 하드웨어 기준 회귀 시 알려주는 서비스)"은 갖고 있지 않다** — 이 갭이 C03의 실제 카브아웃.
- 출처: [johannesgaessler.github.io/llamacpp_performance](https://johannesgaessler.github.io/llamacpp_performance), [llama-bench README](https://github.com/ggml-org/llama.cpp/blob/master/tools/llama-bench/README.md), [llama-benchy](https://github.com/eugr/llama-benchy)

## 6. 바텀업 TAM 근거
- Edge AI 시장: 2026년 $375~476억(자료마다 편차, Fortune Business Insights/Grand View Research), 추론 최적화 칩 시장만 2026년 $500억+ 추정(Deloitte). — 하향식 대조용, report-mill 아닌 GVR/FBI/Deloitte 기준.
- llama.cpp 프로덕션 채택: "Llama 계열이 엔터프라이즈 프로덕션 워크로드의 약 9%, 그중 다수가 llama.cpp 기반 추론 사용" — 출처 불명확(2차 서술, 원 통계 미확인 — ⚠️가정 태그, 신뢰도 낮춤).
- 회사별 llama.cpp 프로덕션 채택 목록 자체는 공개 데이터 없음(보안/경쟁상 비공개) — 이 갭은 데스크 리서치로 못 메움, 1차 조사 필요 갭으로 명시.
- 출처: [Edge AI Market Report — Grand View Research](https://www.grandviewresearch.com/industry-analysis/edge-ai-market-report), [Edge AI Market — Fortune Business Insights](https://www.fortunebusinessinsights.com/edge-ai-market-107023), [Deloitte 2026 compute prediction](https://www.deloitte.com/us/en/insights/industry/technology/technology-media-and-telecom-predictions/2026/compute-power-ai.html)

## 접근 실패/미확인 항목 (규칙1 체크리스트)
- [x] llama.cpp 프로덕션 채택 회사 명단 — 조사 목적: 바텀업 TAM 정밀화 — 실패 사유: 기업들이 LLM 인프라 스택을 경쟁/보안상 비공개로 취급, 공개 리스트 자체가 존재하지 않음(구조적 한계, browsermcp 재조사로도 해결 불가한 유형) — 2026-07-04
- [ ] "llama.cpp 백엔드 회귀 벤치마킹" 전담 채용공고 원문 — 조사 목적: 규칙4 §4-2-6 구인공고 신호 확보 — 실패 사유: WebSearch에서 직접적 채용공고 미발견(에이전시 마케팅페이지만 발견), 니치가 너무 좁아 "회귀벤치마킹 전담직" 자체가 별도 직무로 존재하지 않을 가능성 — 2026-07-04
