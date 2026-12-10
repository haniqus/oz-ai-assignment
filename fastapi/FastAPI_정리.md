# FastAPI를 활용한 인공지능 모델 서빙


## 1. FastAPI와 웹 API

FastAPI는 Python의 타입 힌트를 활용하는 비동기 웹 프레임워크이다. 요청 데이터 검증과 API 문서 자동 생성 기능을 제공한다.

- 가상환경(.venv): 프로젝트별 Python 라이브러리 및 의존성 관리
- Routing: HTTP 메서드와 URL 경로에 따라 실행할 핸들러 함수 결정
- Decorator: `@app.get()` 등을 이용해 함수와 API 경로 연결
- HTTP는 무상태(Stateless)이므로 필요한 상태는 서버에서 별도로 관리

```bash
python -m venv .venv
source .venv/bin/activate
pip install "fastapi[standard]"
fastapi dev main.py
```

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def root_handler():
    return {"ping": "pong"}
```

Swagger UI(`http://127.0.0.1:8000/docs`)에서 API 요청과 응답을 테스트할 수 있다.

## 2. 요청 데이터와 응답 데이터

| 구분 | 역할 | 예시 |
|---|---|---|
| Path | URL 경로에 포함된 값 | `/posts/1` |
| Query | 검색 및 필터링 조건 | `/posts/search?q=python` |
| Body | 요청 본문에 전달되는 데이터 | JSON |
| response_model | 응답 데이터의 형식 검증 및 필터링 | `PostResponse` |

Pydantic의 `BaseModel`로 데이터 구조를 정의하고 `Field`, `Path`, `Query` 등으로 입력 조건을 설정한다. `ge`, `gt`, `le`, `lt`는 각각 이상, 초과, 이하, 미만을 의미한다. 잘못된 요청 데이터는 일반적으로 422 응답을 반환한다.

```python
from fastapi import Path, Query, Body
from pydantic import BaseModel, Field

class CreatePostRequest(BaseModel):
    title: str = Field(min_length=1)
    content: str

class PostResponse(BaseModel):
    id: int
    title: str
    content: str

@app.get("/posts/search")
def search_posts(q: str = Query(min_length=2)):
    return {"keyword": q}

@app.get("/posts/{post_id}")
def get_post(post_id: int = Path(ge=1)):
    return {"id": post_id}
```

고정 경로(`/posts/search`)는 동적 경로(`/posts/{post_id}`)보다 먼저 등록한다. `Body(embed=True)`를 사용하면 단일 값도 `{"user_prompt": "질문"}` 형태로 받을 수 있다. `response_model`은 누락된 필수 값을 자동으로 만들어 주지는 않는다.

## 3. CRUD API

| 작업 | HTTP 메서드 | 경로 | 대표 성공 상태 코드 |
|---|---|---|---|
| Create | POST | `/posts` | 201 |
| Read | GET | `/posts`, `/posts/{post_id}` | 200 |
| Update | PATCH | `/posts/{post_id}` | 200 |
| Delete | DELETE | `/posts/{post_id}` | 204 |

PATCH는 일부 필드만 수정하는 데 사용한다. 수정할 필드의 기본값을 `None`으로 설정하면 생략된 값을 구분할 수 있다(현재 실습에서는 명시적으로 전달한 null도 수정하지 않는다).

```python
from fastapi import HTTPException

class UpdatePostRequest(BaseModel):
    title: str | None = None
    content: str | None = None

# 게시물 조회 결과가 없는 경우
if post is None:
    raise HTTPException(status_code=404, detail="존재하지 않는 게시물입니다.")
```

## 4. 데이터베이스와 SQLAlchemy

ORM(Object Relational Mapping)은 DB 테이블과 Python 객체를 연결하여 객체 중심으로 데이터를 관리하는 방식이다. 실습에서는 SQLite와 SQLAlchemy를 사용했다.

- Engine: DB 연결 및 연결 자원 관리
- Session: DB 조회, 객체 변경, 트랜잭션 처리 단위
- SessionFactory: 세션 생성 객체
- `Depends()`: API에 필요한 세션을 의존성 주입으로 제공
- `with`와 `yield`: 세션 생성 및 종료를 공통 함수로 관리

```python
from sqlalchemy import create_engine, select
from sqlalchemy.orm import sessionmaker
from fastapi import Depends

engine = create_engine("sqlite:///./app.db", echo=True)
SessionFactory = sessionmaker(bind=engine, expire_on_commit=False)

def get_session():
    with SessionFactory() as session:
        yield session

@app.get("/posts", response_model=list[PostResponse])
def get_posts_handler(session=Depends(get_session)):
    result = session.execute(select(Post))
    return result.scalars().all()
```

| 메서드 | 역할 |
|---|---|
| `select(Post)` | 조회할 ORM 모델에 대한 SQL 표현식 생성 |
| `execute()` | SQL 실행 |
| `scalar()` | 첫 행의 첫 번째 값 또는 None 반환 |
| `scalars().all()` | 각 행의 첫 번째 값(여기서는 Post 객체) 목록 반환 |
| `add()` | 세션에 새로운 객체 등록 |
| `delete()` | 삭제 대상 객체 등록 |
| `commit()` | 변경 사항을 flush하고 트랜잭션 확정 |
| `rollback()` | 확정되지 않은 트랜잭션 취소 |

## 5. 동기와 비동기 프로그래밍

동기 방식은 현재 작업이 끝날 때까지 다음 작업을 진행하지 않는다. 비동기 방식은 I/O 대기 중 실행권을 이벤트 루프에 반환하여 다른 코루틴을 실행할 수 있다.

- Coroutine: `async def` 함수 호출 시 생성되는 객체
- Event Loop: 코루틴의 실행 및 대기 상태 관리
- `await`: awaitable의 결과를 기다리며 필요할 때 실행권 양보
- I/O Bound: DB 조회, 파일 및 네트워크 통신 등 대기 중심 작업
- CPU/GPU Bound: 모델 추론 등 연산 중심 작업

```python
import asyncio

async def task():
    await asyncio.sleep(2)

async def main():
    await asyncio.gather(task(), task())

asyncio.run(main())
```

수업 실습에서는 2초 대기 작업 두 개를 동기적으로 실행했을 때 약 4초, 비동기적으로 실행했을 때 약 2초가 걸렸다. 비동기는 단일 작업 자체를 빠르게 하기보다는 대기 시간을 활용하여 전체 처리량(Throughput)을 높이는 데 목적이 있다.

## 6. FastAPI의 스레드 풀과 백그라운드 작업

FastAPI는 일반 `def` 엔드포인트를 스레드 풀에서 실행한다. `async def` 엔드포인트에서는 블로킹 동기 함수를 직접 실행하지 않도록 주의한다.

| 구분 | run_in_threadpool() | BackgroundTasks |
|---|---|---|
| 목적 | 블로킹 동기 작업을 스레드 풀에 위임 | 응답 이후 후속 작업 실행 |
| 결과 대기 | O | 기존 응답에서는 X |
| 사용 예 | 동기 라이브러리 호출 결과 반환 | 이메일 발송, 로그 기록 |

```python
from fastapi.concurrency import run_in_threadpool

# 비동기 함수 내부에서 사용하는 예시
result = await run_in_threadpool(sync_function, argument)

# BackgroundTasks 객체에 후속 작업 등록
background_tasks.add_task(send_email, email_list)
```

`add_task()`는 함수를 실행하는 것이 아니라 등록하므로 await가 필요 없다. FastAPI의 기본 AnyIO 스레드 풀 동시 작업 한도는 40 토큰이며, `lifespan()`에서 조정할 수 있다. 이는 서버 전체의 최대 접속자 수를 의미하지 않는다. 스레드가 너무 많으면 자원 사용량도 증가한다.

## 7. SQLAlchemy 비동기 전환

```bash
pip install "sqlalchemy[asyncio]" aiosqlite
```

```python
from sqlalchemy.ext.asyncio import create_async_engine, async_sessionmaker

async_engine = create_async_engine("sqlite+aiosqlite:///./app.db")
AsyncSessionFactory = async_sessionmaker(
    bind=async_engine, expire_on_commit=False
)

async def get_async_session():
    async with AsyncSessionFactory() as session:
        yield session

@app.get("/posts", response_model=list[PostResponse])
async def get_posts_handler(session=Depends(get_async_session)):
    result = await session.execute(select(Post))
    return result.scalars().all()
```

CRUD 로직은 동일하며 세션과 함수 선언, 비동기 메서드 호출 부분만 변경한다.

| await 필요 | await 불필요 |
|---|---|
| `session.execute()` | `select()` |
| `session.commit()` | `session.add()` |
| `session.delete()` | `result.scalar()`, `result.scalars().all()` |

`delete()`는 연관 객체를 추가 조회할 가능성이 있어 AsyncSession에서 비동기 메서드로 정의되어 있다. 실제 추가 조회가 없더라도 await가 필요하다. 이미 정의된 라이브러리 메서드는 awaitable 여부를 기준으로 await 사용을 판단한다.

## 8. LLM의 기본 원리

LLM은 학습한 파라미터를 이용해 문맥에 맞는 다음 토큰을 반복적으로 예측하는 모델이다.

`텍스트 → Tokenization → Token ID → Embedding → Transformer → 다음 토큰 예측`

- Tokenization: 텍스트를 처리 단위인 토큰으로 분리하고 ID로 변환
- Embedding: 토큰 ID를 숫자 벡터로 변환
- Transformer / Attention: 토큰 간 관련성을 계산하고 문맥을 반영
- 학습(Training): 모델 파라미터 최적화
- 추론(Inference): 학습된 파라미터로 새로운 입력에 대한 결과 생성
- 양자화(Quantization): 파라미터의 표현 정밀도를 낮춰 메모리 사용량을 줄이는 기법

GPT, Claude, Gemini는 언어 생성 원리는 유사하지만 학습 데이터, 모델 구조, 토크나이저 및 학습 방식이 달라 서로 다른 답변을 생성할 수 있다.

## 9. 로컬 LLM 모델 서빙

실습 모델은 Llama 3.2 1B Instruct의 양자화 GGUF 모델이다. `llama.cpp`는 추론 엔진이고 `llama-cpp-python`은 Python에서 이를 사용할 수 있게 해주는 라이브러리이다.

```bash
pip install llama-cpp-python
```

| 설정 | 역할 |
|---|---|
| `n_ctx` | 입력과 생성 토큰을 포함하는 컨텍스트 크기 |
| `n_threads` | CPU 추론 스레드 수 |
| `max_tokens` | 생성할 최대 토큰 수 |
| `temperature` | 토큰 선택 확률 분포와 다양성 조절 |

`lifespan()`에서 서버 시작 시 모델을 로드하고 `app.state`에 저장하면 요청마다 모델을 다시 로드하지 않아도 된다.

```python
from contextlib import asynccontextmanager
from llama_cpp import Llama
from fastapi import FastAPI, Request, Body
from fastapi.responses import StreamingResponse

@asynccontextmanager
async def lifespan(app):
    app.state.llm = Llama(
        model_path="./models/Llama-3.2-1B-Instruct-Q4_K_M.gguf",
        n_ctx=4096, n_threads=2, verbose=False,
        chat_format="llama-3",
    )
    yield

app = FastAPI(lifespan=lifespan)
```

## 10. 스트리밍과 대화 문맥 유지

Streaming은 전체 답변이 완성되기 전에 생성된 텍스트 조각을 전달하는 방식이다. 전체 추론 속도 자체를 높이는 것은 아니지만, 첫 결과를 받는 시간(TTFT)을 줄여 사용자 경험을 개선한다.

Generator는 호출 시 객체를 반환하고 `next()` 또는 `for`문을 통해 `yield`까지 실행된다. 실행 상태를 유지하며 모든 값이 반환되면 `StopIteration`으로 종료된다. `StreamingResponse`는 이러한 반복 가능한 객체에서 데이터를 순차적으로 가져온다.

```python
context = [{"role": "system", "content": "짧게 답변해 줘."}]

@app.post("/chats")
def create_chat_handler(request: Request, user_prompt: str = Body(embed=True)):
    llm = request.app.state.llm
    context.append({"role": "user", "content": user_prompt})

    def token_generator():
        response = llm.create_chat_completion(
            messages=context, max_tokens=256,
            temperature=0.7, stream=True,
        )
        assistant_prompt = ""
        for chunk in response:
            token = chunk["choices"][0]["delta"].get("content")
            if token:
                assistant_prompt += token
                yield token
        context.append({"role": "assistant", "content": assistant_prompt})

    return StreamingResponse(token_generator(), media_type="text/plain")
```

```bash
curl -N -X POST http://127.0.0.1:8000/chats \
  -H 'Content-Type: application/json' \
  -d '{"user_prompt":"Python이 뭐야?"}'
```

- System Prompt: 모델의 행동 및 규칙 지정
- User Prompt: 사용자의 현재 요청
- Assistant Message: 모델이 이전에 생성한 답변
- Context: 현재 추론에 사용하는 대화 내역 등의 정보
- Memory: 대화방을 넘어 활용할 사용자 정보 등을 별도로 관리하는 기능

LLM은 이전 대화를 자동으로 기억하는 것이 아니므로 대화 기록을 다음 추론에 전달한다. Context Window 한도를 고려해 최근 대화 위주로 사용하거나 이전 내용을 요약한다. 위 실습의 전역 리스트는 단일 사용자 테스트용이며, 실제 서비스에서는 사용자별 기록 분리와 DB 저장, 모델 동시 접근 제어가 필요하다. `text/plain`은 실습의 원시 텍스트 전송을 명확히 표현한 것이며, SSE를 사용할 경우 별도의 `data:` 이벤트 형식이 필요하다. Prompt Injection 방어는 시스템 프롬프트 외에도 입력·출력 검증과 권한 제어가 필요하다.

## 11. 외부 AI API와 Structured Output

AI 서비스는 모델을 직접 서빙하거나 외부 API에 추론을 위임하는 방식으로 구현할 수 있다. 외부 API 방식은 자체 모델 로드가 불필요하고 네트워크 I/O 대기가 주된 작업이 된다.

API Key는 환경변수나 `.env`로 관리하고 GitHub에 올리지 않는다. Structured Output은 AI 응답을 정의된 데이터 구조로 받아 DB 저장이나 후속 로직에 활용하는 방식이다.

```bash
pip install openai
```

```python
from openai import AsyncOpenAI
from pydantic import BaseModel, Field

client = AsyncOpenAI()  # OPENAI_API_KEY 환경변수 사용

class OpenAIResponse(BaseModel):
    result: str
    keywords: list[str] = Field(description="주요 키워드 3개")
    confidence: float = Field(ge=0, le=1)

@app.post("/chat-gpt")
async def call_chat_gpt(user_prompt: str = Body(embed=True)):
    response = await client.responses.parse(
        model="gpt-4.1-mini",
        input=[
            {"role": "system", "content": "한 줄로 짧게 답변"},
            {"role": "user", "content": user_prompt},
        ],
        text_format=OpenAIResponse,
    )
    return {"output": response.output_parsed}
```

일반 응답은 `responses.create()`와 `output_text`, 구조화된 응답은 `responses.parse()`와 `output_parsed`를 활용한다. 모델이 생성한 confidence는 검증된 정답 확률이 아니며, 파싱 결과가 없는 응답도 실제 서비스에서는 처리해야 한다.

외부 API 스트리밍은 비동기 제너레이터로 이벤트를 기다리면서 클라이언트에게 전달할 수 있다.

```python
async def event_generator():
    async with client.responses.stream(
        model="gpt-4.1-mini", input=user_prompt,
        text_format=OpenAIResponse,
    ) as stream:
        async for event in stream:
            if event.type == "response.output_text.delta":
                yield event.delta
```

이 제너레이터를 `StreamingResponse(event_generator(), media_type="text/plain")`에 전달한다. 구조화된 응답을 스트리밍하면 JSON 텍스트 조각이 전달되며, 완성된 객체가 조각마다 반환되는 것은 아니다.

## 12. 동시 요청 처리와 모델 서빙

웹 서버의 동시 요청 처리와 모델의 동시 추론은 서로 다르다. 스레드 풀이 여러 요청을 처리하더라도 공유 Llama 객체 하나에 동시에 접근하면 내부 상태가 충돌할 수 있다.

- Lock: 공유 모델의 동시 접근 제한
- Queue: 처리 가능한 모델이 생길 때까지 요청 대기
- 다중 모델 인스턴스: 요청을 분배하여 독립적으로 추론
- Batching: 여러 요청을 묶어 효율적으로 추론
- RPS(Requests Per Second): 초당 요청 수

대규모 서비스에서는 여러 서버와 GPU를 활용하고, 요청량과 처리 능력에 따라 추론 자원과 학습 자원을 배분한다. 인스턴스 수가 늘어나면 메모리 및 연산 자원도 추가로 필요하므로 실제 처리량을 기준으로 확장해야 한다.

## 마무리

FastAPI의 요청·응답 처리와 CRUD 구현에서 시작하여 DB 연동, 비동기 처리, LLM 추론 API, 스트리밍 및 대화 문맥 관리까지 학습했다. AI 서비스 구현에서는 모델의 성능뿐만 아니라 데이터 검증, 서버의 동시 처리, 사용자별 상태 관리와 자원 관리도 중요하다.
