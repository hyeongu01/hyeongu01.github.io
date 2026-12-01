---
layout: post
title: "[Docker] Docker Compose 이해하기: compose.yaml 작성법과 명령어 정리"
categories: [backend, docker]
tags: [backend, docker]
---

## docker compose 란?

docker compose 는 컨테이너의 상태를 목표 상태와 맞추는 명령어.

- 기본적으로 `compose.yaml` 에 정의된 상태와 일치시킨다. 

> **파일 이름은 `compose.yaml` 이 권장된다**
>
> 예전에는 `docker-compose.yml` 을 많이 썼지만, [Docker 공식 문서](https://docs.docker.com/compose/intro/compose-application-model/)에서는 현재 `compose.yaml` 을 권장한다.
> - 기본으로 찾는 파일: `compose.yaml` (권장), `compose.yml`
> - `docker-compose.yaml`, `docker-compose.yml` 은 **하위 호환** 용도로만 지원
> - 여러 개가 같이 있으면 `compose.yaml` 을 우선 사용
>
> `docker-compose` 라는 이름은 예전 v1 (파이썬으로 만든 별도 실행 파일 `docker-compose`) 시절의 흔적이다. 지금은 docker CLI 플러그인인 v2 (`docker compose`, 띄어쓰기) 를 사용한다.
>
> 같은 이유로 파일 맨 위에 적던 `version: "3.8"` 같은 필드도 이제 [obsolete](https://docs.docker.com/reference/compose-file/version-and-name/) 이다. 적어도 무시되고 경고만 출력되므로 적지 않는다.
{: .prompt-info }

## docker compose 의 동작
  1. 지금 떠있는 도커 인스턴스의 상태와 `compose.yaml` 의 상태와 비교
  2. 같으면 그대로 종료, 다르면 생성 혹은 재생성

여기서 의문이 하나 든다. `docker compose 는 어떤 기준으로 상태를 판단할까?`

이때 사용되는 라벨이 3개 있다.
- com.docker.compose.project - 프로젝트 이름
- com.docker.compose.service - 서비스 이름
- com.docker.compose.config-hash - config-hash

위 라벨을 확인하기 위해 테스트용 docker compose 파일을 만들어 확인해 보자.

**compose.yaml**
```yaml
name: compose test
services:
  web:
    image: nginx
    ports:
      - "8080:80"
  db:
    image: mysql
    environment:
      MYSQL_ROOT_PASSWORD: 1234
```

**docker compose 실행 및 설정 출력**
{% raw %}
```bash
# compose.yaml 과 동일한 위치에서 아래 명령어 실행
docker compose up -d # docker compose 실행 명령어 - `-d` 옵션: 백그라운드에서 실행

docker inspect composetest-web-1 --format '{{json .Config.Labels}}' | jq
```
{% endraw %}

**실행 결과**
```json
{
  "com.docker.compose.config-hash": "f3bd03ea666f08645557a71e46313f367713e950177918b309e8a1e5bde8397c",
  "com.docker.compose.container-number": "1",
  "com.docker.compose.depends_on": "",
  "com.docker.compose.image": "sha256:fc7fc95759b787b066d1a0242f7e3f2f930f6fda5fab96dd7548072f593f25ae",
  "com.docker.compose.oneoff": "False",
  "com.docker.compose.project": "composetest",
  "com.docker.compose.project.config_files": "/path/to/temp/compose.yaml",
  "com.docker.compose.project.working_dir": "/path/to/temp",
  "com.docker.compose.service": "web",
  "com.docker.compose.version": "5.7.1",
  "maintainer": "NGINX Docker Maintainers <docker-maint@nginx.com>"
}
```

위 결과에서 중요하게 봐야 할 것은 아래 세 가지이다.
```json
{
  "com.docker.compose.config-hash": "f3bd03ea666f08645557a71e46313f367713e950177918b309e8a1e5bde8397c",
  "com.docker.compose.project": "composetest",
  "com.docker.compose.service": "web"
}
```

1. config-hash
   - 환경변수, 포트정보, 볼륨, 실행 명령어 등을 해시화한 값 
   - 이 값이 다르면 컨테이너를 재생성함 (삭제 후 다시 생성)
2. project
   - compose 이름
   - 기본적으로 compose 파일이 위치한 디렉토리 이름
   - `compose.yaml` 에서 name 으로 지정 가능
3. service
   - 서비스 이름
   - container-number 와 함께 사용되어 컨테이너 이름을 구성함 `{project}-{service}-{container-number}` 형식

## compose.yaml 문법

### 1. 최상단 요소

```yaml
name: app   # 프로젝트 이름 (생략하면 디렉터리 이름) 띄어쓰기 무시, 소문자로 고정

services:    # 컨테이너 정의
networks:   # 네트워크 정의
volumes:    # 명명 볼륨 정의 (컨테이너가 삭제돼도 데이터를 유지할 때 사용)
configs:    # 설정 파일 주입
secrets:    # 민감 정보 주입

include:    # 다른 compose 파일 가져오기
x-anything: # 확장 필드 (공통 설정 재사용, 아래 3-6 참고)
```

service 를 제외한 4개의 정의 요소는 "이름 등록" 하는 역할이다.

### 2. service 정의 키

#### 2-1. 이미지 불러오기 (image or build or both)
```yaml
services:
  web:
    image: nginx:alpine
    # 또는
    build: 
      context: ./web
      dockerfile: Dockerfile
      target: builder           # 멀티스테이지 중 특정 스테이지
      args:                     # Dockerfile 의 ARG 에 전달 (빌드할 때만 사용, 컨테이너 환경변수 X)
        NODE_VERSION: "22"
      cache_from:
        - type=registry,ref=myrepo/web:cache
    pull_policy: always         # never | missing | always | build
    platform: linux/amd64
```

- `image` 만 있으면 이미지를 받아서 실행
- `build` 만 있으면 빌드해서 실행 (이미지 이름은 `{project}-{service}` 로 자동 지정)
- 둘 다 있으면 빌드한 결과에 `image` 의 이름을 붙임 → 빌드한 이미지를 레지스트리에 push 할 때 사용
- `args` 는 `environment` 와 헷갈리기 쉬운데, `args` 는 **빌드 시점**에만 존재하고 `environment` 는 **실행 시점**에 컨테이너 안에 존재한다.
- `pull_policy`
  - `missing`(기본값): 로컬에 없을 때만 pull
  - `always`: 항상 pull
  - `never`: pull 하지 않음 (로컬에 없으면 에러)
  - `build`: 항상 빌드

#### 2-2. 컨테이너 이름, 재시작 정책
```yaml
services:
  web:
    container_name: my-web      # 컨테이너 이름 고정 (기본: {project}-{service}-{number})
    hostname: web               # 컨테이너 내부 hostname
    restart: unless-stopped     # no | always | on-failure | unless-stopped
```

- `container_name` 을 지정하면 이름이 고정되기 때문에 `docker compose up --scale web=3` 처럼 여러 개를 띄울 수 없다.
- `restart`
  - `no`(기본값): 재시작 안 함
  - `always`: 항상 재시작 (도커 데몬 재시작 시에도)
  - `on-failure`: 종료 코드가 0 이 아닐 때만 재시작
  - `unless-stopped`: `always` 와 같지만, 직접 stop 한 컨테이너는 재시작 안 함

#### 2-3. 실행 명령어
```yaml
services:
  app:
    image: node:22
    working_dir: /app                     # 명령어가 실행될 위치 (Dockerfile 의 WORKDIR 덮어쓰기)
    entrypoint: ["docker-entrypoint.sh"]  # Dockerfile 의 ENTRYPOINT 덮어쓰기
    command: ["npm", "run", "start"]      # Dockerfile 의 CMD 덮어쓰기
    user: "1000:1000"                     # 실행 유저 (uid:gid)
```

- `command: npm run start` 처럼 문자열로 적어도 되지만, 배열 형식이 공백이나 따옴표 처리에서 안전하다.

#### 2-4. 환경변수
```yaml
services:
  db:
    image: mysql
    environment:                  # 직접 지정 (map 형식)
      MYSQL_ROOT_PASSWORD: ${DB_PASSWORD:-1234}
      MYSQL_DATABASE: app
    # environment:                # list 형식도 가능
    #   - MYSQL_DATABASE=app
    env_file:                     # 파일에서 불러오기
      - ./db.env
```

여기서 헷갈리는 게 두 가지 있다.

1. `${DB_PASSWORD:-1234}` 같은 **변수 치환**
   - compose 파일을 읽을 때 쉘 환경변수 또는 **프로젝트 디렉토리의 `.env` 파일**에서 값을 가져와 치환한다.
   - `:-1234` 는 값이 없을 때의 기본값
   - `:?에러메시지` 로 쓰면 값이 없을 때 에러를 내고 멈춘다.
2. `env_file`
   - 파일의 내용을 그대로 **컨테이너 안의 환경변수**로 넣는다.

즉, `.env` 는 **compose 파일을 위한 변수**, `env_file` 은 **컨테이너를 위한 변수** 이다.
치환이 잘 되었는지는 `docker compose config` 로 최종 결과를 확인할 수 있다.

#### 2-5. 포트
```yaml
services:
  web:
    ports:
      - "8080:80"             # 호스트 8080 → 컨테이너 80
      - "127.0.0.1:3000:3000" # 로컬에서만 접근 가능하게 바인딩
      - "9000"                # 호스트 포트는 랜덤으로 지정
    expose:
      - "80"                  # 호스트에는 열지 않고 문서화 용도
```

- `ports` 는 `"호스트:컨테이너"` 순서
- 반드시 따옴표로 감싸자. YAML 에서 `22:22` 같은 값은 60진수로 해석될 수 있다.
- 같은 compose 안의 컨테이너끼리는 `ports` 없이도 통신 가능하다. (2-7 참고)
- DB 처럼 외부에 노출할 필요 없는 서비스는 `ports` 를 아예 안 적거나 `127.0.0.1` 로 바인딩하는 것이 안전하다.

#### 2-6. 볼륨
```yaml
services:
  db:
    image: mysql
    volumes:
      - db-data:/var/lib/mysql                     # named volume
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql:ro  # bind mount (읽기 전용)
      - type: tmpfs                                 # long syntax
        target: /tmp

volumes:
  db-data:   # 최상단에서 이름 등록
```

- `이름:경로` → named volume (도커가 관리하는 저장소, 최상단 `volumes` 에 등록 필요)
- `./경로:경로` 또는 `/절대경로:경로` → bind mount (호스트의 파일/폴더를 그대로 연결)
- `:ro` → 읽기 전용
- named volume 은 `docker compose down` 으로 지워지지 않고, `docker compose down -v` 를 해야 지워진다.
  - 반대로 `down -v` 를 습관적으로 쓰다가 DB 데이터를 날리는 경우가 많으니 주의하자.

#### 2-7. 네트워크
```yaml
services:
  app:
    networks:
      - backend
  db:
    networks:
      backend:
        aliases:
          - mysql   # backend 네트워크에서 db 를 mysql 이라는 이름으로도 접근 가능

networks:
  backend:
    driver: bridge
```

- 같은 네트워크 안에서는 **서비스 이름이 곧 hostname** 이다.
  - 그래서 app 에서 DB 에 접속할 때 `localhost:3306` 이 아니라 `db:3306` 으로 접속해야 한다.

#### 2-8. 실행 순서와 헬스체크
```yaml
services:
  app:
    depends_on:
      db:
        condition: service_healthy   # db 의 healthcheck 가 통과된 후 실행
  db:
    image: mysql
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s      # 검사 주기
      timeout: 5s        # 검사 1회 제한 시간
      retries: 5         # 몇 번 실패하면 unhealthy 인지
      start_period: 30s  # 초기 실행 유예 시간 (이 동안의 실패는 무시)
```

- `depends_on: [db]` 처럼 이름만 적으면 **컨테이너가 시작된 순서**만 보장한다. DB 가 접속 가능한 상태인지는 보장하지 않는다.
- `condition`
  - `service_started`(기본값): 컨테이너 시작만 확인
  - `service_healthy`: healthcheck 통과까지 대기
  - `service_completed_successfully`: 해당 컨테이너가 정상 종료될 때까지 대기 (마이그레이션 같은 일회성 작업에 사용)

#### 2-9. 리소스 제한과 로그
```yaml
services:
  app:
    deploy:
      resources:
        limits:
          cpus: "0.5"     # CPU 0.5 개
          memory: 512M    # 메모리 512MB
    logging:
      driver: json-file
      options:
        max-size: "10m"   # 로그 파일 하나의 최대 크기
        max-file: "3"     # 로그 파일 최대 개수
```

- 로그 설정을 안 하면 json-file 로그가 끝없이 쌓여서 서버 디스크가 가득 차는 경우가 있다.

**logging 기본값**

| 옵션 | 기본값 | 의미 |
|---|---|---|
| `driver` | `json-file` | JSON 형식으로 파일에 저장 |
| `max-size` | `-1` (무제한) | 파일 하나가 끝없이 커짐 |
| `max-file` | `1` | 파일 1개만 사용 |
| `compress` | `false` | 지난 로그 파일 압축 안 함 |

**로테이션 동작**
- `{컨테이너 ID}-json.log` 가 `max-size`(10MB) 에 도달하면 `.log` → `.log.1` → `.log.2` 로 이름이 밀리고, `max-file`(3개) 를 넘는 가장 오래된 파일은 삭제된다.
- 그래서 위 설정이면 이 컨테이너의 로그는 최대 약 30MB 만 차지한다.

**주의사항**
- `max-file` 은 현재 쓰고 있는 파일까지 포함한 개수다. (3 이면 현재 1개 + 지난 파일 2개)
- `max-size` 가 있어야 `max-file` 이 동작한다. `max-file` 만 적으면 로테이션이 일어나지 않는다.
- 삭제된 로그는 `docker logs` 로도 볼 수 없다. 오래 보관해야 하면 별도 로그 수집 도구가 필요하다.
- 로그 설정은 컨테이너를 만들 때 정해진다. compose 에서는 설정을 바꾸면 `config-hash` 가 달라져서 `docker compose up -d` 때 컨테이너가 재생성되며 적용된다.
- Docker 가 수집하는 건 컨테이너의 stdout/stderr 출력뿐이다. 앱이 컨테이너 안의 파일에 직접 쓰는 로그는 `docker logs` 에 안 나오고, 로테이션도 적용되지 않는다.

#### 2-10. profiles
```yaml
services:
  app:
    image: my-app
  adminer:
    image: adminer
    profiles: ["debug"]   # 평소에는 실행되지 않음
```

```bash
docker compose up -d                   # app 만 실행
docker compose --profile debug up -d   # app + adminer 실행
```

- 개발용 도구처럼 필요할 때만 띄우고 싶은 서비스에 사용한다.

### 3. 최상단 정의 요소

#### 3-1. networks
```yaml
networks:
  frontend:               # 옵션 없이 이름만 등록 → 전부 기본값
  backend:
    driver: bridge        # 네트워크 종류
    internal: true        # 외부(인터넷) 통신 차단
    name: my-backend      # 실제 네트워크 이름 고정
    ipam:                 # IP 대역 직접 지정
      config:
        - subnet: 172.28.0.0/16
  shared:
    external: true        # compose 밖에서 이미 만든 네트워크 사용 (docker network create shared)
```

`networks` 를 아예 안 적으면 compose 가 `{project}_default` 네트워크를 아래 기본값으로 만들고 모든 서비스를 연결한다.

**1. driver**
- 기본값: `bridge`
- 옵션
  - `bridge`: 호스트 안에 가상 네트워크를 만들어 컨테이너끼리 연결 (거의 모든 경우)
  - `host`: 컨테이너가 호스트 네트워크를 그대로 사용 (격리 없음, `ports` 가 의미 없음)
  - `overlay`: 여러 서버에 걸친 네트워크 (Docker Swarm 용)
  - `none`: 네트워크 없음
- 기본값이 `bridge` 라서 `driver: bridge` 는 생략해도 똑같이 동작한다.

**2. internal**
- 기본값: `false` (외부 통신 가능)
- `true` 로 하면
  - 같은 네트워크의 컨테이너끼리는 통신 가능
  - 인터넷으로 나갈 수 없고, `ports` 로 열어도 외부에서 들어올 수 없다.
- DB 처럼 앱에서만 접근하면 되는 서비스를 가둘 때 사용한다.

**3. name**
- 기본값: `{project}_{네트워크 키}` (예: `myapp_backend`)
- 지정하면 프로젝트 이름 접두사 없이 그 이름으로 고정된다.
- 다른 프로젝트에서 이 네트워크를 가져다 쓸 때 이름을 예측하기 쉬워진다.

**4. external**
- 기본값: `false` (compose 가 `up` 할 때 만들고 `down` 할 때 지움)
- `true` 로 하면 compose 가 네트워크를 만들지도, 지우지도 않는다.
  - 미리 `docker network create` 로 만들어 둬야 하고, 없으면 에러가 난다.
- 서로 다른 compose 프로젝트끼리 통신해야 할 때 사용한다.

**5. ipam**
- 기본값: Docker 가 안 쓰는 대역을 자동 할당
  - `172.17.0.0/16` ~ `172.31.0.0/16` 에서 `/16` 단위로 먼저 할당
  - 다 차면 `192.168.0.0/16` 에서 `/20` 단위로 할당
- 회사 VPN 이나 사내망이 `172.x` 대역을 쓰면 겹쳐서 접속이 안 되는 문제가 생긴다.
  - 이럴 때 `subnet` 으로 겹치지 않는 대역을 직접 지정한다.

#### 3-2. volumes
```yaml
volumes:
  db-data:            # 기본 설정으로 생성 (실제 이름: {project}_db-data)
  legacy-data:
    external: true    # 이미 존재하는 볼륨 사용
```

#### 3-3. configs
```yaml
services:
  web:
    image: nginx
    configs:
      - source: nginx_conf
        target: /etc/nginx/conf.d/default.conf

configs:
  nginx_conf:
    file: ./nginx.conf
```

- bind mount 와 비슷하지만 "설정 파일" 이라는 용도가 명확하게 드러난다.

#### 3-4. secrets
```yaml
services:
  db:
    image: mysql
    environment:
      MYSQL_ROOT_PASSWORD_FILE: /run/secrets/db_password   # 파일 경로로 비밀번호 전달
    secrets:
      - db_password

secrets:
  db_password:                # secret 이름 → 컨테이너 안의 파일 이름이 된다
    file: ./db_password.txt   # 호스트에 있는 원본 파일
```

**왜 텍스트 파일을 따로 두는가?**

`MYSQL_ROOT_PASSWORD: 1234` 처럼 compose 파일에 직접 적으면 비밀번호가 두 군데에 노출된다.
- compose 파일 → git 에 같이 올라간다.
- `docker inspect` → 환경변수가 그대로 보인다.

secret 을 쓰면 실제 값은 `db_password.txt` 에만 있고, compose 파일에는 "어떤 파일을 쓸지" 만 적는다.
이 파일은 반드시 `.gitignore` 에 추가해서 git 에 올리지 않는다.

```text
# .gitignore
db_password.txt
```

**텍스트 파일에는 값만, 줄바꿈 없이 넣는다**

`KEY=VALUE` 형식이 아니라 **비밀번호 값만** 적는다.

```bash
printf '%s' 'MyS3cret!Pass' > db_password.txt   # 줄바꿈 없이 값만 저장
```

- `echo 'MyS3cret!Pass' > db_password.txt` 처럼 만들면 끝에 줄바꿈(`\n`)이 붙는다.
- 에디터로 저장해도 마지막 줄에 줄바꿈이 자동으로 붙는 경우가 많다.
- mysql 공식 이미지는 줄바꿈을 알아서 지우지만, 직접 만든 앱에서 파일을 읽으면 `MyS3cret!Pass\n` 까지 비밀번호로 인식해서 로그인이 실패할 수 있다.

**secret 은 환경변수가 아니라 파일이다**

위 설정으로 실행하면 `db_password` 라는 환경변수가 생기는 것이 아니라, 컨테이너 안에 `/run/secrets/db_password` 라는 **파일**이 생긴다.

```bash
docker compose exec db cat /run/secrets/db_password   # → MyS3cret!Pass (파일 내용 출력)
docker compose exec db env | grep -i password         # → MYSQL_ROOT_PASSWORD_FILE=/run/secrets/db_password 만 출력
```

| 구분 | 이름 | 내용 |
|---|---|---|
| 파일 | `/run/secrets/db_password` | 실제 비밀번호 |
| 환경변수 | `MYSQL_ROOT_PASSWORD_FILE` | 파일 경로 (`/run/secrets/db_password`) |
| 환경변수 | `db_password` | 없음 |

그러면 mysql 은 비밀번호를 어떻게 알까?
1. compose 가 `./db_password.txt` 를 컨테이너의 `/run/secrets/db_password` 에 읽기 전용으로 마운트한다.
2. mysql 이미지의 시작 스크립트(entrypoint)가 `MYSQL_ROOT_PASSWORD_FILE` 에 적힌 경로의 파일을 읽는다.
3. 읽은 값으로 root 비밀번호를 설정한다.

그래서 `docker inspect` 를 보면 파일 경로와 마운트 정보만 보이고, 비밀번호 값은 보이지 않는다.

**주의할 점**

- `_FILE` 환경변수는 **이미지가 지원해야** 동작한다. mysql, postgres 같은 공식 이미지는 지원하지만, 직접 만든 앱은 코드에서 파일을 직접 읽어야 한다.

```ts
import fs from "fs";

const password = fs.readFileSync("/run/secrets/db_password", "utf8").trim(); // 혹시 모를 줄바꿈 제거
```

- 암호화는 아니다. Swarm 이 아닌 일반 compose 에서 secret 은 파일을 bind mount 한 것이라, 컨테이너에 접근할 수 있는 사람은 `cat` 으로 내용을 볼 수 있다. 막아주는 것은 **git, compose 파일, inspect, 환경변수에 노출되는 것** 까지이다.

#### 3-5. include
```yaml
include:
  - ./monitoring/compose.yaml   # 다른 compose 파일의 서비스를 그대로 포함
```

- compose 파일이 커질 때 기능별로 나눠서 관리할 수 있다.
- Docker Compose 2.20 버전부터 사용할 수 있다.

#### 3-6. x- 확장 필드
```yaml
x-common: &common          # &common: YAML 앵커 (이 블록에 이름 붙이기)
  restart: unless-stopped
  logging:
    driver: json-file
    options:
      max-size: "10m"

services:
  web:
    <<: *common            # *common: 앵커 내용 그대로 가져오기
    image: nginx
  app:
    <<: *common
    image: my-app
```

- `x-` 로 시작하는 키는 compose 가 무시한다.
- 그래서 YAML 앵커(`&`, `*`)와 함께 **공통 설정을 한 곳에 모아두는 용도**로 사용한다.
- 서비스가 많아지면 restart, logging 같은 반복 설정을 줄이는 데 꽤 유용하다.

## 전체 예시

위 내용을 합쳐서 nginx + app + mysql 구성을 만들어보면 아래와 같다.

```yaml
name: myapp

x-common: &common
  restart: unless-stopped
  logging:
    driver: json-file
    options:
      max-size: "10m"
      max-file: "3"

services:
  nginx:
    <<: *common
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - app
    networks:
      - frontend

  app:
    <<: *common
    build:
      context: .
      dockerfile: Dockerfile
    env_file:
      - ./app.env
    environment:
      DB_HOST: db          # 서비스 이름으로 접속
      DB_PORT: 3306
    depends_on:
      db:
        condition: service_healthy
    networks:
      - frontend
      - backend

  db:
    <<: *common
    image: mysql:8.4
    environment:
      MYSQL_ROOT_PASSWORD: ${DB_PASSWORD:?DB_PASSWORD 를 .env 에 설정하세요}
      MYSQL_DATABASE: app
    volumes:
      - db-data:/var/lib/mysql
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 30s
    networks:
      - backend            # nginx 와 분리 → nginx 에서는 db 에 접근 불가

networks:
  frontend:
  backend:

volumes:
  db-data:
```

- 외부에 열린 포트는 nginx 의 80 하나뿐이다.
- db 는 backend 네트워크에만 있어서 nginx 에서는 접근할 수 없고, app 만 접근할 수 있다.

## 자주 쓰는 명령어

모든 명령어는 `compose.yaml` 이 있는 디렉토리에서 실행한다.

### 실행 / 종료

```bash
docker compose up -d                   # 전체 실행 (변경된 서비스만 재생성)
docker compose up -d app               # 특정 서비스만 실행
docker compose up -d --build           # 이미지 다시 빌드 후 실행
docker compose up -d --force-recreate  # 변경 여부 상관없이 전부 재생성
docker compose up -d --remove-orphans  # compose 파일에서 지운 서비스의 컨테이너 정리

docker compose down                    # 컨테이너 + 네트워크 삭제 (볼륨은 유지)
docker compose down -v                 # 볼륨까지 삭제 (DB 데이터 삭제 주의)
```

- `up` 은 몇 번을 실행해도 바뀐 부분만 반영하기 때문에, compose 파일을 수정한 뒤에는 `up -d` 만 다시 실행하면 된다.

### 상태 확인

```bash
docker compose ps        # 실행 중인 컨테이너 목록 (상태, 포트, healthcheck 결과)
docker compose ps -a     # 종료된 컨테이너까지 포함
docker compose top       # 컨테이너 안에서 실행 중인 프로세스
docker compose images    # 각 서비스가 사용하는 이미지
```

### 로그 확인

```bash
docker compose logs                    # 전체 서비스 로그
docker compose logs app                # app 로그만
docker compose logs -f app             # app 로그 실시간 확인 (Ctrl + C 로 종료)
docker compose logs --tail 100 app     # 마지막 100줄만
docker compose logs --since 10m app    # 최근 10분 로그만
docker compose logs -t app             # 시간 표시
```

- 옵션은 같이 쓸 수 있다. 예) `docker compose logs -f --tail 100 app`
- 컨테이너가 바로 죽는 경우 `docker compose ps -a` 로 종료 코드를 확인하고 `logs` 로 원인을 찾는다.

### 컨테이너 관리

```bash
docker compose stop app        # 정지 (컨테이너는 남아 있음)
docker compose start app       # 정지된 컨테이너 다시 시작
docker compose restart app     # 재시작

docker compose exec app sh                     # 실행 중인 컨테이너에 접속
docker compose exec db mysql -uroot -p         # 실행 중인 컨테이너에 명령 실행
docker compose run --rm app npm run migration  # 일회성 컨테이너로 명령 실행 후 삭제
```

- `restart` 는 compose 파일의 변경 사항을 **반영하지 않는다.** 설정을 바꿨다면 `up -d` 를 사용해야 한다.
- `exec` 는 이미 떠 있는 컨테이너 안에서, `run` 은 새 컨테이너를 만들어서 실행한다.

### 이미지 관리

```bash
docker compose pull              # image 로 지정된 이미지 최신으로 받기
docker compose build             # build 로 지정된 이미지 빌드
docker compose build --no-cache  # 캐시 없이 처음부터 빌드
```

- `pull` 이나 `build` 만으로는 실행 중인 컨테이너가 바뀌지 않는다. 이후 `up -d` 를 실행해야 새 이미지로 재생성된다.

### config 확인

```bash
docker compose config             # 변수 치환, include 등이 모두 적용된 최종 compose 파일 출력
docker compose config -q          # 문법 검사만 (문제 없으면 아무것도 출력하지 않음)
docker compose config --services  # 서비스 이름 목록
docker compose config --volumes   # 볼륨 이름 목록
docker compose config --hash="*"  # 서비스별 config-hash 출력
```

- `.env` 값이 제대로 들어갔는지, `x-` 확장 필드와 앵커가 어떻게 합쳐졌는지 확인할 때 유용하다.
- `config` 출력에는 환경변수 값이 그대로 나오므로, 공유하거나 로그에 남길 때 비밀번호 노출에 주의하자.

### 다른 파일 이름 사용

```bash
docker compose -f compose.prod.yaml up -d   # 다른 이름의 파일 사용
```
