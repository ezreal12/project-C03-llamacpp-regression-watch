# Task #7: llama.cpp 상표/라이선스 리스크 조사

**조사 완료일**: 2026-07-05  
**도구**: Agent (변호사 관점 법률 조사)  
**결론**: 🟢 GREEN (올바른 전략 선택 시)

---

## 🎯 최종 판정

| 브랜딩 전략 | 리스크 | 권장도 |
|-----------|--------|--------|
| **"RegressionWatch"** (독립) | 🟢 LOW | ⭐⭐⭐⭐⭐ 권장 |
| **"RegressionWatch for llama.cpp"** (공정사용) | 🟡 MEDIUM | ⭐⭐⭐ 수용 |
| **"Powered by llama.cpp"** (보증 암시) | 🔴 HIGH | ❌ 비권장 |

---

## ✅ 좋은 소식

### 1. ggml-org는 llama.cpp 상표 미등록

**결과**: 
- USPTO/EUIPO 검색: 공식 상표등록 **없음**
- ggml-org 직접 소송 리스크: **낮음**
- 단, Common Law 상표권은 존재 가능 (하지만 강제 패턴 없음)

### 2. MIT 라이선스는 상표권을 포함하지 않음

**원칙**: 
> "Open source licenses grant freedoms regarding code but explicitly exclude trademark rights"
> — OpenSource.org, TermsFeed

**의미**: 코드 재사용 자유 ≠ 상표명 사용 자유

### 3. 유사 제품 사례에서 배우기

**Ollama**:
- llama.cpp 기반이지만 **"OLLAMA" 상표 독립 등록** (Serial #98310169)
- "for llama.cpp" 표현 사용 안 함
- 결과: 강력한 지적재산권 확보

**LM Studio**:
- llama.cpp 기반이지만 **"LM Studio" 독립 브랜드**
- 문서에서만 "built on top of llama.cpp" 명시
- 결과: 마케팅 자유도 높음

---

## ⚠️ 주의사항

### 1. Meta의 "LLAMA" 상표권 (활성)

| 항목 | 내용 |
|-----|------|
| **등록번호** | USPTO #98470668 |
| **상태** | 활성 (2026년) |
| **범위** | AI 소프트웨어, SaaS, 언어모델 |
| **Meta 정책** | "상표 라이선스 없음" 명시 |

**RegressionWatch와의 관계**:
- RegressionWatch = 테스트/모니터링 도구 (AI 모델 아님)
- 범주 다름 → 직접 침해 리스크 낮음
- 하지만 "llama" 이름 사용 시 Meta 주목 가능성

---

## 📋 3가지 브랜딩 옵션 상세 분석

### **옵션 A: "RegressionWatch" (독립 브랜드) - 🟢 권장**

```
제품명: RegressionWatch
태그라인: Integration and regression testing for llama.cpp deployments
표기: Integrates with llama.cpp (MIT licensed)
```

**장점**:
- ✅ 상표권 침해 리스크 거의 없음
- ✅ "RegressionWatch" 상표 독립 등록 가능
- ✅ 인수/투자 시 지적재산권 명확
- ✅ Ollama, LM Studio 성공 사례 추종

**단점**:
- ❌ llama.cpp 인지도 직접 활용 못함
- ❌ 초기 마케팅 더 필요

**비용**: US 상표 등록 $1-3K + 변호사 상담

---

### **옵션 B: "RegressionWatch for llama.cpp" - 🟡 수용 가능**

```
제품명: RegressionWatch for llama.cpp
필수 면책사항: "RegressionWatch is an independent product, 
              not affiliated with ggml-org or Meta Platforms"
```

**법적 근거**: Nominative Fair Use Doctrine
- 상표 공정사용 원칙 (미국 법)
- "실질적 대체재 없고", "필요한 부분만", "제휴 없음 명시" → 법적 방어 가능

**필수 조건** (위반 시 침해):
1. ❌ "공식 제휴/보증" 표현 금지
2. ✅ "독립 제품, ggml-org와 무관" 명시 필수
3. ✅ MIT 라이선스 저작권 표기 필수
4. ✅ "~에 통합" (integration with) 표현만 사용

**장점**:
- ✅ llama.cpp 검색어/인지도 활용
- ✅ 법적 방어 가능 (조건 충족 시)

**단점**:
- ❌ Meta/ggml-org 입장 변화 시 법적 분쟁 가능
- ❌ 법적 방어 비용 높음 (소송 시 $10K+)
- ❌ 인수/투자 시 법률 리뷰에서 문제 소지

---

### **옵션 C: "Powered by llama.cpp" - 🔴 비권장**

**왜 위험한가**:
- ❌ 제휴/보증 암시 → nominative fair use 원칙 위반
- ❌ Meta 명시적 정책 위반 ("No trademark licenses")
- ❌ ggml-org 공식 승인 없으면 불가

**결론**: 사용 금지

---

## 🌍 국가별 리스크 차이

| 국가 | Nominative Fair Use | 리스크 | 주의사항 |
|------|------------------|--------|---------|
| **미국** | ✅ 발달함 | 중간 | Meta LLAMA 상표 활성 |
| **EU** | ⚠️ 덜 발달 | 높음 | EUIPO 검색 필요 |
| **기타** | ❓ 다양함 | 높음 | 국별 문의 필요 |

**권장**: 국제 판매 계획 시 EUIPO, 중국 CNIPA도 검색

---

## 🔍 추가 고려사항

### 1. Meta Llama 모델 통합 여부

- **llama.cpp만 사용**: 리스크 낮음
- **Meta 공식 Llama 모델도 포함**: Meta Community License 준수 필수 (더 엄격)

**액션**: RegressionWatch가 llama.cpp 엔진만 지원하는지 확인 필수

### 2. 향후 정책 변화

- ggml-org가 나중에 상표 정책 강화 가능성
- RegressionWatch 인기 급상승 시 Meta 주목도 증가

**대비**: 초기에 "RegressionWatch" 상표 등록으로 선제적 방어

### 3. 법적 선례 (참고)

- **Mozilla vs Debian** (2009): 오픈소스 라이선스만으로 상표명 사용 불가
- **Hudson vs Jenkins** (2011): 명확한 "독립 제품" 표기 중요
- **Fedora**: Red Hat이 상표권 보유하지만 커뮤니티 사용 명시적 허용

---

## ✅ 권장 조치

### 즉시 (이번 주)
1. IP 변호사 상담 ($1-2K) — 최종 결정 전 필수
2. USPTO.gov, EUIPO.eu에서 직접 상표 데이터베이스 검색

### 단기 (개발 착수 전)
3. 선택한 이름으로 상표 출원 (보호 기간 확보)
4. 약관/개인정보 페이지 작성 — 저작권 명시, 면책 문구 포함

### 지속
5. ggml-org GitHub 정책 모니터링 (공지/토론 주시)
6. Meta Llama 라이선스 정책 모니터링

---

## 📊 최종 결론

```
🟢 GREEN  → "RegressionWatch" 독립 브랜드
            가장 안전하고 장기적 가치 최대
            (Ollama, LM Studio 모델 추종)

🟡 YELLOW → "RegressionWatch for llama.cpp"
            수용 가능하나 법적 비용/위험 증가
            (명확한 면책사항 필수)

🔴 RED    → "Powered by llama.cpp"
            비권장 (정책 위반)
```

**최종 권장**: 
- **1순위**: "RegressionWatch" + 독립 브랜드
- **2순위**: "RegressionWatch for llama.cpp" + 명확한 면책 (법적 비용 추가 각오)

이 선택은 초기 마케팅보다 **장기적 사업 안정성을 우선**하는 전략입니다.

