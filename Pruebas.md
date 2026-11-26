# Pruebas unitarias y Cobertura

**Framework:** Vitest con cobertura `@vitest/coverage-v8`. Las pruebas y el umbral de cobertura se ejecutan en el **Job 1 (`Lint + Tests`)** del pipeline y bloquean el merge si fallan o si la cobertura del backend cae por debajo del umbral.

## 1. Ejecución local y en CI

```bash
cd apps/api && npm run test:coverage
cd apps/web && npm run test:coverage
```

## 2. Suites activas

| Archivo | Qué valida | Pruebas |
|---|---|---:|
| `apps/api/test/salud.test.ts` | `GET /`, `GET /api/salud` (ambiente/versión), `GET /api/demo-error` (HTTP 500 + `traceId` para APM), 404 | 4 tests |
| `apps/web/src/data/lotes.test.ts` | Filtros, validación y estructura de lotes agrícolas | 7 tests |
| `apps/web/src/data/pedidos.test.ts` | Máquina de estados de pedidos, garantía simulada y cálculos | 7 tests |

**Total activo: 18 pruebas unitarias** + ESLint + TypeScript `--noEmit` + smoke tests UAT en Docker Compose.

## 3. Gate de cobertura y artefactos

- **Backend (`apps/api/vitest.config.ts`):** provider `v8`, reporteros `text`, `json`, `html`, `json-summary`, y **gate automático** (`statements >= 60%`, `lines >= 60%`).
- **Frontend (`apps/web/vite.config.ts`):** provider `v8`, reporteros `text`, `json`, `html`, `json-summary`.
- En cada corrida de GitHub Actions se publica una tabla resumen en el **Job Summary** y se adjunta el artefacto descargable `coverage-reports`.

## 4. Plan de pruebas evolutivo (H2–H6)

| # | Archivo | Componente | Hito |
|---|---|---|---|
| 1 | `salud.test.ts` | API + observabilidad/APM | H1 ✅ |
| 2 | `lotes.test.ts` / `pedidos.test.ts` | Datos, filtros, estados y margen | H2/H3 ✅ (Web) |
| 3 | `ofertas.test.ts` / `garantia.test.ts` | Reglas de dominio en API | H2/H3 |
| 4 | `sync.test.ts` | Idempotencia `POST /api/sync` | H6 |

---

← [Inicio](Home) · [Pipeline CI/CD](Pipeline-CICD) · [Plan de trabajo](Plan-de-trabajo)
