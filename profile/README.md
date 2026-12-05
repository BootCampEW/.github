<div align="center">

<img src="https://raw.githubusercontent.com/BootCampEW/.github/main/profile/assets/banner.svg" alt="BootCampEW · Infection QA" width="100%" />

<h1>Infection QA</h1>

<p><strong>법정감염병 관리지침 검색 챗봇</strong><br/>질문을 입력하면 답변의 근거가 된 지침 페이지까지 확인할 수 있습니다.</p>

<p><a href="http://10.174.96.95:28000/"><img alt="챗봇 열기 · 내부망" src="https://img.shields.io/badge/챗봇_열기-내부망_접속-007F79?style=for-the-badge" /></a></p>

<p><img alt="React" src="https://img.shields.io/badge/React-176579?style=flat-square&amp;logo=react&amp;logoColor=white" /> <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-007D72?style=flat-square&amp;logo=fastapi&amp;logoColor=white" /> <img alt="MongoDB" src="https://img.shields.io/badge/MongoDB-226842?style=flat-square&amp;logo=mongodb&amp;logoColor=white" /> <img alt="Gemini" src="https://img.shields.io/badge/Gemini-51468C?style=flat-square&amp;logo=googlegemini&amp;logoColor=white" /></p>

<p><a href="#서비스-이용">서비스 이용</a>　·　<a href="#시스템-구조">시스템 구조</a>　·　<a href="#기술-스택">기술 스택</a>　·　<a href="#팀-구성">팀 구성</a></p>

</div>

---

## 서비스 이용

**2026-2 국립부경대학교 AI 부트캠프 · BootCampEW**  
[부산광역시 감염병관리지원단](https://www.busancidc.or.kr/)의 의뢰로 개발했습니다. 신고기한이나 격리 기준처럼 원문 확인이 필요한 질문을 다룹니다.

| ① 질문 입력 | ② 답변과 출처 확인 | ③ 지침 원문 열기 |
| :--- | :--- | :--- |
| “홍역의 신고기한은 어떻게 되나요?”처럼 감염병과 궁금한 기준을 입력합니다. | 답변 아래에서 지침 이름과 버전, 인용 페이지를 확인합니다. | 출처 링크를 눌러 해당 페이지의 문구와 적용 조건을 읽습니다. |

**[챗봇 열기](http://10.174.96.95:28000/)** · `http://10.174.96.95:28000/` · 서버에 접근 가능한 내부망에서 이용하세요.

> 감염병 관리지침 내용을 조회·안내하는 참고 서비스입니다. 환자 개인에 대한 임상 진단·감별·처방이나 의료진의 의학적 판단을 대신하지 않습니다. 질문에는 개인을 식별할 수 있는 정보를 입력하지 마세요.

## 시스템 구조

질문이 들어오면 FastAPI가 현행 지침에서 관련 문구를 찾고, Gemini가 그 내용을 바탕으로 답변을 작성합니다. 사용자는 답변에서 인용한 페이지를 직접 열 수 있습니다.

```mermaid
flowchart TD
    U["React · 질문 입력"] --> A["FastAPI · 지침 검색"]
    D[("MongoDB · 현행 지침")] --> A
    A --> G["Gemini · 근거 기반 답변"]
    G --> R["답변과 출처 표시"]
    R --> P["지침 원문 페이지"]
    F[("GridFS · 파일 번들")] --> P
    classDef ui fill:#123B4A,stroke:#65C9BB,color:#FFFFFF
    classDef data fill:#EEF8F5,stroke:#287B70,color:#123B37
    class U,R,P ui
    class D,F data
```

<details>
<summary>질문 처리 · 지침 개정 상세 구조</summary>

## 시스템 아키텍처

아래는 **현재 저장소 코드(`backend`·`frontend`)에서 확인한 구성 요소와 데이터 흐름**입니다.

**1. 질문·답변 및 원문 확인 구조**

```mermaid
flowchart TB
    Web["React (사용자 화면)"] <-->|"HTTP 요청 · SSE 응답"| API["FastAPI (질의 · 원문 API)"]
    API <-->|"최근 대화 (24시간 TTL)"| Chat[("MongoDB conversations<br/>SQLite 폴백")]
    API --> Search["지침 검색 · 프롬프트 엔진<br/>(한국어 엔티티 · 원문 페이지 확장)"]
    Search <-->|"현행 지침 · 페이지 · 청크"| Mongo[("MongoDB 컬렉션<br/>guidelines · pages · chunks")]
    Search <-->|"질문 임베딩 (선택 RRF 보조)"| Jina["Jina Embeddings"]
    Search -->|"질문 · 대화 · 원문 페이지 근거"| Gemini["Gemini API<br/>(원문 기반 답변 생성)"]
    Gemini -->|"답변 청크"| API
    Web <-->|"원문 보기 (#page-N)"| API
    API <-->|"원문 HTML · 이미지 자산"| Files[("MongoDB GridFS<br/>로컬 파일 번들")]
```

질문이 들어오면 FastAPI가 세션 대화 이력을 조회한 뒤 MongoDB 컬렉션에서 현행 지침 청크·페이지를 검색하고(선택적으로 Jina 임베딩 RRF 융합 포함), 실제 원문 HTML의 `#page-N` 앵커를 검증한 근거만 Gemini API에 전달합니다. 사용자가 답변의 `원문 보기`를 선택하면 MongoDB GridFS 또는 로컬 파일 번들에서 페이지 보존 HTML을 제공합니다.

**2. 관리자 지침 등록·개정 및 동기화 순서**

```mermaid
flowchart TB
    Admin["React · 관리자 화면 (/admin)"]
    Upload["FastAPI · 관리자 인증 및 보안 검증<br/>(최대 50MB · PDF/HWPX/HTML/TXT/MD)"]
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

| 구성 | 역할 |
| :--- | :--- |
| **React** | 사용자 질문·답변·원문 새 탭 열람 화면과 관리자(`/admin`) 등록·개정·동기화 화면 |
| **FastAPI** | 질의/스트리밍 API, 관리자 인증·업로드 처리, GridFS·번들 기반 원문 HTML 서빙 |
| **MongoDB (컬렉션·GridFS)** | 현행 지침 카탈로그·버전 이력·원문 페이지·청크·대화·설정(컬렉션) 및 원본·HTML·자산 파일(GridFS) 저장 |
| **로컬 파일 번들** | 버전별 `index.html`·원본·청크 번들 보관 및 MongoDB 미연결/동기화 시 원천 파일 제공 |
| **PyMuPDF · 파서** | PDF·HWPX·HTML·TXT·MD 텍스트·표·이미지 추출 및 페이지 보존 HTML 렌더링 |
| **Jina Embeddings** | 필요 시 질문·문단 임베딩 생성으로 MongoDB 하이브리드 RRF 검색 보조 |
| **SQLite (폴백)** | MongoDB 미연결 환경에서 세션 대화 이력·목록 보조 유지 |
| **Gemini API** | 질문·최근 대화·검색된 현행 지침 페이지 원문을 바탕으로 답변 생성 |
| **ngrok** | 외부 HTTPS 접속 경로 제공 |

답변 생성에 필요한 질문·최근 대화·검색된 지침 근거 본문은 외부 Gemini API에 전달됩니다. 구성도는 컴포넌트 사이의 논리적 관계를 나타내며, 특정 장비·내부 주소·포트·프록시 배치를 가정한 배포도는 아닙니다.

</details>

<details>
<summary>기능별 구현 내용</summary>

## 주요 기능

| 기능 | 구현 내용 |
| :--- | :--- |
| **현행 지침 원문 기반 안내** | MongoDB 다단계 검색(법정감염병 명칭·급수·토큰/BM25·표 우선)과 선택적 Jina 임베딩 RRF 보조, 페이지 원문(`guideline_pages`) 확장을 결합해 Gemini가 지침 원문 기준으로 답변 생성 |
| **페이지 단위 원문 HTML 근거 확인** | 답변마다 문서명·버전·근거 페이지(`#page-N`) 출처를 제공하고, GridFS 및 파일 번들에서 서빙되는 페이지 보존 HTML을 새 탭에서 열람 |
| **실시간 스트리밍 · 대화 문맥 관리** | SSE(`/api/query/stream`)로 답변과 검증된 출처를 실시간 전달하며, MongoDB `conversations`(24시간 TTL, 미연결 시 SQLite 폴백)로 세션 대화 문맥 유지 및 초기화 지원 |
| **관리자 지침 등록 · 원자적 개정 (`/admin`)** | 관리자 인증 후 PDF·HWPX·HTML·TXT·MD 파일(최대 50MB)을 검증·파싱(PyMuPDF 등)·HTML 변환·청킹해 저장하고, 적재가 모두 성공한 경우에만 현행 버전(`current_version_id`)을 전환하며 실패 시 기존 현행본 유지 |
| **원시 자료 파일화 · 동기화 및 설정 관리** | 원시 지침 ZIP을 버전별 파일 번들로 빌드·동기화(`POST /api/admin/sync-files` 및 CLI)하며, 허용된 Gemini 모델·`temperature` 설정과 개정 이력을 MongoDB(`system_settings`, `guideline_versions`)로 관리 |

답변 생성 시에는 공식 감염병 명칭·법정 급수·신고기한·격리 기준·법적 근거 조항을 지침 원문에 적힌 그대로 인용하도록 제한하며, 근거가 부족한 항목은 임의로 추측하지 않고 확인 불가로 안내합니다.

</details>

## 기술 스택

| 영역 | 기술 |
| :--- | :--- |
| **화면** | JavaScript, React, Vite, React Router, React Markdown |
| **API** | Python, FastAPI, Uvicorn, Pydantic, SSE |
| **저장소 · 파싱 · 검색** | MongoDB (PyMongo, GridFS), PyMuPDF, BeautifulSoup4, LangChain, Jina Embeddings, Sentence Transformers, PyTorch, SQLite (폴백) |
| **답변 생성** | Gemini API |
| **접속 · 실행 구성** | ngrok, Docker Compose, Nginx |
| **검증 도구** | pytest, oxlint, GitHub Actions |

## 팀 구성

| 역할 | 담당 |
| :--- | :--- |
| **Backend (BE)** | 김지우, 장재원 |
| **Frontend (FE)** | 라현준, 전서영 |
| **Project Manager (PM)** | 장재원 |
| **멘토** | 홍성석 |

## 저장소와 개발 기록

<details>
<summary>저장소와 문서</summary>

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

</details>

<details>
<summary>개발 이력</summary>

## 개발 이력

개발 문서와 날짜별 작업기록을 요약했습니다. 날짜를 확인할 수 없는 연구 항목은 날짜 칸을 비워두었습니다.

| 날짜 | 단계 | 주요 내용 |
| :--- | :--- | :--- |
|  | **코드 분석·모델 연구** | 기존 챗봇 코드 분석, 벡터 검색·임베딩 모델 비교, FAISS에서 Qdrant로의 전환과 Gemini 활용 검토 |
| **2026.09.28** | **질문·지침 처리 보완** | 질문 유형에 따른 안내 프롬프트 보완, 지침 업로드 후 Qdrant 적재·검색 반영 흐름 점검 |
| **2026.10.02** | **협업·동기화 절차 정리** | FE/BE 작업 코드 동기화와 팀원별 브랜치의 main 변경사항 병합 절차 정리 |
| **2026.10.03** | **라우터·서비스 구조 분리** | 사용자·관리자 라우터와 서비스 계층 분리, 관리자 대시보드·지침 연도 필터·업로드 이력·대화 초기화 보완 |
| **2026.10.10** | **임베딩 전환 작업** | 원격 임베딩 연동과 Jina 전환 구성, 모델별 벡터 차원·컬렉션 분리 및 인코딩 문제 정리 |
| **2026.10.13** | **기술 구성 조사** | 의존성 파일·애플리케이션 진입점·실행 스크립트를 기준으로 기술 스택 정리. 해당 작업은 코드 변경 없이 수행 |
| **2026.10.16** | **FE/BE·실행 경계 정리** | 프런트엔드 기준점과 API 경로, 배포·실행 경로 및 운영 문서 정리. FastAPI 요청·응답과 라우터 학습 자료 작성 |
| **2026.10.17** | **React 화면·API 점검** | React 화면과 FastAPI·RAG·서비스 코드의 GitHub main 반영, 화면·API 응답 구조와 후속 점검 과제 정리 |
| **2026.10.18** | **공개 소개 정비** | 조직 프로필의 시스템 아키텍처·기술 스택·팀 구성을 정리하고 서비스 링크 추가 |
| **2026.11.14** | **지침 버전·원문 제공 설계** | 실무자용 현행 지침 검색 요구사항 정리, 원문 HTML 변환 및 신규 등록·개정 버전 관리 설계 |
| **2026.11.21** | **문서 변환·출처 연결·QA 준비** | PDF·HWPX 파싱·청킹·페이지 보존 HTML 렌더링 통합, 출처 새 탭(`#page-N`) 연결 및 100문항 QA 평가셋 정비 |
| **2026.11.22** | **MongoDB 파일 저장소 전환·검색 고도화** | Qdrant에서 MongoDB(GridFS·컬렉션·파일 번들)로 전환, 원시 지침 파일화, 한국어 법정감염병 다단계 검색·원문 기반 프롬프트·`/admin` 동기화 UI 반영 및 GitHub 공개 프로필 갱신 |

과거의 모델 전환·실행 구성은 당시 작업 이력이며, 현재 구성은 위의 시스템 아키텍처와 기술 스택을 기준으로 확인할 수 있습니다.

</details>
