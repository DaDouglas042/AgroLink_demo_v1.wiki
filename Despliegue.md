# Despliegue — Los dos destinos

El proyecto tiene **DOS destinos de despliegue que comparten el mismo código fuente** (ADR-002):

| Destino | Corre en | Para qué materia | Componentes |
|---|---|---|---|
| **Docker Compose** | Laptop del desarrollador + runner de CI | Infraestructura como Código (demo en clase) | `web` (nginx) + `api` (Hono/Node) + `db` (MySQL) + volumen |
| **Cloudflare** | Workers + Pages + D1 | URL pública | Static Assets (PWA) + Worker (API Hono) + D1 (SQLite) |

El pipeline de GitHub Actions orquesta ambos: en PR valida con lint/test/build; en `develop` corre UAT con Compose; en `master` hace push a Docker Hub **y** `wrangler deploy` a Cloudflare.

![Figura 3. Diagrama de deployment — los dos destinos (Compose + Cloudflare) desde un solo código](03_diagrama_deployment.png)

> **Figura 3.** Los dos destinos desde un solo código fuente. Fuente: `03_diagrama_deployment.dot` (Graphviz).

## Docker Hub

Requisito del curso: las imágenes se publican en Docker Hub desde el pipeline. Se usan repos **públicos** (ilimitados y gratis) con un token de escritura guardado como secret en GitHub.

| Aspecto | Detalle |
|---|---|
| Repositorios | `agrolink-web` y `agrolink-api` (públicos) |
| Autenticación | Secret `DOCKERHUB_TOKEN` en GitHub (token con permiso de escritura, no la contraseña) + `DOCKERHUB_USERNAME` |
| Cuándo se sube | Job del pipeline: solo en push a `master` (tras PR aprobado + UAT verde) |
| Tags | `latest` + sha corto del commit (ej. `a64918c`) para trazabilidad |
| Dockerfile | **API:** multi-stage (builder compila TS → runner solo prod deps). **Web:** multi-stage (vite build → nginx). |
| `.dockerignore` | Excluye `node_modules`, `dist`, `.git` para reducir el contexto de build |
| Pull local | `docker compose pull && docker compose up -d` (la laptop jala las imágenes subidas) |

### Flujo de imágenes

```
PR a develop  ──► lint + vitest + docker build (sin push)
merge a develop ──► UAT: docker compose up + smoke tests
PR a master   ──► todo verde
merge a master  ──► docker push agrolink-web:latest + :<sha>
                  ──► docker push agrolink-api:latest + :<sha>
                  ──► wrangler deploy (Cloudflare)
```

## Verificación en vivo (smoke tests)

Tras `docker compose up --build -d`:

```bash
curl http://localhost:3000/api/salud   # {"ok":true,...}
curl -I http://localhost:8080/         # 200 OK, contiene "AgroLink"
docker compose ps                      # db: healthy
```

---

← [Inicio](Home) · [Infraestructura](Infraestructura)
