# CLAUDE_MANAGER4.md — Phase 4 검증 체크리스트

## 검증 목적
MCP 프로토콜 연결이 올바른지, tool 3종이 실제로 동작하는지 확인한다.
이 단계가 통과되면 MCP 클라이언트(Claude Desktop, Claude Code)에서
실제로 사용할 수 있는 상태가 된다.

---

## 체크리스트

### tool 스키마 확인
실행자가 제출한 `list_tools` 핸들러 코드를 직접 읽고 확인:

- [ ] tool이 정확히 3개인가: `analyze_data`, `preview_config`, `build_rag`
- [ ] `analyze_data` inputSchema에 `sources` (array, required) 있는가
- [ ] `preview_config` inputSchema에 `sources` (required) + `overrides` (optional) 있는가
- [ ] `build_rag` inputSchema에 `sources` (required) + `output_dir`, `project_name`, `anthropic_model`, `overrides` (optional) 있는가
- [ ] 각 tool에 description이 있는가

### call_tool 라우팅 확인
- [ ] `analyze_data` → `analyze_data_source()` 호출하는가
- [ ] `preview_config` → `analyze_data_source()` + `build_config()` 순서로 호출하는가
- [ ] `build_rag` → `analyze_data_source()` + `generate_rag_project()` 순서로 호출하는가
- [ ] 알 수 없는 tool 이름 → `ValueError` 발생하는가

### 반환 형식 확인
- [ ] 모든 반환이 `list[types.TextContent]` 형식인가
- [ ] `analyze_data`: JSON 문자열 반환 (`json.dumps`, `ensure_ascii=False`)
- [ ] `preview_config`: YAML 문자열 반환 (`yaml.dump`, `allow_unicode=True`)
- [ ] `build_rag`: JSON 문자열 반환

### build_rag 기본값 확인
- [ ] `output_dir` 미입력 시 `"./generated_rag"` 사용
- [ ] `project_name` 미입력 시 `"my_rag"` 사용
- [ ] `anthropic_model` 미입력 시 `"claude-sonnet-4-20250514"` 사용
- [ ] `overrides` 미입력 시 `{}` 사용
- [ ] `enrichment` 미입력 시 `None`이 generator로 전달됨

### enrichment 인자 처리 확인
- [ ] `build_rag` tool 스키마에 `enrichment` 속성이 추가되어 있는가
- [ ] `preview_config` tool 스키마에도 `enrichment` 속성이 추가되어 있는가
- [ ] `enrichment.features`가 `enum: ["summary", "contextual_header"]`로 제한되어 있는가
- [ ] `enrichment.when`이 `enum: ["build_time", "runtime", "both"]`로 제한되어 있는가
- [ ] `enrichment.enabled=True`인데 `ANTHROPIC_API_KEY` 환경변수가 없으면 ValueError 발생하는가
- [ ] `enrichment`가 `generate_rag_project`에 인자로 전달되는가

### 실행 확인
실행자가 제출한 두 확인 명령어 결과를 검토:

- [ ] `Tools registered: ['analyze_data', 'preview_config', 'build_rag']` 출력되는가
- [ ] `call_tool('analyze_data', ...)` 결과에서 `case_key: mixed` 출력되는가
- [ ] `retrieval_mode: hybrid` 출력되는가

### 에러 처리 확인
- [ ] `ValueError`를 server 레벨에서 catch해서 삼키지 않는가 (MCP 에러로 전파)
- [ ] 예상치 못한 예외에 `logging.error` 후 재발생하는가

### import 구조 최종 확인
- [ ] server.py가 analyzer, config_builder, generator를 모두 import하는가
- [ ] 반대 방향 import가 없는가

### 전체 테스트 통과
- [ ] `python -m pytest tests/ -v` 전체 PASSED (이전 단계 누적 포함)

### 공통 코드 품질
- [ ] `from __future__ import annotations` 포함
- [ ] 타입 힌트 완전
- [ ] `print()` 없음

---

## 판정 기준

**승인**: 전 항목 통과
**반려**: 하나라도 미달 — 구체적 항목과 수정 방향 명시
