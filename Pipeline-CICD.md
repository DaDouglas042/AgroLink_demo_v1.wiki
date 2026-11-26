# Pipeline CI/CD — GitHub Actions

Workflow: [`.github/workflows/ci.yml`](https://github.com/DaDouglas042/AgroLink_demo_v1/blob/master/.github/workflows/ci.yml)

**Disparadores:** `pull_request` y `push` sobre las ramas `develop` y `master`.

## 1. Jobs y Ambientes (Dev y Prod)

| # | Job | Cuándo corre | Ambiente | Qué hace |
|---|---|---|---|---|
| 1 | **Lint + Tests** | PR + push | — | ESLint + `tsc --noEmit` + Vitest con cobertura v8 (gate `>= 60%` en API) + resumen y artefactos |
| 2 | **Build Docker images** | PR + push | — | `docker build-push-action` (`push: false`, `load: true`) para API y Web |
| 3 | **UAT (Compose + Smoke tests)** | PR + push | — | `docker compose up` con MySQL + smoke tests contra `/api/salud` y Web `:8080` |
| 4 | **Deploy Dev (Cloudflare Workers + Pages)** | push a `develop` | `dev` | Despliega Backend (`agrolink-api-dev`) + Frontend (`agrolink-web`, rama `develop`) |
| 5 | **Push to Docker Hub** | push a `master` | — | Login con secrets → push de `agrolink-api` y `agrolink-web` (`latest` + `:<sha>`) |
| 6 | **Deploy Prod (Cloudflare Workers + Pages)** | push a `master` | **`production` (aprobación manual)** | Tras aprobación de revisor → despliega Backend (`agrolink-api-prod`) + Frontend (`agrolink-web`, rama `master`) |

```text
PR / push ──► Lint + Tests (cobertura) ──► Build Docker images ──► UAT (Compose + Smoke)
                                                                      │
                        ┌─────────────────────────────────────────────┴──────────────────────────────────────────────┐
                        ▼ (push a develop)                                                                           ▼ (push a master)
              ┌───────────────────────┐                                                                   ┌───────────────────────┐
              │ Deploy Dev            │                                                                   │ Push to Docker Hub    │
              │ Worker dev + Pages dev│                                                                   │ agrolink-api / web    │
              └───────────────────────┘                                                                   └───────────┬───────────┘
                                                                                                                      ▼ (Aprobación manual: Environment production)
                                                                                                          ┌───────────────────────┐
                                                                                                          │ Deploy Prod           │
                                                                                                          │ Worker prod+Pages prod│
                                                                                                          └───────────────────────┘
```

## 2. Herramientas de calidad y observabilidad

| Herramienta | Uso |
|---|---|
| ESLint + TypeScript `--noEmit` | Validación estática en API y Web |
| Vitest + `@vitest/coverage-v8` | Pruebas unitarias + cobertura con umbral mínimo (`statements/lines >= 60%` en API) y artefactos descargables |
| UAT con Docker Compose | Levanta el stack completo (Web + API + MySQL) y valida `/api/salud` y renderizado de Web |
| Cloudflare Workers Observability (APM) | Logs estructurados JSON, trazas de error (`/api/demo-error` con `traceId`), métricas de CPU y requests |

## 3. Secrets configurados

| Secret | Uso |
|---|---|
| `DOCKERHUB_USERNAME` | Namespace real de Docker Hub (`frankdelgado042`) |
| `DOCKERHUB_TOKEN` | PAT de Docker Hub con permisos Read/Write/Delete |
| `CLOUDFLARE_API_TOKEN` | Token de API de Cloudflare (Workers Scripts Edit + D1 Edit + Cloudflare Pages Edit) |
| `CLOUDFLARE_ACCOUNT_ID` | ID de cuenta Cloudflare |

> Los secrets están cifrados en GitHub Actions y nunca se exponen en código ni en logs.

## 4. Bugs encontrados y corregidos durante la integración

| # | Síntoma | Causa raíz | Fix |
|---|---|---|---|
| 1 | `Setup Node` falla: *"Some specified paths were not resolved"* | `develop` estaba atrasada 2 commits (sin `package-lock.json`) | Fast-forward de `develop` a `master` |
| 2 | UAT: `Bind for 0.0.0.0:3306 failed: port is already allocated` | `services: mysql` duplicaba el MySQL de `docker-compose.yml` | Se eliminó el bloque `services:` |
| 3 | Docker Hub: `malformed HTTP Authorization header` | El login usaba `github.repository_owner` (`DaDouglas042`) en vez de `frankdelgado042` | Nuevo secret `DOCKERHUB_USERNAME` |
| 4 | PR bloqueado esperando UAT | El job `uat` solo corría en `push`, no en `pull_request` | `if:` ampliado a `pull_request` |
| 5 | Cloudflare Pages error `10000` | El token inicial solo tenía permisos de Workers/D1 | Renovación de token incluyendo `Cloudflare Pages: Edit` |

---

← [Inicio](Home) · [Estrategia de ramas](Estrategia-de-ramas) · [Pruebas](Pruebas)
