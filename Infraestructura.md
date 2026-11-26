# Infraestructura — Recursos por plataforma

Lista completa de recursos que se crean en cada plataforma durante el proyecto. El diagrama los muestra agrupados por plataforma con sus conexiones.

## 1. Recursos

| Plataforma | Recurso | Nombre / Detalle | Costo |
|---|---|---|---|
| GitHub | Repositorio | `AgroLink_demo_v1` (público) | Gratis |
| GitHub | Ramas | `master`, `develop`, `feature/*` | Gratis |
| GitHub | Protecciones | Branch protection en `master` y `develop` | Gratis |
| GitHub | Project Board | Columnas: Backlog · Listo · En curso · En revisión · Hecho | Gratis |
| GitHub | Issues | Backlog de tareas H0–H7 (ver [Plan de trabajo](Plan-de-trabajo)) | Gratis |
| GitHub | Actions | Workflow `ci.yml` (5 jobs) | Gratis (repos públicos) |
| GitHub | Secrets | `DOCKERHUB_TOKEN`, `DOCKERHUB_USERNAME`, `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID` | Gratis |
| GitHub | Wiki | Esta documentación (MD + diagramas) | Gratis |
| Docker Hub | Repo de imágenes | `agrolink-web` (tag `latest` + sha) | Gratis (público) |
| Docker Hub | Repo de imágenes | `agrolink-api` (tag `latest` + sha) | Gratis (público) |
| Local / CI | Contenedor web | `nginx:alpine`, puerto `8080→80` | Gratis |
| Local / CI | Contenedor api | `node:20-alpine`, puerto `3000` | Gratis |
| Local / CI | Contenedor db | `mysql:8.0`, puerto `3306`, healthcheck | Gratis |
| Local / CI | Volumen | `mysql_data` (persistencia de datos) | Gratis |
| Cloudflare | Pages / Static Assets | `agrolink-demo.pages.dev` (PWA) | Gratis (100k req/día) |
| Cloudflare | Worker | API Hono (mismo código, 10 ms CPU/req) | Gratis |
| Cloudflare | D1 | Base SQLite (5 GB, 5 M lecturas/día) | Gratis |
| Cloudflare | R2 (opcional) | Fotos de lotes (10 GB) — Should | Gratis |
| Cloudflare | `wrangler.toml` | Configuración de despliegue desde Actions | Gratis |

## 2. Diagrama de infraestructura

![Figura 2. Diagrama de infraestructura — recursos por plataforma y flujo del pipeline](02_diagrama_infraestructura.png)

> **Figura 2.** Recursos por plataforma (GitHub · Docker Hub · contenedores · Cloudflare) y flujo del pipeline. Fuente: `02_diagrama_infraestructura.dot` (Graphviz).

### Nodos principales del diagrama

**GitHub** — código + CI + gestión
- `repo` → Repositorio AgroLink: `master` / `develop` / `feature/*`
- `issues` → Issues + Project Board (Backlog, En curso, Hecho)
- `wiki` → Wiki (documentación MD)
- `actions` → GitHub Actions: CI = lint → test → build → UAT
- `secrets` → Secrets: `DOCKERHUB_TOKEN`, `CLOUDFLARE_API_TOKEN`

**Docker Hub** — registro de imágenes
- `agrolink-web:latest` (tag por commit)
- `agrolink-api:latest` (tag por commit)

**Infraestructura en contenedores** (laptop / runner de CI)
- `nginx` (web) · `node` (api) · `mysql` (db) + volumen

**Cloudflare** — capa gratuita
- Static Assets (PWA) · Worker (API Hono) · D1 (SQLite)

---

← [Inicio](Home) · [Despliegue](Despliegue)
