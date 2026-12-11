---
title: 'Tracer: crear un proyecto y una tarea dentro de él'
type: 'feature'
ticket: '1'
created: '2026-12-11'
status: 'built'
baseline_revision: 'b011c11f8e1109166cd55dfbd6988d3bb96b60cb'
route: 'full'
route_source: 'auto'
risk: 'medium'
review: 'quick'
review_source: 'pinned'
lenses_ran: ['quick']
review_loop_iteration: 0
context: []
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** Las tareas son una lista plana; no hay forma de agruparlas en proyectos (épica 9, R1 y R2).

**Approach:** Proyectos propios con miembros y rol en la API, una pantalla «Proyectos» para crearlos y listarlos, un selector opcional de proyecto al crear una tarea y el nombre del proyecto visible en la tarea.

## Boundaries & Constraints

**Always:**
- El proyecto es opcional: sin elegirlo, la tarea es individual y se crea como hoy.
- Quien crea un proyecto queda como miembro `lider`, en la misma transacción. Roles: `lider`, `miembro`.
- Nombre sin espacios al borde, de 1 a 80 caracteres, sin repetirse por usuario (sin distinguir mayúsculas).
- Un proyecto ajeno o inexistente responde `NO_ENCONTRADO` y no crea nada (AD-7). Todo acceso parte de `Current.user`.
- El selector aparece en los tres formularios de tarea (Hoy, día y Tareas) solo si hay algún proyecto.
- El nombre del proyecto se ve en la fila de Tareas y en la de cada compromiso.

**Never:** cambiar el proyecto de una tarea existente, filtrar, renombrar, archivar, borrar, tablero, resumen, invitar miembros ni mostrar roles.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Crear proyecto | `POST /proyectos` con «  Casa » | 201, nombre «Casa», creador `lider` | — |
| Nombre vacío o no texto | «   » | 422, no se crea | `NOMBRE_PROYECTO_REQUERIDO` |
| Nombre largo | 81 caracteres | 422 | `NOMBRE_PROYECTO_INVALIDO` |
| Nombre repetido | «casa» existiendo «Casa» | 422 | `PROYECTO_DUPLICADO` |
| Listar | usuario con proyectos | solo los suyos, por nombre | — |
| Tarea en proyecto | `proyecto_id` propio, en cualquiera de las tres formas de crear | tarea con `proyecto: {id, nombre}` | — |
| Tarea individual | `proyecto_id` ausente o null | `proyecto: null` | — |
| Proyecto ajeno | `proyecto_id` de otro usuario o no entero | 404, sin tarea ni compromiso | `NO_ENCONTRADO` |

</frozen-after-approval>

## Code Map

API (`/home/cherrego/proyectos/Octatech/productivity-master-api`):
- `app/operations/tareas/crear.rb` -- tres caminos de creación; todos pasan por `crear_tarea`.
- `app/operations/tareas/datos.rb` -- patrón de validación de texto (`titulo!`).
- `app/queries/tarea_json.rb` -- única serialización de tarea (la usan `compromiso_json.rb` y `tareas_activas.rb`).
- `app/controllers/api/v1/tareas_controller.rb`, `config/routes.rb` -- entrada.
- `app/domain/errores.rb` -- catálogo de códigos (AD-9).
- `config/initializers/e2e.rb` -- `limpiar!` lista cada tabla a mano.
- `spec/swagger_helper.rb`, `spec/requests/api/v1/tareas_spec.rb` -- contrato rswag.
- `db/schema.rb` -- el volcado reescribe checks ajenos; conservar solo las líneas de la migración.

Web (`/home/cherrego/proyectos/Octatech/productivity-master-web`):
- `src/components/NuevaTarea.vue` -- formulario único de las tres vistas; `DatosTarea` viaja entero a la API.
- `src/api/endpoints.ts`, `src/api/mensajes.ts` -- cliente y mensajes por código (no compila si falta uno).
- `src/stores/tareas.ts` -- patrón de store.
- `src/views/TareasView.vue`, `src/components/ListaCompromisos.vue` -- filas de tarea.
- `src/router/index.ts`, `src/components/BarraApp.vue` -- ruta y menú.
- `e2e/tareas.spec.ts`, `e2e/fixtures.ts` -- patrón e2e.

## Tasks & Acceptance

**Execution:**
- [x] API `db/migrate/` -- `proyectos` (user_id, nombre; índice único por usuario y `lower(nombre)`), `proyecto_miembros` (proyecto_id, user_id, rol con check; único por par), `tareas.proyecto_id` nulo con clave foránea.
- [x] API `app/models/`, `app/operations/proyectos/crear.rb` -- modelos, asociaciones y creación transaccional con el líder.
- [x] API `app/controllers/api/v1/proyectos_controller.rb`, `config/routes.rb`, `app/domain/errores.rb` -- `GET` y `POST /proyectos` y los tres códigos.
- [x] API `app/operations/tareas/crear.rb`, `tareas_controller.rb`, `app/queries/tarea_json.rb` -- aceptar `proyecto_id` y serializar `proyecto`, sin N+1 en las listas.
- [x] API `config/initializers/e2e.rb` -- limpiar las tablas nuevas.
- [x] API `spec/` -- matriz completa citando R1 y R2; regenerar `swagger/v1/openapi.yaml`.
- [x] Web `src/api/` -- `npm run api:sync`, `proyectosApi` y mensajes.
- [x] Web `src/stores/proyectos.ts`, `src/views/ProyectosView.vue`, router y `BarraApp.vue` -- pantalla con formulario, lista y estado vacío (sistema visual Hallmark vigente, claro y oscuro).
- [x] Web `NuevaTarea.vue` -- selector «Proyecto» con «Sin proyecto» por defecto.
- [x] Web `TareasView.vue`, `ListaCompromisos.vue` -- mostrar el nombre.
- [x] Web `src/__tests__/`, `e2e/proyectos.spec.ts` -- selector, pantalla y recorrido completo.

**Acceptance Criteria:**
- Given una persona sin proyectos, when abre un formulario de tarea, then no ve selector y crea la tarea como antes.
- Given la pantalla Proyectos, when crea «Casa» y luego «Pintar» eligiendo «Casa», then la fila de la tarea muestra «Casa», también tras recargar.

## Implementation Notes

Implementado directamente, sin subagente: la memoria del proyecto limita los subagentes a revisión. Bases: api 30481e3, web d5673d6.

## Plan Change Log

## Review Triage Log

Pasada 1 (quick): high 0, medium 1, low 4, false 0, maybe-false 0.

| Hallazgo | Veredicto | Ruta | Evidencia |
|---|---|---|---|
| `db/schema.rb` reescribe el check de `focos` | low | patch | `git diff` lo mostraba; restaurada la línea de HEAD. |
| La lista de proyectos sobrevive al cierre de sesión | medium | patch | `cerrar()` solo limpiaba `hoy`; ahora vacía la lista, con test. |
| Si falla la recarga, el proyecto nuevo queda al final | low | patch | La lista se ordena por nombre. |
| El error de carga sigue visible tras crear | low | patch | `crear()` lo limpia. |
| Con meta de cantidad y proyecto, el formulario ancho salta de fila | low | patch | Reproducido a 1280 px; columna de 36rem y campos desde 7rem, comprobado con captura. |

## Design Notes

`proyectos.user_id` cumple AD-7 (tabla raíz con dueño) y delimita el acceso en esta épica; `proyecto_miembros` queda preparada para que la épica 10 amplíe el acceso. La vista de listas carga los proyectos una vez en el store.

## Verification

**Commands:**
- API `docker compose exec api bundle exec rspec` -- sin fallos.
- Web `docker compose exec web npm run test:unit -- --run`, `npm run lint`, `npm run type-check`, `npm run api:check` -- sin errores.
- Web `docker compose run --rm e2e --project=chromium --workers=2` -- todo pasa.
