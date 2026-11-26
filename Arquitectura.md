# Arquitectura — Componentes del proyecto

El sistema se divide en **10 componentes de dominio** y **3 componentes técnicos** (contenedores). Los componentes de dominio son las entidades sobre las que recae la lógica de negocio; los técnicos son las piezas de infraestructura que las sirven.

## 1. Componentes

| # | Componente | Tipo | Responsabilidad |
|---|---|---|---|
| 1 | `Usuario` | Dominio | Base de autenticación: id, nombre, teléfono, email, rol (productor/comprador). Hereda de él `Productor` y `Comprador`. |
| 2 | `Productor` | Dominio | Publica lotes, acepta/rechaza ofertas, confirma peso, califica. |
| 3 | `Comprador` | Dominio | Busca lotes, oferta, deposita garantía (simulada), confirma peso. Verificado con RFC. |
| 4 | `Lote` | Dominio | Cosecha publicada: producto, cantidad kg, calidad, precio mínimo, ubicación aproximada, estado. |
| 5 | `Oferta` | Dominio | Propuesta de precio/kg y cantidad de un comprador a un lote. Se acepta o rechaza. |
| 6 | `Pedido` | Dominio | Transacción resultante de aceptar una oferta. Tiene máquina de estados y doble confirmación de peso. |
| 7 | `Calificación` | Dominio | Reputación mutua post-transacción: puntaje 1-5 + comentario, de ambas partes. |
| 8 | `CalculadoraDeMargen` | Servicio | Compara ingreso neto coyote vs. AgroLink (con comisión simulada). Alimenta el comparador. |
| 9 | `SimuladorDeGarantia` | Servicio | Retiene/libera/devuelve el pago simulado según el estado del pedido. |
| 10 | `OperacionPendiente` | Dominio | Cola offline: operaciones creadas sin señal con id idempotente, enviadas vía `POST /api/sync`. |
| 11 | `web` (nginx + PWA) | Técnico | React 18 + Vite + TS compilado, servido por nginx con proxy `/api`. Contenedor `:8080`. |
| 12 | `api` (Hono + Node) | Técnico | API REST en Hono, corre igual en Node (Compose) y Cloudflare Workers. Contenedor `:3000`. |
| 13 | `db` (MySQL 8.0) | Técnico | Base de datos con volumen persistente. En Cloudflare se sustituye por D1 (SQLite). Contenedor `:3306`. |

## 2. Diagrama de clases

Diagrama UML de clases con atributos, métodos HTTP y relaciones (herencia, asociación y dependencia). Es el "diagrama de componentes y métodos" que pide la rúbrica.

![Figura 1. Diagrama de clases de AgroLink (atributos + métodos CRUD)](01_diagrama_clases.png)

> **Figura 1.** Diagrama de clases de AgroLink (atributos + métodos CRUD). Fuente: `01_diagrama_clases.dot` (Graphviz).

## 3. Máquina de estados del Pedido

```
                 ┌──────────────────────────────────────────────┐
                 │                                              │
  Oferta ──aceptar──► Pactado ──deposito──► PagoRetenido        │
                                                 │              │
                                          cargar │              │
                                                 ▼              │
                                             Cargado           │
                                                 │              │
                                      peso doble │ (ambas       │
                                                 ▼    partes)   │
                                             Pesado ────────────┤  (pesos difieren >2%)
                                                 │              │   └──► EnDisputa
                                      pagar      │              │
                                                 ▼              │
                                             Pagado            │
                                                 │              │
                                    calificar    │              │
                                                 ▼              │
                                           Calificado ─────────┘
```

- **Doble confirmación de peso:** productor y comprador registran el peso por separado. Si coinciden → `Pesado`; si difieren más de 2% → `EnDisputa`.
- **Garantía simulada:** el `SimuladorDeGarantia` retiene el pago en `PagoRetenido`, lo libera en `Pagado` y lo devuelve si se cancela.

Ver [API](API) para los endpoints exactos de cada transición.

---

← [Inicio](Home)
