# Infraestructura — Recursos y Terraform (IaC)

Lista completa de recursos aprovisionados en cada plataforma. La infraestructura en la nube se gestiona mediante **Infrastructure as Code (IaC)** con Terraform en el repositorio dedicado **`AgroLink_infra`**.

## 1. Repositorio de Infraestructura (Terraform)

- **Repositorio:** `https://github.com/DaDouglas042/AgroLink_infra`
- **Provider:** `cloudflare/cloudflare ~> 5.28` (Terraform `>= 1.5.0`)
- **Módulos:**
  - `modules/worker` → Workers `agrolink-api-dev` y `agrolink-api-prod`
  - `modules/subdomain` → Habilitación de subdominios públicos `*.workers.dev`
  - `modules/d1` → Bases de datos D1 `agrolink-db-dev` y `agrolink-db-prod`
  - `modules/pages` → Proyecto Cloudflare Pages `agrolink-web` (Prod: `master`, Dev: `develop`)

## 2. Recursos por plataforma

| Plataforma | Recurso | Nombre / Detalle | Costo |
|---|---|---|---|
| GitHub | Repositorio App | `AgroLink_demo_v1` (público) | Gratis |
| GitHub | Repositorio Infra | `AgroLink_infra` (Terraform modular) | Gratis |
| GitHub | Ramas + Protecciones | `master`, `develop`, `feature/*` con PR y 3 checks obligatorios | Gratis |
| GitHub | Environments | `dev` (automático) y `production` (con revisor aprobador) | Gratis |
| GitHub | Project Board + Issues | Backlog H0–H7 (29 issues con 20 etiquetas) | Gratis |
| GitHub | Actions | Workflow `ci.yml` (6 jobs: Lint/Test+Cobertura, Build, UAT, Dev, Docker Hub, Prod) | Gratis |
| Docker Hub | Imágenes | `frankdelgado042/agrolink-web` y `frankdelgado042/agrolink-api` | Gratis |
| Local / CI | Contenedores Compose | `web` (nginx:8080), `api` (node:3000), `db` (mysql:3306) + volumen `mysql_data` | Gratis |
| Cloudflare | Pages (Dev y Prod) | `develop.agrolink-web.pages.dev` (Dev) y `agrolink-web.pages.dev` (Prod) | Gratis |
| Cloudflare | Workers (Dev y Prod) | `agrolink-api-dev` y `agrolink-api-prod` con Observability habilitada | Gratis |
| Cloudflare | D1 (Dev y Prod) | `agrolink-db-dev` y `agrolink-db-prod` | Gratis |

## 3. Diagrama de infraestructura

![Figura 2. Diagrama de infraestructura — recursos por plataforma y flujo del pipeline](02_diagrama_infraestructura.png)

> **Figura 2.** Recursos por plataforma (GitHub · Docker Hub · contenedores · Cloudflare) y flujo del pipeline. Fuente: `02_diagrama_infraestructura.dot` (Graphviz).

---

← [Inicio](Home) · [Despliegue](Despliegue)
