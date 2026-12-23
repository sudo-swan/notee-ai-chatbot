# Notee!

학교 공지사항을 카카오톡에서 물어보면 AI가 찾아서 답해주는 챗봇입니다.

학술동아리 yANUs · 3인 팀 프로젝트 · 2025.03 ~ 2025.06

> **내 담당: 카카오톡 봇 서버** ([`app.js`](app.js))
>
> 팀 저장소 [Notee-Project/notee-ai-chatbot](https://github.com/Notee-Project/notee-ai-chatbot)를 포크한 저장소입니다. RAG 파이프라인과 Python 서버는 팀원이 만들었습니다.

![Notee](https://github.com/user-attachments/assets/6a87db01-3952-46c9-828c-03a33800263f)

## 수상

**2025 한국정보기술학회 하계종합학술대회 대학생 논문경진대회 우수논문상 은상** (2025.06.13)
논문 「AI 기반 학사정보 수집 및 제공 챗봇 서비스 설계 및 구현」 · 정용태, 김선혁, 안상우, 김현기, 정기현

## 구조

![시스템 구조도](https://github.com/user-attachments/assets/90b1ab99-fc04-492e-be0a-66e00cbc56b2)

구조도는 프로젝트 전체 설계입니다. 이 저장소에는 카카오톡 봇 서버와 RAG 서버가 있고, 공지 데이터는 테스트용 예시 5건입니다.

## 카카오톡 봇 서버에서 한 일

카카오톡과 RAG 서버를 잇는 서버를 만들었습니다.

- 카카오톡에서 받은 질문을 RAG 서버로 전달
- RAG 서버의 답변을 카카오톡 응답 형식으로 바꿔 전송
- 빈 메시지가 오면 질문 예시를 안내

## 돌아보며 고친 것

2026년에 저장소를 정리하면서 다음을 고쳤습니다.

- **응답 시간 제한 대응**: 카카오톡은 스킬 서버의 응답을 오래 기다리지 않는데, 처음 코드는 AI 답변이 끝날 때까지 기다렸습니다. 콜백 URL이 오면 "검색하고 있습니다"를 먼저 보내고, 답변이 완성되면 따로 전송하도록 바꿨습니다.
- **콜백을 쓸 수 없을 때**: RAG 서버를 4초까지만 기다리고, 넘으면 안내 문구를 보냅니다.
- **RAG 서버 장애**: 연결에 실패하면 빈 답변이 나가던 문제를 고쳐 안내 문구를 보냅니다.

## 기술 스택

| 구분 | 사용 기술 |
|---|---|
| 카카오톡 봇 서버 | Node.js, Express, Axios |
| RAG 서버 | Python, FastAPI, LangChain |
| AI | OpenAI `gpt-3.5-turbo`, `ko-sroberta-multitask` 임베딩 |
| 벡터 DB | Chroma |

## 실행 방법

Python 3.9와 Node.js 18 이상, OpenAI API 키가 필요합니다.

```bash
# 1. 환경 변수
echo "OPENAI_API_KEY=발급받은_키" > .env

# 2. RAG 서버
pip install -r requirements.txt
python utils/vector_store.py    # 공지 데이터로 벡터 DB 생성
python webhook_server.py        # http://localhost:8000

# 3. 카카오톡 봇 서버 (새 터미널)
npm install
node app.js                     # http://localhost:3000
```

RAG 서버 주소가 다르면 `.env`에 `RAG_SERVER_URL`을 추가합니다. 카카오톡에 연결하려면 봇 서버를 외부에서 접속할 수 있는 주소로 열고, 챗봇 관리자센터의 스킬 URL에 `/webhook` 경로를 등록합니다.

## 폴더 구조

```
notee-ai-chatbot/
├── app.js                       # 카카오톡 봇 서버
├── webhook_server.py            # RAG 서버
├── llm.py                       # 프롬프트와 RAG 파이프라인
├── utils/
│   ├── document_processing.py   # 공지 불러오기, 분할
│   └── vector_store.py          # 벡터 DB 생성, 검색
└── data/raw/                    # 예시 공지 데이터
```
