# Task #2: llama.cpp 공식 CI/벤치마크 자동화 격상 조짐 조사

**조사 완료일**: 2026-07-05  
**Agent**: general-purpose (GitHub 깊이 조사)  
**결론**: 공식 CI 격상 가능성 **MEDIUM** (단기 위협 낮음)

---

## 📊 발견 요약

### 1. GitHub Issues — 벤치마크 자동화 요청 (2년 이상 미흡)

| Issue | 상태 | 개설일 | 요약 |
|-------|------|--------|------|
| #6233 | OPEN | March 2024 | "server: bench: continuous performance testing" — Azure T4에서 k6 기반 성능 모니터링 제안. **2년+ OPEN, 메인테이너 구현 안 함** |
| #19213 | CLOSED (not planned) | Jan 2026 | "CI/CD systems for llama.cpp+Vulkan" — **메인테이너가 명시적 거절** |
| #24182 | OPEN | June 2026 | NVFP4 성능 회귀 — 사용자가 수동 bisection |
| #21655 | OPEN | April 2026 | Metal 3.8x 회귀 — 사용자 수동 보고 |

**해석**: 커뮤니티 수요는 명확하나, 메인테이너 우선순위는 매우 낮음.

---

### 2. GitHub Discussions — 자동화 제안

| Discussion | 상태 | 요약 |
|------------|------|------|
| #11486 | 미구현 | **Bencher 통합 제안** — epompeii(Bencher 개발자)가 직접 제안. slaren(메인테이너)가 "가능할 것 같다"고만 답변. **구현 안 됨** |
| #2126 | 비공식 | 커뮤니티 성능 수치 공유 (비공식) |

**해석**: 메인테이너 관심도 있으나 비커밋 상태. 외부 도구 제안도 진행 없음.

---

### 3. 메인테이너 개인 벤치마크 페이지

**johannesgaessler.github.io/llamacpp_performance**
- 상태: **WIP (Work In Progress)**
- 데이터: "a little old" (오래된 상태)
- 자동화: **없음** (수동 벤치마크만)
- 공식화: **미흡** (개인 프로젝트 수준)

**해석**: 공식 CI로 격상될 가능성 낮음. 개인 관심사 수준.

---

### 4. 공식 로드맵

- llama.cpp README: **벤치마크 자동화 명시 없음**
- GitHub Projects: 관련 공식 이슈 없음
- 공식 지원: llama-bench(도구)만 제공 (사용자 수동 실행)

**해석**: 우선순위 아님.

---

### 5. 최근 커밋/PR (최근 3개월)

- PR #12874, #21282, #25261: llama-bench **도구 자체** 개선만 진행
- CI 자동화 PR: **없음**

---

## 🔴 핵심 신호

### 낮은 공식화 신호
1. ❌ Issue #6233이 2년+ OPEN 상태 → 메인테이너가 액션 안 함
2. ❌ Bencher 제안이 미구현 → 외부 도구도 관심 없음
3. ❌ Issue #19213 "not planned" 거절 → 명시적 거절
4. ❌ 로드맵에 명시 안 됨

### 높은 커뮤니티 수요 신호
1. ✅ Issue #6233 개설부터 지금까지 지속적 수요 표현
2. ✅ 사용자들이 수동으로 회귀 보고 (Issue #21655, #24182)
3. ✅ Spark Arena(커뮤니티 벤치마크 플랫폼, Feb 2026) 출시

---

## 🎯 최종 평가

### 공식 CI 격상 가능성

| 시기 | 평가 | 근거 |
|------|------|------|
| **단기 (6~12개월)** | 🟢 LOW | Issue #6233 2년 미흡 + 명시적 거절 (Issue #19213) |
| **중기 (1~2년)** | 🟡 MEDIUM | Spark Arena 성숙 + 커뮤니티 수요 계속 증가 가능성 |
| **장기 (2년+)** | 🔴 MEDIUM-HIGH | llama.cpp 채택 확대 시 투자 압력 가능성 |

### 우리 SaaS 제품에 미치는 영향

**결론**: 단기 (6~12개월)에는 **우리의 존재 이유가 무효화될 위협이 낮다**. 
- 메인테이너가 2년간 구현 안 했고, Issue #19213에서 CI/CD는 "not planned"로 거절함.
- 하지만 중기적으로 Spark Arena 같은 커뮤니티 도구가 성숙되거나, 커뮤니티 수요가 계속 커지면 공식화될 가능성 남아있음.

**모니터링 대상**:
- Issue #6233의 진전 여부 (매분기 확인)
- Spark Arena의 기능 확장 (자동 bisection 추가 시 경쟁)
- 메인테이너의 공식 성명 변화

---

## 📌 출처

- [Issue #6233](https://github.com/ggml-org/llama.cpp/issues/6233)
- [Issue #19213](https://github.com/ggml-org/llama.cpp/issues/19213)
- [Discussion #11486](https://github.com/ggml-org/llama.cpp/discussions/11486)
- [johannesgaessler.github.io/llamacpp_performance](https://johannesgaessler.github.io/llamacpp_performance)
- [Spark Arena](https://spark-arena.com/)
