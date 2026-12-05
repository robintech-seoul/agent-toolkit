# robin-cloud-onboarding

Onboard **your** project to [Robin-Cloud](https://robin-cloud.com) end-to-end with
an AI agent — no cluster access required. The agent analyzes your repo, generates
the Dockerfiles + nginx + a `robin-deploy.yaml` and a **keyless CI workflow** (zero
repo secrets) that calls the shared `robin-cloud-deploy@v1` workflow, then walks you
through the console setup (project, GitHub App, ECR + building repo, deploy-config,
DB, env/secrets, custom domain + TLS), verifying each step with tools you already
have (`gh`, `curl`, `dig`, the log API).

Distilled from real onboardings and kept in step with the current console — every
landmine (retired console host, unassigned building repo, port 8080, the injected
`postgresql://` URL for async drivers, subpath SPAs, custom-domain TLS, ArgoCD apply
lag) is encoded so your run avoids them.

## Install

```bash
/plugin marketplace add robintech-seoul/agent-toolkit
/plugin install robin-cloud-onboarding@robintech
```

## Use

In your project repo, with Claude Code:

```
/robin-cloud-onboarding:onboard     # or just: "onboard this repo to Robin-Cloud"
```

The `onboard` skill drives the flow. You do the console clicks it hands you; it
writes the repo files and confirms the effect after each step.

## What it produces in your repo

- `<component>/Dockerfile` — one per image (SPA → nginx:8080, Python → uvicorn:8080),
  monorepo-aware (repo-root context).
- `<component>/nginx.conf` — SPA serving (root or subpath).
- `robin-deploy.yaml` — the component list (module, build context, Dockerfile, watch
  globs) that the shared deploy workflow reads at CI time.
- `.github/workflows/deploy-robin-cloud.yml` — a few lines calling
  `robintech-seoul/robin-cloud-deploy@v1`: GitHub OIDC → short-lived project-scoped
  ECR creds → build/push changed components → request deploy. **No secrets.**
- `.dockerignore`.

Templates live in [`templates/`](./templates); the runbook is
[`skills/onboard/SKILL.md`](./skills/onboard/SKILL.md).

## Requirements

- An approved Robin-Cloud console account (https://robin-cloud.com — sign in with
  Google; a first sign-in files a signup request that an admin approves).
- `gh` authenticated + admin on the GitHub repo.
- Default host is `<project>.robin-cloud.com`; custom-domain A records point to
  `3.35.86.196`.
