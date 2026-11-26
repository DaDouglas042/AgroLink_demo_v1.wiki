# Decisiones Arquitectónicas (ADRs)

Registro de las 4 decisiones estructurales del proyecto. Cada ADR queda **Decidido** y es la respuesta a "¿por qué está así?" durante la presentación.

| ADR | Decisión | Estado |
|---|---|---|
| **ADR-001** | Sin Kubernetes: **Docker Compose solamente** (laptop + runner de CI) | Decidido |
| **ADR-002** | **Un API, dos destinos**: Hono corre en Node y en Workers; capa de repositorios con adaptadores MySQL/D1 | Decidido |
| **ADR-003** | **Sincronización simple**: cola local + el servidor decide, sin CRDTs | Decidido |
| **ADR-004** | **Garantía simulada**: sin custodia real de fondos, evita regulación Fintech | Decidido |

## ADR-001 — Sin Kubernetes

Kubernetes queda **formalmente descartado**: sobre-complejidad para 3 contenedores y el curso pide Compose. Se usa `docker compose up` tanto en la laptop como en el runner de CI, de modo que lo que se demuestra en clase es idéntico a lo que corre en el pipeline.

## ADR-002 — Un API, dos destinos

El mismo código fuente de la API (`apps/api`) corre en:

- **Node** dentro de Docker Compose (materia de Infraestructura).
- **Cloudflare Workers** para la URL pública (10 ms CPU/req).

La capa de repositorios usa adaptadores intercambiables (`MySQL` / `D1`) seleccionados por variable de entorno, de modo que el cambio de destino **no toca la lógica de negocio**. Las migraciones viven en paralelo: `db/migrations/mysql/` y `db/migrations/d1/`.

## ADR-003 — Sincronización simple

El modo sin señal funciona con una **cola local de operaciones** (IndexedDB) que se reenvía al servidor vía `POST /api/sync` con **id idempotente**: el reenvío no duplica operaciones. El servidor es el que decide el resultado final; no se usan CRDTs ni resolución de conflictos distribuida — innecesaria para este alcance.

## ADR-004 — Garantía simulada

No hay custodia real de fondos ni integración bancaria: el pago se **simula** con la máquina de estados del pedido. Esto mantiene el producto fuera del alcance regulatorio Fintech y permite demostrar el flujo de confianza completo sin licencias.

---

← [Inicio](Home) · [Arquitectura](Arquitectura)
