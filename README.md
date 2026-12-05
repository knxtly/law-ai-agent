# Law AI Agent ⚖️

대화로 사건 정보를 모아 **관련 판례를 검색(RAG)** 하고, 그 판례에 근거해 답변하는 법률 상담 챗봇입니다.
LLM 한 번에 답을 맡기지 않고 **역할이 나뉜 4단계 파이프라인**으로 사건 정보 수집 → 검색 쿼리 생성 → 판례 검색 → 답변을 수행합니다.

> ⚠️ 학습·포트폴리오 목적의 프로젝트입니다. 실제 법률 자문을 대체하지 않습니다.

<!-- TODO: 실행 화면 스크린샷 또는 데모 GIF 추가 (docs/demo.gif) -->

## 프로젝트 상태

- 로컬에서 실행하는 프로젝트입니다. 배포 서버는 없습니다.
- 실행에는 **본인의 OpenAI API 키**가 필요합니다 (원 개발에 사용한 키는 폐기했습니다).
- 데모 화면은 위 스크린샷/GIF를 참고해 주세요.

## 동작 방식

```mermaid
flowchart LR
    U[사용자 입력] --> C[Chat Model<br/>사실관계 질문]
    C -- CONTINUE --> U
    C -- DONE --> E[Extract Model<br/>사건 정보 구조화]
    E --> Q[Query Model<br/>검색 쿼리 생성·충분성 판단]
    Q -- mandatory<br/>정보 부족 --> C
    Q -- sufficient / warning --> S[판례 검색]
    S --> R[(로컬 Chroma DB<br/>판례집 RAG)]
    S --> A[(국가법령정보<br/>공동활용 API)]
    R --> AN[Answer Model<br/>판례 근거 답변]
    A --> AN
    AN --> U
```

| 단계 | 역할 | 출력 |
| --- | --- | --- |
| **Chat Model** | 사용자에게 부족한 사실관계를 한 번에 한 질문씩 물어봄. 최종 확인을 받으면 종료 | `status`(CONTINUE/DONE), `message` |
| **Extract Model** | 대화를 6개 필드로 구조화 (당사자, 행위, 결과·손해, 법적 쟁점, 법률 분야, 사용자 의도) | Pydantic 스키마(`ExtractSchema`) |
| **Query Model** | 구조화된 정보로 검색 쿼리 2종 생성 (의미 중심 / 판례 본문에 쓰이는 법률 표현 중심), 정보가 충분한지 판단 | `sufficient` / `warning` / `mandatory` |
| **Answer Model** | 검색된 판례와 사건 정보를 연결해 설명 | 텍스트 |

- Query Model이 `mandatory`(필수 정보 부족)를 반환하면, 어떤 필드가 비었는지 피드백을 Chat Model에 돌려주어 **추가 질문을 이어갑니다.**
- 각 단계의 출력은 OpenAI Structured Outputs(`responses.parse` + Pydantic)로 **스키마를 강제**해 파이프라인 단계 사이의 파싱 오류를 줄였습니다.

### 판례 검색: 두 경로를 함께 사용

1. **로컬 RAG** — 6개 법령(민법, 민사소송법, 상법, 헌법, 형법, 형사소송법)의 판례집 PDF에서 약 **3,100건**의 판례를 텍스트로 변환·전처리해 판례 단위로 분할하고, 한국어 임베딩 모델(`jhgan/ko-sroberta-multitask`)로 ChromaDB에 저장합니다. 의미 중심 쿼리로 상위 5건을 검색합니다.
2. **법령정보 공동활용 API** — 키워드 쿼리로 판례를 본문 검색(최대 40건)하고, 각 판례의 상세 본문을 조회해 임시 컬렉션에 임베딩한 뒤 의미 쿼리로 상위 5건을 다시 추립니다.

두 경로의 결과를 한 컨텍스트로 합쳐 Answer Model에 전달합니다.

## 기술 스택

- **Backend**: Python, FastAPI, Pydantic
- **Frontend**: Streamlit (여러 대화 관리, 대화 다운로드/삭제)
- **LLM**: OpenAI `gpt-5-mini`
- **Vector DB / Embedding**: ChromaDB, sentence-transformers (`jhgan/ko-sroberta-multitask`)
- **외부 API**: 국가법령정보 공동활용 Open API (판례 검색·조회)

## 폴더 구조

```
law-ai-agent/
├── back.py                  # FastAPI 서버: 4단계 파이프라인과 대화 관리 API
├── front.py                 # Streamlit 프론트엔드
├── modules/
│   ├── config.py            # 법령별 판례 수·본문 페이지 범위, TOP_N
│   ├── preprocess.py        # PDF → 텍스트 변환 및 전처리
│   ├── build_database.py    # 판례 chunk 파싱, Chroma 컬렉션 구축
│   ├── db_manager.py        # 임베딩 함수·DB 초기화 관리
│   └── query.py             # RAG 검색 + 공동활용 API 검색, 컨텍스트 구성
├── prompts/                 # 단계별 시스템 프롬프트 (0.chat ~ 3.answer)
├── data/
│   ├── source_data/         # 판례집·법령 PDF 원본
│   ├── raw_texts/           # PDF에서 추출한 텍스트
│   └── preprocessed_texts/  # 판례 단위로 정리된 텍스트
└── requirements.txt
```

## 실행 방법

### 1. 환경 설정

```powershell
python -m venv .venv
.\.venv\Scripts\activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

프로젝트 루트에 `.env` 파일을 만들고 OpenAI API 키를 넣습니다.

```
OPENAI_API_KEY=sk-your-api-key-here
```

### 2. 서버 실행 (터미널 2개, 가상환경 활성화 상태)

```powershell
# Back-end (FastAPI, 포트 8000)
uvicorn back:app --reload

# Front-end (Streamlit, 포트 8501)
streamlit run front.py
```

### 3. 사용 순서

1. 웹 화면의 **'DB 업데이트'** 버튼으로 벡터 DB를 구축합니다 (첫 실행 시 필수, 임베딩에 시간이 걸립니다).
2. 하단 채팅창에 상황을 입력하면 챗봇이 필요한 사실관계를 질문하고, 정보가 모이면 판례 기반 답변을 줍니다.

## 한계와 개선 아이디어

- 세션과 대화 기록을 서버 메모리에 보관하며, 단일 세션을 가정합니다 (서버 재시작 시 초기화).
- 검색 품질에 대한 정량 평가(예: 정답 판례 대비 recall@k)를 아직 하지 않았습니다.
- 판례 chunk 분할이 판례집 PDF 형식에 맞춘 규칙 기반 파싱이라, 다른 형식의 문서에는 별도 작업이 필요합니다.
- 모든 단계에 상용 API(`gpt-5-mini`)를 사용합니다. 오픈웨이트 모델로 바꿨을 때 단계별 구조화 출력 정확도가 어떻게 달라지는지 비교하는 것이 개선 아이디어입니다.
