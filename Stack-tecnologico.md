# Stack tecnológico

Todas las piezas se eligieron por: **(a)** costo cero en capa gratuita, **(b)** pertinencia DevOps (contenedores + CI/CD), **(c)** que el mismo código corra en los dos destinos de despliegue.

## 1. Tecnologías

| Capa | Tecnología | Versión | Por qué se eligió |
|---|---|---|---|
| Frontend (PWA) | React + Vite + TypeScript | React 18 / Vite 5 | Compilación rápida, PWA con manifest + Service Worker, tipado estricto con TS. |
| State local offline | IndexedDB (vía `idb`) + Service Worker | — | Modo sin señal: cola de operaciones pendientes y caché de datos. |
| Backend (API) | Hono + `@hono/node-server` | Hono 4.x | Framework ultraligero que corre **IGUAL en Node (Compose) y Cloudflare Workers** (10 ms CPU/req). Un solo código, dos destinos. |
| Validación | Zod | 3.x | Validación de esquemas compartida entre frontend y backend. |
| Base de datos (Compose) | MySQL | 8.0 | Contenedor exigido para la demo de Infra; volumen persistente con healthcheck. |
| Base de datos (Cloudflare) | Cloudflare D1 (SQLite) | — | Gratis: 5 GB, 5 M lecturas/día. Migraciones paralelas en `db/migrations/d1`. |
| Servidor web | nginx | alpine | Sirve la PWA compilada y hace proxy reverso de `/api` al contenedor api. |
| Contenedores | Docker + Docker Compose | Compose v2 (sin `version:`) | Orquestación local de 3 servicios; es el núcleo de la materia de Infra. |
| CI/CD | GitHub Actions | — | Pipeline: lint → pruebas → build → UAT con Compose → push Docker Hub → deploy Cloudflare. |
| Registro de imágenes | Docker Hub | — | Requisito del curso: repo público `agrolink-web` y `agrolink-api`. |
| Despliegue nube | Cloudflare Workers + Pages + D1 | — | Capa gratuita: 100k req/día, sin tarjeta de crédito. |
| Pruebas unitarias | Vitest | 1.x | Rápido, nativo de Vite, cobertura v8. |
| Linter / formato | ESLint + Prettier | — | Estándar en el pipeline de CI (job 1). |
| Gestión de código | Git + GitHub | — | Ramas protegidas, PRs, Project Board, Wiki. |

## 2. Estructura del repositorio

```
AgroLink_demo_v1/
├── .github/
│   ├── workflows/ci.yml          # Pipeline de 5 jobs
│   └── PULL_REQUEST_TEMPLATE.md  # Plantilla de PR
├── apps/
│   ├── api/                      # Hono + Node (test: Vitest)
│   │   ├── src/
│   │   ├── test/
│   │   └── Dockerfile            # multi-stage: builder → runner
│   └── web/                      # React + Vite (test: Vitest)
│       ├── src/
│       ├── public/               # manifest + Service Worker
│       └── Dockerfile            # multi-stage: vite build → nginx
├── db/
│   └── migrations/
│       ├── mysql/001_initial_schema.sql
│       └── d1/001_initial_schema.sql
├── docs/                         # Visión, arquitectura, plan, ADRs
├── docker-compose.yml            # web + api + db + healthcheck
├── PROGRESS.md                   # Bitácora de iteraciones
└── PROGRESO.md                   # Tabla de avance por hito
```

---

← [Inicio](Home) · [Arquitectura](Arquitectura)
