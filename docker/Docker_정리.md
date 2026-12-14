# Docker를 활용한 웹 서비스 배포

학습 기간: 2026.12.10 ~ 2026.12.14 (Day 01 ~ 03)

## 1. Docker의 개념

같은 소스 코드라도 운영체제, Python 버전, 설치된 라이브러리가 다르면 실행 결과가 달라질 수 있다. Docker는 프로그램과 실행 환경을 함께 구성하여 다른 환경에서도 일관되게 실행할 수 있도록 한다.

| 구분 | 설명 |
|---|---|
| Dockerfile | 이미지를 생성하기 위한 명령어를 작성한 파일 |
| Image | 소스 코드, 라이브러리, 실행 환경 등을 담은 정적 템플릿 |
| Container | 이미지로부터 생성된 실행 인스턴스 |

`Dockerfile → build → Image → run → Container`

하나의 이미지로 여러 컨테이너를 생성할 수 있다. 컨테이너는 격리된 실행 환경을 사용하며 커널을 공유한다. macOS에서는 Docker Desktop이 제공하는 Linux 환경에서 Linux 컨테이너가 실행된다.

### 기본 명령어

```bash
docker run -it python:3.10-slim bash
python --version
exit

docker ps -a
docker start 3c0c61a55504
```

실습에서는 로컬 Python 환경을 변경하지 않고 컨테이너 내부에서 Python 3.10.22를 실행했다.

| 명령어 | 역할 |
|---|---|
| `docker images` | 로컬 이미지 목록 확인 |
| `docker run` | 새로운 컨테이너 생성 및 실행 |
| `docker ps` | 실행 중인 컨테이너 확인 |
| `docker ps -a` | 종료된 컨테이너까지 확인 |
| `docker start` | 기존 컨테이너 재실행 |
| `docker stop` | 실행 중인 컨테이너 중지 |
| `docker exec -it 컨테이너 bash` | 실행 중인 컨테이너 내부에서 셸 실행 |

컨테이너를 종료하는 것과 삭제하는 것은 다르다. `run`은 새 컨테이너를 생성하고 `start`는 기존 컨테이너를 다시 실행한다.

## 2. Dockerfile과 이미지 빌드

FastAPI를 컨테이너에서 실행하기 위해 다음과 같이 작성했다.

```python
# main.py
from fastapi import FastAPI

app = FastAPI(title="도커 컨테이너 서버")
```

```dockerfile
FROM python:3.14-slim
WORKDIR /app
COPY main.py main.py
RUN pip install "fastapi[standard]" sqlalchemy pymysql cryptography
CMD ["fastapi", "run", "--reload"]
```

| 명령어 | 역할 |
|---|---|
| `FROM` | 기반 이미지 지정 |
| `WORKDIR` | 컨테이너 내부 작업 디렉토리 지정 |
| `COPY` | Build Context의 파일을 이미지 내부로 복사 |
| `RUN` | 이미지 빌드 중 명령어 실행 |
| `CMD` | 컨테이너 시작 시 실행할 기본 명령어 지정 |

```bash
docker build -t myapp .
docker run -p 9000:8000 myapp
```

`-t`는 이미지 이름을 지정하고 `.`은 현재 디렉토리를 Build Context로 사용한다. `-p 9000:8000`은 호스트의 9000번 포트와 컨테이너의 8000번 포트를 연결한다. 서버는 컨테이너 내부에서 외부 요청을 받을 수 있도록 `0.0.0.0`에 바인딩해야 한다.

Swagger UI: `http://127.0.0.1:9000/docs`

로컬 Python 환경과 컨테이너의 Python 환경은 독립적이므로 로컬에 라이브러리가 설치되어 있어도 이미지 내부에 필요한 라이브러리를 별도로 설치해야 한다.

## 3. Docker Compose

Docker Compose는 여러 컨테이너를 하나의 YAML 파일에서 정의하고 함께 실행 및 관리하는 도구이다.

```yaml
services:
  api:
    build: .
    ports:
      - "9000:8000"
  db:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: password
      MYSQL_DATABASE: fastapi
```

`build`는 Dockerfile로 이미지를 빌드하고, `image`는 기존 이미지를 사용한다. `environment`는 컨테이너에 환경변수를 전달한다. 위 비밀번호는 실습용이다.

```bash
docker compose up -d
docker compose ps
docker compose logs
docker compose down
```

`up -d`는 백그라운드에서 서비스를 실행하고 `down`은 컨테이너와 기본 네트워크를 제거한다. Dockerfile 변경 시 `docker compose up -d --build`로 이미지를 다시 빌드한다.

## 4. MySQL 컨테이너와 서비스 간 통신

```bash
docker exec -it docker-db-1 bash
mysql -u root -p
```

`MYSQL_DATABASE`에 지정한 `fastapi` 데이터베이스는 MySQL의 최초 초기화 시 자동으로 생성된다.

```sql
USE fastapi;
CREATE TABLE user (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50),
    age INT
);
INSERT INTO user (name, age)
VALUES ('alex', 20), ('bob', 30), ('chris', 40);
SELECT * FROM user;
```

실습 결과 `alex`, `bob`, `chris` 데이터 3건을 확인했다.

```python
# connection.py
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker

DATABASE_URL = "mysql+pymysql://root:password@db:3306/fastapi"
engine = create_engine(DATABASE_URL)
SessionFactory = sessionmaker(
    bind=engine,
    autoflush=False,
    autocommit=False,
    expire_on_commit=False,
)
```

동일한 Compose 네트워크에서는 서비스 이름으로 통신할 수 있다. API 컨테이너에서 `localhost`는 자기 자신을 의미하므로 MySQL에 연결할 때는 `db:3306`을 사용한다. 컨테이너 간 통신만 필요하다면 DB 포트를 호스트에 공개하지 않아도 된다.

세션은 직접 생성 후 종료하거나, 컨텍스트 매니저 또는 FastAPI의 의존성 주입을 통해 관리할 수 있다.

## 5. Volume과 Bind Mount

컨테이너를 삭제하고 재생성하면 컨테이너 내부에만 저장한 데이터가 유실될 수 있다. DB 데이터는 컨테이너의 생명주기와 분리하여 관리해야 한다.

```yaml
services:
  api:
    build: .
    ports:
      - "9000:8000"
    volumes:
      - .:/app
  db:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: password
      MYSQL_DATABASE: fastapi
    volumes:
      - local_db:/var/lib/mysql
volumes:
  local_db:
```

| 구분 | Named Volume | Bind Mount |
|---|---|---|
| 예시 | `local_db:/var/lib/mysql` | `.:/app` |
| 저장 위치 | Docker가 관리하는 저장소 | 호스트의 디렉토리 |
| 실습 목적 | DB 데이터 영속성 확보 | 소스 코드 변경 반영 |

Named Volume을 사용하면 `docker compose down` 이후에도 데이터를 유지할 수 있다. `down -v`는 선언된 볼륨까지 삭제하므로 주의해야 한다. 기존 데이터가 새로운 볼륨으로 자동 이전되는 것은 아니다.

Bind Mount는 로컬 디렉토리를 컨테이너에 연결한다. `--reload`와 함께 사용하면 소스 코드 변경 시 FastAPI가 자동으로 재시작된다. 라이브러리 설치 등 이미지 실행 환경 변경은 다시 빌드해야 한다.

## 6. AI 모델 자체 서빙과 동시성 문제

FastAPI는 동기 함수(`def`)에서도 Thread Pool을 이용하고, 비동기 함수(`async def`)에서는 Event Loop를 이용해 여러 요청을 처리할 수 있다.

| 구분 | CPU/GPU Bound | I/O Bound |
|---|---|---|
| 병목 원인 | 연산 처리 속도 | 외부 작업의 응답 대기 |
| 예시 | 직접 모델 추론, 이미지 처리, 해싱 | DB 조회, Redis 통신, 외부 API 호출 |

LLM을 직접 서빙하면 모델이 RAM/VRAM을 차지하고 추론 시 CPU/GPU 자원을 사용한다. 여러 요청이 동시 접근을 안전하게 지원하지 않는 동일한 모델 인스턴스를 공유하면 Context, KV Cache 등 추론 중 사용하는 내부 상태가 충돌할 수 있다(Race Condition). 학습된 가중치가 변경되는 것은 아니다.

### Queue와 Worker

- Queue: 처리할 작업을 저장하는 대기열
- Enqueue: 작업을 대기열에 추가
- Dequeue: 작업을 대기열에서 꺼냄
- Inference Worker: 작업을 가져와 모델 추론을 수행하는 프로그램

한 Worker가 모델을 순차적으로 사용하면 안전하지 않은 동시 접근을 방지할 수 있다. 하지만 Queue가 모델 추론 속도나 처리량 자체를 높이는 것은 아니다. 요청이 많아지면 대기 시간이 길어진다. Worker와 모델 인스턴스를 늘려 처리량을 개선할 수 있지만 RAM/VRAM과 CPU/GPU 자원의 한계가 있다.

외부 API를 이용하면 호출하는 서버 입장에서는 추론 결과를 기다리는 I/O Bound 작업이 되므로 직접 추론 및 하드웨어 관리 부담이 줄어든다. 외부 서버에서는 여전히 추론 연산이 이루어진다.

Queue는 Docker 없이도 구현할 수 있다. Docker를 사용하는 목적은 API와 Worker의 실행 환경을 분리하여 독립적으로 실행, 재시작, 확장 및 배포하기 위해서이다.

## 7. Redis와 Pub/Sub

Redis(Remote Dictionary Server)는 RAM을 주요 저장 공간으로 사용하는 인메모리 데이터 저장소이다. RAM의 빠른 읽기·쓰기 속도를 활용하면서 네트워크를 통해 서로 다른 프로세스에서 데이터를 공유할 수 있다. MySQL과 달리 Key-Value, List 등의 자료구조를 이용하며 Queue, 캐시, Pub/Sub 등에 활용한다.

```bash
docker exec -it docker-redis-1 redis-cli
```

### Redis 기본 명령어

```text
SET name alex
GET name        → "alex"
SET age 20
INCR age        → 21
DEL age         → 1
GET age         → (nil)
```

### Queue 구현

```text
LPUSH queue job1
LPUSH queue job2
LPUSH queue job3
RPOP queue      → "job1"
RPOP queue      → "job2"
RPOP queue      → "job3"
```

`LPUSH`는 왼쪽에 작업을 추가하고 `RPOP`은 오른쪽에서 작업을 꺼낸다. 두 명령을 조합하면 FIFO(First In, First Out) 방식의 Queue를 구현할 수 있다. `BRPOP`은 작업이 없으면 작업이 들어올 때까지 대기할 수 있다.

### Pub/Sub (Publish/Subscribe)

Publisher가 특정 Channel에 메시지를 발행하면 현재 구독 중인 Subscriber에게 전달된다.

```text
# 구독자
SUBSCRIBE news

# 발행자 (별도 Redis 연결)
PUBLISH news hello
```

`PUBLISH`의 반환값은 메시지를 전달한 구독자 수이다. 구독자가 없으면 메시지가 유실되며 이후 구독해도 이전 메시지를 받을 수 없다.

Queue는 작업을 전달하고 Pub/Sub는 추론 결과를 반환하는 데 사용한다.

## 8. API와 Worker 분리 및 모델 파일 관리

```text
docker/
├── api/
│   ├── main.py
│   ├── connection.py
│   └── Dockerfile
├── worker/
│   ├── main.py
│   ├── Dockerfile
│   ├── .dockerignore
│   └── models/
└── docker-compose.yml
```

서비스마다 필요한 라이브러리와 실행 환경이 다르므로 Dockerfile과 Build Context를 분리한다.

```dockerfile
# worker/Dockerfile
FROM python:3.14
WORKDIR /app
COPY . .
CMD ["python", "-u", "main.py"]
```

`-u`는 Python의 출력 버퍼링을 비활성화해 Docker 로그에서 출력 내용을 즉시 확인할 수 있게 한다. Worker에서 `print("Worker")`만 실행하면 프로세스가 종료되므로 컨테이너도 종료된다. FastAPI는 Uvicorn의 이벤트 루프가 HTTP 요청을 계속 기다리기 때문에 실행 상태를 유지한다. Worker 역시 작업을 지속적으로 처리하려면 반복 실행 구조가 필요하다.

```text
# worker/.dockerignore
models/
```

GGUF 모델 파일은 학습된 가중치 등의 데이터이므로 이미지 빌드에서 제외하고 Bind Mount를 통해 실행 시 접근한다. 이미지 용량과 빌드 시간을 줄일 수 있다.

### 최종 Compose 구성 (수업에서 배운 설정 통합)

```yaml
services:
  api:
    build: ./api
    ports:
      - "9000:8000"
    volumes:
      - ./api:/app
  db:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: password
      MYSQL_DATABASE: fastapi
    volumes:
      - local_db:/var/lib/mysql
  redis:
    image: redis:8
  worker:
    build: ./worker
    volumes:
      - ./worker:/app
volumes:
  local_db:
```

## 9. Redis를 활용한 AI 추론 아키텍처

```text
Client → FastAPI → Redis Queue → Inference Worker → Llama
            ↑                         ↓ 추론 결과
            └──── Redis Channel ← Publish
```

1. FastAPI에서 요청별 고유 ID를 생성하고 결과 채널을 구독한다.
2. ID와 사용자 프롬프트를 Queue에 추가한다.
3. Worker가 Queue에서 작업을 가져와 모델 추론을 수행한다.
4. Worker가 요청 ID에 해당하는 채널로 결과를 발행한다.
5. FastAPI가 결과를 수신하고 클라이언트에게 반환한다.

Worker는 시작할 때 모델을 한 번 로딩하고 작업 대기, Dequeue, 추론, Publish를 반복하도록 설계한다. 결과를 발행하기 전에 채널 구독을 완료해야 메시지가 유실되지 않는다.

### API 구현 (수업 마지막 단계)

```python
import redis
import json
import uuid
from fastapi import FastAPI, Body

redis_client = redis.from_url(
    "redis://redis:6379",
    decode_responses=True,
)
app = FastAPI(title="도커 컨테이너 서버")

@app.post("/llama", summary="Llama 호출 API")
def llama_chat_handler(user_prompt: str = Body(embed=True)):
    # [0] 채널 구독 (아직 미구현)
    task_id = str(uuid.uuid4())

    # [1] Queue에 작업 추가
    task = {
        "channel_id": task_id,
        "prompt": user_prompt,
    }
    redis_client.lpush("task_queue", json.dumps(task))

    # [2] 채널에서 결과 대기
    # [3] 클라이언트에게 응답
    return
```

UUID를 문자열로 변환하고 `json.dumps()`를 사용하여 작업 데이터를 Redis에 저장할 수 있는 JSON 문자열로 변환한다. API 이미지에는 `redis` 패키지가 필요하다. 현재 구현은 Enqueue까지 진행했으며 실제 구독, Worker 추론 및 결과 반환은 아직 구현하지 않았다.

## 10. 학습 정리

Docker는 애플리케이션의 실행 환경을 구성하고 격리하며, Docker Compose는 여러 서비스를 통합 관리한다. Volume은 데이터 영속성을 확보하고 Bind Mount는 호스트 파일을 연결한다. Redis와 Worker를 활용하면 API 서버와 AI 모델 추론을 분리하고 작업 전달 및 동시 접근을 제어할 수 있다. 이러한 구조를 통해 각각의 서비스를 독립적으로 운영하고 확장할 수 있다는 것을 배웠다.
