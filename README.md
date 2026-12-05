# Law AI Agent ⚖️

대화로 사건 정보를 모아 관련 판례를 검색(RAG)하고, 판례에 근거해 답하는 법률 상담 챗봇.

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

- **Chat**: 사실관계를 한 번에 한 질문씩 확인
- **Extract**: 당사자·행위·손해·쟁점·법률 분야·의도를 구조화
- **Query**: 검색 쿼리 2종(의미/키워드) 생성, 정보 충분 여부 판단
- **Answer**: 검색된 판례를 근거로 답변
- 단계별 출력은 Pydantic 스키마로 강제 (OpenAI Structured Outputs)

## 판례 검색

- **로컬 RAG**: 6개 법령 판례집 약 3,100건을 ChromaDB에 저장 (`jhgan/ko-sroberta-multitask`)
- **공동활용 API**: 국가법령정보 API로 실시간 검색 → 임베딩 → 상위 5건
- 두 결과를 합쳐 Answer에 전달

## 스택

Python · FastAPI · Streamlit · OpenAI `gpt-5-mini` · ChromaDB

## 실행

```powershell
python -m venv .venv
.\.venv\Scripts\activate
python -m pip install -r requirements.txt
```

`.env`에 키 입력

```
OPENAI_API_KEY=sk-...
```

```powershell
uvicorn back:app --reload      # 터미널 1 (8000)
streamlit run front.py         # 터미널 2 (8501)
```

첫 실행 시 화면의 **DB 업데이트** 버튼으로 벡터 DB 구축.

## 한계

- 로컬 실행 전용
- 검색 품질 정량 평가 없음
