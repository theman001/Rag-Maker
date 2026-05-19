# CLAUDE_MANAGER3.md — Phase 3 검증 체크리스트

## 검증 목적
config_builder와 generator가 서로 올바르게 연결되어 있고,
generator가 출력하는 파일들이 실제로 실행 가능한 코드인지 확인한다.
생성된 ingest.py / main.py를 직접 읽고 논리적 오류를 검토한다.

---

## 체크리스트

### 테스트 통과 확인
- [ ] `python -m pytest tests/test_config_builder.py -v` 전부 PASSED (10개)
- [ ] `python -m pytest tests/test_enricher.py -v` 전부 PASSED (5개)
- [ ] `python -m pytest tests/test_generator.py -v` 전부 PASSED (5개)
- [ ] `python -m pytest tests/ -v` 누적 전체 PASSED (이전 단계 포함)

### config_builder.py enrichment 로직 확인
- [ ] `build_config` 시그니처에 `enrichment` 파라미터가 있는가
- [ ] enrichment 미입력 시 `{"enabled": False, "features": [], "when": "build_time", "model": "claude-sonnet-4-20250514"}` 기본값으로 채워지는가
- [ ] `features`에 `{"summary", "contextual_header"}` 외 값 → ValueError 발생
- [ ] `when`에 허용되지 않은 값 → ValueError 발생
- [ ] `enabled=True`인데 `features=[]` → ValueError 발생

### enricher.py 구조 확인
- [ ] `enrich_chunks(chunks, features, model, anthropic_api_key, doc_summaries=None)` 시그니처와 일치
- [ ] 반환값이 `(enriched_chunks, failures)` 튜플인가
- [ ] LLM 호출 실패 시 원본 청크가 유지되는가 (드롭하지 않음)
- [ ] `failures` 리스트에 `chunk_id`, `reason`, `feature`, `suggested_retry_model` 필드가 있는가
- [ ] `RUNTIME_ENRICH_TEMPLATE` 상수가 valid Python (ast.parse 통과)인가
- [ ] 템플릿에 `anthropic`, `enriched_chunks.jsonl`, `enrichment_failures.json` 식별자가 포함되어 있는가

### enricher 프롬프트 일관성
- [ ] 빌드타임 함수와 런타임 템플릿이 **같은 프롬프트, 같은 실패 정책** 사용하는가
- [ ] summary 프롬프트가 "1-2 sentence summary in the same language"를 요구하는가
- [ ] contextual_header 프롬프트가 "[location/role] one sentence" 형식을 요구하는가

### config_builder.py 기본 로직 확인
- [ ] `analysis["config"]`를 deep copy하는가 (`dict(...)` 또는 `copy.deepcopy` 사용)
- [ ] `ALLOWED_OVERRIDE_KEYS` 상수가 정의되어 있는가
- [ ] 허용되지 않은 override 키는 무시하는가
- [ ] `retrieval_mode=="hybrid"` → `use_bm25=True` 강제 로직 있는가
- [ ] `retrieval_mode=="dense"` → `use_bm25=False` 강제 로직 있는가
- [ ] 반환 dict의 최상위 키가 정확히 8개인가: `rag`, `embedding`, `vector_store`, `retrieval`, `metadata`, `api`, `llm`, `enrichment`

### generator.py 구조 확인
- [ ] `generate_rag_project`가 내부 helper 함수들로 분리되어 있는가 (모놀리식 1000줄 함수 불인정)
- [ ] 각 helper가 단일 파일을 담당하는가
- [ ] 시그니처에 `enrichment: dict | None = None` 파라미터가 있는가
- [ ] 반환 dict에 `status`, `output_dir`, `case`, `case_label`, `files_written`, `next_steps` 키 존재
- [ ] `enrichment.enabled=True`일 때만 반환 dict에 `enrichment` 키가 추가되는가

### generator의 enrichment 처리 흐름 확인
- [ ] `enrichment=None`이면 enrich.py / enriched_chunks.jsonl 생성하지 않는가
- [ ] `when="build_time"`이면 `enricher.enrich_chunks` 호출 후 `enriched_chunks.jsonl` 저장하는가
- [ ] `when="runtime"`이면 LLM 호출 없이 `enrich.py` 파일만 생성하는가 (내용은 `RUNTIME_ENRICH_TEMPLATE`)
- [ ] `when="both"`이면 두 동작 모두 수행하는가
- [ ] 실패한 청크가 있으면 `enrichment_failures.json` 저장하는가
- [ ] 반환 dict의 `enrichment.build_time_executed`가 정확히 `when in ("build_time", "both")`와 일치하는가

### 생성된 ingest.py 코드 검토
generator가 생성하는 ingest.py 코드를 직접 읽고 확인:
- [ ] 로더가 5종 이상 구현되어 있는가 (PDF, DOCX, TXT/MD, JSON, CSV, URL)
- [ ] 인라인 JSON(`{` 또는 `[` 시작) 처리 로직이 있는가
- [ ] ChromaDB metadata value를 str/int/float/bool로 변환하는 로직이 있는가
- [ ] `use_bm25=True`일 때만 BM25 인덱스 저장 로직이 있는가
- [ ] 소스 로딩 실패 시 try/except 후 건너뛰는가 (전체 실패 아님)

### enrichment 활성화 시 생성된 ingest.py 코드 검토
`enrichment.enabled=True`로 생성된 ingest.py를 직접 읽고 확인:
- [ ] `RAG_ENRICHMENT_MODE` 환경변수로 분기 처리하는 로직이 있는가
- [ ] `enriched_chunks.jsonl`이 존재하면 그것을 사용하고, 없으면 원본 raw_chunks 사용
- [ ] `when in ("runtime", "both")`이면 `enrich.py`를 import해서 호출하는 로직이 있는가

### 생성된 retriever.py 코드 검토
- [ ] `dense`, `hybrid` 두 검색 모드가 구현되어 있는가
- [ ] BM25 검색이 `use_bm25` 설정에 따라 조건부로 동작하는가
- [ ] Reranker가 `use_reranker` 설정에 따라 조건부로 동작하는가
- [ ] `retrieve(query, metadata_filter)` 공개 함수가 있는가
- [ ] `@lru_cache`로 모델/컬렉션을 캐싱하는가 (매 쿼리마다 재로딩 방지)

### 생성된 main.py 코드 검토
- [ ] 4개 엔드포인트 존재: `GET /health`, `POST /query`, `GET /search`, `GET /config`
- [ ] `POST /query`가 `answer`, `sources`, `model`, `case` 를 반환하는가
- [ ] `ANTHROPIC_API_KEY`를 환경변수에서 읽는가 (하드코딩 금지)
- [ ] lifespan으로 startup 워밍업이 구현되어 있는가
- [ ] 빈 question에 대해 400 에러를 반환하는가

### 생성된 config.yaml 내용 확인 (테스트를 통해 간접 확인)
- [ ] `test_generate_config_yaml_content` 테스트가 web 케이스의 hybrid 모드를 올바르게 검증하는가

### 공통 코드 품질
- [ ] `from __future__ import annotations` 포함
- [ ] 타입 힌트 완전
- [ ] 매직 넘버 없음 (상수 선언)
- [ ] 외부 I/O에 try/except 존재

---

## 판정 기준

**승인**: 전 항목 통과
**반려**: 하나라도 미달 — 구체적 항목과 수정 방향 명시
