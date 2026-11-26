# Despliegue — Ambientes Dev, Prod y Monitoreo

El proyecto tiene **dos destinos de despliegue desde el mismo código fuente** (ADR-002), con separación estricta entre **Dev** (`develop`) y **Prod** (`master` con aprobación manual).

| Destino | Ambiente | Qué corre | Cómo se publica |
|---|---|---|---|
| **Docker Compose** | Local / UAT en CI | `web` (nginx) + `api` (Hono/Node) + `db` (MySQL 8) | Job `UAT` en cada PR y push |
| **Docker Hub** | Registro de contenedores | `frankdelgado042/agrolink-api` y `frankdelgado042/agrolink-web` | Job `Push to Docker Hub` en push a `master` |
| **Cloudflare Dev** | **Dev** (`develop`) | Worker `agrolink-api-dev` + Pages `develop.agrolink-web.pages.dev` | Job `Deploy Dev` automático al mergear a `develop` |
| **Cloudflare Prod** | **Prod** (`master`) | Worker `agrolink-api-prod` + Pages `agrolink-web.pages.dev` | Job `Deploy Prod` tras **aprobación manual** en GitHub Environment `production` |

![Figura 3. Diagrama de deployment — los dos destinos (Compose + Cloudflare) desde un solo código](03_diagrama_deployment.png)

> **Figura 3.** Los dos destinos desde un solo código fuente. Fuente: `03_diagrama_deployment.dot` (Graphviz).

## Monitoreo APM y Métricas (Cloudflare Observability)

- **Trazas y errores (APM):** `apps/api/wrangler.toml` habilita `[observability] enabled = true`. Cada request emite un log estructurado JSON con `method`, `path`, `status`, `durationMs` y `ambiente`. El endpoint `/api/demo-error` dispara un error controlado con `traceId` y stack trace completo visible en **Cloudflare Dashboard → Workers & Pages → `agrolink-api-prod` → Logs / Observability**.
- **Métricas de ejecución:** En el mismo panel de Cloudflare Workers se consultan **Requests**, **Errors**, **CPU Time (ms)** y **Duration**, complementado con `docker stats` para CPU y Memoria de los contenedores locales.

## Verificación local (smoke tests)

```bash
docker compose up --build -d
curl http://localhost:3000/api/salud   # {"ok":true,"servicio":"agrolink-api",...}
curl -I http://localhost:8080/         # 200 OK
docker compose ps                      # db: healthy
```

---

← [Inicio](Home) · [Infraestructura](Infraestructura)
