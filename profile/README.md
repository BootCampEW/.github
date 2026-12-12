<div align="center">

<img src="https://raw.githubusercontent.com/BootCampEW/.github/main/profile/assets/banner.svg" alt="BootCampEW · Infection QA" width="100%" />

# Infection QA
### 법정감염병 관리지침 검색 · 정보 안내 서비스

**2026-2 국립부경대학교 AI 부트캠프 · BootCampEW**

**[서비스 열기 · Visit Website](https://outboard-retrieval-aqueduct.ngrok-free.dev/)**

`React` · `FastAPI` · `MongoDB` · `GridFS` · `PyMuPDF` · `Jina Embeddings` · `Gemini`

[프로젝트 소개](#프로젝트-소개) · [개발 단계](#개발-단계-1차--2차) · [주요 기능](#주요-기능) · [시스템 아키텍처](#시스템-아키텍처) · [코드 구조](#코드-구조) · [기술 스택](#기술-스택) · [팀 구성](#팀-구성) · [저장소와 문서](#저장소와-문서)

</div>

## 프로젝트 소개

**본 프로젝트는 [부산광역시 감염병관리지원단](https://www.busancidc.or.kr/)의 의뢰를 받아 제작되었습니다.**

**Infection QA**는 질병관리청 법정감염병 관리지침을 **MongoDB 파일 저장소(GridFS·컬렉션·버전별 파일 번들)**로 관리하고, 사용자의 질문에 대해 **현행 지침 원문 그대로의 기준과 페이지 근거(`#page-N`)**를 안내하는 웹 서비스입니다. 다단계 한국어 법정감염병 검색과 선택적 Jina 임베딩 RRF 보조, 페이지 원문 확장을 결합해 정확한 근거 조회·SSE 스트리밍 응답·관리자 지침 개정을 지원합니다.

> 감염병 관리지침 내용을 조회·안내하는 참고 서비스입니다. 환자 개인에 대한 임상 진단·감별·처방이나 의료진의 의학적 판단을 대신하지 않습니다. 질문에는 개인을 식별할 수 있는 정보를 입력하지 마세요.

## 개발 단계 (1차 · 2차)

프로젝트는 **1차 발표(2026.10.24)**를 기준으로 두 단계로 나뉩니다. 1차는 증상 입력 기반 안내 챗봇을 만든 단계, 2차는 같은 질문에 답이 달라지는 오류를 확인한 뒤 **현행 지침 원문과 근거 페이지 확인 중심**으로 서비스를 다시 설계한 단계입니다.

| 구분 | 1차 개발 (~2026.10.24 발표) | 2차 개발 (발표 이후 ~ 현재) |
| :--- | :--- | :--- |
| **목표** | 증상 입력 → 분류·감별·문진·검사 제안 등 임상 지원형 챗봇 | 현행 법정감염병 관리지침 검색과 **근거 원문(`#page-N`) 확인** 중심 서비스 |
| **검색·저장** | Qdrant 벡터 DB + Jina 임베딩, 최근 1~2년 연도 메타데이터 필터 | 버전별 파일 번들(`mongodb_files`) + 다단계 한국어 검색, 현행 버전(`current_version_id`) 기준 검색 (MongoDB·GridFS는 선택 구성) |
| **답변 생성** | triage 규칙 선행 응답 후 Gemini | Gemini가 검색된 현행 지침 원문 근거 안에서만 답변, 근거가 없으면 확인 불가 안내 |
| **지침 관리** | 파일 업로드 중심 | 신규 등록·개정 구분, 원본·변환 HTML 버전별 보관, **적재가 모두 성공한 경우에만 현행본 전환** |
| **원문 제공** | 출처의 원문·페이지 연결 부족 | 문서·버전·페이지 식별자와 함께 원문 HTML 새 탭 열람, 한컴 HTML은 서식(CSS)을 그대로 보존, 원본(PDF·HWP·HWPX) 해시 검증 보존 |
| **화면** | 응급도·법정 등급·감별·문진 카드, 증상 태그 | 근거 문서·버전·페이지·원문 보기 중심, 스트리밍 실패·근거 없음 상태 구분, 관리자 신규·개정·이력 화면 |
| **검증·배포** | 기능 시연, 공개 임베딩 벤치마크 | QA 100문항 평가셋, 원시 지침 대조, Ubuntu 24.04 Docker 이미지 배포, 업로드 최대 500MB |

## 서비스 이용

**[https://outboard-retrieval-aqueduct.ngrok-free.dev/](https://outboard-retrieval-aqueduct.ngrok-free.dev/)**

처음 접속할 때 ngrok 안내 화면이 나타나면 **Visit Site**를 선택하면 됩니다. ngrok 터널과 서비스가 실행 중일 때 이용할 수 있습니다.

## 주요 기능

| 기능 | 구현 내용 |
| :--- | :--- |
| **현행 지침 원문 기반 안내** | 다단계 검색(법정감염병 명칭·급수·토큰/BM25·표 우선)과 선택적 Jina 임베딩 RRF 보조, 페이지 원문(`guideline_pages`) 확장을 결합해 Gemini가 지침 원문 기준으로 답변 생성 |
| **페이지 단위 원문 HTML 근거 확인** | 답변마다 문서명·버전·근거 페이지(`#page-N`) 출처를 제공하고, GridFS 및 파일 번들에서 서빙되는 페이지 보존 HTML을 새 탭에서 열람 |
| **실시간 스트리밍 · 대화 문맥 관리** | SSE(`/api/query/stream`)로 답변과 검증된 출처를 실시간 전달하며, 대화 저장소(SQLite, MongoDB 연결 시 `conversations` 컬렉션, 24시간 보관)로 세션 대화 문맥 유지 및 초기화 지원 |
| **관리자 지침 등록 · 원자적 개정 (`/admin`)** | 관리자 인증 후 PDF·HWP·HWPX·HTML·TXT·MD 파일(최대 500MB)을 검증·파싱(PyMuPDF 등)·HTML 변환·청킹해 저장하고, 적재가 모두 성공한 경우에만 현행 버전(`current_version_id`)을 전환하며 실패 시 기존 현행본 유지 |
| **원시 자료 파일화 · 동기화 및 설정 관리** | 원시 지침 ZIP을 버전별 파일 번들로 빌드·동기화(`POST /api/admin/sync-files` 및 CLI)하며, 허용된 Gemini 모델·`temperature` 설정과 개정 이력을 MongoDB(`system_settings`, `guideline_versions`)로 관리 |

답변 생성 시에는 공식 감염병 명칭·법정 급수·신고기한·격리 기준·법적 근거 조항을 지침 원문에 적힌 그대로 인용하도록 제한하며, 근거가 부족한 항목은 임의로 추측하지 않고 확인 불가로 안내합니다.

## 시스템 아키텍처

### 1차 구조 (증상 기반 챗봇, ~2026.10.24)

React 화면에서 증상을 입력하면 FastAPI가 규칙 기반 triage로 먼저 응답하고, Qdrant에서 검색한 지침 문단을 근거로 Gemini가 답변합니다.

```mermaid
flowchart TB
    Web1["React (증상 입력 · 분류 카드)"] <-->|"HTTP"| API1["FastAPI (질의 · 관리자 API)"]
    API1 --> Triage["triage 규칙 응답<br/>(응급도 · 법정 등급)"]
    API1 <-->|"세션 대화"| SQL1[("SQLite")]
    API1 <-->|"질문 임베딩 검색<br/>(최근 1~2년 필터)"| Qdrant[("Qdrant 벡터 DB")]
    Qdrant --- Jina1["Jina Embeddings"]
    API1 -->|"질문 · 검색 문단"| Gemini1["Gemini API"]
```

### 2차 구조 (현행 지침 근거 중심, 발표 이후 ~ 현재)

아래는 **현재 저장소 코드(`backend`·`frontend`)에서 확인한 구성 요소와 데이터 흐름**입니다.

**1. 질문·답변 및 원문 확인 구조**

```mermaid
flowchart TB
    Web["React (사용자 화면)"] <-->|"HTTP 요청 · SSE 응답"| API["FastAPI (질의 · 원문 API)"]
    API <-->|"최근 대화 (24시간 TTL)"| Chat[("대화 저장소<br/>SQLite · MongoDB 연결 시 conversations")]
    API --> Search["지침 검색 · 프롬프트 엔진<br/>(한국어 엔티티 · 원문 페이지 확장)"]
    Search <-->|"현행 지침 · 페이지 · 청크"| Mongo[("지침 저장소<br/>파일 번들 · 선택: MongoDB 컬렉션")]
    Search <-->|"질문 임베딩 (선택 RRF 보조)"| Jina["Jina Embeddings"]
    Search -->|"질문 · 대화 · 원문 페이지 근거"| Gemini["Gemini API<br/>(원문 기반 답변 생성)"]
    Gemini -->|"답변 청크"| API
    Web <-->|"원문 보기 (#page-N)"| API
    API <-->|"원문 HTML · 이미지 자산"| Files[("파일 번들 (index.html · 원본 · 이미지)<br/>선택: MongoDB GridFS")]
```

질문이 들어오면 FastAPI가 세션 대화 이력을 조회한 뒤 지침 저장소(파일 번들, MongoDB 연결 시 컬렉션)에서 현행 지침 청크·페이지를 검색하고(선택적으로 Jina 임베딩 RRF 융합 포함), 실제 원문 HTML의 `#page-N` 앵커를 검증한 근거만 Gemini API에 전달합니다. 사용자가 답변의 `원문 보기`를 선택하면 파일 번들(또는 MongoDB GridFS)에서 페이지 보존 HTML을 제공합니다.

**2. 관리자 지침 등록·개정 및 동기화 순서**

```mermaid
flowchart TB
    Admin["React · 관리자 화면 (/admin)"]
    Upload["FastAPI · 관리자 인증 및 보안 검증<br/>(최대 500MB · PDF/HWP/HWPX/HTML/TXT/MD)"]
    Parse["문서 파싱 · HTML 변환 · 청킹<br/>(PyMuPDF · HWPX · HTML)"]
    Embed["선택적 Jina 임베딩 생성"]
    Store[("MongoDB GridFS · 컬렉션 · 파일 번들<br/>(원본 · index.html · pages · chunks)")]
    Switch["원자적 현행본 전환<br/>(성공 시 current_version_id 갱신 · 실패 시 기존본 유지)"]

    Admin -->|"신규 등록 / 기존 지침 개정"| Upload
    Upload --> Parse
    Parse --> Embed
    Embed --> Store
    Store --> Switch
```

대량 원시 지침 파일 번들을 동기화할 때도 관리자 화면의 동기화 버튼(`/api/admin/sync-files`) 또는 동기화 CLI가 동일한 MongoDB GridFS·컬렉션 구조로 적재합니다. 관리자 모델·`temperature` 설정과 버전 상태 역시 MongoDB(`system_settings`, `guideline_versions`)에서 관리합니다.

**질문 처리:** 질문과 최근 대화 조회 → 현행 버전 기준 다단계 검색(선택적 Jina RRF) 및 페이지 확장 → `#page-N` 원문 앵커 검증 → 원문 기반 프롬프트 구성 → Gemini 답변 SSE 전달 → 완료된 대화 저장.

**지침 반영:** 관리자 인증 → 업로드 파일 보안 검증 → 파싱·HTML 변환·청킹 → 선택적 Jina 임베딩 → GridFS·컬렉션·파일 번들 저장 → 모든 단계 성공 시 현행 버전 원자적 전환(실패 시 기존본 보존).

**3. 지침 파일 번들 구조 (`mongodb_files/`)**

```text
mongodb_files/
├─ catalog.json                      # 현행 지침 카탈로그 (지침 ID · 현행 버전)
├─ guidelines/<지침ID>/
│  ├─ guideline.json
│  └─ versions/<버전ID>/
│     ├─ index.html                  # 페이지별 #page-N 앵커가 있는 근거 원문
│     ├─ original.pdf | assets/sources/   # 원본 또는 한컴 HTML·CSS 원형
│     ├─ pages.jsonl · chunks.jsonl  # 검색용 페이지·청크 (is_current 표시)
│     ├─ version.json                # 버전 상태 · 원본 SHA-256
│     └─ assets/                     # 쪽 이미지(WebP 무손실) · 그림
├─ raw/                              # 원시 지침 ZIP 원본을 그대로 보존
└─ original-views/                   # 원본 열람 보조 자료
```

운영 구성은 이 파일 번들을 직접 읽는 **파일 저장소 모드**이며, MongoDB(GridFS·컬렉션) 연결은 선택 구성입니다. 대화 이력은 SQLite에 저장하고 24시간이 지나면 정리합니다.

| 구성 | 역할 |
| :--- | :--- |
| **React** | 사용자 질문·답변·원문 새 탭 열람 화면과 관리자(`/admin`) 등록·개정·동기화 화면 |
| **FastAPI** | 질의/스트리밍 API, 관리자 인증·업로드 처리, GridFS·번들 기반 원문 HTML 서빙 |
| **파일 번들 (`mongodb_files`)** | 버전별 `index.html`·원본·청크·쪽 이미지 보관, 운영 기본 저장소 |
| **MongoDB (컬렉션·GridFS, 선택)** | 현행 지침 카탈로그·버전 이력·원문 페이지·청크·설정(컬렉션) 및 원본·HTML·자산 파일(GridFS) 저장 |
| **PyMuPDF · 파서** | PDF·HWPX·HTML·TXT·MD 텍스트·표·이미지 추출 및 페이지 보존 HTML 렌더링 |
| **Jina Embeddings** | 필요 시 질문·문단 임베딩 생성으로 MongoDB 하이브리드 RRF 검색 보조 |
| **SQLite** | 운영 기본 대화 저장소(세션 이력·24시간 보관), MongoDB 연결 시에는 `conversations` 컬렉션 사용 |
| **Gemini API** | 질문·최근 대화·검색된 현행 지침 페이지 원문을 바탕으로 답변 생성 |
| **Docker (Ubuntu 24.04)** | 백엔드·React 정적 번들을 한 이미지로 배포, 읽기 전용 컨테이너 · 비루트 사용자 실행 |
| **ngrok** | 외부 HTTPS 접속 경로 제공 |

답변 생성에 필요한 질문·최근 대화·검색된 지침 근거 본문은 외부 Gemini API에 전달됩니다. 구성도는 컴포넌트 사이의 논리적 관계를 나타내며, 특정 장비·내부 주소·포트·프록시 배치를 가정한 배포도는 아닙니다.

## 코드 구조

**백엔드 (`backend`)**

| 경로 | 역할 |
| :--- | :--- |
| `app/main.py` | FastAPI 진입점, 헬스체크, 버전별 원문·이미지 서빙, React SPA 서빙 |
| `app/routers/` | 사용자(`user.py`: 질의·SSE·대화)와 관리자(`admin.py`: 업로드·개정·동기화·설정) API |
| `app/services/` | 지침 관리·질의 준비(출처 검증)·대화·설정·업로드 보안 검증 |
| `app/core/` | 파일/MongoDB 저장소(`mongo_store.py`), 한국어 법정감염병 검색(`korean_search.py`), 검색·프롬프트 엔진(`rag_engine.py`) |
| `app/guidelines/` | PDF·HWP·HWPX·HTML 파싱, 청킹, 페이지 보존 HTML 렌더링, 원시 ZIP 번들 빌드, 원본 보존 |
| `scripts/` | 번들 빌드·감사·동기화, 검색 평가, 문서 검증 |
| `tests/` · `react/` | 자동 테스트, 프론트 빌드 결과(정적 번들) |

**프론트엔드 (`frontend`)**

| 경로 | 역할 |
| :--- | :--- |
| `src/pages/User.jsx` | 질문 입력, 스트리밍 답변, 근거 문서·버전·페이지와 원문 새 탭 링크 |
| `src/pages/Admin.jsx` · `src/pages/admin/` | 관리자 로그인, 신규 등록·개정, 지침 목록·이력, 동기화 |
| `src/lib/` | SSE 답변 스트림 처리, 출처 링크 안전 검증 |
| `tools/sync-backend.mjs` | 빌드 결과를 `backend/react/`로 동기화 |

## 기술 스택

| 영역 | 기술 |
| :--- | :--- |
| **화면** | JavaScript, React, Vite, React Router, React Markdown |
| **API** | Python, FastAPI, Uvicorn, Pydantic, SSE |
| **저장소 · 파싱 · 검색** | 파일 번들(운영 기본), MongoDB (PyMongo, GridFS, 선택), PyMuPDF, HWP·HWPX 변환(rhwp), BeautifulSoup4, LangChain, Jina Embeddings, Sentence Transformers, PyTorch, SQLite |
| **답변 생성** | Gemini API |
| **접속 · 실행 구성** | Docker (Ubuntu 24.04), Docker Compose, ngrok, Nginx |
| **검증 도구** | pytest, oxlint, GitHub Actions |

## 팀 구성

**1차 개발 역할 (발표 기준)**

| 역할 | 담당 |
| :--- | :--- |
| **Backend (BE)** | 김지우, 장재원 |
| **Frontend (FE)** | 라현준, 전서영 |
| **Project Manager (PM)** | 장재원 |
| **멘토** | 홍성석 |

**2차 개발 세부 역할 (발표 이후 업무 기준)**

| 담당 | 역할 | 주요 산출물 |
| :--- | :--- | :--- |
| **장재원** | PM · 지침 버전 관리 · 백엔드 통합 | 팀 간 데이터·API 형식 확정, 신규·개정 업로드와 원본 보관, 성공 시에만 현행 전환, 일반·스트리밍 답변과 출처 연결, 원문 HTML 제공 |
| **라현준** | 문서 변환 · 청킹 · 적재 · 검색 | PDF·HWPX 페이지·표·이미지 보존 HTML 변환, 청킹·메타데이터 통일, 현행 버전 조건 검색, 원시 지침 파일화 |
| **전서영** | 사용자·관리자 프론트엔드 | 근거 중심 사용자 화면(문서·버전·페이지·새 탭 링크), 스트리밍 실패·근거 없음 상태, 관리자 신규·개정·이력 화면 |
| **김지우** | QA 정답지 · 평가 · 원문 대조 | QA 100문항과 근거 매핑표, 답 있음·답 없음·범위 밖 판정, 변환 원문의 표·이미지·각주 검수 |

팀원별 협업 흐름은 변환·검색(현준) → 버전 관리·API 통합(재원) → 화면 연결(서영)이고, QA와 원문 대조(지우)는 이와 병렬로 진행합니다.

## 저장소와 문서

| 저장소 | 책임 | 공개 범위 |
| :--- | :--- | :--- |
| [**frontend**](https://github.com/BootCampEW/frontend) | React 사용자·관리자 화면과 API·SSE 연동 | Private |
| [**backend**](https://github.com/BootCampEW/backend) | FastAPI, MongoDB 파일 저장소, 지침 파싱·검색, 대화·설정 서비스 | Private |
| [**.github**](https://github.com/BootCampEW/.github) | 공개 조직 프로필과 소개 자산 | Public |

소스와 내부 문서는 접근 권한이 있는 구성원만 열람할 수 있습니다.

| 문서 | 내용 |
| :--- | :--- |
| [PRD.md](https://github.com/BootCampEW/backend/blob/main/docs/PRD.md) | 프로젝트 목적·사용자·제공 범위 |
| [REQUIREMENTS.md](https://github.com/BootCampEW/backend/blob/main/docs/REQUIREMENTS.md) | 기능·비기능 요구사항 |
| [APP_ARCHITECTURE.md](https://github.com/BootCampEW/backend/blob/main/docs/APP_ARCHITECTURE.md) | 내부 애플리케이션 구조 문서 |
| [API_SPEC.md](https://github.com/BootCampEW/backend/blob/main/docs/API_SPEC.md) | 요청·응답과 SSE 계약 |
| [OPERATIONS.md](https://github.com/BootCampEW/backend/blob/main/docs/OPERATIONS.md) | 구성원용 실행·운영 안내 |
| [GUIDELINE_SCHEMA.md](https://github.com/BootCampEW/backend/blob/main/docs/GUIDELINE_SCHEMA.md) | 지침·버전·페이지·청크 저장 스키마 |
| [ZIP_INTEGRATION.md](https://github.com/BootCampEW/backend/blob/main/docs/ZIP_INTEGRATION.md) | 원시 지침 파일화·변환·검색 통합 구조 |
| [docs-manifest.json](https://github.com/BootCampEW/backend/blob/main/docs/docs-manifest.json) | 문서 해시 목록 |

이 페이지의 아키텍처는 현재 `frontend`·`backend` 코드에 대조해 작성한 공개 소개입니다. 내부 문서에는 제품·요구사항·API·운영에 관한 상세 개발 자료가 있습니다.

## 개발 이력

개발 문서와 날짜별 작업기록을 1차·2차로 나눠 요약했습니다. 날짜를 확인할 수 없는 연구 항목은 날짜 칸을 비워두었습니다.

| 날짜 | 구분 | 단계 | 주요 내용 |
| :--- | :--- | :--- | :--- |
|  | 1차 | **코드 분석·모델 연구** | 기존 챗봇 코드 분석, 벡터 검색·임베딩 모델 비교, FAISS에서 Qdrant로의 전환과 Gemini 활용 검토 |
| **2026.09.28** | 1차 | **질문·지침 처리 보완** | 질문 유형에 따른 안내 프롬프트 보완, 지침 업로드 후 Qdrant 적재·검색 반영 흐름 점검 |
| **2026.10.02** | 1차 | **협업·동기화 절차 정리** | FE/BE 작업 코드 동기화와 팀원별 브랜치의 main 변경사항 병합 절차 정리 |
| **2026.10.03** | 1차 | **라우터·서비스 구조 분리** | 사용자·관리자 라우터와 서비스 계층 분리, 관리자 대시보드·지침 연도 필터·업로드 이력·대화 초기화 보완 |
| **2026.10.10** | 1차 | **임베딩 전환 작업** | 원격 임베딩 연동과 Jina 전환 구성, 모델별 벡터 차원·컬렉션 분리 및 인코딩 문제 정리 |
| **2026.10.13** | 1차 | **기술 구성 조사** | 의존성 파일·애플리케이션 진입점·실행 스크립트를 기준으로 기술 스택 정리. 해당 작업은 코드 변경 없이 수행 |
| **2026.10.16** | 1차 | **FE/BE·실행 경계 정리** | 프런트엔드 기준점과 API 경로, 배포·실행 경로 및 운영 문서 정리. FastAPI 요청·응답과 라우터 학습 자료 작성 |
| **2026.10.17** | 1차 | **React 화면·API 점검** | React 화면과 FastAPI·RAG·서비스 코드의 GitHub main 반영, 화면·API 응답 구조와 후속 점검 과제 정리 |
| **2026.10.18** | 1차 | **공개 소개 정비** | 조직 프로필의 시스템 아키텍처·기술 스택·팀 구성을 정리하고 서비스 링크 추가 |
| **2026.11.14** | 2차 | **지침 버전·원문 제공 설계** | 실무자용 현행 지침 검색 요구사항 정리, 원문 HTML 변환 및 신규 등록·개정 버전 관리 설계 |
| **2026.11.21** | 2차 | **문서 변환·출처 연결·QA 준비** | PDF·HWPX 파싱·청킹·페이지 보존 HTML 렌더링 통합, 출처 새 탭(`#page-N`) 연결 및 100문항 QA 평가셋 정비 |
| **2026.11.22** | 2차 | **MongoDB 파일 저장소 전환·검색 고도화** | Qdrant에서 MongoDB(GridFS·컬렉션·파일 번들)로 전환, 원시 지침 파일화, 한국어 법정감염병 다단계 검색·원문 기반 프롬프트·`/admin` 동기화 UI 반영 및 GitHub 공개 프로필 갱신 |
| **2026.11.28** | 2차 | **단일 번들·정밀 점검** | DB·백엔드·프론트엔드 전수 점검, 현행 지침 단일 번들과 단일 설정 파일로 정리 |
| **2026.12.05** | 2차 | **163종 번들 재구축·배포 준비** | 원시 지침 ZIP 기준으로 163종 번들 전면 재구축(한컴 HTML·CSS 서식 보존), Ubuntu 24.04 Docker 이미지와 업로드 500MB 상한 반영 |
| **2026.12.12** | 2차 | **원본 보존·용량 최적화** | 원본 PDF·HWP·HWPX 바이트 보존과 해시 검증, 쪽 이미지를 WebP 무손실로 변환해 번들 용량 28% 축소, 비공개 원문 목록 경로 삭제 |

과거의 모델 전환·실행 구성은 당시 작업 이력이며, 현재 구성은 위의 시스템 아키텍처와 기술 스택을 기준으로 확인할 수 있습니다.

---

<div align="center">

**BootCampEW · Infection QA**  
지침을 검색하고, 감염병 정보를 안내합니다.

<sub>소개 기준: 2026-12-12 · 현재 backend·frontend 저장소 코드 기준 갱신</sub>

</div>
