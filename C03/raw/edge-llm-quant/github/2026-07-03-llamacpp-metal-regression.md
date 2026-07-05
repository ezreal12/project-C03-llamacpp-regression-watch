# GitHub — ggml-org/llama.cpp — Apple Silicon(Metal) 성능 회귀

접근일: 2026-07-03

## Issue #21655 — ~3.8x generation speed regression on Apple M4 (Metal)
- URL: https://github.com/ggml-org/llama.cpp/issues/21655
- 작성자: onriv
- 작성일: 2026-04-09 (최신)
- 인용: "llama-server built from current master (commit d12cc3d, ~1–2 weeks after tag b8680) runs ~3.8x slower for generation on the same model and identical launch flags compared to llama-server built from tag b8680."
- 수치: b8680 소스빌드 27.18 tok/s → master d12cc3d 8.14 tok/s (Homebrew b8680 30.91 tok/s)
- 모델: Gemma 4 26B A4B IQ4_XS. 메모리/스왑 차이(+76MB)로는 설명 안 됨 — Metal 커널 선택/컴퓨트 버퍼 재할당/MoE 라우팅 오버헤드 등 원인 추정.

## Issue #23752 — MTP speculative decoding degrades throughput on Metal — net loss at every configuration
- URL: https://github.com/ggml-org/llama.cpp/issues/23752
- 작성자: thewesjohnson
- 작성일: 2026-05-27 (최신)
- 인용: "The draft evaluation overhead on Metal exceeds the speculative gain."
- 수치: baseline 25.3 tok/s → --spec-draft-n-max 0: 22.4 tok/s(-11%) → n_max 6: 19.3 tok/s(-28%, 수용률 43%)
- 환경: MacBook Pro 14" (2021) M1 Max, Qwen3.5-9B-MTP Q4_K_M.

## 요약 패턴
Apple Silicon(Metal 백엔드)에서 최신 커밋이 이전 버전 대비 눈에 띄게 느려지는 회귀가 반복 보고됨 — 엣지 디바이스(맥) 로컬 서빙 사용자에게 실질적 신뢰성 문제.

## 벤더 자기홍보 여부
둘 다 실사용 재현 리포트(벤치마크 수치 첨부), ggml-org 관계자 계정 아님.
