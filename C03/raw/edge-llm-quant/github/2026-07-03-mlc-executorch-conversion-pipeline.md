# GitHub — mlc-ai/mlc-llm, pytorch/executorch — 변환 파이프라인/온디바이스 배포 마찰

접근일: 2026-07-03

## mlc-llm Issue #1364 — [Tracking] UX of the new compilation CLI
- URL: https://github.com/mlc-ai/mlc-llm/issues/1364
- 작성자: junrushao (메인테이너로 추정 — 관계자 발언이므로 "커뮤니티 자발 신호"로는 카운트하지 않음, 참고용으로만 기록)
- 작성일: 2023-12-01 (오래됨, 12개월 초과 — 오래된 자료지만 CLI 중복/복잡성 이슈가 근본구조 문제라는 배경 설명용으로만 인용)
- 인용: "the set of overlapped flags will continue to grow if the usecases expand to more fine-grained control"
- 요약: `mlc_chat compile`과 `gen_mlc_chat_config` 간 플래그 중복, 설정 파편화.

## mlc-llm 관련 다수 이슈 (검색 확인, 본문 미열람 — 근거 약함, 참고용)
- #1738 [Bug] weight conversion error, #1873 Problem compiling llama model, #2643 LLaVA 변환 방법 문의, #3252 [Bug] model libs 패키징 에러
- 이들은 제목만 확인, 본문 미열람 — 독립 DP로 카운트하지 않음 (규칙4 §4-2-4/증거≠존재확인 위반 방지).

## executorch Issue #13502 — Quantization of mobilenet_v2 on Android shows no acceleration
- URL: https://github.com/pytorch/executorch/issues/13502
- 작성자: MiZhou22
- 작성일: 2025-08-19 (오래됨, 12개월 초과했지만 아래 패턴 확인용)
- 인용 수치: FP32 5.234ms vs INT8 5.639ms (양자화 버전이 오히려 느림)
- 환경: Redmi K50 (Dimensity 8100), ExecuTorch 0.7.0, XNNPACK delegate, PyTorch 2.8.0.
- 요약: 공식 문서대로 양자화해도 기대한 가속이 전혀 나오지 않음 — "왜 양자화해도 안 빨라지는가" 유형 불만.

## 벤더 자기홍보 여부
MiZhou22는 일반 사용자(버그 리포트+벤치마크 로그), executorch/mlc-ai 관계자 아님. junrushao는 mlc-llm 메인테이너로 추정되어 관계자 발언이라 커뮤니티 자발 신호 카운트에서 제외.

## 규칙1 접근 실패 체크리스트
- [ ] mlc-llm #1738, #1873, #2643, #3252 본문 — 변환 파이프라인 마찰 심층 확인 — WebSearch 제목만 확인, 본문 미열람(시간 제약) — 2026-07-03
