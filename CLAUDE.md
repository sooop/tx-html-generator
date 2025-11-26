# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

TracX Logis HTML Generator - TracX Logis 브랜드 테마가 적용된 HTML 문서(공지사항, 이메일 템플릿)를 자동으로 생성하는 Python 기반 도구입니다.

## Core Architecture

이 프로젝트는 3단계 파이프라인으로 구성됩니다:

1. **tx_markdown_parser.py**: 커스텀 마크업을 HTML로 파싱 (테이블, 콜아웃, 버튼, 변수 등)
2. **tx_html_builder.py**: 파싱된 HTML을 템플릿과 결합하여 완전한 HTML 문서 생성
3. **tx_generate.py**: 위 두 스크립트를 오케스트레이션하는 통합 실행 스크립트

## Key Commands

### 콘텐츠만 생성 (헤더/푸터 제외)
```bash
/c/Python/Python314/python.exe scripts/tx_markdown_parser.py input.md output.html
```

### 완전한 HTML 문서 생성 (템플릿 포함)
```bash
/c/Python/Python314/python.exe scripts/tx_generate.py input.md output.html --title "문서제목" --template-dir tx-html-generator/assets
```

### 개발 시 테스트
```bash
# 마크업 파싱 테스트
/c/Python/Python314/python.exe scripts/tx_markdown_parser.py references/example.md test_output.html -v

# 전체 파이프라인 테스트
/c/Python/Python314/python.exe scripts/tx_generate.py references/example.md test_output.html --title "테스트" --template-dir tx-html-generator/assets -v
```

## Markup Syntax

**핵심 마크업 요소**:

- **변수**: `|!#-변수명|` (또는 `{변수명}` 자동 변환)
- **테이블**:
  - 가로형: `[표: 가로형]` - 파이프 `|` 구분자
  - 세로형: `[표: 세로형]` - **콜론 `:` 권장** (파이프도 지원)
- **콜아웃**: `[정보: 제목]`, `[경고: 제목]`, `[강조: 제목]`
- **버튼**: `[버튼, 레이블, URL, 스타일]` (스타일 생략 시 자동 결정)

**중요한 변환 규칙**:
- 세로형 테이블: 콜론(`:`)이 기본 구분자 (직관적), 값에 콜론 포함 시 파이프(`|`) 사용
- 빈 줄 없이 개행만으로 연결된 버튼들은 하나의 `<p class="btn-group">`으로 그룹화
- 버튼 스타일 미지정 시 레이블 키워드로 자동 결정(primary, secondary, warn, outline)

상세 문법은 `tx-html-generator/references/MARKUP_SYNTAX.md` 참조

## Project Structure

```
tx-html-generator/
├── scripts/
│   ├── tx_generate.py          # 통합 실행 스크립트 (메인 진입점)
│   ├── tx_markdown_parser.py   # 마크업 파서 (핵심 변환 로직)
│   └── tx_html_builder.py      # 템플릿 빌더 (최종 HTML 조립)
├── assets/
│   ├── template_base.html      # HTML 템플릿
│   ├── template.css            # TracX Logis 브랜드 스타일
│   ├── logo_tx.png             # 로고 (Base64로 인코딩됨)
│   └── header.html             # 헤더 템플릿
├── references/
│   ├── MARKUP_SYNTAX.md        # 마크업 문법 전체 명세
│   └── example.md              # 마크업 예제
└── SKILL.md                    # AI 에이전트용 작업 가이드
```

## Development Notes

### Python 실행 환경
- **Python 경로**: `/c/Python/Python314/python.exe` 사용 필수
- **패키지 설치**: `uv pip install --system <package>` 사용
- **파일 인코딩**: 모든 파일 읽기/쓰기 시 `encoding='utf-8'` 명시

### 파싱 로직 핵심
- `BaseMarkdownParser`: 표준 마크다운 문법 처리 (제목, 목록, 인용, 인라인)
- `CustomComponentParser`: TracX Logis 전용 컴포넌트 (테이블, 콜아웃, 버튼)
- `TracXMarkdownParser`: 메인 파서 (블록 단위 파싱, 연속 버튼 래핑)

### 템플릿 시스템
- 로고는 Base64로 인코딩되어 HTML에 임베드됩니다
- `{{title}}`, `{{styles}}`, `{{logo_base64}}`, `{{content}}` 플레이스홀더 사용
- 헤더 플레이스홀더(`<!--HEADER_PLACEHOLDER-->`)로 선택적 헤더 삽입 제어

## Important Constraints

1. **의존성 없음**: 표준 라이브러리만 사용 (외부 패키지 설치 불필요)
2. **콘텐츠 vs 완전한 HTML**: 사용자가 "완전한 HTML", "전체 HTML", "독립 실행 가능한"이라고 요청하면 `tx_generate.py` 사용, 그 외는 `tx_markdown_parser.py`만 사용
3. **마크업 승인 프로세스**: 사용자가 간단한 텍스트만 제공하면, 마크업 초안을 작성해 **승인을 받은 후** HTML 변환 진행
4. **파이프 구분자 우선**: 테이블 셀에 콤마가 포함될 수 있으므로 파이프(`|`)를 구분자로 사용

## Testing Tips

- 예제 파일(`references/example.md`)로 빠른 테스트 가능
- `--verbose` 플래그로 각 단계별 상세 출력 확인
- 통계 정보(테이블 수, 버튼 수 등)가 자동으로 출력됨
