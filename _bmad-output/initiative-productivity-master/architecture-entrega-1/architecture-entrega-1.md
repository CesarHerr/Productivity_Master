---
name: 'Productivity_Master — Entrega 1'
type: architecture-spine
purpose: build-substrate
altitude: feature
paradigm: 'Monolito modular en capas: SPA delgada + API Rails con operaciones de caso de uso transaccionales'
scope: 'Entrega 1 (ciclo diario) y su extensión 1.1 (correcciones FR-12)'
status: draft
created: '2026-12-05'
updated: '2026-12-05'
binds: [FR-1, FR-2, FR-3, FR-4, FR-5, FR-6, FR-7, FR-8, FR-9, FR-11, FR-13, S-01, S-02, S-03, S-04, S-05, S-06, S-07, S-08]
sources:
  - ../prd-productivity-master/prd-productivity-master.md
  - ../prd-productivity-master/entrega-1-propuesta.md
  - ../../../docs/discovery/requirements-baseline.md
companions: []
---

# Architecture Spine — Productivity_Master, Entrega 1

## Design Paradigm

**Monolito modular en capas.** Rails API es la **única autoridad** de reglas de negocio; la SPA Vue es un cliente delgado que muestra estado y envía intenciones.

```mermaid
flowchart LR
  subgraph Frontend["frontend/ (Vue 3 + TS)"]
    V[views/components] --> S[stores Pinia] --> C[api/ cliente generado]
  end
  subgraph Backend["backend/ (Rails API)"]
    CT[controllers] --> OP[operations/ casos de uso] --> M[models + domain/]
    CT --> Q[queries/ lecturas]
    Q --> M
    OP --> CAL[domain/calendario]
  end
  C -- "REST/JSON + cookie sesión" --> CT
  M --> DB[(PostgreSQL)]
```

| Capa | Ubicación | Responsabilidad |
| --- | --- | --- |
| Controllers | `backend/app/controllers/api/v1/` | Autenticar, parsear, invocar una operación o query, serializar. Sin reglas. |
| Operations | `backend/app/operations/<contexto>/<verbo>.rb` | Un caso de uso = una clase; valida reglas, muta, registra historial, en una transacción. |
| Queries | `backend/app/queries/` | Lecturas compuestas (vista del día, progreso acumulado). Sin efectos. |
| Domain | `backend/app/models/`, `backend/app/domain/` | Entidades, catálogos de estado, transiciones permitidas, Calendario. |
| Frontend | `frontend/src/` | Vistas, stores por recurso, cliente API tipado. |

## Invariants & Rules

```mermaid
flowchart TD
  controllers --> operations
  controllers --> queries
  operations --> domain[models / domain]
  queries --> domain
  operations -. "nunca" .-x controllers
  domain -. "nunca" .-x operations
```

### AD-1 — El backend es la única fuente de reglas de negocio [ADOPTED]

- **Binds:** all
- **Prevents:** que frontend y backend validen o deriven estados con reglas distintas.
- **Rule:** Toda regla de negocio (transiciones, bloqueos de cierre, justificaciones, fechas admisibles, coincidencias) se evalúa en `operations/`. El frontend puede deshabilitar acciones según campos que la API entrega (p. ej. `acciones_permitidas`), pero nunca recalcula estados ni reglas por su cuenta.

### AD-2 — Toda mutación pasa por una operación transaccional

- **Binds:** FR-1, FR-3, FR-4, FR-5, FR-7, FR-11, FR-13, FR-12 (1.1)
- **Prevents:** dos caminos que muten el mismo estado; aplicaciones parciales (CA-DEC62-32, FR-3, CA-DEC69-11..14).
- **Rule:** Cada caso de uso es una clase en `app/operations/` con `call` que ejecuta todo dentro de una sola `ActiveRecord::Base.transaction`. Los controllers no llaman `save/update` sobre modelos de dominio. Los modelos no tienen callbacks con efectos de dominio (crear compromisos, cambiar otros estados, escribir historial). Una operación puede invocar otra solo dentro de la misma transacción.

### AD-3 — Historial append-only y planificación inmutable

- **Binds:** RNF-002, RF-012, FR-1, FR-5, FR-7, FR-12
- **Prevents:** pérdida del compromiso original o de la trazabilidad.
- **Rule:** Cada cambio de estado de tarea, compromiso o jornada inserta una fila en la tabla de transiciones de su entidad (`*_transiciones`: estado anterior, nuevo, categoría, explicación, actor, `ocurrido_en`) en la misma transacción. Las filas de transición y de avance nunca se actualizan ni borran. Los valores planificados de un compromiso se fijan al crearlo; ediciones permitidas por RF-012 se registran como transición con valor anterior y nuevo.

### AD-4 — Propiedad única de cada entidad y de cada avance

- **Binds:** FR-1, FR-2, FR-13, RF-017, RF-019, S-03
- **Prevents:** doble contabilización de avances y dos dueños de la identidad de tarea.
- **Rule:** `Tarea` es la identidad persistente. `Compromiso` pertenece a una `Tarea` y a una `Jornada`, y referencia opcionalmente a su compromiso de origen (`origen_id`) cuando nace de una reprogramación. `Avance` pertenece a exactamente un `Compromiso` y guarda su propia `fecha_ejecucion`: la fecha local de **inicio** de la sesión, calculada por `Calendario` con la zona vigente al comenzar (CA-DEC68-14..17), además de sus instantes reales de inicio y término. Esa fecha nunca se deriva de la jornada ni se divide entre días. Una continuación nunca copia avances: el progreso acumulado de una tarea se calcula sumando sus avances (en `queries/`), nunca se almacena. No se incorpora una tarea a una jornada donde ya tiene un compromiso PENDIENTE (S-06); en reprogramaciones, los candidatos existentes se resuelven según FR-13.

### AD-5 — El día actual lo calcula solo `Calendario`, en el servidor

- **Binds:** FR-8, FR-9, FR-7, CA-DEC67-13
- **Prevents:** que distintos módulos o el cliente determinen "hoy" de forma distinta.
- **Rule:** El cliente envía en cada request la cabecera `X-Time-Zone` con la zona IANA del navegador. Solo `Domain::Calendario` resuelve la zona efectiva (zona válida reportada → última zona válida del usuario → exigir selección, FR-8) y la fecha local actual. Ningún otro código usa `Date.today`, `Time.zone.today` ni fechas enviadas por el cliente como "hoy". `Jornada` guarda la zona usada al abrirse; `Avance` guarda sus instantes UTC y la zona usada al iniciar. Si no existe ninguna zona válida, las operaciones que dependen de la fecha responden `ZONA_REQUERIDA`.

### AD-6 — Estados como catálogos cerrados con transiciones explícitas

- **Binds:** CA-DEC62-34/35, FR-5, S-08
- **Prevents:** estados ad hoc (p. ej. EN_PROGRESO) o transiciones no aprobadas.
- **Rule:** Los estados se guardan como texto con `CHECK` en la base de datos: tarea `ACTIVA|COMPLETADA|CANCELADA_DEFINITIVAMENTE`; compromiso `PENDIENTE|COMPLETADO|CANCELADO|REPROGRAMADO`; jornada `SIN_ABRIR|ABIERTA|CERRADA` (+ `es_descanso`). Cada entidad declara su mapa de transiciones permitidas en un solo lugar (`app/domain/transiciones/`); las operaciones lo consultan y nada más cambia el estado. Una fecha sin fila de jornada equivale a `SIN_ABRIR` sin compromisos; la fila se crea cuando se planifica, se abre o recibe una continuación, siempre mediante `Jornada.para(user, fecha)` (buscar o crear) con índice único `(user_id, fecha)`.

### AD-7 — Aislamiento por usuario desde el primer día

- **Binds:** RF-001, S-01, RNF-004
- **Prevents:** filtrar datos entre usuarios cuando exista más de uno.
- **Rule:** Toda tabla raíz (`tareas`, `jornadas`, `preferencias_usuario`) tiene `user_id NOT NULL`, y toda tabla hija llega al usuario por su padre. Todo acceso parte de `Current.user` (`Current.user.tareas.find(id)`); `Modelo.find(id)` sin ámbito está prohibido en controllers, operations y queries. La autenticación usa sesión de servidor en cookie `httpOnly`, `SameSite=Lax`, con frontend y API servidos bajo el mismo origen. [ASSUMPTION: generador de autenticación de Rails 8]

### AD-8 — Contrato de API único y tipos generados

- **Binds:** all
- **Prevents:** que los tipos TypeScript del frontend y el JSON de Rails diverjan.
- **Rule:** El contrato OpenAPI en `backend/swagger/v1/openapi.yaml` es la fuente del contrato. Se genera desde los request specs y se versiona en git. El frontend genera `frontend/src/api/schema.d.ts` desde ese archivo y no escribe tipos de respuesta a mano. CI falla si el contrato generado difiere del versionado. [ASSUMPTION: rswag + openapi-typescript]

### AD-9 — Errores de negocio con códigos estables

- **Binds:** all
- **Prevents:** que cada pantalla interprete los fallos de forma distinta.
- **Rule:** Una violación de regla responde `422` con `{ "error": { "code": "JORNADA_CON_PENDIENTES", "message": "…", "details": {…} } }`. Los códigos se escriben en `SCREAMING_SNAKE_CASE`, se definen en `app/domain/errores.rb` y se documentan en el contrato. Otros casos: conflicto de concurrencia `409 CONFLICTO_VERSION`, no autenticado `401`, recurso ajeno o inexistente `404`. El frontend decide los mensajes por `code`, nunca por `message`.

### AD-10 — Concurrencia en operaciones de jornada y compromiso

- **Binds:** FR-5, FR-7, FR-13, RNF-003 (PROPUESTO)
- **Prevents:** cerrar una jornada mientras otra operación incorpora o reprograma compromisos en ella.
- **Rule:** Toda operación que lea y cambie el estado de una jornada o de sus compromisos toma `lock!` sobre las filas de jornada afectadas (origen y destino), en orden ascendente por `id`, al inicio de la transacción. Las mutaciones solicitadas desde la UI envían `lock_version` del recurso; si no coincide, la API responde `409`. [ASSUMPTION]

## Consistency Conventions

| Concern | Convention |
| --- | --- |
| Idioma de dominio | Entidades, estados y códigos de error en español, alineados con el PRD (`Tarea`, `Jornada`, `Compromiso`, `Avance`, `CategoriaJustificacion`). Código técnico (infraestructura, utilidades) en inglés. |
| Trazabilidad | Specs y tests citan el ID del criterio en su descripción (`it "CA-DEC62-02 …"`). |
| JSON | `snake_case` de extremo a extremo, sin conversión a camelCase en el cliente. |
| Identificadores | `bigint` autoincremental; expuestos como número en JSON. |
| Fechas | Fecha de jornada `YYYY-MM-DD` (tipo `date`); instantes en `timestamptz` UTC, ISO 8601 con `Z`. |
| Avances | `fecha_ejecucion` (date), `inicio_en`/`fin_en` (timestamptz, opcionales para cantidad), `zona`. |
| Magnitudes | Tiempo en minutos enteros; cantidad `numeric(12,2)` con `unidad` texto (S-04). |
| Justificaciones | `categoria` (catálogo FR-11) + `explicacion` no vacía tras `strip` (CA-DEC65-04..06), validadas solo en la operación. |
| Rutas API | `/api/v1/<recurso>`; las acciones de dominio se exponen como sub-recurso POST (`POST /api/v1/compromisos/:id/reprogramacion`), no como PATCH de estado. |
| Frontend | Composition API con `<script setup lang="ts">`; un store Pinia por recurso; las llamadas HTTP solo en `src/api/`. |
| Pruebas | Backend: RSpec (operations con unit, request specs que generan el contrato). Frontend: Vitest. E2E: Playwright sobre los flujos principales. |

## Stack

| Name | Version |
| --- | --- |
| Ruby | 4.0.x |
| Ruby on Rails (API-only) | 8.1.x (8.1.4.1) |
| PostgreSQL | 18 [ASSUMPTION] |
| TypeScript | 7.0.x |
| Vue | 3.5.x |
| Vite | 8.4.x |
| Vue Router | 5.6.x |
| Pinia | 4.1.x |
| Vitest | 5.1.x |
| Playwright | 1.65.x |
| create-vue (starter) | 3.24.x |
| Docker Compose | entorno local |

## Structural Seed

```mermaid
erDiagram
  USER ||--o{ TAREA : posee
  USER ||--o{ JORNADA : posee
  USER ||--o| PREFERENCIA_USUARIO : "zona válida conocida"
  TAREA ||--o{ COMPROMISO : "se asume en"
  JORNADA ||--o{ COMPROMISO : contiene
  COMPROMISO |o--o{ COMPROMISO : "origen de continuación"
  COMPROMISO ||--o{ AVANCE : registra
  TAREA ||--o{ TAREA_TRANSICION : historial
  COMPROMISO ||--o{ COMPROMISO_TRANSICION : historial
  JORNADA ||--o{ JORNADA_TRANSICION : historial
```

```mermaid
flowchart LR
  B[Navegador] --> P["Proxy mismo origen<br/>(Vite dev server en desarrollo)"]
  P -- "/" --> F[frontend estático]
  P -- "/api" --> R[Rails API :3000]
  R --> PG[(PostgreSQL 18)]
```

```text
Productivity_Master/
  backend/                 # Rails API-only
    app/controllers/api/v1/
    app/operations/        # casos de uso (AD-2)
    app/queries/           # lecturas compuestas
    app/domain/            # calendario, transiciones, errores
    app/models/
    spec/                  # RSpec; request specs generan swagger/
    swagger/v1/openapi.yaml
  frontend/                # create-vue + TS
    src/api/               # cliente + schema.d.ts generado (AD-8)
    src/stores/
    src/views/
  e2e/                     # Playwright
  docker-compose.yml       # postgres (+ servicios de desarrollo)
  docs/  _bmad/  _bmad-output/
```

## Capability → Architecture Map

| Capability / Area | Lives in | Governed by |
| --- | --- | --- |
| FR-1/FR-2 continuidad y reprogramación | `operations/compromisos/reprogramar`, `queries/progreso_tarea` | AD-2, AD-3, AD-4, AD-10 |
| FR-3 incorporación automática | `operations/tareas/crear` (crea compromiso si la jornada está ABIERTA) | AD-2, AD-6 |
| FR-4/S-08 cancelación definitiva y finalización | `operations/tareas/cancelar_definitivamente`, `operations/tareas/completar` | AD-2, AD-3, AD-6 |
| FR-5/FR-6 jornadas, descanso, regularización | `operations/jornadas/{abrir,cerrar,declarar_descanso}`, `operations/compromisos/{completar,cancelar}` | AD-2, AD-5, AD-6, AD-10 |
| FR-7 reapertura | `operations/jornadas/reabrir` | AD-3, AD-5 |
| FR-8 zona horaria | `domain/calendario`, `preferencias_usuario` | AD-5 |
| FR-9 días vacíos | `domain/calendario`, `queries/jornadas_pendientes` | AD-5, AD-6 |
| FR-11 categorías y explicación | `domain/categorias_justificacion` | AD-9, convenciones |
| FR-13 coincidencias y fechas admisibles | `operations/compromisos/reprogramar` (devuelve candidatos y exige decisión explícita) | AD-1, AD-2, AD-5 |
| Avances (RF-016/017, S-03) | `operations/avances/registrar` | AD-4, AD-5 |
| Auth (S-01) | `controllers/sessions`, `Current` | AD-7 |
| FR-12 correcciones (Entrega 1.1) | `operations/correcciones/*` | AD-2, AD-3, AD-10 |

## Deferred

| Tema | Motivo para diferirlo |
| --- | --- |
| Destino de despliegue y entornos remotos (VPS/Kamal, PaaS) | No hace falta hasta que la Entrega 1 sea usable localmente; el despliegue no condiciona las AD. |
| Respaldo, retención y monitoreo | Sin objetivos aprobados (línea base: no inventarlos). |
| Tablas de objetivos, hitos, hábitos, periodos y estadísticas | Fuera de la Entrega 1; las AD-3, AD-4 y AD-7 aplican cuando se incorporen. |
| Fórmulas de cumplimiento (DEC-63) | S-05: solo recuentos y sumas en `queries/`. |
| Registro público y multiusuario real (DEC-70) | AD-7 deja preparado el aislamiento. |
| Mecanismo de detección del cambio de zona en el cliente | Cualquier mecanismo que envíe `X-Time-Zone` cumple AD-5. |
| Estrategia de caché y rendimiento | Sin requisitos aprobados; un solo usuario. |
