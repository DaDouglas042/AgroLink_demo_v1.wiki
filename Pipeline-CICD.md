# Pipeline CI/CD — GitHub Actions

Workflow: [`.github/workflows/ci.yml`](https://github.com/DaDouglas042/AgroLink_demo_v1/blob/master/.github/workflows/ci.yml)

**Disparadores:** `pull_request` y `push` sobre las ramas `develop` y `master`.

## 1. Jobs

| # | Job | Cuándo corre | Qué hace |
|---|---|---|---|
| 1 | **Lint + Tests** | PR + push | ESLint + `tsc --noEmit` + Vitest en API y Web |
| 2 | **Build Docker images** | PR + push | `docker build-push-action` con `push: false` y `load: true` (valida sin publicar) |
| 3 | **UAT (Compose + Smoke tests)** | PR + push | `docker compose up` con MySQL + pruebas de humo contra `/api/salud` |
| 4 | **Push to Docker Hub** | solo push a `master` | Login con secrets → push de `agrolink-api` y `agrolink-web` con tags `latest` y `:<sha>` |
| 5 | **Deploy to Cloudflare** | solo push a `master` | `wrangler deploy` de la PWA a Cloudflare Pages |

```
                 ┌────────────────┐
   PR ──────────►│ Lint + Tests   │
   push ────────►│ Build images   │
                 │ UAT + smoke    │   ← los 3 checks exigidos por la
                 └────────┬───────┘     branch protection
                          │ (solo push a master)
                          ▼
                 ┌────────────────┐
                 │ Push Docker Hub│──► docker.io/frankdelgado042/agrolink-*
                 └────────┬───────┘
                          ▼
                 ┌────────────────┐
                 │Deploy Cloudflare│──► *.pages.dev
                 └────────────────┘
```

## 2. Herramientas de calidad en el pipeline

| Herramienta | Uso en el pipeline |
|---|---|
| ESLint | Job 1: lint sobre `apps/api` y `apps/web` (falla el PR si hay errores) |
| TypeScript `--noEmit` | Job 1: typecheck estricto |
| Vitest + cobertura v8 | Job 1: pruebas unitarias con reporte de cobertura |
| Pruebas de humo (smoke) | Job 3 (UAT): `curl` contra `/api/salud` y flujo mínimo tras `compose up` |

## 3. Secrets

| Secret | Uso |
|---|---|
| `DOCKERHUB_USERNAME` | Namespace real de Docker Hub (`frankdelgado042`) — **no** es el usuario de GitHub |
| `DOCKERHUB_TOKEN` | PAT de Docker Hub con permisos Read/Write/Delete |
| `CLOUDFLARE_API_TOKEN` | Token de API de Cloudflare para `wrangler` |
| `CLOUDFLARE_ACCOUNT_ID` | ID de cuenta Cloudflare |

> Los 4 secrets están cifrados con la public key del repo (libsodium sealed box); jamás se almacenan en claro ni se imprimen en los logs.

## 4. Bugs encontrados y corregidos durante la integración

| # | Síntoma | Causa raíz | Fix |
|---|---|---|---|
| 1 | `Setup Node` falla: *"Some specified paths were not resolved"* | `develop` estaba atrasada 2 commits (sin `package-lock.json`) | Fast-forward de `develop` a `master` |
| 2 | UAT: `Bind for 0.0.0.0:3306 failed: port is already allocated` | El job definía un `services: mysql` **y** Compose levantaba otro MySQL en el mismo puerto | Se eliminó el bloque `services:` (redundante) |
| 3 | Docker Hub: `malformed HTTP Authorization header` | El login usaba `github.repository_owner` (`DaDouglas042`), pero el namespace de Docker Hub es `frankdelgado042` | Nuevo secret `DOCKERHUB_USERNAME` usado en tags y login |
| 4 | El PR quedaba bloqueado para siempre | El job UAT solo corría en `push`, no en `pull_request` — y la protección lo exige como check | `if:` ampliado para correr también en PRs |

## 5. Estado actual (26 nov 2026)

| Rama | Run | Resultado |
|---|---|---|
| `develop` | [45787129306](https://github.com/DaDouglas042/AgroLink_demo_v1/actions/runs/45787129306) | ✅ **success** (jobs 1–3) |
| `feature/*` (PR) | [45794940197](https://github.com/DaDouglas042/AgroLink_demo_v1/actions/runs/45794940197) | ✅ **success** — 3 checks exigidos en verde |
| `master` | [45796218982](https://github.com/DaDouglas042/AgroLink_demo_v1/actions/runs/45796218982) | 🟡 4/5 jobs ✅ — **Push to Docker Hub ✅**; falla solo el deploy a Cloudflare (permiso Pages pendiente) |

---

← [Inicio](Home) · [Estrategia de ramas](Estrategia-de-ramas) · [Pruebas](Pruebas)
