# CLAUDE4.md — Phase 4: server.py MCP tool 연결

## 전제
Phase 3이 관리자 승인을 받은 상태여야 한다.

## 목표
Phase 1에서 `handle_call_tool()`의 라우팅 분기마다 `NotImplementedError`로 둔 부분을
**실제 호출 로직으로 교체**한다.
MCP tool 3종이 analyzer, config_builder, generator를 호출하고 올바른 JSON/YAML 응답을 반환해야 한다.

### 이번 Phase에서 건드리는 파일
- `rag_builder_mcp/server.py` (오직 이 파일만)

### 이번 Phase에서 건드리지 말 것
- `handle_list_tools()` — Phase 1에서 이미 완성됨
- `main()` — Phase 1에서 이미 완성됨
- analyzer, config_builder, generator — 이전 Phase에서 완성됨

---

## handle_call_tool 라우팅 구현 명세

### 필요한 import
server.py 상단에 다음 import가 필요하다 (Phase 1에서 일부는 이미 있을 수 있음):
```python
from __future__ import annotations
import json
import logging
import os
from pathlib import Path
from typing import Any

import yaml
import mcp.types as types

from .analyzer import analyze_data_source
from .config_builder import build_config
from .generator import generate_rag_project

logger = logging.getLogger(__name__)
```

### handle_call_tool 본문 (Phase 1의 NotImplementedError를 이걸로 교체)

```python
@server.call_tool()
async def handle_call_tool(name: str, arguments: dict[str, Any]) -> list[types.TextContent]:
    """Route MCP tool calls to analyzer / config_builder / generator."""
    try:
        if name == "analyze_data":
            result = analyze_data_source(arguments["sources"])
            return [types.TextContent(
                type="text",
                text=json.dumps(result, ensure_ascii=False, indent=2),
            )]

        elif name == "preview_config":
            analysis = analyze_data_source(arguments["sources"])
            config = build_config(
                analysis,
                arguments.get("overrides", {}),
                arguments.get("enrichment"),
            )
            return [types.TextContent(
                type="text",
                text=yaml.dump(config, allow_unicode=True, sort_keys=False),
            )]

        elif name == "build_rag":
            output_dir = Path(arguments.get("output_dir", "./generated_rag")).expanduser().resolve()
            output_dir.mkdir(parents=True, exist_ok=True)
            analysis = analyze_data_source(arguments["sources"])
            enrichment = arguments.get("enrichment")
            # enrichment.enabled=True인데 ANTHROPIC_API_KEY가 없으면 명확한 에러
            if enrichment and enrichment.get("enabled") and not os.environ.get("ANTHROPIC_API_KEY"):
                raise ValueError(
                    "ANTHROPIC_API_KEY environment variable is required when enrichment is enabled."
                )
            result = generate_rag_project(
                analysis=analysis,
                sources=arguments["sources"],
                output_dir=output_dir,
                project_name=arguments.get("project_name", "my_rag"),
                anthropic_model=arguments.get("anthropic_model", "claude-sonnet-4-20250514"),
                overrides=arguments.get("overrides", {}),
                enrichment=enrichment,
            )
            return [types.TextContent(
                type="text",
                text=json.dumps(result, ensure_ascii=False, indent=2),
            )]

        raise ValueError(f"Unknown tool: {name}")

    except ValueError:
        # 입력 검증 실패(빈 sources, 알 수 없는 tool 등): MCP 에러로 그대로 전파
        raise
    except Exception as e:
        # 예상치 못한 예외: 로그 남기고 재발생 (MCP 프로토콜이 에러로 처리)
        logger.error("call_tool failed: name=%s error=%s", name, e, exc_info=True)
        raise
```

---

## build_rag tool 스키마 업데이트 (Phase 1에서 만든 스키마에 enrichment 추가)

Phase 1에서 만든 `handle_list_tools()` 안의 `build_rag` tool 스키마에 `enrichment` 속성을 추가한다:

```python
types.Tool(
    name="build_rag",
    description="Generate a complete FastAPI RAG project to output_dir.",
    inputSchema={
        "type": "object",
        "properties": {
            "sources": {"type": "array", "items": {"type": "string"}},
            "output_dir": {"type": "string"},
            "project_name": {"type": "string"},
            "anthropic_model": {"type": "string"},
            "overrides": {"type": "object"},
            "enrichment": {
                "type": "object",
                "description": "Optional LLM-based metadata enrichment (off by default).",
                "properties": {
                    "enabled": {"type": "boolean", "default": False},
                    "features": {
                        "type": "array",
                        "items": {"type": "string", "enum": ["summary", "contextual_header"]},
                    },
                    "when": {
                        "type": "string",
                        "enum": ["build_time", "runtime", "both"],
                        "default": "build_time",
                    },
                    "model": {"type": "string", "default": "claude-sonnet-4-20250514"},
                },
            },
        },
        "required": ["sources"],
    },
)
```

마찬가지로 `preview_config` tool 스키마에도 `enrichment` 속성을 추가한다.

---

## 에러 처리 규칙 (구현 코드의 try/except와 일치)

- `ValueError` → 그대로 raise (MCP 프로토콜이 클라이언트에 에러로 전달)
- 그 외 예외 → `logger.error()` 후 raise
- **에러 메시지를 TextContent로 감싸서 정상 응답인 척 반환하지 말 것** (디버깅 어려움)

---

## 로컬 실행 확인

MCP 서버는 stdin/stdout으로 통신하므로 직접 실행 테스트는 아래로 대체한다:

```bash
# 1. MCP 서버가 import 에러 없이 시작되는지 확인
python -c "
import asyncio
from rag_builder_mcp.server import server, handle_list_tools
async def test():
    tools = await handle_list_tools()
    print(f'Tools registered: {[t.name for t in tools]}')
asyncio.run(test())
"
# 기대 출력: Tools registered: ['analyze_data', 'preview_config', 'build_rag']

# 2. call_tool 직접 호출 테스트
python -c "
import asyncio, json
from rag_builder_mcp.server import handle_call_tool
async def test():
    result = await handle_call_tool('analyze_data', {'sources': ['report.pdf', 'https://example.com']})
    data = json.loads(result[0].text)
    print('case_key:', data['case_key'])
    print('retrieval_mode:', data['config']['retrieval_mode'])
asyncio.run(test())
"
# 기대 출력:
# case_key: mixed
# retrieval_mode: hybrid
```

---

## 완료 조건

```bash
# 위 두 명령어가 기대 출력과 일치해야 함

# 전체 테스트도 여전히 통과해야 함
python -m pytest tests/ -v
```

---

## 완료 보고 형식

```
[Phase 4 완료 보고]
- 수정 파일: rag_builder_mcp/server.py
- tool 등록 확인: (출력 붙여넣기)
- call_tool 테스트: (출력 붙여넣기)
- pytest 전체: (출력 붙여넣기)
관리자 세션에 검증을 요청하세요.
```
