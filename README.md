# KGB(Korean-culture Guide Book) AI 서버
여행객을 위한 맞춤 여행 가이드북 생성 서비스 [KGB 링크](https://kguidebook.site/)

여행 조건(지역 · 기간 · 관심사 · 여행 스타일 · 동행)과 후보 장소·행사를 받아
LLM 으로 **날짜별 일정을 짜고, 장소마다 추천 이유를 쓴 가이드북**을 만드는 서버입니다.

## 핵심 기능
| 기능 | 설명 |
|:---:|---|
| **맞춤 일정** | 관심사·여행 스타일·동행에 맞춰 후보를 추리고, LLM이 날짜별 일정을 짭니다 |
| **추천 이유** | 장소 소개글을 읽고 "왜 이곳인지"에 대한 근거를 바탕으로 추천 이유를 작성합니다.|
| **병렬 글쓰기** | 날짜별로 동시에 써서 생성 시간을 단축시킵니다.|


## AI 서버 파이프라인

```
워커 ─> prepare ─┬─ find_places ─┬─> filter_closed ─> arrange ─> write ─> build
                └─ find_events ─┘    (Haiku 판정)    (배치)    (날짜별 병렬)
     ─> 일정 JSON + 가이드북 HTML ─> 콜백(진행 단계·결과) ─> 백엔드
```

---

## 실행 방법

```bash
uv sync
cp .env.example .env
```

실제 모델로 띄우려면 `.env` 에 `ANTHROPIC_API_KEY` 와 `SAVE_MODE=OFF` 를 적고:

```bash
uv run --env-file .env uvicorn src.main:app --port 8000
```
## 폴더 구조

```
src/
  engine/      LangGraph 노드·후보 고르기
  llm/         배치·글쓰기·방문 불가 판정·재생성·vLLM
  output/      가이드북 HTML·CSS
  server/      요청 검증·작업 큐
  main.py      엔드포인트

data/          지역·분류·취향 코드표
model/         자체 모델 학습·평가
```


## 주요 환경변수

| 이름 | 설명 |
|---|---|
| `LLM_MODE` | `fake` 면 가짜 모델 응답 (부하 테스트용) (비우면 실제) |
| `SAVE_MODE` | `ON`/`OFF` — 호출 기록 파일 저장 (필수) |
| `ANTHROPIC_API_KEY` | 실제 모드에서 필수 |
| `JOB_WORKERS` | 동시 처리 수 |
| `LLM_WRITE_BACKEND` · `VLLM_*` | 글쓰기를 자체 모델로 |
| `BE_CALLBACK_BASE_URL` · `AI_CALLBACK_TOKEN` | 백엔드 콜백 |
| `RABBITMQ_URL` | 큐에서 요청 받기 (비우면 HTTP) |
| `LANGFUSE_*` | 트레이싱 (비우면 트레이싱 안함) |

전체 목록은 `.env.example`.



