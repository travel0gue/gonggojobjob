# RAG Research Roadmap

> 한국 연구기관 논문 기반 개선 계획. 목적: 이론적 방법론을 실무 시스템에 적용하고 실측 결과 확인.
> 작성일: 2026-05-09

## 현재 시스템 수준

**위치: Advanced RAG Baseline**

```
Naive RAG → Hybrid RAG → [현재] → Modular RAG → Agentic RAG
              (vector)   (RRF+Eval) (rerank,HyDE) (multi-step)
```

현재 구현:
- Vector Search: pgvector + Gemini embedding (768-dim) / Upstage Solar (4096-dim) 선택 가능
- Keyword Search: PostgreSQL full-text + trigram fallback
- 병합: RRF (Reciprocal Rank Fusion) with configurable weights
- LLM 스코어링: Gemini로 카테고리별 매칭 점수 생성
- Eval 프레임워크: SearchEvalTest, EvalMetrics 존재

---

## 방법론별 적용 계획

### 1단계 — 즉시 적용 가능 (이번 주)

#### ① Upstage Groundedness Check (1-2일)
- **출처**: Upstage AI — 실제 프로덕션 검증 (한국언론재단 BIG KINDS AI, 품질점수 86, 만족도 92.2)
- **핵심 아이디어**: 생성된 추천 이유(reason)가 실제 공고 내용에 근거했는지 검증. (context, answer) 쌍을 API에 전송 → grounded / not-grounded 판정
- **적용 포인트**: `RecommendationBatchWorker`에 post-generation filter로 추가. Gemini가 생성한 reason이 실제 공고 내용에서 벗어나면 드롭.
- **현황**: `UpstageGroundednessService.kt` 존재하나 미연결 상태
- **참고**: console.upstage.ai/docs/capabilities/groundedness-checking
- **주의**: 배치 규모에서 API 비용 발생 — 1000건당 비용 측정 후 활성화

#### ② Solar vs Gemini Embedding A/B (1일)
- **출처**: Upstage Solar Embedding-1-Large (2024) — 비대칭 검색에서 query/passage 분리 모델
- **핵심 아이디어**: 짧은 검색 쿼리(query model)와 긴 공고 본문(passage model)이 같은 벡터 공간에서 의미적으로 매칭됨. OpenAI text-embedding-3-large 대비 한국어 벤치마크 우위.
- **적용 포인트**: `RagProperties.embeddingProvider = UPSTAGE` 설정 후 `SearchEvalTest`로 Gemini 대비 실측 비교
- **현황**: `UpstageEmbeddingService` 이미 통합됨. 실측 eval만 없음.
- **참고**: upstage.ai/blog/en/solar-embedding-1-large

---

### 2단계 — 2주 내 (핵심 개선)

#### ③ KAIST Adaptive-RAG 쿼리 라우터 (2-4일)
- **출처**: Soyeong Jeong et al., KAIST — "Adaptive-RAG: Learning to Adapt Retrieval-Augmented Large Language Models through Question Complexity" (NAACL 2024, 3번째 영향력 논문)
- **논문**: arxiv.org/abs/2403.14403 | github.com/AsH1605/Adaptive-RAG
- **핵심 아이디어**: 쿼리 복잡도를 분류(simple/medium/complex)해 검색 전략을 분기. 단순 쿼리는 임베딩 API 호출 없이 키워드만, 복잡한 쿼리는 multi-step.
- **적용 포인트**: `HybridSearchService.search()` 앞단에 라우터 추가
  - Simple: "백엔드 개발자" → keyword-only (embedding API 호출 없음, 빠름)
  - Medium: "스타트업 데이터 엔지니어링 인턴" → 현재 hybrid RRF
  - Complex: "AI 석사 졸업예정 + 병역특례 + 서울 + 3개월 이내" → multi-step filter + rerank
- **구현 전략**: 초기엔 rule-based (쿼리 토큰 수 + 필터 필드 수), 이후 small classifier로 교체
- **연락처**: ailab.kaist.ac.kr

#### ④ Personalized RAG — 검색 히스토리 활용 (1주)
- **출처**: ARAG: Agentic RAG for Personalized Recommendation (arXiv 2506.21931)
- **핵심 아이디어**: 사용자의 장기/세션 검색 히스토리를 임베딩 쿼리에 반영 → NDCG@5 +42% 향상
- **적용 포인트**: `SearchHistoryRepository`의 최근 3-5개 검색어를 쿼리 벡터 생성 시 concatenate
  - 현황: `SearchHistory`, `ActivitySearchHistory` 엔티티 있으나 검색/추천에 미반영
  - 추천 배치에서도 사용자 선호 태그를 히스토리 기반으로 동적 조정 가능
- **논문**: arxiv.org/abs/2506.21931

---

### 3단계 — 연구 목적 (1개월+)

#### ⑤ NAVER CLOVA Adaptive Contrastive Decoding (3-5일)
- **출처**: Youna Kim et al., NAVER CLOVA — "Adaptive Contrastive Decoding in Retrieval-Augmented Generation for Handling Noisy Contexts" (EMNLP 2024 Findings)
- **논문**: arxiv.org/abs/2408.01084 | aclanthology.org/2024.findings-emnlp.136
- **핵심 아이디어**: LLM이 검색 결과가 노이즈인지 추론 중 자동 감지하고 context 가중치를 낮춤 — 재학습 불필요
- **적용 포인트**: Gemini 추천 생성 시 "context 있는 버전" + "context 없는 baseline 버전" 이중 호출, 차이로 context 품질 판단
- **연락처**: clova.ai/en/ai-research | github.com/clovaai

#### ⑥ POSTECH HELIOS — 멀티 코퍼스 통합 (2-4주, 코드 공개 후)
- **출처**: Park S. et al., POSTECH Data Systems Lab — "HELIOS: Harmonizing Early Fusion, Late Fusion, and LLM Reasoning for Multi-Granular Table-Text Retrieval" (ACL 2025, Vienna)
- **핵심 아이디어**: 구조화(테이블)/비구조화(텍스트) 혼재 문서를 단일 패스로 검색하는 early/late fusion + LLM reasoning 결합
- **적용 포인트**: Job 공고(구조화)와 Activity 공고(반구조화)를 `HybridSearchService` + `ActivityHybridSearchService` 분리 대신 단일 검색으로 통합
- **현황**: ACL 2025 코드 7월 공개 예정. 그 전에 논문 읽고 설계 검토.
- **연락처**: dslab.postech.ac.kr

#### ⑦ NAVER AI Lab DADA 도메인 적응 (1-2주)
- **출처**: Dohyeon Lee et al., NAVER AI Lab — "DADA: Distribution-Aware Domain Adaptation of PLMs for Information Retrieval" (ACL 2024 Findings)
- **논문**: aclanthology.org/2024.findings-acl.825 | github.com/ldilab/DADA
- **핵심 아이디어**: 레이블 데이터 없이 500-1000개 대표 문서만으로 임베딩 모델을 타겟 도메인에 파인튜닝
- **적용 포인트**: DB의 실제 공고 500-1000건으로 Upstage Solar embedding을 채용 도메인(직무, 인턴, 공모전 어휘)에 적응시킴
- **연락처**: github.com/ldilab

---

## Eval 측정 계획

각 방법론 적용 전후 측정:

| 지표 | 측정 방법 | 현재 도구 |
|---|---|---|
| Retrieval 품질 | NDCG@10, MRR | `EvalMetrics.kt` |
| 추천 정확도 | matchScore 분포 | `SearchEvalTest.kt` |
| Groundedness | Upstage Groundedness Check | `UpstageGroundednessService.kt` |
| 임베딩 비교 | Gemini vs Solar A/B | `SearchEvalTest.kt` |

레이블 데이터 구축: `SearchHistoryRepository`에서 실제 (쿼리, 클릭한 공고) 쌍 50-100개 추출 → KLUE-MRC 패턴으로 eval set 구성

---

## 연구 갭 발견

**한국 기관 중 채용 공고 검색 RAG를 주제로 한 논문이 없음.**

가장 가까운 사례: Upstage BIG KINDS AI (뉴스 검색 RAG)

이 프로젝트에서 논문 방법론 적용 + 실측 eval을 축적하면:
- 실무자 시각의 도메인 특화 RAG 벤치마크 데이터 기여 가능
- 연구자 컨택 시 "실제 프로덕션 데이터로 검증했다"는 근거 제공 가능

---

## 참고 자료

| 기관 | 컨택 |
|---|---|
| NAVER CLOVA | clova.ai/en/ai-research, github.com/clovaai |
| Upstage AI | developers.upstage.ai, upstage.ai/blog/en |
| KAIST AI Lab | ailab.kaist.ac.kr, lklab.kaist.ac.kr |
| POSTECH Data Systems Lab | dslab.postech.ac.kr |
| LG AI Research (EXAONE) | lgresearch.ai, huggingface.co/LGAI-EXAONE |
| KLUE Benchmark | klue-benchmark.com |