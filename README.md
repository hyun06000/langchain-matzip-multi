# LangChain으로 만드는 멀티 에이전트 맛집 추천

> “성수역 근처에 지금 문 연 식당 중에서 혼자 밥 먹기 좋은 곳을 찾아줘.”

영업 여부와 평점은 지도에서, 혼자 방문하기 편한 분위기인지는 후기에서 확인할 수 있습니다. 이 프로젝트는 **Supervisor가 질문에 따라 지도 검색, 웹 검색, 번역을 조합해 식당을 추천하는 과정**을 실험합니다.

![터미널의 질문을 받은 Supervisor가 지도, 블로그, 번역 서비스 중 하나를 호출하고 응답에 따라 다음 행동을 결정하는 구조](docs/architecture.svg)

## 한 가지 질문이 처리되는 과정

위 질문을 예로 들면 다음 순서로 답을 찾을 수 있습니다. 실제 호출 순서는 [Supervisor](apps/supervisor.py)가 각 단계에서 받은 응답에 따라 달라집니다.

1. **후보 찾기** · 지도 에이전트가 Google Places에 영업 중인 평점 4.0 이상 식당을 최대 5곳 요청합니다.
2. **후기 확인하기** · 블로그 에이전트가 후보 이름과 ‘혼밥’, ‘1인석’ 같은 검색어로 웹 문서를 찾고 본문을 읽습니다.
3. **추천 이유 정리하기** · Supervisor가 장소 정보와 후기를 종합합니다. 영문 후기를 한국어로 옮겨야 할 때는 번역 서비스를 호출할 수 있습니다.

## 서비스 구성

[호출 코드](apps/tools/conversation_tool.py)는 세 서비스를 같은 방식으로 연결합니다. 각 FastAPI 서비스는 `POST /prompt/`에서 `text`로 요청을 받고 `ai_answer`에 결과를 담아 응답합니다.

| 서비스 | 포트 | 사용하는 도구와 역할 |
| --- | --- | --- |
| [지도 에이전트](apps/map_expert.py) | 8002 | Google Places로 상호, 주소, 가격대, 평점, 평가 수 조회 |
| [블로그 에이전트](apps/blog_expert.py) | 8001 | SerpApi로 웹 검색 후 URL에서 본문 추출 |
| [번역 체인](apps/translation_expert.py) | 8003 | GPT-4로 한국어와 영어 간 번역 |

## 로컬 실행

코드에서 사용하는 모델은 `gpt-4`입니다. 저장소에 의존성 버전이 고정돼 있지 않으므로 [Supervisor의 import 목록](apps/supervisor.py)에서 `LLMSingleActionAgent` 등 기존 LangChain API와의 호환성을 먼저 확인하세요.

- **Python 환경** · LangChain, OpenAI, FastAPI, Uvicorn, Pydantic, python-dotenv, requests, google-search-results, beautifulsoup4, PyPDF2
- **환경 변수** · `OPENAI_API_KEY`, `GOOGLE_API_KEY`, `SERPAPI_API_KEY`
- **지도 검색** · Google Places API를 사용할 수 있는 키와 `curl`이 필요합니다.

저장소의 `apps/` 디렉터리에서 아래 명령을 각각 별도 터미널로 실행합니다.

```sh
uvicorn blog_expert:app --port 8001
uvicorn map_expert:app --port 8002
uvicorn translation_expert:app --port 8003
```

세 서비스가 준비되면 같은 디렉터리에서 네 번째 터미널을 열고 아래 명령을 실행합니다. 입력창에 질문을 적으면 터미널에서 도구 호출 과정과 응답을 확인할 수 있습니다.

```sh
python supervisor.py
```

> **실행 시 주의**
>
> [지도 검색 도구](apps/tools/tools.py)는 검색어를 셸 명령에 넣어 실행합니다. 신뢰할 수 있는 입력으로 격리된 환경에서만 테스트하세요. [일괄 실행 스크립트](apps/run_app.sh)는 다른 Uvicorn 프로세스까지 종료할 수 있어 각 터미널에서 Ctrl+C로 종료하는 편이 안전합니다.
