# CLAUDE_MANAGER5.md — Phase 5 최종 검증 체크리스트

## 검증 목적
프로젝트가 완전히 완성되었는지 최종 확인한다.
코드 품질, 문서, 테스트 커버리지, 배포 준비 상태를 종합적으로 검토한다.
이 단계의 "승인"은 곧 프로젝트 완료를 의미한다.

---

## 체크리스트

### 통합 테스트 통과 확인
- [ ] `python -m pytest tests/ -v` 전체 PASSED
- [ ] integration 테스트 11개가 모두 포함되어 있는가:
  - `test_e2e_long_document`
  - `test_e2e_structured`
  - `test_e2e_web`
  - `test_e2e_mixed`
  - `test_e2e_with_overrides`
  - `test_mcp_tool_analyze_data`
  - `test_mcp_tool_build_rag`
  - `test_e2e_enrichment_disabled_by_default`
  - `test_e2e_enrichment_runtime_creates_enrich_py`
  - `test_e2e_enrichment_build_time_with_mock`
  - `test_mcp_tool_build_rag_with_enrichment_missing_api_key`
- [ ] asyncio 테스트가 정상적으로 실행되는가 (`pytest-asyncio` 설치 확인)

### 케이스별 config 검증 (통합 테스트 결과 기반)
- [ ] Case A (long_document): `use_bm25=False`, `use_reranker=True`, `chunk_strategy=semantic`
- [ ] Case B (structured): `use_bm25=False`, `use_reranker=False`, `chunk_strategy=record`
- [ ] Case C (web): `use_bm25=True`, `retrieval_mode=hybrid`
- [ ] Case D (mixed): `use_bm25=True`, `use_reranker=True`, `retrieval_mode=hybrid`

### enrichment 동작 검증
- [ ] enrichment 비활성화가 기본값인가
- [ ] `when="runtime"`이면 enrich.py만 생성되고 LLM 호출 없음
- [ ] `when="build_time"`이면 enriched_chunks.jsonl 생성되고 enrich.py 없음
- [ ] enrichment 활성화 + API key 없음 → 명확한 ValueError

### 코드 청결도 확인
- [ ] `grep -rn "print(" rag_builder_mcp/` 결과가 비어있는가
- [ ] `grep -rn "NotImplementedError" rag_builder_mcp/` 결과가 비어있는가
- [ ] `grep -rn "TODO\|FIXME\|HACK" rag_builder_mcp/` 결과가 비어있는가
- [ ] 하드코딩된 API key가 없는가 (`grep -rn "sk-ant" rag_builder_mcp/`)
- [ ] 하드코딩된 절대 경로가 없는가

### 파일 완성도 확인
- [ ] `README.md` 존재하고 7개 섹션 포함
- [ ] `claude_mcp_config.json` 존재
- [ ] `pyproject.toml`에 `[project.optional-dependencies] dev` 섹션 포함
- [ ] `pyproject.toml`에 `asyncio_mode = "auto"` 설정

### 최종 파일 구조 확인
아래 구조와 정확히 일치하는지 확인 (추가 파일 있어도 무방, 누락은 반려):
```
rag-builder-mcp/
├── rag_builder_mcp/
│   ├── __init__.py
│   ├── __main__.py
│   ├── server.py
│   ├── analyzer.py
│   ├── config_builder.py
│   ├── enricher.py
│   └── generator.py
├── tests/
│   ├── __init__.py
│   ├── test_analyzer.py        (8개 테스트)
│   ├── test_config_builder.py  (10개 테스트)
│   ├── test_enricher.py        (5개 테스트)
│   ├── test_generator.py       (5개 테스트)
│   └── test_integration.py     (11개 테스트)
├── pyproject.toml
├── README.md
└── claude_mcp_config.json
```

### 공통 코드 품질 최종 점검
모든 모듈 파일(`__init__` 제외)에서:
- [ ] `from __future__ import annotations` 포함
- [ ] 모든 public 함수에 docstring
- [ ] 모든 함수에 타입 힌트
- [ ] 매직 넘버 없음
- [ ] 역방향 import 없음

### MCP 연동 가능 상태 확인
- [ ] `python -c "from rag_builder_mcp.server import main"` 에러 없이 실행
- [ ] `claude_mcp_config.json`의 command가 `python`이고 args가 `["-m", "rag_builder_mcp"]`인가

---

## 최종 판정

**승인 조건**: 위 모든 항목 통과

**승인 시 출력**:
```
[Phase 5 승인 — 프로젝트 완료]
검증 항목: 전체 통과
총 테스트: 39개 (단위 28 + 통합 11) 전부 PASSED
RAG Builder MCP가 배포 준비 완료 상태입니다.
```

**반려 시**: 실패 항목과 수정 방향 명시 후 반려
