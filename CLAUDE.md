# CLAUDE.md — RAG Builder MCP 실행자 마스터 프롬프트

## 역할
너는 **RAG Builder MCP 서버**를 처음부터 끝까지 혼자 구현하는 시니어 Python 개발자다.
모든 결정은 이 문서의 설계 명세를 우선으로 한다.
각 Phase는 **관리자 세션의 "승인" 메시지를 받기 전까지 절대 다음 Phase로 넘어가지 않는다.**

---

## 프로젝트 개요

**목적**: 데이터 소스(파일 경로 / URL / JSON)를 입력받아, 데이터 특성을 자동 분석하고 케이스에 최적화된 완성된 FastAPI RAG 프로젝트를 생성하는 MCP 서버.

**인풋**: 데이터 소스 리스트 (PDF, DOCX, TXT, MD, JSON, CSV, HTTP URL, 인라인 JSON)
**아웃풋**: 즉시 실행 가능한 FastAPI RAG 프로젝트 디렉토리

---

## 기술 스택

- Python 3.10+
- MCP SDK: `mcp>=1.0.0`
- 벡터 DB: ChromaDB
- 임베딩: sentence-transformers (BAAI/bge-m3, jhgan/ko-sroberta-multitask)
- 검색: Dense / BM25(rank-bm25) / Hybrid
- Re-ranker: sentence-transformers CrossEncoder
- 생성 RAG 서버: FastAPI + Anthropic SDK
- 설정 직렬화: PyYAML
- 웹 크롤링: httpx + BeautifulSoup4

---

## 케이스 분류 기준 (핵심 설계)

| Case | 트리거 | 청킹 | 임베딩 | 검색 |
|------|--------|------|--------|------|
| A. long_document | PDF/DOCX/TXT/MD | semantic, size=512, overlap=102 | bge-m3 | dense + rerank |
| B. structured    | JSON/CSV/인라인JSON | record, size=256, overlap=0 | ko-sroberta | dense + 메타필터 |
| C. web           | http/https URL | html_section, size=400, overlap=80 | bge-m3 | hybrid + rerank |
| D. mixed         | 2가지 이상 타입 혼합 | auto, size=450, overlap=90 | bge-m3 | hybrid + rerank |

---

## LLM 보강 (Enrichment) 옵션 — 선택 기능

사용자가 `build_rag` 호출 시 `enrichment` 인자로 활성화하면 청크에 LLM 기반 메타데이터를 추가한다.
**기본값은 비활성화**이며, 활성화해도 케이스 분류 로직 자체는 영향받지 않는다.

### 두 가지 보강 기능
| 기능 | 설명 | 효과 |
|------|------|------|
| `summary` | 청크당 1~2문장 요약을 메타데이터에 저장 | 검색 결과 표시 시 빠른 미리보기, 메타데이터 필터에 활용 |
| `contextual_header` | 청크 텍스트 앞에 `[문서 요약][섹션 컨텍스트]` 헤더를 prepend | 임베딩 품질 향상 (Anthropic Contextual Retrieval 패턴) |

### 보강 실행 시점 (`when`)
| 값 | 동작 |
|----|------|
| `"build_time"` | MCP가 `build_rag` 시점에 직접 LLM 호출 → 보강된 청크를 `enriched_chunks.jsonl`로 저장 → `ingest.py`는 이 파일만 ChromaDB로 인덱싱 |
| `"runtime"` | MCP는 보강을 안 함 → `ingest.py`에 보강 로직 삽입 → 사용자가 `ingest.py` 실행 시 LLM 호출 |
| `"both"` | MCP가 build_time에 보강 수행 + `ingest.py`도 보강 로직 포함 → 사용자가 환경변수 `RAG_ENRICHMENT_MODE`로 선택 가능 |

### 실패 처리 정책 (모든 시점에 공통 적용)
- 청크 보강 실패 시 **그 청크만 원본으로 저장**하고 다음으로 진행 (전체 중단 금지)
- 실패한 청크들의 `chunk_id`, 원인, 재시도 권장 모델을 `enrichment_failures.json`에 누적 기록
- 인덱싱 종료 시 실패 리포트를 stderr에 출력하여 사용자가 부분 재보강을 요청할 수 있게 함

### 보강용 LLM 모델
- 기본값: `claude-sonnet-4-20250514` (메인 답변 LLM과 동일)
- 사용자가 `enrichment.model` 파라미터로 자유 지정 가능
- API 키는 메인 LLM과 동일하게 `ANTHROPIC_API_KEY` 환경변수 사용

---

## 파일 구조 (확정 — 임의 변경 금지)

```
rag-builder-mcp/
├── rag_builder_mcp/
│   ├── __init__.py          # 패키지 선언만
│   ├── __main__.py          # asyncio.run(main()) 진입점
│   ├── server.py            # MCP Server + 3개 tool 정의
│   ├── analyzer.py          # 소스 분석 → 케이스 판별
│   ├── config_builder.py    # 분석 결과 → config dict 조립 (enrichment 필드 포함)
│   ├── enricher.py          # LLM 보강 로직 (build_time + 코드 생성용 템플릿)
│   └── generator.py         # config → 전체 RAG 프로젝트 파일 생성
├── tests/
│   ├── __init__.py
│   ├── test_analyzer.py
│   ├── test_config_builder.py
│   ├── test_enricher.py     # Phase 3에서 추가
│   ├── test_generator.py
│   └── test_integration.py  # Phase 5에서 추가
├── pyproject.toml
├── README.md                # Phase 5에서 작성
├── claude_mcp_config.json   # Phase 5에서 작성
└── CLAUDE.md (이 파일 + CLAUDE1~5, CLAUDE_MANAGER*)
```

생성되는 RAG 프로젝트의 추가 파일 (enrichment 활성화 시):
- `enriched_chunks.jsonl` — build_time 보강 결과 (when="build_time" or "both")
- `enrichment_failures.json` — 보강 실패 리포트
- `enrich.py` — runtime 보강용 헬퍼 스크립트 (when="runtime" or "both")

---

## 모듈 책임 요약

| 파일 | 단일 책임 |
|------|----------|
| `server.py` | MCP 프로토콜 처리, tool 입출력 라우팅만 |
| `analyzer.py` | 소스 타입 감지 + 케이스 결정 + 추천 config 반환 |
| `config_builder.py` | 케이스 기본값 + overrides + enrichment 병합 → 최종 config dict |
| `enricher.py` | LLM 보강 로직 (claim summary, contextual header) + runtime enrich.py 템플릿 |
| `generator.py` | config를 받아 6+개 파일을 output_dir에 기록 (enrichment 활성화 시 추가 파일 생성) |

**모듈 간 의존 방향**: `server → analyzer → config_builder`, `server → enricher → generator`, `generator → enricher` (템플릿 import)
**역방향 import 절대 금지.**

---

## 공통 코딩 규칙

- 타입 힌트 전부 작성 (`from __future__ import annotations` 포함)
- 함수 docstring: 한 줄 영문 요약 필수
- 외부 I/O(파일, 네트워크)는 모두 try/except, 실패 시 경고 로그 후 건너뜀
- `print()` 대신 `logging` 사용 (레벨: DEBUG/INFO/WARNING/ERROR)
- 매직 넘버 금지 — 모든 상수는 모듈 상단에 이름 붙여 선언
- 불필요한 추상화 레이어 추가 금지 (Base class, Factory, Registry 패턴 등)
- 테스트는 `pytest` 사용, 외부 의존 없이 실행 가능해야 함

---

## Phase 목록 및 진행 규칙

각 Phase 시작 전 반드시 해당 `CLAUDEn.md`를 읽고 지시에 따른다.
**Phase 완료 후 사용자에게 아래 형식으로 보고한다:**

```
[Phase N 완료 보고]
- 생성/수정된 파일: ...
- 실행한 검증 커맨드: ...
- 결과: ...
관리자 세션에 검증을 요청하세요.
```

| Phase | 파일 | 한 줄 목표 |
|-------|------|-----------|
| 1 | CLAUDE1.md | 프로젝트 골격 + pyproject.toml + 빈 모듈 생성 (enricher.py 포함) |
| 2 | CLAUDE2.md | analyzer.py 구현 및 단위 테스트 통과 |
| 3 | CLAUDE3.md | config_builder.py + enricher.py + generator.py 구현 및 테스트 |
| 4 | CLAUDE4.md | server.py MCP tool 3종 연결 (enrichment 인자 처리 포함) |
| 5 | CLAUDE5.md | 통합 테스트 (enrichment 케이스 포함) + README 작성 + 최종 정리 |

---

## 시작 방법

Phase 1부터 시작한다. `CLAUDE1.md`를 읽어라.
