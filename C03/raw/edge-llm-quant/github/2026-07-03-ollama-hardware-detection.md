# GitHub — ollama/ollama — GPU/hardware detection & support issues

접근일: 2026-07-03

## Issue #8777 — Adding support for Intel GPUs
- URL: https://github.com/ollama/ollama/issues/8777
- 작성자: Maksim3l
- 작성일: 2025-02-02 (오래됨, 12개월 초과 — 단 이슈가 여전히 open/closed 상태로 반복 재현되는 근본 문제로 아래 #13677과 같은 카테고리)
- 인용: "I noticed that Ollama seems to have no support to easily switch between GPU usages and doesn't even have native support for Intel GPUs."
- 요약: Intel Iris Xe(8GB) 노트북에서 DeepSeek 실행 시 GPU 미지원으로 CPU 사용률 폭증, 8B 모델도 버거움.

## Issue #13677 — AMD GPU incorrect VRAM-detection
- URL: https://github.com/ollama/ollama/issues/13677
- 작성자: arktisk-varg
- 작성일: 2026-01-11 (최신, 12개월 이내)
- 인용: "In VULKAN VRAM is being used, so VRAM should be detected with 16GB." / 로그: "total='8.1 GiB' available='8.0 GiB'" (BIOS에서는 16GB 할당했음에도)
- 요약: AMD 780M iGPU에서 VRAM 오탐지로 실제 가용 메모리의 절반만 사용, 이전 수정 PR #13196도 문제 해결 못함.

## Issue #14674 — Lack of granular control over model quantization and memory management for large models
- URL: https://github.com/ollama/ollama/issues/14674
- 작성자: guicybercode
- 작성일: 2026-03-06 (최신), 상태: closed as not planned
- 인용: "Users cannot see how much VRAM/RAM will be needed before pulling a model" / "Quantization choices are not optimized based on actual hardware capabilities"
- 요약: 72B+ 대형모델 실행 시 (a)사전 메모리 요구량 확인 불가 (b)무설명 실패 (c)양자화 전략 선택 불가 (d)하드웨어 맞춤 양자화 부재. 유저들은 HF에서 GGUF 직접 다운로드하거나 커스텀 Modelfile 작성하는 우회책 사용.

## Issue #10885 — quantized model outputs gibberish
- URL: https://github.com/ollama/ollama/issues/10885
- 작성자: lazydog2
- 작성일: 2025-05-28 (오래됨, 12개월 초과했으나 아래 클러스터의 반복 패턴 확인용)
- 인용: "the model outputs a sequence of random characters / gibberish" (Llama 3.1 8B Instruct, `--quantize q8_0`/`q4_k_m` 사용 시; 비양자화 버전은 정상)
- 참고: 댓글 섹션 로드 실패로 타 사용자 확인 여부 미확인 (규칙1 체크리스트 등록)

## 벤더 자기홍보 여부
모든 게시자는 이슈 리포터(실사용자, 버그 재현 로그 첨부)로 확인됨. Ollama/ggml-org 소속 관계자로 의심되는 계정 없음.
