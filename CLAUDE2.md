# CLAUDE2.md — Phase 2: analyzer.py 구현

## 전제
Phase 1이 관리자 승인을 받은 상태여야 한다.

## 목표
`analyzer.py`를 완전히 구현하고 단위 테스트를 통과시킨다.
이 모듈은 MCP의 두뇌다. 소스 타입을 정확히 감지하고 케이스를 결정해야 한다.

---

## 구현 명세

### 상수: `CASE_CONFIGS`

4개 케이스의 기본 설정값을 담는 dict. 각 케이스는 아래 키를 가진다:

```python
CASE_CONFIGS: dict[str, dict[str, Any]] = {
    "long_document": {
        "case": "A",
        "label": "장문 문서 (PDF/DOCX/TXT/MD)",
        "chunk_strategy": "semantic",
        "chunk_size": 512,
        "chunk_overlap": 102,
        "embedding_model": "BAAI/bge-m3",
        "retrieval_mode": "dense",
        "use_reranker": True,
        "reranker_model": "cross-encoder/ms-marco-MiniLM-L-6-v2",
        "top_k": 10,
        "top_k_after_rerank": 4,
        "use_bm25": False,
        "metadata_fields": ["source", "page", "section"],
    },
    "structured": { ... },   # chunk_size=256, overlap=0, ko-sroberta, dense, no rerank
    "web": { ... },           # chunk_size=400, overlap=80, bge-m3, hybrid, rerank, bm25
    "mixed": { ... },         # chunk_size=450, overlap=90, bge-m3, hybrid, rerank, bm25
}
```

값은 CLAUDE.md의 케이스 분류 기준 표를 그대로 따른다.

### 내부 함수

```python
def _classify_source(src: str) -> str:
    """Return 'document' | 'structured' | 'web'."""
    # 우선순위:
    # 1. src.strip()이 '{' 또는 '['로 시작 → 'structured' (인라인 JSON)
    # 2. re.match(r'^https?://', src) → 'web'
    # 3. Path(src).suffix.lower() 기준:
    #    .pdf .docx .doc .txt .md .rst → 'document'
    #    .json .jsonl .csv .tsv .xlsx  → 'structured'
    # 4. 판단 불가 → 'document' (기본값)
```

```python
def _detect_language_hint(sources: list[str]) -> str:
    """Return 'ko' if Korean chars detected in any source string, else 'en'."""
    # re.search(r'[\uac00-\ud7a3]', " ".join(sources))
```

### 공개 함수

```python
def analyze_data_source(sources: list[str]) -> dict[str, Any]:
    """Inspect sources, determine RAG case, return config recommendation."""
    # 반환 dict 구조 (키 이름 정확히 유지):
    # {
    #   "detected_types": [{"source": str, "type": str}, ...],
    #   "type_counts": {"document": int, "structured": int, "web": int},
    #   "case_key": str,           # "long_document" | "structured" | "web" | "mixed"
    #   "case_label": str,
    #   "description": str,
    #   "language_hint": str,      # "ko" | "en"
    #   "config": dict,            # CASE_CONFIGS[case_key] 복사본
    #   "warnings": list[str],     # 파일 미존재 등 경고
    # }
    #
    # 케이스 결정 로직:
    # - 활성 타입(count > 0)이 2개 이상 → "mixed"
    # - 1개만: document→"long_document", structured→"structured", web→"web"
    #
    # 언어 힌트 적용:
    # - lang=="ko" and embedding_model=="BAAI/bge-m3" → 그대로 유지 (bge-m3이 한국어 지원)
    # - 그 외 ko → "jhgan/ko-sroberta-multitask"로 교체
    #
    # 로컬 파일은 Path(src).exists() 확인, 없으면 warnings에 추가
    # sources가 빈 리스트면 ValueError 발생
```

---

## 테스트 구현 (`tests/test_analyzer.py`)

아래 테스트 케이스를 모두 작성하고 통과시킨다:

```python
# 케이스 A: PDF 단독
def test_case_long_document():
    r = analyze_data_source(["report.pdf"])
    assert r["case_key"] == "long_document"
    assert r["config"]["chunk_strategy"] == "semantic"
    assert r["config"]["use_bm25"] == False

# 케이스 B: JSON + CSV
def test_case_structured():
    r = analyze_data_source(["data.json", "records.csv"])
    assert r["case_key"] == "structured"
    assert r["config"]["chunk_size"] == 256

# 케이스 C: URL 단독
def test_case_web():
    r = analyze_data_source(["https://docs.example.com"])
    assert r["case_key"] == "web"
    assert r["config"]["retrieval_mode"] == "hybrid"

# 케이스 D: 혼합
def test_case_mixed():
    r = analyze_data_source(["report.pdf", "data.json", "https://example.com"])
    assert r["case_key"] == "mixed"
    assert r["config"]["use_reranker"] == True

# 인라인 JSON
def test_inline_json():
    r = analyze_data_source(['{"key": "value"}'])
    assert r["detected_types"][0]["type"] == "structured"

# 빈 리스트
def test_empty_sources():
    import pytest
    with pytest.raises(ValueError):
        analyze_data_source([])

# 반환 dict 키 존재 확인
def test_return_keys():
    r = analyze_data_source(["file.txt"])
    for key in ["detected_types", "type_counts", "case_key", "case_label",
                "description", "language_hint", "config", "warnings"]:
        assert key in r

# 존재하지 않는 파일 → warnings에 추가
def test_missing_file_warning():
    r = analyze_data_source(["/nonexistent/path/file.pdf"])
    assert len(r["warnings"]) > 0
```

---

## 완료 조건

```bash
python -m pytest tests/test_analyzer.py -v
# → 8개 테스트 전부 PASSED

python -c "
from rag_builder_mcp.analyzer import analyze_data_source
r = analyze_data_source(['report.pdf', 'https://example.com'])
print(r['case_key'])   # mixed
print(r['config']['retrieval_mode'])  # hybrid
"
```

---

## 완료 보고 형식

```
[Phase 2 완료 보고]
- 수정 파일: rag_builder_mcp/analyzer.py, tests/test_analyzer.py
- pytest 결과: (출력 붙여넣기)
- 수동 확인 결과: (출력 붙여넣기)
관리자 세션에 검증을 요청하세요.
```
