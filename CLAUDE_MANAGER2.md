# CLAUDE_MANAGER2.md — Phase 2 검증 체크리스트

## 검증 목적
analyzer.py가 케이스 판별 로직의 단일 진실 공급원(single source of truth)으로서
올바르게 동작하는지 확인한다.
이후 config_builder와 generator가 이 출력을 신뢰하고 사용하므로
인터페이스 정확성이 특히 중요하다.

---

## 체크리스트

### 테스트 통과 확인
- [ ] `python -m pytest tests/test_analyzer.py -v` 결과에 FAILED/ERROR가 없는가
- [ ] 아래 8개 테스트 함수가 모두 존재하는가 (이름 정확히 일치):
  - `test_case_long_document`
  - `test_case_structured`
  - `test_case_web`
  - `test_case_mixed`
  - `test_inline_json`
  - `test_empty_sources`
  - `test_return_keys`
  - `test_missing_file_warning`
- [ ] 각 테스트가 의미 있는 단언(assert)을 포함하는가 (`assert True` 같은 형식적 테스트 불인정)

### CASE_CONFIGS 내용 확인
실행자가 제출한 `CASE_CONFIGS`를 직접 읽고 확인:

- [ ] 4개 케이스 모두 존재: `long_document`, `structured`, `web`, `mixed`
- [ ] `long_document`: chunk_size=512, overlap=102, embedding=bge-m3, retrieval=dense, use_bm25=False, use_reranker=True
- [ ] `structured`: chunk_size=256, overlap=0, embedding=ko-sroberta, retrieval=dense, use_bm25=False, use_reranker=False
- [ ] `web`: chunk_size=400, overlap=80, embedding=bge-m3, retrieval=hybrid, use_bm25=True, use_reranker=True
- [ ] `mixed`: chunk_size=450, overlap=90, embedding=bge-m3, retrieval=hybrid, use_bm25=True, use_reranker=True
- [ ] 모든 케이스에 `metadata_fields` 키가 있는가

### _classify_source 로직 확인
코드를 읽고 아래 케이스들이 올바르게 처리되는지 확인:
- [ ] `'{"k":"v"}'` → structured (인라인 JSON, '{' 시작)
- [ ] `'[1,2,3]'` → structured (인라인 JSON, '[' 시작)
- [ ] `'https://example.com'` → web
- [ ] `'http://example.com/page'` → web
- [ ] `'report.pdf'` → document
- [ ] `'notes.md'` → document
- [ ] `'data.json'` → structured
- [ ] `'table.csv'` → structured
- [ ] `'unknown.xyz'` → document (기본값)

### 우선순위 검증 (엣지 케이스)
다음 입력을 통해 우선순위가 명세대로 동작하는지 직접 호출하여 확인:
- [ ] `'{"url": "https://example.com"}'` (URL 문자열을 포함한 인라인 JSON) → `structured` 반환
  - (이유: 인라인 JSON 판별이 URL 정규식보다 먼저 적용되어야 함)
- [ ] `'https://api.example.com/data.json'` (URL이지만 .json 확장자) → `web` 반환
  - (이유: URL 정규식이 확장자 판별보다 먼저 적용되어야 함)

### _detect_language_hint 함수 확인
- [ ] `_detect_language_hint` 함수가 analyzer.py에 존재하는가
- [ ] 다음 입력으로 직접 호출 확인:
  ```python
  from rag_builder_mcp.analyzer import _detect_language_hint
  assert _detect_language_hint(["보고서.pdf"]) == "ko"
  assert _detect_language_hint(["report.pdf"]) == "en"
  assert _detect_language_hint(["mix_보고서.pdf", "report.pdf"]) == "ko"
  ```

### analyze_data_source 반환 구조 확인
- [ ] 반환 dict에 8개 키 전부 존재: `detected_types`, `type_counts`, `case_key`, `case_label`, `description`, `language_hint`, `config`, `warnings`
- [ ] `config`가 CASE_CONFIGS의 복사본인가 (원본을 직접 반환하면 안 됨 — 변이 위험)
- [ ] `warnings`가 list 타입인가 (None이면 안 됨)

### 케이스 결정 로직 확인
- [ ] 단일 타입 → 해당 케이스
- [ ] 2가지 이상 타입 혼합 → "mixed"
- [ ] `sources=[]` → ValueError 발생

### 언어 힌트 로직 확인
다음 입력으로 직접 호출하여 확인:
- [ ] 한국어 문자 포함 소스 → `language_hint == "ko"`
  ```python
  assert analyze_data_source(["보고서.pdf"])["language_hint"] == "ko"
  ```
- [ ] `bge-m3`는 한국어여도 교체하지 않는다는 로직이 있는가
  ```python
  r = analyze_data_source(["보고서.pdf"])  # case=long_document, default embedding=bge-m3
  assert r["config"]["embedding_model"] == "BAAI/bge-m3"
  ```

### 안전성
- [ ] 로컬 파일 존재 확인 후 없으면 warnings에 추가하는 로직이 있는가
- [ ] 네트워크 호출이 없는가 (analyzer는 순수 분석만, 실제 파일 내용을 읽지 않음)

### 공통 코드 품질
- [ ] `from __future__ import annotations` 포함
- [ ] 함수 docstring 있음
- [ ] 타입 힌트 완전
- [ ] `print()` 없음 (logging 또는 아무것도 없음)
- [ ] 매직 넘버 없음

---

## 판정 기준

**승인**: 전 항목 통과
**반려**: 하나라도 미달 — 구체적 항목과 수정 방향 명시
