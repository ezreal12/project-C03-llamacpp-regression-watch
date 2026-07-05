# Task #4: llama-bench 출력 포맷·CLI 안정성

**조사 완료일**: 2026-07-05  
**도구**: Agent (general-purpose, GitHub 깊이 조사)  
**결론**: **Maintenance Risk: HIGH** ⚠️

---

## 📋 지원되는 출력 포맷

```bash
llama-bench -o [format]
```

| 포맷 | 용도 | 안정성 |
|------|------|--------|
| **Markdown** (기본) | 사람 읽기용 테이블 | ✓ 안정 |
| **CSV** | 스프레드시트 용 | ⚠️ 필드 추가/삭제 가능 |
| **JSON** | 구조화 데이터 | ❌ 진단 로깅 섞임 (Issue #15554) |
| **JSONL** | 스트리밍용 | ⚠️ JSON과 동일 문제 |
| **SQL** | SQLite 저장 | ⚠️ 테이블 스키마 변경 가능 |

### 포함되는 메타데이터 (40+ 필드)

```json
{
  "build_commit": "d12cc3d...",
  "build_number": 12874,
  "cpu_info": "...",
  "gpu_info": "...",
  "backends": ["metal", "cuda"],
  "model_filename": "model.gguf",
  "model_type": "llama",
  "model_size": "7b",
  "model_n_params": 7000000000,
  "n_batch": 256,
  "n_threads": 8,
  "n_gpu_layers": 40,
  "prompt_t/s": 27.18,
  "gen_t/s": 8.14,
  "avg_ns": 123456789,
  "stddev_ns": 456789
}
```

---

## 🚨 Breaking Changes & 안정성 문제

### 1. **PR #12874** (2024년) — 심각한 구조 변경

**변경 전**:
```python
throughput = (n_prompt + n_gen) / e2e_time  # 단일 메트릭
```

**변경 후**:
```python
prompt_t/s = n_prompt / prompt_time  # 분리된 메트릭
gen_t/s = n_gen / gen_time
```

**영향**: 
- 파서가 예상하는 필드명 변경 → 기존 스크립트 깨짐
- 공식 비교 스크립트(`scripts/compare_llama_bench.py`)도 수정 필요
- **Deprecation period 없음** (버전 안내 없음)

**출처**: [PR #12874](https://github.com/ggml-org/llama.cpp/pull/12874)

---

### 2. **Issue #15554** — JSON 출력 오염

**문제**: `-o json` 사용 시 진단 로깅이 JSON 구조 밖에 출력됨

```
$ llama-bench -o json
[
  { ... valid json ... }
]
GGML: Loading GPU device #0 info...  ← 이 줄이 끼어들어감
GGML: Backend: Metal
```

**결과**: 일반 JSON 파서가 실패

**해결 방법**: 사용자들이 regex로 필터링해서 처리

**출처**: [Issue #15554](https://github.com/ggml-org/llama.cpp/issues/15554)

---

### 3. **알려진 추가 문제**

| 이슈 | 설명 |
|------|------|
| **Issue #13169** | llama-bench가 헤더만 출력하고 데이터 없음 (충돌 버그) |
| **Issue #13491** | Windows 에서 파라미터 인식 실패 |
| **Discussion #23979** | llama-bench와 llama-server 간 인자 불일치 (e.g., speculative decoding 미지원) |

**공통점**: 각각 별도의 도구/버전에서 처리되어 일관성 부족

---

## 📌 버전 관리 & 호환성 보장 부재

| 항목 | 현황 |
|------|------|
| **README 버전 정보** | ❌ 없음 |
| **Semantic Versioning** | ❌ 없음 (llama-bench는 llama.cpp 빌드에 포함됨) |
| **호환성 보장** | ❌ 명시되지 않음 |
| **Deprecation Policy** | ❌ 없음 |
| **Breaking Change 공지** | ❌ 과거 없음 (PR #12874 증거) |
| **Changelog** | ❌ 스키마 변경 기록 없음 |

**결론**: llama-bench는 **llama.cpp 개발 팀의 내부 도구**로 취급되며, 외부 파서를 위한 계약이 없음.

---

## 🔄 커뮤니티 생태계 반응

### llama-benchy (eugr) — 우회 솔루션

llama-bench 파싱의 불안정성 때문에 **llama-benchy가 탄생**:

```python
# llama-bench 출력 파싱 (fragile) ❌
# → llama-benchy는 이 경로를 버림

# 대신 직접 inference API 호출 ✅
response = requests.post(
  'http://localhost:8000/v1/chat/completions',
  json={...}
)
# HuggingFace tokenizer로 토큰 수 카운팅
```

**해석**: "llama-bench 출력 파싱이 너무 불안정해서, 우리는 완전히 다른 방식으로 우회했다"

**출처**: [llama-benchy GitHub](https://github.com/eugr/llama-benchy)

---

## 📊 메인테이너의 우선순위

### 활동 현황 (2024~2026)

| 시기 | llama-bench 활동 | 해석 |
|------|-----------------|------|
| 2024 | PR #12874: 메트릭 변경 | 기능 추가/개선 중심 |
| 2025 | Issue #23979: speculative 미지원 | 새 기능 추가 요청만 쌓임 |
| 2026~06 | 새 옵션 추가 (`--threads-all`) | **파싱 안정성은 관심 없음** |

**결론**: 메인테이너들은 "기능 추가"에는 관심이 있지만, "외부 파서를 위한 안정성"은 고려 대상이 아님.

---

## ⚠️ 우리 제품에 미치는 영향

### 시나리오: 파서 유지보수

```
Time 0: 우리가 llama-bench 파서 작성 (v1.0)
  → JSON 스키마: 40개 필드

Time 6개월: llama.cpp에서 새 기능 추가 (speculative decoding)
  → llama-bench가 50개 필드로 확장
  → 우리의 기존 필드 매핑은 계속 작동

Time 12개월: PR #12874 같은 breaking change
  → 메트릭 필드 명 변경 또는 구조 재조정
  → 우리 파서 깨짐
  → 긴급 패치 필요 (~1주)

Time 18개월: Issue #15554 같은 출력 오염 버그
  → 특정 환경/백엔드에서 JSON 파싱 실패
  → 방어적 파싱 추가 필요
```

### 예상 유지보수 비용

- **Breaking change 빈도**: 1-2회/년
- **각 패치 소요 시간**: 3-5일 (테스트 포함)
- **연간 유지보수**: ~2-3주/년
- **급급한 대응**: 버그 리포트 → 패치 → 재배포 (1-2일 turnaround)

---

## ✅ 권장 완화 전략

### 필수 (REQUIRED)

#### 1. 다중 버전 파서 지원
```python
def parse_llama_bench(output: str):
    # 스키마 버전 감지
    if 'prompt_t/s' in output:  # 새로운 형식
        return parse_v2(output)
    elif 'throughput' in output:  # 구형식
        return parse_v1(output)
    else:
        raise SchemaError("Unknown llama-bench version")
```

#### 2. 방어적 JSON 파싱
```python
# 진단 로깅 필터링
lines = [l for l in output.split('\n') 
         if not l.startswith('GGML')]
json_str = '\n'.join(lines)
data = json.loads(json_str)
```

#### 3. llama.cpp 버전 핀 설정
```yaml
# requirements.txt
llama-cpp>=b9850  # 최소 버전 명시
# 또는
# "Tested with llama.cpp b9850-b9873"
```

### 강력 권장 (STRONGLY RECOMMENDED)

#### 4. 통합 테스트 (Multiple Versions)
```bash
# CI/CD에서 여러 llama.cpp 버전으로 테스트
- llama.cpp b9850 (1년 전)
- llama.cpp b9860 (6개월 전)
- llama.cpp b9873 (current)
```

#### 5. 모니터링 & 알림
```python
# Parse fail 발생 시
logger.error(f"llama-bench parse failed: {e}")
logger.debug(f"Full output: {output[:1000]}...")  # 진단용 로깅
# Alert를 SRE 팀에 → 즉각 조사
```

### 대안 고려

#### 6. llama-server API 경로 (High Risk Acceptance)

llama-benchy처럼 직접 inference 서버 API 호출로 우회:

```python
# llama-bench 파싱 ❌
# → llama-server /v1/chat/completions API ✓
```

**장점**: 출력 포맷 변경 영향 안 받음  
**단점**: 벤치마크 실행 환경 복잡도 증가 (서버 띄워야 함)

---

## 🎯 최종 평가

### Maintenance Risk: **HIGH** ⚠️

### 점수표

| 요소 | 점수 | 이유 |
|------|------|------|
| 버전 호환성 관리 | 1/10 | Breaking change 전례, 정책 없음 |
| 문서화 | 2/10 | README에 스키마 설명만, 버전 관리 없음 |
| 커뮤니티 지원 | 3/10 | 사용자 자체 파싱 → llama-benchy 우회로 대이동 |
| 코드 품질 | 4/10 | JSON 오염, 진단 로깅 혼입 |
| 테스트 자동화 | 2/10 | 스키마 변경 시 하위호환성 테스트 없음 |

**종합**: `(1+2+3+4+2)/5 = 2.4/10` → **Very High Risk**

---

## 💡 구현 결정

### Option A: "래핑만 해서 진행" ❌ 비권장
- 단기적으로는 작동하나, 6-12개월 후 급작스러운 파서 오류 발생
- 사용자 벤치마크 데이터 손실 위험

### Option B: "견고한 파서 + 다중 버전" ✅ 권장
- 초기 개발 비용: +1-2주 (다중 버전 지원, 테스트)
- 장기 유지비용 절감: 각 breaking change 시 "작은 패치"로 대응
- 안정성: 예측 가능

### Option C: "API 우회" ⚠️ 고려 사항
- 개발 복잡도 증가 (inference 서버 필수)
- 벤치마크 환경 구성 난이도 ↑
- 하지만 "llama-bench 의존성 제거" → 최장기 안정성

---

## 📌 출처

- [llama.cpp/tools/llama-bench/README.md](https://github.com/ggml-org/llama.cpp/blob/master/tools/llama-bench/README.md)
- [Issue #15554: JSON output is too verbose](https://github.com/ggml-org/llama.cpp/issues/15554)
- [PR #12874: Enhanced benchmark token throughput measurements](https://github.com/ggml-org/llama.cpp/pull/12874)
- [Discussion #23979: Inconsistent Arguments](https://github.com/ggml-org/llama.cpp/discussions/23979)
- [llama-benchy (eugr)](https://github.com/eugr/llama-benchy)

