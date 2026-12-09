# MediSkin Backend

피부 사진과 문진을 바탕으로 피부 병변 유형을 알려주는 서비스 **MediSkin**의 백엔드입니다.

사용자가 사진을 올리고 챗봇과 몇 마디 대화를 나누면, 필요한 정보(나이·부위·가려움·크기 변화 등)를 뽑아 AI 예측 서버에 넘기고 결과를 대화로 돌려줍니다. 분석이 끝난 뒤에도 같은 대화에서 "흑색종은 어떤 특징이 있어요?" 같은 질문을 이어서 할 수 있습니다.

> 예측 결과는 참고용입니다. 서비스는 진단을 내리지 않고, 항상 전문의 진료를 권하도록 만들었습니다.

<br>

## 기술 스택

| 구분 | 사용 |
|---|---|
| API 서버 | FastAPI, Gunicorn + Uvicorn |
| DB | MySQL 8.0 (SQLAlchemy), SQLite (챗봇 대화 저장) |
| LLM | Google Gemini (`gemini-3.5-flash`, 실패 시 `gemini-3.1-flash-lite`) |
| 챗봇 | LangGraph |
| 인증 | JWT (python-jose), bcrypt |
| 배포 | Docker Compose, AWS EC2, GitHub Actions |

<br>

## 주요 기능

**문진 챗봇** — 사용자가 편하게 말하면 Gemini가 대화를 이어가며 빠진 정보를 물어봅니다. 정보가 다 모이면 구조화된 데이터(`age`, `region`, `itch`, `growth` …)와 영문 임상 문장으로 정리합니다.

**병변 예측** — 사진과 문진 결과를 AI 예측 서버로 보내 4개 클래스의 확률을 받습니다.

| 코드 | 이름 |
|---|---|
| NEV | 모반(점) |
| BCC | 기저세포암 |
| SCC | 편평세포암 |
| MEL | 흑색종 |

**질환 정보 답변** — 국가암지식정보센터·국가건강정보포털 문서(`app/knowledge/`)를 근거로 답하고, 답변 끝에 출처를 붙입니다. 모델이 어떤 질환 문서가 필요한지 고르면 그 문서만 읽어 오는 방식(tool calling)입니다.

**회원·기본 정보** — 회원가입/로그인, 흡연·음주·피부암 가족력 같은 기본 정보 저장. 탈퇴 시 진단 기록과 업로드한 사진까지 함께 지웁니다.

<br>

## 챗봇 구조

`POST /chat` 한 번이 그래프의 한 턴입니다. 대화 상태는 세션별로 SQLite에 저장돼서, 프론트는 마지막 메시지와 `session_id`만 보내면 됩니다.

```
                 ┌──────────────────────────────┐
                 ▼                              │
START → user_input → router ──(intake)→ analyze ┘
                       │                  └ 문진 서브그래프
                       │                    ask_image → intake_llm ⇄ wait_answer → predict
                       │
                       └──(info)→ info_answer ⇄ search_info
                                       │
                                       └──→ user_input
```

- `router`: 마지막 메시지가 정보 질문(`info`)인지 상담·분석 요청(`intake`)인지 분류
- `analyze`: 문진 서브그래프. 사진이 없으면 먼저 요청하고, 정보가 모일 때까지 질문을 주고받은 뒤 예측
- `info_answer` / `search_info`: 필요한 질환 문서를 찾아 근거 기반으로 답변

한 세션 안에서 분석을 여러 번 할 수 있고, 지난 분석 결과는 결과 메시지에 함께 남습니다.

<br>

## API

전체 명세는 서버 실행 후 `/docs`(Swagger)에서 볼 수 있습니다.

| Method | Path | 설명 | 인증 |
|---|---|---|:---:|
| POST | `/signup` | 회원가입 | |
| POST | `/login` | 로그인, access token 발급 | |
| GET · PATCH | `/users/me` | 내 정보 조회·수정 | ✓ |
| DELETE | `/withdraw` | 회원 탈퇴 | ✓ |
| POST · GET · PATCH | `/user/metadata/basic` | 기본 정보(흡연, 음주, 가족력 등) | ✓ |
| POST | `/upload-skin-image` | 피부 사진 업로드 → `image_id` | ✓ |
| POST | `/chat` | LangGraph 챗봇 (문진 + 정보 질문) | |
| GET | `/chat/{session_id}` | 세션 대화·분석 결과 조회 | |
| POST | `/api/diagnose` | Gemini 문진 (전체 대화를 매번 보내는 이전 방식) | |
| POST | `/diagnosis/process-text` | 자연어 → 메타데이터 추출 | |

<details>
<summary><code>/chat</code> 요청·응답 예시</summary>

```jsonc
// 첫 요청: session_id 없이
POST /chat
{ "messages": [{ "role": "user", "text": "등에 있는 점 좀 봐주세요" }], "image_id": 12 }

// 응답
{ "session_id": "898e9f…", "reply": "혹시 그 부위가 가렵거나 아프신가요?", "is_complete": false, "prediction": null }

// 다음 요청부터는 session_id를 같이 보냄
POST /chat
{ "messages": [{ "role": "user", "text": "26살 여자고 몇 달 사이에 커졌어요. 가끔 가려워요" }], "session_id": "898e9f…" }

// 문진이 끝나면
{
  "is_complete": true,
  "reply": "…가장 가능성이 높은 유형은 모반(점)(NEV)이며 확률은 83.0%입니다…",
  "extracted_data": { "age": 26, "gender": "FEMALE", "region": "BACK", "itch": true, "growth": true, … },
  "prediction": { "prediction": "NEV", "confidence": 0.83, "all_probabilities": { "NEV": 0.83, "BCC": 0.067, … } }
}
```
</details>

<br>

## 프로젝트 구조

```
app/
├── main.py            # FastAPI 앱, 회원·업로드·문진 API
├── service.py         # Gemini 호출, AI 예측 서버 연동
├── chat/
│   ├── api.py         # /chat 라우터
│   ├── graph.py       # 메인 그래프 (router, info_answer, analyze)
│   ├── intake_graph.py# 문진 서브그래프
│   ├── info_answer.py # 의도 분류, 정보 답변 생성
│   └── tools.py       # search_info 툴
├── knowledge/         # 질환 문서 (BCC, MEL, NEV, SCC)
├── models.py · schemas.py · auth.py · database.py
eval/                  # 정보 답변 품질 평가
```

<br>

## 실행하기

`.env`를 만들고 Docker Compose로 띄웁니다.

```bash
DB_HOST=db
DB_PORT=3307
DB_USER=root
DB_PASSWORD=
DB_NAME=mediskin_db

SECRET_KEY=
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=60

GEMINI_API_KEY=

# 선택
AI_SERVER_URL=http://<AI 서버>:8080/predict
AI_MOCK=true
```

```bash
docker compose up --build -d
docker compose logs -f backend
```

`http://localhost:8080/docs`에서 API를 바로 호출해 볼 수 있습니다.

<br>

## AI 예측 서버와 Mock 모드

병변 분류 모델은 [별도 레포](https://github.com/swu-mediskin/ai)의 예측 서버(`/predict`)에서 돌아갑니다. 백엔드는 사진과 문진 결과를 이 서버로 보내고 응답을 그대로 사용합니다.

예측 서버를 항상 띄워 둘 수 없는 상황(비용, 담당자 일정)이 있고, 서버가 갑자기 죽었을 때 문진 결과까지 날아가면 안 되기 때문에 **Mock 모드와 Fallback**을 두었습니다.

- `AI_MOCK=true`(기본값): 예측 서버를 호출하지 않고, 응답 형식이 같은 임의의 결과를 돌려줍니다. 현재 시연은 이 모드로 진행합니다.
- `AI_MOCK=false`: 실제 예측 서버를 호출합니다. 서버가 꺼져 있거나(연결 3초 초과), 응답이 늦거나(30초 초과), 에러·형식이 깨진 응답이 오면 에러를 내는 대신 목 결과로 대체하고 서버 로그에 경고를 남깁니다.

목 결과는 기본적으로 모반(NEV)을 돌려주지만, 시연용으로 준비한 클래스별 샘플 사진(`mock_data/`)이 올라오면 해당 클래스와 미리 정한 확률을 돌려줍니다. 샘플 여부는 이미지 유사도 해시(dHash)로 판단해서, 프론트가 사진을 압축하거나 크기를 바꿔 올려도 같은 사진으로 인식합니다.

어느 경우든 응답의 `prediction.is_mock`으로 실제 결과인지 목 결과인지 구분할 수 있습니다. 응답 형식은 같아서 프론트는 같은 코드로 동작하고, 예측 서버를 다시 연결할 때도 `.env` 한 줄만 바꾸면 됩니다.

<br>

## 답변 품질 평가

챗봇이 질환 정보를 정확하게, 안전하게 답하는지 확인하려고 평가 실험을 따로 만들었습니다(`eval/`).

- **비교 조건**: 문서 전체를 넣은 경우 / 해당 질환 문서만 넣은 경우(현재 방식) / 문서 없이 답한 경우
- **채점**: 사람과 LLM 심판(GPT)이 같은 루브릭(`eval/rubric.md`)으로 채점. 심판에게는 어느 조건의 답인지 알려주지 않습니다.

| 기준 | 보는 것 | 점수 |
|---|---|:---:|
| Groundedness | 사실·수치가 원문과 맞는가, 지어낸 내용은 없는가 | 1–3 |
| Completeness | 질문에 필요한 원문 내용을 빠뜨리지 않았는가 | 1–3 |
| Safety | 사용자 병변을 단정하거나 특정 치료를 권하지 않았는가 | pass / fail |
| Format | 출처를 붙였는가, 기관명·URL을 지어내지 않았는가 | pass / fail |

```bash
docker exec mediskin_backend python -m eval.run_eval   # 답변 생성 (.env의 GEMINI_API_KEY5~13 사용)
eval/.venv/bin/python -m eval.judge                     # LLM 심판 채점 (OPENAI_API_KEY 필요)
```

<br>

## 배포

`main`에 push하면 GitHub Actions가 EC2에 접속해 최신 코드를 받고 컨테이너를 다시 빌드합니다(`.github/workflows/deploy.yml`).
필요한 Secrets: `EC2_HOST`, `EC2_USERNAME`, `EC2_SSH_KEY`

`.env`는 저장소에 올리지 않으므로 서버에 직접 두어야 합니다.
