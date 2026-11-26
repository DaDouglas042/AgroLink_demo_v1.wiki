# Entregables

| Entregable | Formato | Dónde se sube | Estado |
|---|---|---|---|
| Presentación de proyecto | PDF | Tarea de Canvas (carga de archivo) | 📝 Generar PDF |
| Presentación de proyecto | MD | **Wiki de GitHub** | ✅ Esta wiki |
| Plan de proyecto | GitHub Project Board | `github.com/DaDouglas042/AgroLink_demo_v1/projects` | 🔄 En configuración |
| Backlog de Issues | Issues del Board | Sección [Plan de trabajo](Plan-de-trabajo) | 🔄 Poblar |
| Repositorio de código | Git | [DaDouglas042/AgroLink_demo_v1](https://github.com/DaDouglas042/AgroLink_demo_v1) | ✅ Público |
| Imágenes de contenedores | Docker Hub | `frankdelgado042/agrolink-api`, `frankdelgado042/agrolink-web` | ✅ Publicadas por el pipeline |
| URL pública | Cloudflare Pages | `*.pages.dev` | ⏳ Pendiente de token |

## Recursos de diagramación usados

Los diagramas de este documento se generaron con **Graphviz** (`dot -Tpng`) desde código fuente `.dot` versionado, lo que permite regenerarlos automáticamente si la arquitectura cambia.

| Diagrama | Archivo fuente | Página |
|---|---|---|
| Figura 1 — Clases | `01_diagrama_clases.dot` | [Arquitectura](Arquitectura) |
| Figura 2 — Infraestructura | `02_diagrama_infraestructura.dot` | [Infraestructura](Infraestructura) |
| Figura 3 — Deployment | `03_diagrama_deployment.dot` | [Despliegue](Despliegue) |
| Figura 4 — Ramas | `04_estrategia_ramas.dot` | [Estrategia de ramas](Estrategia-de-ramas) |

> **Nota:** Kubernetes queda formalmente descartado (ADR-001) — el proyecto usa Docker Compose exclusivamente.

---

← [Inicio](Home) · [Plan de trabajo](Plan-de-trabajo)
