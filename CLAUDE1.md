# CLAUDE1.md — Phase 1: 프로젝트 골격 생성

## 목표
실행 가능한 최소 골격을 만든다.
로직은 없어도 되지만, **import 구조와 파일 책임은 확정**해야 한다.

---

## 생성할 파일 목록

### `pyproject.toml`
```toml
[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[project]
name = "rag-builder-mcp"
version = "1.0.0"
description = "MCP server that generates case-optimized RAG FastAPI projects"
requires-python = ">=3.10"
dependencies = [
    "mcp>=1.0.0",
    "pyyaml>=6.0",
    "httpx>=0.27.0",
    "beautifulsoup4>=4.12.0",
    "lxml>=5.0.0",
    "anthropic>=0.40.0",
]

[project.optional-dependencies]
dev = [
    "pytest>=7.0",
    "pytest-asyncio>=0.23",
]

[project.scripts]
rag-builder-mcp = "rag_builder_mcp.__main__:main"

[tool.hatch.build.targets.wheel]
packages = ["rag_builder_mcp"]

[tool.pytest.ini_options]
testpaths = ["tests"]
asyncio_mode = "auto"
```

### `rag_builder_mcp/__init__.py`
패키지 docstring만. 내용 없음.

### `rag_builder_mcp/__main__.py`
```python
import asyncio
from .server import main

if __name__ == "__main__":
    asyncio.run(main())
```

### `rag_builder_mcp/server.py`
- **모듈 레벨에 다음을 전역으로 노출 (다른 파일과 검증 스크립트가 import해서 사용함)**:
  - `server: Server` — `Server("rag-builder")` 인스턴스
  - `handle_list_tools()` async 함수 — `@server.list_tools()` 데코레이터 적용
  - `handle_call_tool(name, arguments)` async 함수 — `@server.call_tool()` 데코레이터 적용
  - `main()` async 함수 — `mcp.server.stdio.stdio_server()` 실행
- **이번 Phase에서 구현할 것**:
  - `handle_list_tools()` 본문: tool 3개(analyze_data, preview_config, build_rag) 스키마 반환을 **완전히 구현**
  - `main()` 본문: stdio_server 실행 코드 **완전히 구현**
  - analyzer, config_builder, generator import 문은 작성 (실제 호출은 다음 단계에서)
- **이번 Phase에서 미구현으로 둘 것**:
  - `handle_call_tool()` 본문: 라우팅 if/elif 구조까지는 만들되, 각 branch 안에서 `raise NotImplementedError("Phase 4에서 구현")`로 둘 것

### `rag_builder_mcp/analyzer.py`
- `analyze_data_source(sources: list[str]) -> dict[str, Any]` 함수 선언
- 본문: `raise NotImplementedError`
- 모듈 상단에 케이스 상수 `CASE_CONFIGS: dict[str, dict]` 를 빈 dict로 선언

### `rag_builder_mcp/config_builder.py`
- `build_config(analysis: dict[str, Any], overrides: dict[str, Any] | None = None) -> dict[str, Any]` 선언
- 본문: `raise NotImplementedError`

### `rag_builder_mcp/generator.py`
- `generate_rag_project(...) -> dict[str, Any]` 선언
- 파라미터: `analysis, sources, output_dir, project_name, anthropic_model, overrides`
- 본문: `raise NotImplementedError`

### `rag_builder_mcp/enricher.py`
- `enrich_chunks(chunks: list[dict], features: list[str], model: str, anthropic_api_key: str) -> tuple[list[dict], list[dict]]` 함수 선언
  - 반환: (보강된 청크 리스트, 실패 리포트 리스트)
- `RUNTIME_ENRICH_TEMPLATE: str` 상수 선언 (런타임용 enrich.py 코드 템플릿, 일단 빈 문자열로)
- 함수 본문: `raise NotImplementedError`

### `tests/__init__.py`
빈 파일.

### `tests/test_analyzer.py`, `tests/test_config_builder.py`, `tests/test_enricher.py`, `tests/test_generator.py`
각 파일에 더미 테스트 1개씩 작성 (pytest가 "no tests collected" 경고를 띄우지 않도록):
```python
def test_placeholder():
    """Will be replaced in Phase 2/3."""
    assert True
```

---

## 완료 조건 (이 명령어들이 에러 없이 실행되어야 함)

```bash
# 1. 패키지 + dev 의존성 설치
pip install -e ".[dev]"

# 2. import 확인
python -c "from rag_builder_mcp.server import main, server, handle_list_tools, handle_call_tool; print('OK')"
python -c "from rag_builder_mcp.analyzer import analyze_data_source; print('OK')"
python -c "from rag_builder_mcp.config_builder import build_config; print('OK')"
python -c "from rag_builder_mcp.enricher import enrich_chunks, RUNTIME_ENRICH_TEMPLATE; print('OK')"
python -c "from rag_builder_mcp.generator import generate_rag_project; print('OK')"

# 3. list_tools가 실제로 3개 tool을 반환하는지 확인 (Phase 1에서 완전 구현된 부분)
python -c "
import asyncio
from rag_builder_mcp.server import handle_list_tools
tools = asyncio.run(handle_list_tools())
names = [t.name for t in tools]
assert names == ['analyze_data', 'preview_config', 'build_rag'], names
print('tools:', names)
"

# 4. pytest 실행 (각 파일의 더미 테스트 3개가 통과해야 함)
python -m pytest tests/ -v
```

---

## 완료 보고 형식

위 3개 명령어의 실행 결과를 그대로 붙여넣고 아래를 출력한다:
```
[Phase 1 완료 보고]
- 생성된 파일: (목록)
- 검증 결과: (각 명령어 결과)
관리자 세션에 검증을 요청하세요.
```
