# API — Métodos de cada componente (CRUD + operaciones)

34 métodos HTTP agrupados por componente. Este es el detalle que exige la rúbrica en **"Métodos"**; el diagrama completo está en [Arquitectura](Arquitectura).

## Usuario

| Componente | Método | HTTP | Descripción |
|---|---|---|---|
| Usuario | `registrar` | `POST /api/auth/registro` | Alta de cuenta con correo/código OTP |
| Usuario | `iniciarSesion` | `POST /api/auth/login` | Autenticación y emisión de sesión |
| Usuario | `verPerfil` | `GET /api/usuarios/:id` | Consulta de perfil y estadísticas |
| Usuario | `actualizarPerfil` | `PUT /api/usuarios/:id` | Edición de datos de cuenta |

## Productor

| Componente | Método | HTTP | Descripción |
|---|---|---|---|
| Productor | `publicarLote` | `POST /api/lotes` | CRUD CREATE: crea un lote de cosecha |
| Productor | `aceptarOferta` | `POST /api/ofertas/:id/aceptar` | Acepta oferta y genera Pedido |
| Productor | `rechazarOferta` | `POST /api/ofertas/:id/rechazar` | Rechaza oferta con motivo |
| Productor | `confirmarPeso` | `POST /api/pedidos/:id/peso` | Registra peso del productor |
| Productor | `verMisPedidos` | `GET /api/pedidos?rol=productor` | CRUD READ: lista pedidos propios |

## Comprador

| Componente | Método | HTTP | Descripción |
|---|---|---|---|
| Comprador | `ofertar` | `POST /api/ofertas` | CRUD CREATE: ofrece precio/kg a un lote |
| Comprador | `depositarGarantia` | `POST /api/pedidos/:id/deposito` | Simula depósito → estado `PagoRetenido` |
| Comprador | `confirmarPeso` | `POST /api/pedidos/:id/peso` | Registra peso del comprador |
| Comprador | `buscarLotes` | `GET /api/lotes?filtros` | Búsqueda con filtros producto/zona/precio |

## Lote

| Componente | Método | HTTP | Descripción |
|---|---|---|---|
| Lote | `crear` | `POST /api/lotes` | CRUD CREATE |
| Lote | `listar` | `GET /api/lotes` | CRUD READ (lista con paginación y filtros) |
| Lote | `verDetalle` | `GET /api/lotes/:id` | CRUD READ (detalle + ofertas recibidas) |
| Lote | `actualizar` | `PUT /api/lotes/:id` | CRUD UPDATE (editar precio/cantidad) |
| Lote | `archivar` | `DELETE /api/lotes/:id` | CRUD DELETE (baja lógica del lote) |

## Oferta

| Componente | Método | HTTP | Descripción |
|---|---|---|---|
| Oferta | `crear` | `POST /api/ofertas` | CRUD CREATE |
| Oferta | `listarPorLote` | `GET /api/lotes/:id/ofertas` | CRUD READ |
| Oferta | `aceptar` | `POST /api/ofertas/:id/aceptar` | Transición: genera Pedido |
| Oferta | `rechazar` | `POST /api/ofertas/:id/rechazar` | Cierra oferta sin generar pedido |

## Pedido

| Componente | Método | HTTP | Descripción |
|---|---|---|---|
| Pedido | `crearDeOferta` | `POST /api/pedidos` | CRUD CREATE desde oferta aceptada |
| Pedido | `listar` | `GET /api/pedidos` | CRUD READ (filtrado por rol) |
| Pedido | `avanzarEstado` | `POST /api/pedidos/:id/eventos` | Máquina de estados (transiciones) |
| Pedido | `registrarPeso` | `POST /api/pedidos/:id/peso` | Doble confirmación de peso |
| Pedido | `abrirDisputa` | `POST /api/pedidos/:id/disputa` | Abre disputa si pesos difieren (>2%) |
| Pedido | `cancelar` | `POST /api/pedidos/:id/cancelar` | Cancelación con motivo |

## Calificación

| Componente | Método | HTTP | Descripción |
|---|---|---|---|
| Calificación | `crear` | `POST /api/pedidos/:id/calificacion` | CRUD CREATE (mutua) |
| Calificación | `listar` | `GET /api/usuarios/:id/calificaciones` | CRUD READ (reputación) |

## Servicios

| Componente | Método | HTTP | Descripción |
|---|---|---|---|
| CalculadoraDeMargen | `calcular` | `GET /api/comparador` | netoCoyote vs netoAgroLink + % mejora |
| SimuladorDeGarantia | `retener` / `liberar` / `devolver` | `POST /api/pedidos/:id/deposito` … | Transiciones de pago simulado |
| OperacionPendiente | `encolar` / `enviar` / `limpiar` | `POST /api/sync` | Sync idempotente offline-first |

## Endpoints de infraestructura

| Método | HTTP | Descripción |
|---|---|---|
| `salud` | `GET /api/salud` | Health check → `{"ok":true, servicio, timestamp}` — usado por los smoke tests del pipeline |

---

← [Inicio](Home) · [Arquitectura](Arquitectura)
