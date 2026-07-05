# Progress — C03 제품 명세 작성

- [x] 1단계: 기존 raw 재검토 — 완료 — 2026-07-05 14:49
  - 읽은 파일: raw/stage3-c03/websearch-findings.md, raw/methodd-edge-quant/C03.md, raw/edge-llm-quant/github/2026-07-03-llamacpp-metal-regression.md, candidates.md(C03 딥다이브 섹션, read-only 참조만)
  - 결과: Issue #21655(Apple M4 Metal, 3.8x 회귀), #23752(MTP speculative decoding, Metal 순손실), ROCm #20934/#19984, ROCm저장소#4868/#4883 원문 인용 확보. 사용자가 정확히 원한 것 재추출: "어느 커밋에서 회귀가 생겼는지" 자동 특정(bisection), "왜 느려졌는지"(원인 후보: Metal 커널선택/컴퓨트버퍼 재할당/MoE라우팅 오버헤드/ROCm 루프언롤링 등) 자동 설명. 상세는 SPEC-DRAFT.md 참조.
- [x] 2단계: Bencher/CodSpeed 실제 기능·가격 조사(WebFetch) — 완료 — 2026-07-05 14:49 — backup: competitor-research.md
- [x] 3단계: SPEC-DRAFT.md 작성 — 완료 — 2026-07-05 14:49 — 산출물: SPEC-DRAFT.md
