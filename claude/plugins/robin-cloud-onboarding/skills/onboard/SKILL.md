---
name: onboard
description: Onboard a project to Robin-Cloud end-to-end. Use when the user wants to deploy THEIR repo (any stack) to Robin-Cloud. Drives the whole flow — analyze the repo, generate Dockerfiles + nginx + a robin-deploy.yaml and a thin keyless CI workflow that calls the shared robin-cloud-deploy@v1 workflow, then guide the console setup (approved account, create project, GitHub App connect, ECR repos with their building repo, project API key, deploy-config with ports/ingress, DB, env vars/secrets, custom domain + TLS) with a verified checkpoint after each step. Assumes NO cluster access (kubectl/tunnel) — verifies via gh, curl, dig, the log API and the console UI.
---

# Robin-Cloud onboarding

Take a customer's repository from "just code" to "running on Robin-Cloud with
keyless CI and HTTPS," driving every step and verifying it. Robin-Cloud runs
containers on k3s; onboarding = **repo files** (Dockerfiles, nginx,
`robin-deploy.yaml`, a thin CI workflow) + **console setup** (project, GitHub App,
ECR + building repo, deploy-config, DB, env/secrets, domain). You (the agent) write
the repo files and drive the console via clear instructions, then confirm the effect.

## Operating constraints (read first)

- **No cluster access.** The customer has no kubectl/tunnel. Verify only with
  tools they have: `gh` (their repo/Actions), `curl` (their domain, the log API),
  `dig` (DNS), and by asking them to read a value off the console UI. Never
  assume kubectl.
- **You can't click the console.** For each console step, give a precise numbered
  instruction, then verify the observable result (a CI run, an HTTP 200, a DNS
  answer) before moving on. One step at a time — confirm, then continue.
- **Console layout.** Everything per project lives under **프로젝트 설정**
  (`https://robin-cloud.com/p/<project>/settings/<section>`), sections:
  일반 / **Git 연결** / **빌드·배포** (ECR 레포지토리 + 배포 설정 cards) /
  **데이터베이스** / **환경 변수·시크릿** / 멤버 / **배포 토큰·API 키** / 위험 영역.
- **Robin-Cloud invariants** (bake these into everything):
  - Every container **listens on 8080** (deploy-config port 「자동」/0 = 8080).
  - Readiness is a **TCP check on that port** — no HTTP health path, no liveness probe.
  - Public entry is **HTTPS 443 only** — 8080 is internal; never put `:8080` in a URL.
  - The ingress forwards paths **without rewriting** — a component at `/api`
    receives `/api/...` and must route it itself.
  - Ingress **HTTP/2 is disabled** (temporary CVE mitigation): HTTP/1.1 only, no gRPC.
  - Default host is **`<project>.robin-cloud.com`**; the gateway/ingress EIP is
    **`3.35.86.196`** (custom domains point here).
  - Console + API: **`https://robin-cloud.com`** (`/api/v1`). `console.robintech.cloud`
    is retired — its `/api` answers 503.
  - No CronJob, init-container or Job support — everything is a long-running Deployment.
- Templates live in `${CLAUDE_PLUGIN_ROOT}/templates/` — read them, don't reinvent.

## Prerequisites (confirm before starting)

1. An **approved** Robin-Cloud console account. Login at **https://robin-cloud.com**
   with 「Google로 계속하기」. There is no invite code any more: a first login
   only files a signup request (「가입 요청이 접수됐습니다」), and a platform admin
   must approve it before login works. If the user sees 「승인 대기 중입니다」,
   stop here — nothing below can be done until they are approved.
2. The repo is on GitHub, the user has `gh` authenticated + admin on the repo.
3. Docker is available if you want to smoke-build locally (optional — CI builds anyway).

(The log API key is issued per project, so it comes after the project exists — Phase 3.)

---

## Phase 0 — Analyze the repo

Do this before writing anything. Determine, by reading the repo:

- **Components** = things that get their own image (a frontend SPA, an admin SPA,
  an API server, a background worker, …). Each maps to an ECR repo
  `<project>-<module>` and a deploy-config component of the **same module name**.
  Check for a monorepo (pnpm/yarn/npm workspaces, `render.yaml`, a
  `packages`/`apps` layout).
- **Per component**: stack + build command + output + **the port it listens on**
  + entrypoint. Frontends: bundler (Vite base?), `dist` dir, which `VITE_*`/public
  env vars the code reads (`grep import.meta.env.VITE_`). Servers: framework, run
  command, **route prefix** (does it already serve under `/api`?), **DB driver**
  (async SQLAlchemy/asyncpg? → needs the scheme rewrite in Phase 1), migrations.
  Workers: nothing to expose (deploy-config expose off), but the TCP readiness
  probe still applies to every component — a worker that opens no port stays
  `0/1` forever. Give it a trivial listener on 8080 (e.g. a tiny health server).
- **Scheduled jobs**: Robin-Cloud has no CronJob. If the repo relies on cron,
  flag it now — run it in-process (a scheduler inside a worker) or keep it elsewhere.
- **Shared/sibling imports**: does a frontend import a sibling package (alias like
  `@ds` → `../design-system`, or a workspace lib)? If so its build context must be
  the **repo root** and the Dockerfile must COPY those siblings.
- **How it talks to its API**: prefer keeping the frontend's API base **relative
  (`/api/v1`)** so it's same-origin behind one host — no CORS, no rebuild on domain change.
- **Database**: Postgres or SQLite? (SQLite = a volume mounted into ONE component.)

State what you found (components, stacks, ports, paths, API base, DB) and confirm
with the user. Also confirm the project name (lowercase letters/digits/hyphens,
≤ 63 chars, starts and ends alphanumeric).

## Phase 1 — Generate repo files

Adapt the templates in `${CLAUDE_PLUGIN_ROOT}/templates/` to what you found:

- **Dockerfile per component** — `Dockerfile.vite-spa` (static SPA → nginx) /
  `Dockerfile.python-server` (uv/pip). Enforce: **listen 8080**, multi-stage.
  The templates `COPY <module>/…` paths, i.e. they are built with the **repo root
  as context** — pair them with `context: .` + `dockerfile: <module>/Dockerfile` +
  `watch` in `robin-deploy.yaml`. (Per-directory context only for a self-contained
  component, with the prefix dropped from its COPY paths.) If a component has no
  Dockerfile, CI falls back to Cloud Native Buildpacks — acceptable for a simple
  app, but a Dockerfile is more predictable; prefer writing one.
- **nginx** per SPA — `nginx-root.conf` for a root SPA, `nginx-subpath.conf` for a
  subpath (see the subpath landmine below).
- **`robin-deploy.yaml`** at the repo root — from `robin-deploy.yaml`: `project`,
  and one entry per component (`module`, `context`, `dockerfile`, and `watch`
  globs — always set `watch` for a `context: .` component, or every change
  rebuilds it).
- **`.github/workflows/deploy-robin-cloud.yml`** — from `deploy-robin-cloud.yml`;
  fill the default branch and, if frontends need build-time values, the
  `build_args` secret. **Keep `console_url: https://robin-cloud.com`** — the shared
  workflow's default host is retired. Don't copy build logic into the repo; it
  lives in `robintech-seoul/robin-cloud-deploy@v1`.
- **`.dockerignore`** at the repo root.
- **App code fixes**:
  - Async Postgres server: the injected `DATABASE_URL` is `postgresql://…`. Rewrite
    the scheme where the engine is created (e.g.
    `url.replace("postgresql://", "postgresql+asyncpg://", 1)`) — the URL can't be
    edited in the console.
  - Migrations: no init containers — run them in the start command before the
    server (`alembic upgrade head && exec uvicorn …`; default replicas = 1).
  - A server exposed at `/api` must serve `/api/...` (no prefix stripping).

**Verify Phase 1 without deploying**: run each component's real build command
locally (e.g. `pnpm --filter <m> build`, `uv lock --check`), optionally
`docker build -f <dockerfile> <context>`. Commit on a branch; you'll merge to
trigger CI in Phase 5.

## Phase 2 — Console: create project + connect GitHub

Instruct the user (verify each):

1. 프로젝트 목록 (`/all/projects`) → **「새 프로젝트」** → 「프로젝트 생성」 dialog:
   name `<project>`, type (웹 서비스 / API 서버 / 정적 사이트 / 배치). This only
   creates the record (the user becomes OWNER); infra comes later on deploy-config save.
2. 프로젝트 설정 → **Git 연결** → **「GitHub App으로 연결」** → authorize on GitHub
   (install the App on the repo/org when GitHub asks — it must have access to this
   repo) → pick this repo on 「연결할 저장소 선택」 → save. More repos can be added later with
   「저장소 추가」.
   - Must start from the **console button** — a direct install from the GitHub App
     page has nothing to bind to the project.
   - Stay logged in through the round-trip.

Verify: the 「GitHub App 연결」 card lists `owner/repo` with its **default branch**.
Only pushes to that branch can deploy (other branches → 403 in CI).

## Phase 3 — ECR repos + building repo, and a log API key

1. 프로젝트 설정 → **빌드·배포** → 「ECR 레포지토리」 card → 「ECR 레포 생성」
   (single-app or monorepo mode): one repo per component, named exactly
   **`<project>-<module>`** with `module` = the `robin-deploy.yaml` module.
   Robin-Cloud never auto-creates them.
2. **Same card, 「빌드하는 저장소」 column: set it to the connected repo for every
   module.** This is mandatory. Without it CI credential vending returns 403
   「이 저장소가 소유한 모듈이 없습니다」, and deploy-config save is blocked for that
   module. The vended credentials only cover the modules this repo owns.
3. 프로젝트 설정 → **배포 토큰·API 키** → 「API 키」 card → issue a key with the
   **로그 조회** (`logs:read`) scope. Requires MANAGER or above in the project
   (the OWNER qualifies). The key (`rbk_…`) is shown once:
   `export ROBIN_LOG_API_KEY=rbk_…`. This is your only window into pods (Phase 7).

Verify: the card shows every `<project>-<module>` with a building repo set; the key works:
```bash
curl -sS -o /dev/null -w '%{http_code}\n' -H "X-Api-Key: $ROBIN_LOG_API_KEY" \
  https://robin-cloud.com/api/v1/projects/<project>/log-sources
# → 200 (an empty sources list is normal before the first deploy); 401/403 = wrong key or missing 로그 조회 scope
```

## Phase 4 — DB + env vars + secrets (if needed)

Do this before the first rollout so pods start with their config.

1. 프로젝트 설정 → **데이터베이스** → create:
   - **PostgreSQL** (in-cluster). The connection URL is **injected automatically**
     into the project secrets as `DATABASE_URL` (key configurable), in the form
     `postgresql://<user>:<pw>@<project>-db.project-<project>.svc.cluster.local:5432/<db>`.
     The password is never shown — don't try to rebuild the URL by hand; consume
     `DATABASE_URL` (with the Phase-1 scheme rewrite for async drivers).
   - **SQLite** — a volume mounted into ONE component; it needs that component's
     deploy-config saved first, so do it after Phase 6.
2. 프로젝트 설정 → **환경 변수·시크릿**:
   - 「환경 변수」 for non-secret runtime config, 「시크릿」 for secrets
     (`SECRET_KEY`, provider keys …). Both are loaded into **every** component via
     `envFrom`; a secret wins over an env var with the same key.
   - Values are never displayed again after saving.
   - **Every save/delete restarts all the project's deployments immediately.**
3. Frontends' public build values (`VITE_*` …) are **build args** — the
   `build_args` secret in the CI workflow (repo Variables/Secrets) — not runtime config.

## Phase 5 — First CI run (push images)

Merge the Phase-1 branch to the default branch, or **Actions → Run workflow**
(manual dispatch builds all components; `only=web,api` narrows it).

Verify with the user's tools:
```bash
gh run list --limit 3
gh run view <run-id> --log-failed   # if red
```
Expected: `plan` lists the components → vend 200 → ECR login → build/push → the
deploy request returns **404 `project_not_onboarded` (tolerated, warning only)**
because deploy-config isn't saved yet. The images are now in ECR.

CI failure → cause:

| Vend/deploy HTTP | Cause | Fix |
|---|---|---|
| 503 on every run | `console_url` missing → default retired host | set `with: console_url: https://robin-cloud.com` |
| 401 | bad OIDC token | `permissions: id-token: write` on the caller |
| 409 | project has no connected repo | Phase 2 |
| 403 not connected / wrong branch | repo not connected to this project, or push to a non-default branch | connect it / deploy from the default branch |
| 403 「소유한 모듈이 없습니다」 | no 「빌드하는 저장소」 assignment | Phase 3 step 2 |
| warning "not in the vended list", push 404 | ECR repo missing or owned by another repo | create it / set its building repo |
| 422 `unknown_component` | module not in deploy-config (after it's saved) | same module names in deploy-config and `robin-deploy.yaml` |
| 422 `tag_not_found` | image tag not in ECR | check the build/push step of that run |
| error "deploy config … not found" | no `robin-deploy.yaml` at the root | add it |

## Phase 6 — Deploy config (ports + ingress) → save

프로젝트 설정 → **빌드·배포** → 「배포 설정」 card, per component:
- **Port**: 「자동」 (= 8080, matches the images).
- **Expose + path**. Recommended single-host layout: **web → `/`**,
  **api/server → `/api`**, extra SPA → **`/<sub>`** (needs the subpath rebuild below).
  Empty path falls back to a name rule (`web|frontend|ui` → `/`, `api|backend` →
  `/api`, else `/<name>`). Workers: expose **off** (no route, still runs).
- **Ingress 호스트**: leave empty for `<project>.robin-cloud.com`, or a custom
  domain (Phase 8). Optional: per-component 「호스트」 (moves a component to its own
  domain), 「추가 호스트」 (extra domains on the same certificate), ingress
  annotations (e.g. a larger upload limit — nginx's default body limit is 1m).
- Pod count / CPU / memory are platform-admin only — customers keep the defaults (1 pod).

**「배포 설정 저장」**. This commits the project chart to gitops; ArgoCD applies it
within **~3 min** (poll — the customer cannot force it). Wait and re-check, don't
re-save. Then make the deploy request real: re-run the workflow (manual dispatch)
so every component gets a deploy with a tag that exists.

## Phase 7 — Verify it's live, then the deploy → logs → fix loop

First the outside view:
```bash
curl -s -o /dev/null -w '%{http_code}\n' https://<project>.robin-cloud.com/        # app → 200
curl -s -o /dev/null -w '%{http_code}\n' https://<project>.robin-cloud.com/<sub>/  # subpath SPA → 200
```

**Then always read the logs** — a frontend can 200 while the server crashloops, and
a customer has no kubectl, so the log API is your only window in:

```bash
API=https://robin-cloud.com/api/v1/projects/<project>
H="X-Api-Key: $ROBIN_LOG_API_KEY"
# responses are wrapped in {status, data:{…}} — read .data.*
# 1. pods/containers and their status (a crashlooping one shows here)
curl -sS -H "$H" "$API/log-sources" | jq '.data.sources'
# 2. tail one pod's logs (&container=<name> for multi-container pods; tail ≤ 5000)
curl -sS -H "$H" "$API/logs?source=<pod>&tail=200" | jq -r '.data.content'
```
(The optional `robin-logs` plugin wraps the same two endpoints; the console also has
a time-range log search for logged-in users.)

**Loop:** deploy → pull logs → match the tail against the table below → apply the fix
→ re-verify. An **env/secret fix** restarts pods immediately on save; a
**code/Dockerfile fix** needs a push (CI rebuilds). Re-pull logs until you see the
healthy marker (e.g. uvicorn's `Application startup complete`) and `curl` returns 200.

### Symptom → cause → fix

| In the logs / status | Cause | Fix |
|---|---|---|
| `ModuleNotFoundError: No module named 'psycopg2'` | async app got the injected `postgresql://` URL | rewrite the scheme to `postgresql+asyncpg://` in code → push |
| pod `0/1` forever, no crash | nothing listening on the deploy-config port (TCP probe) | listen on **8080** (Dockerfile/nginx), or set the port → push |
| `password authentication failed` / `could not translate host name` | app uses its own DB URL instead of the injected one | read `DATABASE_URL`; remove any hand-made DB URL secret |
| `relation "…" does not exist` / migration errors | schema not migrated | run migrations in the start command before the server |
| `KeyError`/`ValidationError` on a config/env at startup | a required env/secret is unset | add it in 환경 변수·시크릿 (grep the app for the name) |
| provider "fail-closed" refusal (e.g. `mock not allowed in prod`) | prod requires the real provider | set the provider + its key as secrets |
| `ImagePullBackOff` | image/tag not in ECR | check the CI build/push; ECR repo + building repo exist |
| server 404 on every `/api/...` route | app expects the prefix stripped | serve under `/api` (root_path / router prefix) |
| 413 on uploads | nginx ingress 1m body limit | ingress annotation `nginx.ingress.kubernetes.io/proxy-body-size` |

If `log-sources` is empty or the pod never appears, the deploy hasn't landed yet
(ArgoCD lag — wait ~3 min) or no deploy request succeeded (check the CI run).

## Phase 8 — Custom domain + TLS (optional)

1. At the customer's DNS: **A record `<domain>` → `3.35.86.196`**. Create it
   **before** adding the host in the console.
2. 「배포 설정」 → **Ingress 호스트** = `<domain>` (or add it under 「추가 호스트」 to
   keep `<project>.robin-cloud.com` too) → save.
3. cert-manager issues a **Let's Encrypt** cert over HTTP-01 once DNS resolves and the
   ingress has the host. Wait a few minutes after DNS propagates (+ the ArgoCD lag).
   - Extra hosts share one certificate — a host that fails validation blocks issuance
     and renewal for **all** of them. Remove a broken host rather than leaving it.
   - A failed ACME challenge is not retried automatically; if the cert never appears
     after DNS is right, ask Robin-Cloud support.

Verify:
```bash
dig +short <domain>                 # → 3.35.86.196
curl -s -o /dev/null -w '%{http_code}\n' https://<domain>/   # → 200, valid cert
```
Relative `/api/v1` means no CORS/rebuild on domain change. If external providers
(OAuth, payments, identity) are enabled, add `<domain>` to their redirect/allow lists.

---

## Landmines (check every one)

- **Retired console host** — the shared workflow defaults `console_url` to
  `console.robintech.cloud`, whose `/api` returns 503. The caller must pass
  `console_url: https://robin-cloud.com`.
- **Building repo** — an ECR repo without 「빌드하는 저장소」 = 403 at vend and a
  blocked deploy-config save.
- **Module names** — `robin-deploy.yaml` module, ECR `<project>-<module>` and the
  deploy-config component must all be the same string.
- **Default branch only** — CI on any other branch gets 403.
- **Ports** — image not on 8080 → TCP readiness fails → pod `0/1` forever.
- **DATABASE_URL** — injected as `postgresql://`; async drivers need the scheme
  rewritten in code. It can't be edited in the console and the password is never shown.
- **No path rewrite** — the `/api` component receives `/api/...`.
- **Subpath SPA** — a `base:'/'` SPA at `/sub` = white screen (its `/assets/*` load
  from the root app). Fix: Vite `base:'/sub/'` + router `basename` + Dockerfile copies
  `dist` to `/usr/share/nginx/html/sub` + `nginx-subpath.conf`.
- **Trailing slash** — a subpath SPA is reached at `/sub/` (the conf 308-redirects bare `/sub`).
- **`:8080` in a URL** — 8080 is the container port; public is 443. Always `https://host/…`.
- **ArgoCD lag** — deploy-config/domain edits apply within ~3 min. Don't re-save; wait.
- **Build context** — a monorepo frontend with context = its own dir can't reach
  shared siblings. Use `context: .` + `dockerfile: <m>/Dockerfile` + explicit `watch`.
- **Deploy 404 on the first run** is EXPECTED (`project_not_onboarded`). After
  deploy-config is saved, re-run the workflow.
- **Env/secret saves restart everything** — batch changes instead of saving one by one.
- **GitHub connect** must start from the console button, while logged in, in one pass.

## Verification cheatsheet (customer-side only)

```bash
gh run list --limit 3 ; gh run view <id> --log-failed               # CI
curl -s -o /dev/null -w '%{http_code}\n' https://<host>/            # app up
dig +short <domain>                                                 # DNS → 3.35.86.196
API=https://robin-cloud.com/api/v1/projects/<project> ; H="X-Api-Key: $ROBIN_LOG_API_KEY"
curl -sS -H "$H" "$API/log-sources" | jq '.data.sources'            # pods/containers
curl -sS -H "$H" "$API/logs?source=<pod>&tail=200" | jq -r '.data.content'  # log tail
```
Pod status / crash reasons come from the log API; config values from the console
UI — never assume kubectl.
