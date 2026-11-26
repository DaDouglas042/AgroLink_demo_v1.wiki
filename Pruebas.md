# Pruebas unitarias

**Framework:** Vitest (cobertura con provider `v8`). Las pruebas se ejecutan en el **job 1 del pipeline** y bloquean el merge si fallan.

## 1. Ejecución local

```bash
# Ejecución local
cd apps/api && npm test
cd apps/web  && npm test

# Salida actual
✓ test/salud.test.ts (1 test) 9ms
Test Files 1 passed (1) | Tests 1 passed (1)

✓ src/data/lotes.test.ts  (7 tests)
✓ src/data/pedidos.test.ts (7 tests)
Test Files 2 passed (2) | Tests 14 passed (14)
```

**Total actual: 15 pruebas en verde** (1 API + 14 web), más lint y typecheck en ambas apps.

## 2. Estado actual

| Archivo | Qué prueba | Estado |
|---|---|---|
| `apps/api/test/salud.test.ts` | `GET /api/salud` devuelve 200, `ok:true`, servicio, timestamp | ✅ Passing (1 test) |

## 3. Plan de pruebas (por implementar en H2/H3)

| # | Archivo de prueba | Componente | Qué valida | Hito |
|---|---|---|---|---|
| 1 | `salud.test.ts` | API | Health check responde | H1 ✅ |
| 2 | `lotes.test.ts` | Lote | CRUD: crear, listar, detalle, actualizar, archivar | H2 |
| 3 | `ofertas.test.ts` | Oferta | Crear oferta ≥ precio mínimo; aceptar/rechazar | H2 |
| 4 | `pedidos.test.ts` | Pedido | Máquina de estados: transiciones válidas e inválidas | H3 |
| 5 | `garantia.test.ts` | SimuladorDeGarantia | `retener → liberar → devolver` según estado | H3 |
| 6 | `peso.test.ts` | Pedido | Doble confirmación; disputa si \|Δ\| > 2% | H3 |
| 7 | `margen.test.ts` | CalculadoraDeMargen | netoCoyote vs netoAgroLink con comisión 5% | H3 |
| 8 | `calificaciones.test.ts` | Calificacion | Solo post-`Pagado`; mutuas; puntaje 1–5 | H3 |
| 9 | `sync.test.ts` | OperacionPendiente | `POST /api/sync` idempotente (reenvío no duplica) | H6 |
| 10 | `auth.test.ts` | Usuario | Registro/login/OTP; rol productor vs comprador | H2 |

## 4. Cobertura y calidad

| Herramienta | Configuración |
|---|---|
| Vitest | `provider: 'v8'` |
| Reporteros | `text`, `json`, `html` |
| Reporte HTML | `apps/api/coverage/index.html` |

```ts
// apps/api/vitest.config.ts
coverage: {
  provider: 'v8',
  reporter: ['text', 'json', 'html'],
}
```

---

← [Inicio](Home) · [Pipeline CI/CD](Pipeline-CICD) · [Plan de trabajo](Plan-de-trabajo)
