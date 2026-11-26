# AgroLink — Bolsa de cosechas digital con garantía de pago simulada

**Materia:** Infraestructura como Código / DevOps · **Autor:** Francisco Delgado · ITESO
**Repositorio:** [DaDouglas042/AgroLink_demo_v1](https://github.com/DaDouglas042/AgroLink_demo_v1)

---

## 1. Descripción del proyecto

AgroLink es una bolsa de cosechas digital (marketplace agrícola) que conecta directamente a pequeños productores con compradores confiables (mayoristas, centrales de abasto, exportadoras), eliminando la dependencia de intermediarios ("coyotes") que capturan más del 70% del margen final en la cadena de valor agrícola mexicana.

La propuesta de valor central es una **GARANTÍA DE PAGO SIMULADA**: cuando se acepta una oferta, el pedido avanza por una máquina de estados

```
Pactado → PagoRetenido → Cargado → Pesado → Pagado → Calificado
```

donde el peso debe ser confirmado por **AMBAS partes** antes de liberar el pago. Esto resuelve los dos problemas de confianza del productor: no saber si le van a pagar y no ver el peso real en la báscula del intermediario.

Adicionalmente, la plataforma funciona en **modo sin señal** (PWA con Service Worker, IndexedDB y cola de operaciones con sincronización idempotente), un requisito crítico en zonas rurales con conectividad irregular, y ofrece un **comparador de margen** que muestra visualmente cuánto gana el productor vendiendo directo vs. vender al coyote.

### Objetivo

Construir y desplegar un MVP funcional que demuestre el flujo completo de una transacción agrícola con garantía simulada, con arquitectura de **despliegue dual** (Docker Compose para la materia de Infraestructura, Cloudflare para la URL pública) partiendo de **un solo código fuente**, con pipeline CI/CD completo y pruebas automatizadas.

### Público objetivo

| Segmento | Descripción |
|---|---|
| Productores (lado oferta) | Pequeños productores de cultivos perecederos (limón, aguacate, berries, jitomate) en zona sur de Jalisco. Sin departamento comercial. |
| Compradores (lado demanda) | Mayoristas, centrales de abasto, hoteles y exportadoras que necesitan abastecimiento confiable con calidad y cantidad verificables. |
| Uso académico | Demostración de DevOps (Compose + CI/CD + Docker Hub) e Innovación (Lean Canvas + MVP validado). |

---

## 2. Índice de la Wiki

| Página | Contenido |
|---|---|
| [Arquitectura](Arquitectura) | 13 componentes (10 de dominio + 3 técnicos) y diagrama de clases |
| [API](API) | 34 métodos HTTP de cada componente (CRUD + operaciones) |
| [Stack tecnológico](Stack-tecnologico) | 14 tecnologías, versión y por qué se eligió |
| [ADRs](ADRs) | 4 decisiones arquitectónicas registradas |
| [Infraestructura](Infraestructura) | Recursos por plataforma + diagrama de infraestructura |
| [Despliegue](Despliegue) | Los dos destinos (Compose + Cloudflare) + Docker Hub |
| [Estrategia de ramas](Estrategia-de-ramas) | Git Flow simplificado, protecciones y ciclo de una tarea |
| [Pipeline CI/CD](Pipeline-CICD) | Los 5 jobs de GitHub Actions y herramientas de calidad |
| [Pruebas](Pruebas) | Vitest, plan de 10 suites y cobertura |
| [Plan de trabajo](Plan-de-trabajo) | Board de 5 columnas, backlog de 29 issues y hitos H0–H7 |
| [Entregables](Entregables) | Qué se entrega y dónde |

---

## 3. Estado del proyecto (26 nov 2026)

| Hito | Nombre | Estado |
|---|---|---|
| **H0** | Base (repo, ramas, board, secrets) | ✅ **Hecho** — repo público, ramas protegidas, 4 secrets |
| **H1** | Esqueleto que corre (Dockerfiles, compose, `/api/salud`) | ✅ **Hecho** — verificado local y en CI |
| **H2** | Flujo mínimo (auth, CRUD lotes, ofertas) | 🟡 En curso |
| **H3** | Pedido completo (estados, garantía, disputa) | 🟡 Lógica en la web, falta API |
| **H4** | Pipeline (CI + UAT + Docker Hub) | ✅ **Hecho** — 4 de 5 jobs en verde |
| **H5** | Nube (adaptador D1, wrangler, deploy) | 🟡 Deploy a Cloudflare pendiente de token |
| **H6** | Sin señal (SW, IndexedDB, `/sync`) | 🔴 Pendiente |
| **H7** | Pulido y demo | 🟡 Datos semilla y demo en la web |

---

## 4. Cómo correr el proyecto

```bash
git clone https://github.com/DaDouglas042/AgroLink_demo_v1.git
cd AgroLink_demo_v1
docker compose up --build -d
```

| Servicio | URL | Verificación |
|---|---|---|
| Web (nginx + PWA) | http://localhost:8080 | `200 OK` con "AgroLink" |
| API (Hono + Node) | http://localhost:3000/api/salud | `{"ok":true}` |
| DB (MySQL 8.0) | localhost:3306 | `healthy` |

```bash
# Pruebas
cd apps/api && npm test   # 1 test
cd apps/web  && npm test  # 14 tests
```
