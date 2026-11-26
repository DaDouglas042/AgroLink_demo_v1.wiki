# Estrategia de ramas

Modelo simplificado de Git Flow adaptado a un equipo pequeño. **Todo entra por Pull Request; ninguna rama principal acepta push directo.**

## 1. Ramas y protecciones

| Rama | Origen | Propósito | Protección |
|---|---|---|---|
| `master` | — | Estado estable / producción. Lo que se demuestra en clase y se publica a Docker Hub + Cloudflare. | No push directo; requiere PR + checks verdes |
| `develop` | `master` | Integración. Aquí convergen las features. | No push directo; requiere PR + CI verde |
| `feature/<issue>-<nombre>` | `develop` | Trabajo aislado por tarea (ej. `feature/4-pedidos-estados`). | Se mergea vía PR a `develop` |

### Checks obligatorios (required status checks)

La protección de rama exige estos 3 checks en verde antes de poder mergear:

1. **Lint + Tests** — ESLint + `tsc --noEmit` + Vitest en `apps/api` y `apps/web`
2. **Build Docker images** — build de ambas imágenes (sin push)
3. **UAT (Compose + Smoke tests)** — `docker compose up` + pruebas de humo

> Con `strict: true` el PR también se bloquea si la rama base tiene commits nuevos sin incorporar, y `enforce_admins` aplica la regla **también al dueño del repo** — por eso no existe ningún push directo a `master`.

![Figura 4. Estrategia de ramas, flujo de PRs y protecciones de rama en GitHub](04_estrategia_ramas.png)

> **Figura 4.** Ramas, flujo de PRs y protecciones. Fuente: `04_estrategia_ramas.dot` (Graphviz).

## 2. Ciclo de una tarea

```bash
1. git checkout develop && git pull
2. git checkout -b feature/4-pedidos-estados
3. ... trabajo + commits convencionales (feat:, fix:, test:, docs:)
4. git push -u origin feature/4-pedidos-estados
5. Abrir PR → develop   (CI corre: lint + tests + build + UAT)
6. Review + merge (squash)
7. Al cerrar PR develop→master: UAT + Docker Hub + Cloudflare
```

## 3. Evidencias en el repositorio

| Evento | Resultado |
|---|---|
| Push directo a `master` | ❌ **Rechazado por GitHub**: `GH006: Protected branch update failed for refs/heads/master` |
| [PR #1](https://github.com/DaDouglas042/AgroLink_demo_v1/pull/1) — bitácora | ✅ 3 checks en verde → mergeado (squash) |
| [PR #2](https://github.com/DaDouglas042/AgroLink_demo_v1/pull/2) — fix Docker Hub | ✅ 3 checks en verde → mergeado (squash) |

---

← [Inicio](Home) · [Pipeline CI/CD](Pipeline-CICD)
