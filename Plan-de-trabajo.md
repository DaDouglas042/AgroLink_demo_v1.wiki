# Plan de trabajo — GitHub Project Board

Se usa un **GitHub Project (Board)** con las columnas exigidas. El Backlog se puebla con los Issues listados abajo, cada uno con etiqueta de hito y prioridad.

## 1. Columnas del Board

| Columna | Qué contiene | Regla de entrada/salida |
|---|---|---|
| **Backlog** | Issues creados y priorizados, sin iniciar | Entra al crear el Issue |
| **Listo** | Issue con criterios de aceptación definidos y sin bloqueos | Se mueve al refinarse |
| **En curso** | Rama `feature/*` abierta y con commits recientes | Al asignar responsable + crear rama |
| **En revisión** | PR abierto y en espera de review | Al abrir el PR |
| **Hecho** | PR mergeado y verificado en CI/UAT | Al merge con checks verdes |

## 2. Cronograma de hitos

| Hito | Nombre | Contenido | Estado actual |
|---|---|---|---|
| **H0** | Base | Repo, ramas, Project Board, plantilla PR, README | ✅ Hecho (repo, protecciones, secrets) |
| **H1** | Esqueleto que corre | Dockerfiles, compose, `/api/salud`, migraciones | ✅ Verificado local y en CI |
| **H2** | Flujo mínimo | Migraciones, auth, CRUD lotes, ofertas, tests de dominio | 🟡 En curso |
| **H3** | Pedido completo | Estados, garantía, disputa de peso, comparador, `wa.me` | 🟡 Lógica en web |
| **H4** | Pipeline | CI completo + UAT + Docker Hub automático | ✅ Hecho (4/5 jobs) |
| **H5** | Nube | Adaptador D1, wrangler, deploy Cloudflare | 🟡 Pendiente de token |
| **H6** | Sin señal | SW, IndexedDB, cola de ops, `/sync` idempotente | 🔴 Pendiente |
| **H7** | Pulido y demo | Datos semilla, guion, PDF/MD de propuesta | 🟡 En curso |

## 3. Backlog — Issues

| Issue | Título | Hito | Etiquetas | Criterio de aceptación |
|---|---|---|---|---|
| 1 | Repo GitHub público + push de ramas | H0 | `h0`, `infra` | Repo público accesible; `git push` exitoso |
| 2 | Protección de ramas `master` y `develop` | H0 | `h0`, `infra` | Branch protection activa; push directo bloqueado |
| 3 | Project Board con 5 columnas + Backlog | H0 | `h0`, `gestion` | Board creado; columnas visibles; Issues en Backlog |
| 4 | Secrets: `DOCKERHUB_TOKEN`, `CLOUDFLARE_*` | H0 | `h0`, `ci` | Secrets guardados; workflow los lee sin error |
| 5 | Dockerfile API multi-stage (builder → runner) | H1 | `h1`, `docker` | `docker build` de `apps/api` exitoso |
| 6 | Dockerfile Web multi-stage (vite → nginx) | H1 | `h1`, `docker` | `docker build` de `apps/web` exitoso |
| 7 | `docker-compose.yml` con web/api/db + healthcheck | H1 | `h1`, `docker` | `docker compose up -d` levanta 3 contenedores healthy |
| 8 | Endpoint `/api/salud` + test Vitest | H1 | `h1`, `api` | `GET /api/salud` → 200 `ok:true`; test passing |
| 9 | Proxy nginx `/api` hacia contenedor api | H1 | `h1`, `docker` | `localhost:8080/api/salud` responde vía proxy |
| 10 | Migraciones MySQL + D1 (esquema completo) | H2 | `h2`, `db` | Tablas creadas al arrancar; idénticas en ambos dialectos |
| 11 | API: registro e inicio de sesión | H2 | `h2`, `api` | `POST /api/auth/registro` y `/login` funcionan + tests |
| 12 | API: CRUD de lotes | H2 | `h2`, `api` | Crear/listar/detalle/actualizar/archivar + tests |
| 13 | API: ofertas (crear, aceptar, rechazar) | H2 | `h2`, `api` | Regla precio ≥ mínimo validada + tests |
| 14 | Web: conectar formularios a API real | H2 | `h2`, `web` | Publicar lote y lista de lotes usan `fetch` real |
| 15 | Máquina de estados del pedido + tests | H3 | `h3`, `dominio` | Transiciones válidas/inválidas cubiertas por tests |
| 16 | SimuladorDeGarantia + tests | H3 | `h3`, `dominio` | `retener`/`liberar`/`devolver` según estado |
| 17 | Confirmación de peso doble + disputa (>2%) | H3 | `h3`, `dominio` | Pesos coinciden → `Pesado`; difieren → `EnDisputa` |
| 18 | CalculadoraDeMargen + pantalla comparador | H3 | `h3`, `web` | Comparador muestra coyote vs AgroLink con comisión |
| 19 | Enlaces `wa.me` en detalle de lote | H3 | `h3`, `web` | Botón WhatsApp con mensaje prellenado |
| 20 | Workflow CI: lint + tests + build en PR | H4 | `h4`, `ci` | CI verde en PR de prueba; falla con error intencional |
| 21 | Workflow UAT: compose up + smoke tests | H4 | `h4`, `ci` | Job corre compose y prueba `/api/salud` |
| 22 | Workflow push a Docker Hub en `master` | H4 | `h4`, `ci` | Imágenes visibles en Docker Hub tras merge |
| 23 | Adaptador de repositorio D1 | H5 | `h5`, `cloud` | Misma API sirve con D1 (cambiar variable de entorno) |
| 24 | `wrangler.toml` + deploy desde Actions | H5 | `h5`, `cloud` | URL pública de Cloudflare responde |
| 25 | Service Worker + manifest PWA | H6 | `h6`, `pwa` | App instalable; caché de estáticos |
| 26 | IndexedDB + cola de operaciones | H6 | `h6`, `pwa` | Operaciones guardadas sin señal |
| 27 | Endpoint `/sync` idempotente + tests | H6 | `h6`, `api` | Reenvío no duplica operaciones |
| 28 | Datos semilla + guion de demo 3–5 min | H7 | `h7`, `demo` | Demo navegable con datos realistas |
| 29 | Propuesta PDF + MD para Wiki | H7 | `h7`, `docs` | Archivos subidos a la Wiki de GitHub |

---

← [Inicio](Home) · [Pruebas](Pruebas) · [Entregables](Entregables)
