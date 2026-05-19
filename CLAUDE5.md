# CLAUDE5.md — Phase 5: 통합 테스트 + README + 최종 정리

## 전제
Phase 4가 관리자 승인을 받은 상태여야 한다.

## 목표
- 케이스별 end-to-end 통합 테스트 작성 및 통과
- README.md 작성
- `claude_mcp_config.json` (연동 설정 예시) 작성
- 전체 코드 최종 점검

---

## 통합 테스트 (`tests/test_integration.py`)

아래 테스트를 작성한다.
**중요**: `generator.py`는 RAG 프로젝트 파일들을 **생성만** 한다 — 데이터 인덱싱(httpx로 URL fetch, PDF 파싱 등)은 생성된 프로젝트의 `ingest.py`가 실행될 때 일어난다. 따라서 generator 호출 자체는 네트워크/파일 시스템에 접근하지 않는다.

- 통합 테스트는 generator의 **출력 파일 검증**만 한다 (실제 fetch/parse는 검증 대상이 아님).
- 따라서 httpx mock도 PDF 파일 준비도 불필요하다.
- 만약 미래에 generator가 사전 fetch를 한다면 그때 mock을 추가한다.

```python
import tempfile
from pathlib import Path
import pytest

# ── 케이스 A: PDF → long_document 프로젝트 생성 ────────────────────────────

def test_e2e_long_document(tmp_path):
    """PDF 소스 → Case A RAG 프로젝트가 올바르게 생성된다."""
    from rag_builder_mcp.analyzer import analyze_data_source
    from rag_builder_mcp.config_builder import build_config
    from rag_builder_mcp.generator import generate_rag_project

    sources = ["report.pdf"]
    analysis = analyze_data_source(sources)
    assert analysis["case_key"] == "long_document"

    config = build_config(analysis)
    assert config["rag"]["chunk_strategy"] == "semantic"

    result = generate_rag_project(
        analysis=analysis, sources=sources,
        output_dir=tmp_path, project_name="test_long_doc",
        anthropic_model="claude-sonnet-4-20250514", overrides={},
    )
    assert result["status"] == "success"
    assert (tmp_path / "main.py").exists()
    assert (tmp_path / "ingest.py").exists()
    assert (tmp_path / "retriever.py").exists()
    # Case A는 BM25 없음
    retriever_code = (tmp_path / "retriever.py").read_text()
    # config에 use_bm25=False이므로 BM25 조건부 로직이 False로 설정되어야 함
    import yaml
    cfg = yaml.safe_load((tmp_path / "config.yaml").read_text())
    assert cfg["retrieval"]["use_bm25"] == False
    assert cfg["retrieval"]["use_reranker"] == True


# ── 케이스 B: JSON → structured 프로젝트 생성 ──────────────────────────────

def test_e2e_structured(tmp_path):
    """JSON 소스 → Case B RAG 프로젝트가 올바르게 생성된다."""
    from rag_builder_mcp.analyzer import analyze_data_source
    from rag_builder_mcp.generator import generate_rag_project

    sources = ["data.json"]
    analysis = analyze_data_source(sources)
    assert analysis["case_key"] == "structured"

    result = generate_rag_project(
        analysis=analysis, sources=sources,
        output_dir=tmp_path, project_name="test_structured",
        anthropic_model="claude-sonnet-4-20250514", overrides={},
    )
    assert result["status"] == "success"
    import yaml
    cfg = yaml.safe_load((tmp_path / "config.yaml").read_text())
    assert cfg["rag"]["chunk_strategy"] == "record"
    assert cfg["retrieval"]["use_bm25"] == False


# ── 케이스 C: URL → web 프로젝트 생성 ─────────────────────────────────────

def test_e2e_web(tmp_path):
    """URL 소스 → Case C RAG 프로젝트 (Hybrid) 생성."""
    from rag_builder_mcp.analyzer import analyze_data_source
    from rag_builder_mcp.generator import generate_rag_project

    sources = ["https://docs.example.com"]
    analysis = analyze_data_source(sources)
    assert analysis["case_key"] == "web"

    result = generate_rag_project(
        analysis=analysis, sources=sources,
        output_dir=tmp_path, project_name="test_web",
        anthropic_model="claude-sonnet-4-20250514", overrides={},
    )
    import yaml
    cfg = yaml.safe_load((tmp_path / "config.yaml").read_text())
    assert cfg["retrieval"]["mode"] == "hybrid"
    assert cfg["retrieval"]["use_bm25"] == True


# ── 케이스 D: 혼합 소스 → mixed 프로젝트 생성 ─────────────────────────────

def test_e2e_mixed(tmp_path):
    """혼합 소스 → Case D RAG 프로젝트 생성."""
    from rag_builder_mcp.analyzer import analyze_data_source
    from rag_builder_mcp.generator import generate_rag_project

    sources = ["report.pdf", "data.json", "https://example.com"]
    analysis = analyze_data_source(sources)
    assert analysis["case_key"] == "mixed"

    result = generate_rag_project(
        analysis=analysis, sources=sources,
        output_dir=tmp_path, project_name="test_mixed",
        anthropic_model="claude-sonnet-4-20250514", overrides={},
    )
    assert result["status"] == "success"
    assert len(result["files_written"]) >= 6


# ── override 적용 e2e ──────────────────────────────────────────────────────

def test_e2e_with_overrides(tmp_path):
    """chunk_size override가 생성된 config.yaml에 반영된다."""
    from rag_builder_mcp.analyzer import analyze_data_source
    from rag_builder_mcp.generator import generate_rag_project
    import yaml

    analysis = analyze_data_source(["report.pdf"])
    generate_rag_project(
        analysis=analysis, sources=["report.pdf"],
        output_dir=tmp_path, project_name="test_override",
        anthropic_model="claude-sonnet-4-20250514",
        overrides={"chunk_size": 300},
    )
    cfg = yaml.safe_load((tmp_path / "config.yaml").read_text())
    assert cfg["rag"]["chunk_size"] == 300


# ── MCP tool call e2e ──────────────────────────────────────────────────────

@pytest.mark.asyncio
async def test_mcp_tool_analyze_data():
    """MCP analyze_data tool이 올바른 JSON을 반환한다."""
    import json
    from rag_builder_mcp.server import handle_call_tool
    result = await handle_call_tool("analyze_data", {"sources": ["data.csv"]})
    data = json.loads(result[0].text)
    assert data["case_key"] == "structured"


@pytest.mark.asyncio
async def test_mcp_tool_build_rag(tmp_path):
    """MCP build_rag tool이 성공 JSON을 반환하고 파일을 생성한다."""
    import json
    from rag_builder_mcp.server import handle_call_tool
    result = await handle_call_tool("build_rag", {
        "sources": ["report.pdf"],
        "output_dir": str(tmp_path),
        "project_name": "mcp_test",
    })
    data = json.loads(result[0].text)
    assert data["status"] == "success"
    assert (tmp_path / "main.py").exists()


# ── enrichment 통합 테스트 ───────────────────────────────────────────────────

def test_e2e_enrichment_disabled_by_default(tmp_path):
    """enrichment 인자를 안 넘기면 enrich.py가 만들어지지 않는다."""
    from rag_builder_mcp.analyzer import analyze_data_source
    from rag_builder_mcp.generator import generate_rag_project

    analysis = analyze_data_source(["report.pdf"])
    result = generate_rag_project(
        analysis=analysis, sources=["report.pdf"],
        output_dir=tmp_path, project_name="test",
        anthropic_model="claude-sonnet-4-20250514", overrides={},
    )
    assert not (tmp_path / "enrich.py").exists()
    assert not (tmp_path / "enriched_chunks.jsonl").exists()
    assert "enrichment" not in result


def test_e2e_enrichment_runtime_creates_enrich_py(tmp_path):
    """when='runtime'이면 LLM 호출 없이 enrich.py만 생성된다."""
    from rag_builder_mcp.analyzer import analyze_data_source
    from rag_builder_mcp.generator import generate_rag_project

    analysis = analyze_data_source(["report.pdf"])
    result = generate_rag_project(
        analysis=analysis, sources=["report.pdf"],
        output_dir=tmp_path, project_name="test",
        anthropic_model="claude-sonnet-4-20250514", overrides={},
        enrichment={
            "enabled": True,
            "features": ["summary", "contextual_header"],
            "when": "runtime",
            "model": "claude-sonnet-4-20250514",
        },
    )
    assert (tmp_path / "enrich.py").exists()
    # build_time 미실행
    assert not (tmp_path / "enriched_chunks.jsonl").exists()
    assert result["enrichment"]["build_time_executed"] == False
    assert result["enrichment"]["when"] == "runtime"


def test_e2e_enrichment_build_time_with_mock(tmp_path):
    """when='build_time'이면 generator가 LLM을 호출한다 (mock으로 검증)."""
    from unittest.mock import patch, MagicMock
    from rag_builder_mcp.analyzer import analyze_data_source
    from rag_builder_mcp.generator import generate_rag_project
    import os

    os.environ.setdefault("ANTHROPIC_API_KEY", "fake-test-key")

    with patch("rag_builder_mcp.enricher.anthropic.Anthropic") as mock_client:
        mock_resp = MagicMock()
        mock_resp.content = [MagicMock(text="Mocked summary.")]
        mock_client.return_value.messages.create.return_value = mock_resp

        analysis = analyze_data_source(["report.pdf"])
        result = generate_rag_project(
            analysis=analysis, sources=["report.pdf"],
            output_dir=tmp_path, project_name="test",
            anthropic_model="claude-sonnet-4-20250514", overrides={},
            enrichment={
                "enabled": True,
                "features": ["summary"],
                "when": "build_time",
                "model": "claude-sonnet-4-20250514",
            },
        )
    assert result["enrichment"]["build_time_executed"] == True
    # when='build_time' 단독이므로 enrich.py는 없어야 함
    assert not (tmp_path / "enrich.py").exists()


@pytest.mark.asyncio
async def test_mcp_tool_build_rag_with_enrichment_missing_api_key(tmp_path, monkeypatch):
    """MCP build_rag에서 enrichment.enabled=True인데 API key가 없으면 ValueError."""
    from rag_builder_mcp.server import handle_call_tool
    monkeypatch.delenv("ANTHROPIC_API_KEY", raising=False)
    with pytest.raises(ValueError, match="ANTHROPIC_API_KEY"):
        await handle_call_tool("build_rag", {
            "sources": ["report.pdf"],
            "output_dir": str(tmp_path),
            "enrichment": {
                "enabled": True,
                "features": ["summary"],
                "when": "build_time",
            },
        })
```

pytest-asyncio 의존성은 **Phase 1에서 이미 `pyproject.toml`에 포함**되어 있으므로
이번 Phase에서 pyproject.toml은 수정하지 않는다. (이미 다음 설정이 있어야 함)
```toml
[project.optional-dependencies]
dev = ["pytest>=7.0", "pytest-asyncio>=0.23"]

[tool.pytest.ini_options]
asyncio_mode = "auto"
testpaths = ["tests"]
```
만약 Phase 1에서 누락되었다면 이번 Phase에서 추가한다.

---

## README.md 작성

아래 섹션을 포함한다:
1. 프로젝트 한 줄 소개
2. 케이스 분류 기준 표 (A/B/C/D)
3. 설치 방법 (`pip install -e .`)
4. MCP 연동 방법 (`claude_mcp_config.json` 내용 포함)
5. Tool 3종 사용 예시 (Claude에게 말하는 방식으로)
6. 생성되는 프로젝트 파일 구조
7. override 가능한 설정 키 목록

---

## claude_mcp_config.json 작성

```json
{
  "mcpServers": {
    "rag-builder": {
      "command": "python",
      "args": ["-m", "rag_builder_mcp"],
      "cwd": "/절대경로/rag-builder-mcp"
    }
  }
}
```

---

## 최종 코드 점검 항목

모든 파일을 순서대로 열고 아래를 확인한다:
1. `from __future__ import annotations` 누락 파일 없는지
2. `print()` 남아있는 곳 없는지 (`grep -r "print(" rag_builder_mcp/`)
3. `TODO`, `FIXME`, `NotImplementedError` 남아있는 곳 없는지
4. 하드코딩된 경로나 API key 없는지

---

## 완료 조건

```bash
# 1. 전체 테스트 통과
pip install -e ".[dev]"
python -m pytest tests/ -v
# → 전부 PASSED (integration 포함)

# 2. import 최종 확인
python -c "from rag_builder_mcp.server import main; print('최종 확인 OK')"

# 3. 잔여 print 확인
grep -rn "print(" rag_builder_mcp/ || echo "print() 없음"

# 4. 잔여 NotImplementedError 확인
grep -rn "NotImplementedError" rag_builder_mcp/ || echo "NotImplementedError 없음"
```

---

## 완료 보고 형식

```
[Phase 5 완료 보고]
- 생성/수정 파일: (목록)
- pytest 전체 결과: (출력 붙여넣기)
- print() 검사: (결과)
- NotImplementedError 검사: (결과)
관리자 세션에 최종 검증을 요청하세요.
```
