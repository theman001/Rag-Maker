# CLAUDE3.md — Phase 3: config_builder.py + enricher.py + generator.py 구현

## 전제
Phase 2가 관리자 승인을 받은 상태여야 한다.

## 목표
- `config_builder.py`: analyze 결과 + overrides + enrichment 설정 → 최종 config dict
- `enricher.py`: LLM 보강 로직 + 런타임 enrich.py 코드 템플릿
- `generator.py`: config를 받아 완성된 FastAPI RAG 프로젝트 파일들을 기록 (enrichment 활성화 시 추가 파일 포함)

---

## config_builder.py 구현 명세

### 함수 시그니처
```python
def build_config(
    analysis: dict[str, Any],
    overrides: dict[str, Any] | None = None,
    enrichment: dict[str, Any] | None = None,
) -> dict[str, Any]:
    """Merge analysis config with optional overrides and enrichment settings."""
```

### enrichment 파라미터 형식
```python
{
    "enabled": bool,                    # 기본 False
    "features": list[str],              # ["summary", "contextual_header"] 중 1~2개
    "when": str,                        # "build_time" | "runtime" | "both"
    "model": str,                       # 기본 "claude-sonnet-4-20250514"
}
```

### enrichment 검증 규칙
- `enabled=True`인데 `features`가 비어 있으면 ValueError
- `features` 항목이 `{"summary", "contextual_header"}` 외 값이면 ValueError
- `when`이 `{"build_time", "runtime", "both"}` 외 값이면 ValueError
- `enabled=False` 또는 `enrichment=None`이면 모든 필드 기본값 사용

### 처리 순서
1. `analysis["config"]`를 deep copy (원본 변이 금지)
2. `ALLOWED_OVERRIDE_KEYS` 에 있는 키만 overrides에서 적용:
   ```python
   ALLOWED_OVERRIDE_KEYS = {
       "chunk_size", "chunk_overlap", "embedding_model",
       "retrieval_mode", "top_k", "use_reranker",
       "use_bm25", "bm25_weight", "dense_weight", "top_k_after_rerank",
   }
   ```
3. 일관성 보정:
   - `retrieval_mode == "hybrid"` → `use_bm25 = True` 강제
   - `retrieval_mode == "dense"` → `use_bm25 = False` 강제
4. enrichment 입력을 검증하고 정규화 (위 검증 규칙 적용)
5. 반환 dict 구조 (중첩 구조, 키 이름 정확히 유지):

```python
{
    "rag": {
        "case": str,
        "case_label": str,
        "chunk_strategy": str,
        "chunk_size": int,
        "chunk_overlap": int,
    },
    "embedding": {
        "model": str,
        "device": "cpu",
        "batch_size": 32,
    },
    "vector_store": {
        "provider": "chromadb",
        "persist_directory": "./chroma_db",
        "collection_name": "rag_collection",
    },
    "retrieval": {
        "mode": str,
        "top_k": int,
        "use_reranker": bool,
        "reranker_model": str,
        "top_k_after_rerank": int,
        "use_bm25": bool,
        "bm25_weight": float,
        "dense_weight": float,
    },
    "metadata": {"fields": list[str]},
    "api": {"host": "0.0.0.0", "port": 8000, "workers": 1},
    "llm": {
        "provider": "anthropic",
        "model": "claude-sonnet-4-20250514",
        "max_tokens": 1024,
        "temperature": 0.0,
    },
    "enrichment": {
        "enabled": bool,                    # 기본 False
        "features": list[str],              # 기본 []
        "when": str,                        # 기본 "build_time" (enabled=False면 무시됨)
        "model": str,                       # 기본 "claude-sonnet-4-20250514"
    },
}
```

---

## enricher.py 구현 명세

### 두 가지 역할
1. **빌드타임 보강 함수**: MCP가 직접 호출해서 청크를 LLM으로 보강
2. **런타임 보강 템플릿**: 생성된 RAG 프로젝트의 `enrich.py`에 그대로 들어갈 코드 문자열

### 함수 시그니처
```python
def enrich_chunks(
    chunks: list[dict[str, Any]],
    features: list[str],
    model: str,
    anthropic_api_key: str,
    doc_summaries: dict[str, str] | None = None,
) -> tuple[list[dict[str, Any]], list[dict[str, Any]]]:
    """
    Enrich chunks with LLM-generated metadata.

    Args:
        chunks: 각 청크는 {"text", "metadata", "chunk_id"} 키를 가진다
        features: ["summary"], ["contextual_header"], 또는 둘 다
        model: Anthropic 모델 ID
        anthropic_api_key: ANTHROPIC_API_KEY 값
        doc_summaries: contextual_header용 문서별 사전 요약 (없으면 첫 청크 기반 추정)

    Returns:
        (enriched_chunks, failures)
        - enriched_chunks: 보강 성공한 청크는 metadata에 "summary" 추가 / text 앞에 헤더 prepend
                           실패한 청크는 원본 그대로 포함됨 (드롭하지 않음)
        - failures: [{"chunk_id": str, "reason": str, "feature": str, "suggested_retry_model": str}, ...]
    """
```

### 실패 처리 원칙
- 한 청크의 LLM 호출이 실패하면 (네트워크 에러, rate limit, content policy 등):
  1. 그 청크는 **원본 텍스트/메타데이터 그대로** `enriched_chunks`에 포함
  2. `failures` 리스트에 실패 정보 추가
  3. 다음 청크로 진행 (raise 금지)
- 전체 실패율이 50%를 넘으면 WARNING 로그
- 한 청크에 두 feature 적용 시: 하나만 실패해도 그 feature만 실패 처리 (나머지는 적용)

### LLM 프롬프트 (변경 시 일관성 유지)

#### summary 프롬프트
```
System: You are a concise document analyst.
User: Below is a chunk of text. Provide a 1-2 sentence summary in the same language as the chunk.
Output ONLY the summary text, no preamble.

Chunk:
{chunk_text}
```

#### contextual_header 프롬프트
```
System: You are placing a chunk into the context of its parent document.
User: Given the document summary and the chunk, write a 1-sentence contextual header
explaining where this chunk fits in the document.
Output format: "[<location/role>] <one sentence>"

Document summary: {doc_summary}
Chunk: {chunk_text}
```

### 호출 최적화
- `anthropic.Anthropic` 클라이언트는 함수 내에서 1회 생성하여 모든 청크에 재사용
- 청크당 1회 호출 (2 feature 활성화 시 청크당 최대 2회)
- 동시성 제한: `asyncio.Semaphore(5)` 등으로 5 in-flight 이하 유지 권장 (이 Phase에선 동기 호출도 허용)
- `max_tokens`: summary는 100, contextual_header는 150

### RUNTIME_ENRICH_TEMPLATE 상수
**문자열 상수**로 선언되며, 생성된 RAG 프로젝트의 `enrich.py`로 그대로 기록될 코드를 담는다.
이 템플릿은 `enrich_chunks`와 **같은 로직**을 별도 실행 가능한 스크립트 형태로 제공한다.

구조:
```python
RUNTIME_ENRICH_TEMPLATE = '''"""
enrich.py — Runtime LLM enrichment for the generated RAG project.
Reads raw_chunks.jsonl, enriches them, writes enriched_chunks.jsonl + enrichment_failures.json.

Usage:
  python enrich.py
Environment:
  ANTHROPIC_API_KEY (required)
"""
# ... 위 enrich_chunks 함수와 동일한 로직을 standalone 스크립트로 ...
'''
```

이 템플릿은 enricher.py 본문 함수와 **동일한 프롬프트, 동일한 실패 처리 정책**을 사용해야 한다.

---

## generator.py 구현 명세

### 함수 시그니처
```python
def generate_rag_project(
    analysis: dict[str, Any],
    sources: list[str],
    output_dir: Path,
    project_name: str,
    anthropic_model: str,
    overrides: dict[str, Any],
    enrichment: dict[str, Any] | None = None,
) -> dict[str, Any]:
    """Write a complete FastAPI RAG project to output_dir."""
```

### 생성 파일 6개 (내부 helper 함수로 분리)

| helper | 생성 파일 | 핵심 내용 |
|--------|----------|----------|
| `_write_config(cfg, dir)` | `config.yaml` | `yaml.dump(config)` |
| `_write_requirements(cfg, dir)` | `requirements.txt` | 케이스별 + enrichment 조건부 패키지 포함 |
| `_write_ingest(cfg, sources, case_key, dir)` | `ingest.py` | 로더 5종 + 청킹 + ChromaDB 인덱싱 + enrichment 분기 |
| `_write_retriever(cfg, dir)` | `retriever.py` | Dense/BM25/Hybrid + Rerank |
| `_write_main(cfg, project_name, dir)` | `main.py` | FastAPI 4개 엔드포인트 |
| `_write_docker(project_name, cfg, dir)` | `docker-compose.yml` + `Dockerfile` | 컨테이너 실행 설정 |

### enrichment 활성화 시 추가 생성 파일

| 조건 | helper | 생성 파일 | 내용 |
|------|-------|----------|------|
| `enabled=True` and `when in ("build_time", "both")` | `_run_build_time_enrichment(cfg, raw_chunks, dir)` | `enriched_chunks.jsonl`, `enrichment_failures.json` | MCP가 직접 LLM 호출, raw_chunks를 보강해서 저장 |
| `enabled=True` and `when in ("runtime", "both")` | `_write_enrich_script(dir)` | `enrich.py` | `enricher.RUNTIME_ENRICH_TEMPLATE` 내용을 그대로 기록 |

### enrichment 처리 흐름

```
build_rag 호출
   ↓
generator가 케이스별로 raw_chunks 생성 (LLM 없이 청킹)
   ↓
if enrichment.enabled and when in ("build_time", "both"):
    enricher.enrich_chunks(raw_chunks, ...) 호출
    → enriched_chunks.jsonl 저장
    → enrichment_failures.json 저장 (실패 있을 때만)
   ↓
if enrichment.enabled and when in ("runtime", "both"):
    enricher.RUNTIME_ENRICH_TEMPLATE을 enrich.py로 기록
   ↓
ingest.py 생성 (enrichment 설정에 따라 분기 코드 포함)
   ↓
나머지 파일 생성
```

### 생성된 ingest.py의 동작 분기

`enrichment.enabled=True`일 때 생성되는 `ingest.py`는 환경변수로 분기:
```python
mode = os.environ.get("RAG_ENRICHMENT_MODE", "skip")
# "skip" (default): enriched_chunks.jsonl이 있으면 사용, 없으면 원본 raw_chunks 사용
# "run": enrich.py를 import해서 런타임 보강 수행 (when="runtime" or "both"일 때만 가능)
```

### 반환 dict
```python
{
    "status": "success",
    "output_dir": str,
    "case": str,
    "case_label": str,
    "files_written": list[str],   # 절대 경로 목록
    "next_steps": list[str],      # 사용자에게 보여줄 실행 순서
    "enrichment": {                # enrichment.enabled=True일 때만 포함
        "enabled": True,
        "features": list[str],
        "when": str,
        "build_time_executed": bool,        # build_time 보강이 실제로 돌았는지
        "chunks_enriched": int,             # 성공 청크 수
        "chunks_failed": int,               # 실패 청크 수
        "failure_report_path": str | None,  # enrichment_failures.json 경로
    },
}
```

### ingest.py 생성 규칙
- 로더 5종 구현: PDF(`pypdf`), DOCX(`python-docx`), TXT/MD, JSON/JSONL, CSV(`pandas`), URL(`httpx`+`bs4`)
- 인라인 JSON(`{` 또는 `[` 시작) 처리 포함
- BM25 인덱스: `use_bm25=True`일 때만 `bm25_index.pkl` 저장 코드 포함
- ChromaDB metadata value는 str/int/float/bool만 허용 — 변환 로직 포함

### main.py 생성 규칙
- 엔드포인트: `GET /health`, `POST /query`, `GET /search`, `GET /config`
- `POST /query` 응답: `answer`, `sources`(text+metadata+score), `model`, `case`
- lifespan으로 startup 시 모델 워밍업
- `ANTHROPIC_API_KEY`는 환경변수에서 읽음 (`os.environ["ANTHROPIC_API_KEY"]`)

---

## 테스트 구현

### `tests/test_config_builder.py`
```python
def test_basic_build():
    from rag_builder_mcp.analyzer import analyze_data_source
    from rag_builder_mcp.config_builder import build_config
    analysis = analyze_data_source(["report.pdf"])
    cfg = build_config(analysis)
    assert cfg["rag"]["chunk_size"] == 512
    assert cfg["retrieval"]["mode"] == "dense"
    assert cfg["llm"]["provider"] == "anthropic"

def test_override_chunk_size():
    analysis = analyze_data_source(["data.json"])
    cfg = build_config(analysis, overrides={"chunk_size": 128})
    assert cfg["rag"]["chunk_size"] == 128

def test_hybrid_forces_bm25():
    analysis = analyze_data_source(["report.pdf"])
    cfg = build_config(analysis, overrides={"retrieval_mode": "hybrid"})
    assert cfg["retrieval"]["use_bm25"] == True

def test_dense_forces_no_bm25():
    analysis = analyze_data_source(["https://example.com"])  # web → hybrid 기본
    cfg = build_config(analysis, overrides={"retrieval_mode": "dense"})
    assert cfg["retrieval"]["use_bm25"] == False

def test_unknown_override_ignored():
    """허용되지 않은 override 키는 어디에도 추가되지 않아야 한다."""
    analysis = analyze_data_source(["file.txt"])
    original = build_config(analysis)  # overrides 없음
    cfg = build_config(analysis, overrides={"unknown_key": "bad_value"})
    # 최상위 + 모든 하위 dict 어디에도 unknown_key가 없어야 함
    def _has_key_recursively(d, key):
        if not isinstance(d, dict):
            return False
        if key in d:
            return True
        return any(_has_key_recursively(v, key) for v in d.values())
    assert not _has_key_recursively(cfg, "unknown_key")
    # 원본 config와 동일해야 함 (override가 무시되었으므로)
    assert cfg == original

def test_enrichment_default_disabled():
    """enrichment를 안 넘기면 enabled=False, features=[]가 기본."""
    analysis = analyze_data_source(["file.txt"])
    cfg = build_config(analysis)
    assert cfg["enrichment"]["enabled"] == False
    assert cfg["enrichment"]["features"] == []
    assert cfg["enrichment"]["model"] == "claude-sonnet-4-20250514"

def test_enrichment_enabled():
    """enrichment 설정이 config에 반영된다."""
    analysis = analyze_data_source(["file.txt"])
    cfg = build_config(analysis, enrichment={
        "enabled": True,
        "features": ["summary", "contextual_header"],
        "when": "build_time",
        "model": "claude-haiku-4-5-20251001",
    })
    assert cfg["enrichment"]["enabled"] == True
    assert set(cfg["enrichment"]["features"]) == {"summary", "contextual_header"}
    assert cfg["enrichment"]["when"] == "build_time"
    assert cfg["enrichment"]["model"] == "claude-haiku-4-5-20251001"

def test_enrichment_invalid_feature_raises():
    """알 수 없는 feature는 ValueError."""
    import pytest
    analysis = analyze_data_source(["file.txt"])
    with pytest.raises(ValueError):
        build_config(analysis, enrichment={
            "enabled": True,
            "features": ["invalid_feature"],
            "when": "build_time",
        })

def test_enrichment_invalid_when_raises():
    """알 수 없는 when 값은 ValueError."""
    import pytest
    analysis = analyze_data_source(["file.txt"])
    with pytest.raises(ValueError):
        build_config(analysis, enrichment={
            "enabled": True,
            "features": ["summary"],
            "when": "whenever",
        })

def test_enrichment_enabled_but_no_features_raises():
    """enabled=True인데 features가 비어 있으면 ValueError."""
    import pytest
    analysis = analyze_data_source(["file.txt"])
    with pytest.raises(ValueError):
        build_config(analysis, enrichment={
            "enabled": True,
            "features": [],
            "when": "build_time",
        })
```

### `tests/test_enricher.py`

enricher는 LLM 호출이 필요하므로 실제 API 키 없이 테스트하려면 mock을 사용한다.
**중요**: 실제 anthropic API를 호출하는 테스트는 작성하지 않는다 (CI에서 실패하고 비용 발생).

```python
from unittest.mock import patch, MagicMock
import pytest

def test_enrich_chunks_returns_correct_shape():
    """반환값이 (enriched, failures) 튜플이고 청크 수가 보존된다."""
    from rag_builder_mcp.enricher import enrich_chunks
    chunks = [
        {"text": "First chunk", "metadata": {"source": "a"}, "chunk_id": "0"},
        {"text": "Second chunk", "metadata": {"source": "a"}, "chunk_id": "1"},
    ]
    with patch("rag_builder_mcp.enricher.anthropic.Anthropic") as mock_client:
        mock_response = MagicMock()
        mock_response.content = [MagicMock(text="A short summary.")]
        mock_client.return_value.messages.create.return_value = mock_response
        enriched, failures = enrich_chunks(
            chunks, features=["summary"],
            model="claude-sonnet-4-20250514",
            anthropic_api_key="fake-key",
        )
    assert len(enriched) == 2
    assert isinstance(failures, list)
    assert "summary" in enriched[0]["metadata"]

def test_enrich_chunks_failure_keeps_original():
    """LLM 호출이 실패하면 원본 청크가 그대로 enriched에 포함되어야 한다."""
    from rag_builder_mcp.enricher import enrich_chunks
    chunks = [{"text": "Original", "metadata": {"x": 1}, "chunk_id": "0"}]
    with patch("rag_builder_mcp.enricher.anthropic.Anthropic") as mock_client:
        mock_client.return_value.messages.create.side_effect = Exception("API error")
        enriched, failures = enrich_chunks(
            chunks, features=["summary"],
            model="claude-sonnet-4-20250514", anthropic_api_key="fake",
        )
    assert len(enriched) == 1
    assert enriched[0]["text"] == "Original"
    assert "summary" not in enriched[0]["metadata"]
    assert len(failures) == 1
    assert failures[0]["chunk_id"] == "0"
    assert "feature" in failures[0]
    assert "suggested_retry_model" in failures[0]

def test_contextual_header_prepends_to_text():
    """contextual_header가 text 앞에 prepend된다 (메타데이터가 아님)."""
    from rag_builder_mcp.enricher import enrich_chunks
    chunks = [{"text": "Body content", "metadata": {"source": "doc.pdf"}, "chunk_id": "0"}]
    with patch("rag_builder_mcp.enricher.anthropic.Anthropic") as mock_client:
        mock_response = MagicMock()
        mock_response.content = [MagicMock(text="[Section 1] This is the intro.")]
        mock_client.return_value.messages.create.return_value = mock_response
        enriched, _ = enrich_chunks(
            chunks, features=["contextual_header"],
            model="claude-sonnet-4-20250514", anthropic_api_key="fake",
        )
    assert enriched[0]["text"].startswith("[Section 1]")
    assert "Body content" in enriched[0]["text"]

def test_runtime_template_is_valid_python():
    """RUNTIME_ENRICH_TEMPLATE이 문법적으로 valid Python인지 확인."""
    from rag_builder_mcp.enricher import RUNTIME_ENRICH_TEMPLATE
    import ast
    # 컴파일 가능해야 함 (실행 가능까진 아니어도 됨)
    ast.parse(RUNTIME_ENRICH_TEMPLATE)
    # 핵심 식별자가 포함되어 있어야 함
    assert "anthropic" in RUNTIME_ENRICH_TEMPLATE
    assert "enriched_chunks.jsonl" in RUNTIME_ENRICH_TEMPLATE
    assert "enrichment_failures.json" in RUNTIME_ENRICH_TEMPLATE

def test_empty_features_raises():
    """features가 빈 리스트면 ValueError."""
    from rag_builder_mcp.enricher import enrich_chunks
    import pytest
    with pytest.raises(ValueError):
        enrich_chunks([], features=[], model="x", anthropic_api_key="x")
```

### `tests/test_generator.py`
```python
import tempfile
from pathlib import Path
from unittest.mock import patch, MagicMock

def test_generate_creates_files():
    from rag_builder_mcp.analyzer import analyze_data_source
    from rag_builder_mcp.generator import generate_rag_project
    with tempfile.TemporaryDirectory() as tmp:
        analysis = analyze_data_source(["report.pdf"])
        result = generate_rag_project(
            analysis=analysis, sources=["report.pdf"],
            output_dir=Path(tmp), project_name="test_rag",
            anthropic_model="claude-sonnet-4-20250514", overrides={},
        )
        assert result["status"] == "success"
        for fname in ["config.yaml", "requirements.txt", "ingest.py",
                      "retriever.py", "main.py", "docker-compose.yml"]:
            assert (Path(tmp) / fname).exists(), f"{fname} missing"

def test_generate_config_yaml_content():
    import yaml
    from rag_builder_mcp.analyzer import analyze_data_source
    from rag_builder_mcp.generator import generate_rag_project
    with tempfile.TemporaryDirectory() as tmp:
        analysis = analyze_data_source(["https://example.com"])
        generate_rag_project(
            analysis=analysis, sources=["https://example.com"],
            output_dir=Path(tmp), project_name="test_rag",
            anthropic_model="claude-sonnet-4-20250514", overrides={},
        )
        cfg = yaml.safe_load((Path(tmp) / "config.yaml").read_text())
        assert cfg["retrieval"]["mode"] == "hybrid"
        assert cfg["retrieval"]["use_bm25"] == True

def test_generate_without_enrichment_no_extra_files():
    """enrichment 없이 생성하면 enrich.py / enriched_chunks.jsonl 없어야 함."""
    from rag_builder_mcp.analyzer import analyze_data_source
    from rag_builder_mcp.generator import generate_rag_project
    with tempfile.TemporaryDirectory() as tmp:
        analysis = analyze_data_source(["report.pdf"])
        result = generate_rag_project(
            analysis=analysis, sources=["report.pdf"],
            output_dir=Path(tmp), project_name="test_rag",
            anthropic_model="claude-sonnet-4-20250514", overrides={},
        )
        assert not (Path(tmp) / "enrich.py").exists()
        assert not (Path(tmp) / "enriched_chunks.jsonl").exists()
        assert "enrichment" not in result

def test_generate_with_enrichment_runtime_creates_enrich_py():
    """when='runtime'이면 enrich.py가 생성되고 build_time 실행은 안 됨."""
    from rag_builder_mcp.analyzer import analyze_data_source
    from rag_builder_mcp.generator import generate_rag_project
    with tempfile.TemporaryDirectory() as tmp:
        analysis = analyze_data_source(["report.pdf"])
        result = generate_rag_project(
            analysis=analysis, sources=["report.pdf"],
            output_dir=Path(tmp), project_name="test_rag",
            anthropic_model="claude-sonnet-4-20250514", overrides={},
            enrichment={
                "enabled": True,
                "features": ["summary"],
                "when": "runtime",
                "model": "claude-sonnet-4-20250514",
            },
        )
        assert (Path(tmp) / "enrich.py").exists()
        # build_time 실행 안 됐으므로 보강된 청크 파일은 없어야 함
        assert not (Path(tmp) / "enriched_chunks.jsonl").exists()
        assert result["enrichment"]["build_time_executed"] == False

def test_generate_with_enrichment_build_time_runs_llm():
    """when='build_time'이면 generator가 enricher를 호출한다 (mock)."""
    from rag_builder_mcp.analyzer import analyze_data_source
    from rag_builder_mcp.generator import generate_rag_project
    with tempfile.TemporaryDirectory() as tmp:
        analysis = analyze_data_source(["report.pdf"])
        with patch("rag_builder_mcp.enricher.anthropic.Anthropic") as mock_client:
            mock_response = MagicMock()
            mock_response.content = [MagicMock(text="A summary.")]
            mock_client.return_value.messages.create.return_value = mock_response
            # ANTHROPIC_API_KEY 환경변수가 필요할 수 있으므로 monkeypatch 대신 직접 전달 가정
            import os
            os.environ.setdefault("ANTHROPIC_API_KEY", "fake-key-for-test")
            result = generate_rag_project(
                analysis=analysis, sources=["report.pdf"],
                output_dir=Path(tmp), project_name="test_rag",
                anthropic_model="claude-sonnet-4-20250514", overrides={},
                enrichment={
                    "enabled": True,
                    "features": ["summary"],
                    "when": "build_time",
                    "model": "claude-sonnet-4-20250514",
                },
            )
        assert result["enrichment"]["build_time_executed"] == True
        # build_time이므로 enrich.py는 만들지 않음 (when="both"가 아니므로)
        assert not (Path(tmp) / "enrich.py").exists()
```

---

## 완료 조건

```bash
python -m pytest tests/test_config_builder.py tests/test_enricher.py tests/test_generator.py -v
# → 전부 PASSED (config_builder 10개 + enricher 5개 + generator 5개)

python -m pytest tests/ -v
# → 전체 테스트 PASSED (이전 단계 포함)
```

---

## 완료 보고 형식

```
[Phase 3 완료 보고]
- 수정 파일: (목록)
- pytest 결과: (출력 붙여넣기)
관리자 세션에 검증을 요청하세요.
```
