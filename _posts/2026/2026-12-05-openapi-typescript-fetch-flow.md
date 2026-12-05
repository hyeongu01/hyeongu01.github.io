---
layout: post
title: "[OpenAPI] 백엔드 개발자의 프론트 연동 플로우: Swagger + openapi-typescript + Claude Code 에이전트"
categories: [backend, openapi]
tags: [backend, nestjs, nextjs, openapi, swagger, openapi-typescript, openapi-fetch, claude-code]
---

## 상황

백엔드 개발자로 사이드 프로젝트 `algo-route` 를 혼자 만들고 있다.

- **프로젝트**: 풀이 기록을 바탕으로 문제를 추천하고, 성취 분석과 랭킹을 보여주는 서비스
- **백엔드**: NestJS 12, Prisma 7, `@nestjs/swagger`, `@nestjs/authentication` (Redis 세션 쿠키, Google OIDC)
- **프론트**: Next.js 16, React 19, Tailwind CSS 4
- 두 프로젝트는 **git 저장소가 따로** 있다.

프론트는 화면은 다 있는데 전부 목업이었다. `src/data/*` 의 하드코딩 데이터와 `localStorage` 로 돌아가고, API 를 부르는 코드는 하나도 없다.

백엔드 기능을 하나 만들 때마다 프론트에 바로 연결하고 싶었다. 하지만 프론트는 내 주 분야가 아니라서 "뭐가 바뀌었지 → 타입 맞추기 → 목업 걷어내기" 를 매번 손으로 하긴 부담이었다. 그래서 **Swagger 를 계약으로 삼고, 연동은 Claude Code 에이전트에게 맡기는 플로우**를 만들었다. 첫 적용 대상은 Google 로그인이다.

## 역할 나누기: 백엔드는 Swagger 까지만

처음에는 백엔드 저장소에 "프론트 연결" 스킬을 두려고 했다. 방금 만든 기능의 맥락이 백엔드 세션에 있으니까.

그런데 백엔드가 프론트를 알아야 할 이유가 없다. 그래서 이렇게 나눴다.

| 저장소 | 책임 |
|---|---|
| 백엔드 | Swagger 에 요청/응답/에러를 **실제 동작과 똑같이** 노출. 스킬·에이전트 없음 |
| 프론트 | 스펙으로 타입 생성 → 계획 → 병렬 구현. 백엔드에 문제가 있으면 **GitHub 이슈로 요청** |

두 저장소가 직접 대화하는 통로는 **Swagger 와 GitHub 이슈** 두 개뿐이다.

## 전체 플로우

```
[백엔드] 기능 개발 + Swagger 정비 (AGENTS.md 규칙)
        │
        ▼
[프론트] npm run gen        ── .env.local 의 스펙 URL → *.schema.d.ts
        │
        ▼
     /api-plan <이름>        ── 스키마 × 목업 비교 → docs/api-plans/<이름>.md
        │                       백엔드 문제 → GitHub 이슈
        ▼
     (사람이 계획 검토, 이슈 왕복)
        │
        ▼
     /api-implement <이름>   ── wave 별로 api-worker N 개 병렬 (각자 worktree·브랜치)
        │                       wave 끝날 때마다 feat/<이름> 에 머지 + build/tsc/lint
        ▼
     feat/<이름> 완성        ── main 머지·푸시·PR 은 사람이
```

## 1. 백엔드: Swagger 를 "믿을 수 있는 계약" 으로 만들기

프론트가 Swagger 에서 타입을 생성하니까, **문서와 실제 응답이 다르면 플로우 전체가 무너진다.** 처음 확인했을 때 `/auth/me` 는 반환 타입이 추론만 되어 Swagger 응답 스키마가 비어 있었다. 이걸 고치면서 백엔드를 꽤 정리했다.

### 버전별 Swagger 분리

경로를 `/{area}/{version}` 으로 바꾸고 Swagger 도 영역 × 버전별로 나눴다.

| 영역 | 스펙 JSON | UI |
|---|---|---|
| 사용자 | `/api/v1/docs` | `/api/v1/api-docs` |
| AI | `/ai/v1/docs` | `/ai/v1/api-docs` |
| CMS | `/cms/v1/docs` | `/cms/v1/api-docs` |

> Nest 기본 `@Version` 을 쓰면 버전이 영역 앞에 붙어 `/v1/api/...` 가 된다. 그래서 `RouterModule` 경로를 `{area}/{version}` 으로 등록하고, `app.routes.ts` 의 `apiGroups` 한 곳에서 라우팅·모듈 imports·Swagger 문서를 같이 만든다.
{: .prompt-info }

### 공용 응답 봉투

정상 응답은 인터셉터가, 에러 응답은 Exception Filter 가 같은 모양으로 만든다.

```json
// 정상
{ "statusCode": 200, "timestamp": 1796474795831, "message": "ok", "data": { ... } }
// 에러
{ "statusCode": 401, "timestamp": 1796474795842, "message": "Unauthorized",
  "error": { "name": "UnauthorizedException" } }
```

- 에러를 인터셉터가 아니라 **필터**에서 처리한 이유: 가드의 401 은 인터셉터보다 먼저 터져서 인터셉터가 잡지 못한다.
- `@Redirect()` 라우트(OIDC), HTML, 스트림, 204 는 감싸지 않는다. 감싸면 OIDC 로그인이 깨진다.
- Swagger 에는 `@ApiSuccessResponse(UserResponse)` 처럼 라우트마다 `data` 타입을 지정한다. 공통 스키마에 `data: object` 를 박아두면 배열 응답이 `object & T[]` 로 생성되는 문제가 있었다.

### 프론트를 위한 description

`openapi-typescript` 는 description 을 생성된 타입의 JSDoc 주석으로 옮긴다. 그래서 **description 이 곧 프론트 에이전트에게 주는 지시문**이 된다.

```ts
// DateResponse — 프론트는 utc 만 쓰라는 걸 description 에 박아둔다
{ "utc": 1796473805123, "formatted": "2026-12-05 21:30:05" }
// utc: UTC epoch 밀리초. 프론트엔드는 이 값만 사용한다.
// formatted: [디버깅 전용] 프론트엔드에서 사용하면 안 된다.
```

summary·description 은 `@ApiOperation` 대신 메서드 위 JSDoc 으로 쓰도록 `nest-cli.json` 에 `@nestjs/swagger` 플러그인(`introspectComments`)을 켰다.

```ts
/**
 * 로그인 수단 연동 해제
 *
 * @remarks 마지막 하나는 해제할 수 없다 (로그인할 수단이 없어지므로 409).
 */
@Delete(':id')
```

### AGENTS.md 에 규칙으로 고정

정한 것들은 백엔드 `AGENTS.md` 의 "이 프로젝트의 규칙" 섹션에 적었다. 맨 앞에 이유를 적어 둔다: **"프론트가 Swagger 에서 타입을 생성하니 문서와 실제 응답이 같아야 한다."**

- 정상 응답은 `@ApiSuccessResponse(타입)`, 에러는 `type: ErrorResponse`
- 응답 DTO 는 `type/{이름}.response.type.ts`, Prisma 모델을 그대로 반환하지 않음, 날짜는 `DateResponse`
- 컨트롤러마다 `@ApiAuth()` (빠뜨리면 로그인 없이 열린다)
- summary·description 은 JSDoc 주석으로

백엔드 쪽 장치는 이게 전부다. 스킬도 에이전트도 없다.

## 2. 프론트: openapi-typescript + openapi-fetch

### 설치

```bash
npm i openapi-fetch            # 런타임 fetch 래퍼
npm i -D openapi-typescript    # 스펙 → 타입 생성 CLI
```

### 스펙이 여러 개라 스크립트로

Swagger 가 api / cms / ai 세 개이고 프론트는 그중 api, cms 만 쓴다. 스펙 URL 은 `.env.local` 에서 읽도록 작은 스크립트를 만들었다.

```json
"scripts": {
  "dev": "next dev -p 3001",
  "gen:api": "node --env-file=.env.local scripts/gen-openapi.mjs api",
  "gen:cms": "node --env-file=.env.local scripts/gen-openapi.mjs cms",
  "gen": "node --env-file=.env.local scripts/gen-openapi.mjs"
}
```

```js
// scripts/gen-openapi.mjs
import openapiTS, { astToString } from "openapi-typescript";

const TARGETS = {
  api: { env: "API_OPENAPI_URL", out: "src/lib/api/api.schema.d.ts" },
  cms: { env: "CMS_OPENAPI_URL", out: "src/lib/api/cms.schema.d.ts" },
};
// ... 대상별로 process.env[target.env] 를 읽어 openapiTS(new URL(url)) → writeFile
```

- `.env.local` 은 Node 내장 `--env-file` 로 읽어서 dotenv 같은 추가 패키지가 필요 없다 (Node 20.6+).
- 생성된 `*.schema.d.ts` 는 커밋한다. 다시 생성했을 때의 `git diff` 가 곧 "백엔드에서 바뀐 것" 이다.

### 클라이언트와 같은 origin 프록시

```ts
// src/lib/api/client.ts
export const api = createClient<ApiPaths>({
  // 브라우저: same-origin → next.config.ts 의 rewrite 를 거쳐 백엔드로
  // 서버: 백엔드 실제 주소로 직접
  baseUrl: typeof window === "undefined" ? process.env.API_ORIGIN : "",
  credentials: "include",
});
```

```ts
// next.config.ts
async rewrites() {
  if (!API_ORIGIN) return [];
  return [{ source: "/api/v1/:path*", destination: `${API_ORIGIN}/api/v1/:path*` }];
}
```

브라우저는 `localhost:3001/api/v1/...` (Next) 로 요청하고, Next 가 `localhost:3000` (백엔드) 으로 넘긴다. 이렇게 한 이유:

- 브라우저 입장에선 같은 origin 이라 **CORS 와 preflight 가 없다.**
- 백엔드 주소는 서버 env `API_ORIGIN` 한 곳에만 있고 브라우저 번들에 안 들어간다.
- 배포 때 리버스 프록시로 한 도메인에 묶어도 프론트 코드는 그대로다.

생성된 타입은 별칭으로만 꺼내 쓴다. 손으로 같은 타입을 다시 정의하지 않는다.

```ts
// src/lib/api/types.ts
export type User = components["schemas"]["UserResponse"];
export function unwrap<T>(body: Schemas["SuccessResponse"] & { data: T }): T { return body.data; }
export function toDate(d: DateResponse): Date { return new Date(d.utc); } // utc 만 쓴다

// 사용
const { data, response } = await api.GET("/api/v1/users/me");
if (data) return { status: "authenticated", user: unwrap(data) };
```

## 3. Claude Code: 스킬 2개 + 서브에이전트 1개

전부 프론트 저장소에 둔다.

```
.claude/skills/api-plan/SKILL.md       /api-plan <이름>
.claude/skills/api-implement/SKILL.md  /api-implement <이름> (오케스트레이터)
.claude/agents/api-worker.md           작업 하나만 맡는 서브에이전트
docs/api-plans/<이름>.md                계획서 (에이전트끼리 주고받는 문서)
```

### /api-plan: 계획서 + 백엔드 요청

1. 스키마를 읽는다. 없거나 백엔드가 바뀌었으면 `npm run gen` 부터.
2. 목업(`src/data`, `src/lib`)과 그걸 쓰는 화면을 찾는다.
3. Next 16 은 학습 데이터와 다른 부분이 많아서 `node_modules/next/dist/docs/` 를 먼저 읽고, **데이터를 어디서 가져올지(서버 컴포넌트/클라이언트/rewrite) 같은 결정을 계획서에 박아둔다.** 작업자마다 따로 결정하지 않게.
4. 백엔드를 평가한다. 필드 누락, N+1, 페이지네이션 없음, 느슨한 응답 타입 등이 있으면 요청 초안을 쓰고, **사람 확인 후** `gh issue create` 로 백엔드 레포에 올린다.
5. 작업을 **wave** 로 나누고, 작업마다 `owns`(수정할 파일)와 `done-when`(완료 조건)을 적는다. 같은 wave 안에서 한 파일은 한 작업만 소유한다.

auth 계획의 작업 목록은 이렇게 나왔다.

| wave | 작업 |
|---|---|
| 1 | T0 기반: rewrite, 클라이언트, 타입 별칭, `safePath`, `useSession` |
| 2 | T1 로그인·회원가입 → Google, T2 헤더·메뉴·CTA 세션 연동, T3 설정 > 계정 탭 (병렬) |
| 3 | T4 목업 프로필 저장소 제거 |

### /api-implement: wave 단위 병렬 실행

- 통합 브랜치 `feat/<이름>` 을 만든다.
- wave 마다 `api-worker` 를 작업 수만큼 **한 번에** 띄운다 (`isolation: "worktree"`). 각자 독립된 worktree 와 브랜치에서 일한다.
- 작업자가 끝나면 통합 브랜치에 `--no-ff` 로 머지하고 build·tsc·lint 를 돌린다. 다음 wave 는 이 위에서 시작한다.
- `main` 머지, 푸시, PR 은 하지 않는다. 사람 몫이다.

`api-worker.md` 에는 매번 프롬프트에 쓰기 싫은 규칙을 고정했다. 맡은 파일만 고친다, 스키마 파일은 건드리지 않는다, 생성 타입만 쓴다, Next 16 문서를 먼저 본다, 푸시하지 않는다.

> **서브에이전트는 다른 서브에이전트를 띄울 수 없다.** 그래서 "계획 에이전트가 작업 에이전트를 띄우는" 구조는 안 되고, 메인 세션(스킬)이 오케스트레이터가 되어 작업자를 띄운다.
{: .prompt-tip }

## 4. Google 로그인에 실제로 돌려본 과정

### 계획 → 이슈 → 백엔드 → 다시 계획

1. 첫 `/api-plan auth` 는 응답 타입이 전부 빈 스펙으로 돌았다. 그래서 에이전트가 로컬 백엔드에 직접 curl 을 날려 동작을 확인하고, 요청 3건(응답 스키마, 문서와 실제의 차이, `redirectTo` 검증)을 뽑았다.
2. 그 사이 백엔드에서 위의 Swagger 정비를 했다. 계획을 지우고 다시 돌리니 **요청 대부분이 이미 스펙에 반영**돼 있었다. 오히려 계정 연동 API 가 새로 생겨서 "설정 > 계정 탭" 작업이 추가됐다.
3. 에이전트가 `role` 필드를 요청했는데, 관리자는 테이블·API·인증 자체를 따로 둘 거라 빼라고 했다. 이런 **도메인 결정은 사람이 해야** 한다.
4. 남은 요청 하나를 [이슈](https://github.com/hyeongu01/algo-route-be-nestjs/issues/1)로 올렸다: "`redirectTo` 허용 규칙을 Swagger 에 적어달라".
5. 백엔드 세션에서 이슈를 처리하고 코멘트를 달았다. 잘못된 값은 400 이 아니라 **조용히 `/` 로 대체**된다는 사실이 이때 문서로 드러났다.
6. 프론트는 같은 조건으로 미리 거르는 `safePath()` 를 계획에 넣고, 반영 내용을 이슈 댓글로 남겼다.
7. 백엔드 세션이 그 댓글을 읽고 하나를 더 맞췄다. 연동 실패 시 이동 경로를 `/settings` → `/settings/account` 로.

```ts
// 백엔드가 이슈에 준 규칙을 그대로 옮긴 사전 검증
export function safePath(p?: string | null): string | undefined {
  if (typeof p !== "string") return undefined;
  if (p.length <= 2048 && p.startsWith("/") && !p.startsWith("//")
      && !p.includes("\\") && /^[\x21-\x7e]+$/.test(p)) return p;
  return undefined;
}
```

두 Claude 세션이 **GitHub 이슈 하나를 사이에 두고 대화**한 셈이다. 나는 "이슈 확인해", "댓글 달아" 만 했다.

### 구현 결과

`/api-implement auth` 한 번으로 T0 → (T1, T2, T3 병렬) → T4 가 돌았다.

- wave 2 의 세 브랜치가 **충돌 없이** 머지됐다. 파일 소유권을 계획 단계에서 나눠둔 효과다.
- `main` 대비 커밋 13개, 파일 24개 (+557 / −129).
- 로그아웃 상태 검증(401 전달, Google 302, `?error=` 문구, `?next=https://evil.com` 차단)은 작업자들이 백엔드를 띄워 직접 확인했다.
- **실제 Google 로그인은 에이전트가 할 수 없다.** 브라우저에서 사람이 마지막으로 확인했다.

## 5. 겪은 문제들

### 통합 브랜치 하위로 작업 브랜치를 만들 수 없다

`feat/auth` 브랜치가 있는 상태에서 `feat/auth/t1-login` 을 만들면 `cannot lock ref` 에러가 난다. git 은 브랜치를 `.git/refs/heads/` 아래 파일로 저장하는데, `feat/auth` 가 이미 **파일**이라 같은 이름의 **디렉터리**를 만들 수 없기 때문이다. 작업 브랜치는 `feat/auth-t1-login` 처럼 하이픈으로 이었다.

### 프로젝트 안에 생긴 worktree 를 lint 가 같이 검사한다

Claude Code 의 worktree 는 프로젝트 안 `.claude/worktrees/` 에 생긴다. 그래서 `npm run lint` 가 작업자들의 worktree 까지 전부 훑어서 에러가 887개 나왔다. eslint ignore 와 `.gitignore` 에 `.claude/worktrees/` 를 넣어 해결했다.

### worktree 의 node_modules 를 심볼릭 링크로 걸면 Turbopack 빌드가 깨진다

worktree 에는 `node_modules` 가 없다. 매번 `npm i` 하기 싫어서 원본에 심볼릭 링크를 걸었더니 Turbopack 빌드가 깨졌다. macOS 에서는 `cp -cR` (APFS clone) 로 복사하면 디스크도 거의 안 쓰고 빠르다.

### rewrite 대상 env 가 없으면 Next 가 404 를 낸다

브라우저에서 `/api/v1/users/me` 가 404 였다. 백엔드 404 인 줄 알았는데 응답이 `text/html` 이었다. **Next 가 낸 404** 다. `.env.local` 에 `API_ORIGIN` 이 없어서 `rewrites()` 가 빈 배열을 반환했고, Next 는 그 경로를 자기 페이지로 찾다가 404 를 냈다.

- 404 응답의 `Content-Type` 을 보면 어느 서버가 냈는지 바로 구분된다.
- rewrite 는 서버 시작 때 읽으므로 env 를 추가한 뒤 `next dev` 를 재시작해야 한다.

이 문제들은 첫 실행에서 고친 뒤 **스킬·에이전트 정의에 다시 반영**했다. 다음 기능부터는 같은 문제를 안 겪는다.

> 3000 (백엔드) 에서 만든 `__Host-sid` 쿠키가 3001 (프론트) 요청에도 붙는 이유: 쿠키는 포트를 구분하지 않는다. 그래서 Google 콜백이 백엔드로 바로 가도 로컬에서 프록시 구조가 동작한다.
{: .prompt-info }

## 정리

- 백엔드는 **Swagger 를 실제 동작과 똑같이** 만드는 데만 집중한다. 이걸 `AGENTS.md` 규칙으로 고정한다.
- Swagger 의 description 은 사람만 읽는 문서가 아니다. 생성된 타입 주석을 통해 **프론트 에이전트가 읽는 지시문**이 된다.
- 백엔드에 대한 요구는 **GitHub 이슈**로 오간다. 두 저장소, 두 세션이 서로를 몰라도 된다.
- 계획 단계에서 **파일 소유권**을 나누면 병렬 작업이 충돌 없이 머지된다.
- 사람이 하는 일: 도메인 결정(`role` 불필요 같은), 계획 검토, 실제 로그인 확인, 머지·푸시.

다음은 "문제" 도메인이다. 아직 백엔드에 API 가 없어서, 이번엔 `/api-plan` 이 내놓는 백엔드 요청이 곧 API 설계 초안이 될 것 같다.

## 참고

- [openapi-typescript](https://openapi-ts.dev/)
- [openapi-fetch](https://openapi-ts.dev/openapi-fetch/)
- [NestJS OpenAPI](https://docs.nestjs.com/openapi/introduction)
- [NestJS OpenAPI CLI Plugin](https://docs.nestjs.com/openapi/cli-plugin)
- [Next.js rewrites](https://nextjs.org/docs/app/api-reference/config/next-config-js/rewrites)
