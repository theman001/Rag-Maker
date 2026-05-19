# CLAUDE_MANAGER1.md — Phase 1 검증 체크리스트

## 검증 목적
골격이 올바르게 잡혔는지 확인한다.
로직 미구현(NotImplementedError)은 이 단계에서 정상이다.
파일 구조, import 경로, 인터페이스 시그니처가 기준과 일치하는지가 핵심이다.

---

## 체크리스트

### 파일 존재 확인
- [ ] `pyproject.toml` 존재
- [ ] `rag_builder_mcp/__init__.py` 존재
- [ ] `rag_builder_mcp/__main__.py` 존재
- [ ] `rag_builder_mcp/server.py` 존재
- [ ] `rag_builder_mcp/analyzer.py` 존재
- [ ] `rag_builder_mcp/config_builder.py` 존재
- [ ] `rag_builder_mcp/enricher.py` 존재
- [ ] `rag_builder_mcp/generator.py` 존재
- [ ] `tests/test_analyzer.py` 존재
- [ ] `tests/test_config_builder.py` 존재
- [ ] `tests/test_enricher.py` 존재
- [ ] `tests/test_generator.py` 존재

### pyproject.toml 내용 확인
- [ ] `requires-python = ">=3.10"` 명시
- [ ] `mcp>=1.0.0` 의존성 포함
- [ ] `anthropic>=0.40.0` 의존성 포함 (enricher용)
- [ ] `rag-builder-mcp` 스크립트 엔트리포인트 정의
- [ ] `[tool.pytest.ini_options]` testpaths 설정

### 함수 시그니처 확인
실행자가 제출한 코드에서 아래를 직접 확인한다:

```
analyzer.py     : analyze_data_source(sources: list[str]) -> dict[str, Any]
config_builder.py: build_config(analysis: dict[str, Any], overrides: dict[str, Any] | None = None) -> dict[str, Any]
enricher.py     : enrich_chunks(chunks: list[dict], features: list[str], model: str, anthropic_api_key: str) -> tuple[list[dict], list[dict]]
generator.py    : generate_rag_project(analysis, sources, output_dir, project_name, anthropic_model, overrides) -> dict[str, Any]
```
- [ ] 네 함수 모두 위 시그니처와 정확히 일치하는가
- [ ] `enricher.py`에 `RUNTIME_ENRICH_TEMPLATE: str` 상수가 정의되어 있는가
- [ ] `from __future__ import annotations` 각 파일에 포함되어 있는가

### import 구조 확인
- [ ] `server.py`가 analyzer, config_builder, generator를 import 하는가
- [ ] analyzer, config_builder, generator가 server를 import하지 않는가 (역방향 금지)
- [ ] `python -c "from rag_builder_mcp.server import main, server, handle_list_tools, handle_call_tool"` 에러 없이 실행되는가

### MCP server.py 구조 확인
- [ ] 모듈 레벨에 `server = Server("rag-builder")` 인스턴스가 노출되어 있는가
- [ ] `handle_list_tools` async 함수가 모듈 레벨에 노출되어 있는가
- [ ] `handle_call_tool(name, arguments)` async 함수가 모듈 레벨에 노출되어 있는가
- [ ] `main()` async 함수가 모듈 레벨에 노출되어 있는가
- [ ] `handle_list_tools()` 본문이 **완전히 구현**되어 tool 3개를 반환하는가 (NotImplementedError 금지)
- [ ] `main()` 본문이 **완전히 구현**되어 stdio_server를 실행하는가
- [ ] `handle_call_tool()`은 라우팅 분기만 있고, 각 branch가 `NotImplementedError("Phase 4에서 구현")` 형태인가
- [ ] analyzer, config_builder, generator를 import는 했지만 호출은 안 하는가

### 테스트 실행 확인
- [ ] `python -m pytest tests/ -v` 가 4개 더미 테스트 모두 PASSED인가
  - (`test_placeholder` 가 4개 테스트 파일에 하나씩 있어야 함)

### 새 검증 명령어 확인
- [ ] `handle_list_tools` 실행 결과가 정확히 `['analyze_data', 'preview_config', 'build_rag']`인가

### 공통 코드 품질 (CLAUDE_MANAGER.md 공통 항목)
- [ ] 타입 힌트 전부 작성
- [ ] `from __future__ import annotations` 포함
- [ ] 불필요한 추상화 없음

---

## 판정 기준

**승인**: 위 체크리스트 전부 통과
**반려**: 하나라도 미달 — 실패 항목과 수정 방향 명시 후 반려
