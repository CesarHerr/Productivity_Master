---
title: 'Renombrar y archivar'
type: 'feature'
ticket: '3'
created: '2026-12-11'
status: 'built'
baseline_revision: '2b8fdcca8e303e23c1c0ff416bb28970f6a154a6'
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

**Problem:** Un proyecto no se puede corregir ni cerrar una vez creado (épica 9, R1 y R5).

**Approach:** `PATCH /proyectos/:id` renombra y `POST /proyectos/:id/archivar` lo archiva si no tiene tareas activas. Un archivado deja de ofrecerse (selectores y filtro) y se lista aparte, con sus tareas e historial intactos.

## Boundaries & Constraints

**Always:**
- El nombre se valida igual que al crear (recortado, 1 a 80, único por usuario sin distinguir mayúsculas). Renombrar al mismo nombre no cambia nada ni falla.
- «Tarea activa» es estado `ACTIVA` (con o sin compromisos pendientes).
- Archivar bloquea la fila del proyecto; crear o editar una tarea con proyecto la toma compartida y rechaza un archivado, para que ninguna tarea activa entre durante el archivado.
- Un proyecto ajeno o inexistente responde `NO_ENCONTRADO` (AD-7).
- Un archivado no se renombra ni se vuelve a archivar.
- Archivar pide confirmación en pantalla porque no se deshace.

**Never:** desarchivar, borrar, tablero, resumen, mover tareas al archivar, invitar miembros.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Renombrar | «  Hogar » a un proyecto propio | 200, nombre «Hogar» | — |
| Nombre inválido | vacío, no texto, 81 caracteres | 422, sin cambio | `NOMBRE_PROYECTO_REQUERIDO` / `NOMBRE_PROYECTO_INVALIDO` |
| Nombre repetido | «casa» existiendo «Casa» en otro proyecto | 422 | `PROYECTO_DUPLICADO` |
| Archivar libre | sin tareas, o solo completadas o canceladas | 200, `archivado: true` | — |
| Archivar con activas | una tarea `ACTIVA` | 422, sigue activo | `PROYECTO_CON_TAREAS_ACTIVAS` |
| Ya archivado | renombrar o archivar | 422 | `PROYECTO_ARCHIVADO` |
| Asignar a archivado | crear o editar una tarea con su id | 422, sin cambio | `PROYECTO_ARCHIVADO` |
| Ajeno | id de otro usuario o no entero | 404 | `NO_ENCONTRADO` |
| Tarea ya terminada | tarea completada en un archivado | conserva `proyecto` y su historial | — |

</frozen-after-approval>

## Code Map

API (`/home/cherrego/proyectos/Octatech/productivity-master-api`):
- `app/operations/proyectos/crear.rb` -- `nombre!` y la captura de `RecordNotUnique`; extraer el nombre a un módulo `Proyectos::Datos` para reutilizarlo.
- `app/operations/tareas/datos.rb` -- `proyecto_propio!`: rechazar archivados; lo usan `Crear` y `Editar` (el bloqueo compartido va dentro de su transacción).
- `app/controllers/api/v1/proyectos_controller.rb`, `config/routes.rb` -- `update` y `archivar`.
- `app/queries/proyecto_json.rb` -- añadir `archivado`; `spec/swagger_helper.rb` -- esquema `Proyecto`.
- `app/domain/errores.rb` -- `PROYECTO_ARCHIVADO`, `PROYECTO_CON_TAREAS_ACTIVAS`.
- `spec/requests/api/v1/proyectos_spec.rb`, `spec/operations/tareas/{crear,editar}_spec.rb` -- patrón rswag y de operaciones.
- Nueva migración: `proyectos.archivado_en` datetime nulo. `db/schema.rb`: conservar solo las líneas de la migración.

Web (`/home/cherrego/proyectos/Octatech/productivity-master-web`):
- `src/stores/proyectos.ts` -- `lista` trae todos; añadir `activos` (computed) y acciones `renombrar`, `archivar`.
- `src/views/ProyectosView.vue` -- filas con Renombrar y Archivar (confirmación como `CancelarTarea.vue`) y sección «Archivados».
- `NuevaTarea.vue`, `EditarTarea.vue`, `TareasView.vue` -- usar `activos` en selectores y filtro.
- `src/api/endpoints.ts`, `src/api/mensajes.ts` -- cliente (`npm run api:sync`) y mensajes de los dos códigos.
- `e2e/proyectos.spec.ts`, `src/__tests__/ProyectosView.spec.ts` -- pruebas.

## Tasks & Acceptance

**Execution:**
- [ ] API migración -- `proyectos.archivado_en`.
- [ ] API `Proyectos::Renombrar`, `Proyectos::Archivar`, `Proyectos::Datos` -- operaciones transaccionales con bloqueo de fila.
- [ ] API `Tareas::Datos`, `Crear`, `Editar` -- rechazar y bloquear el proyecto archivado.
- [ ] API controlador, rutas, `ProyectoJson`, errores -- exponer.
- [ ] API `spec/` -- matriz completa citando R1 y R5; regenerar `swagger/v1/openapi.yaml`.
- [ ] Web `src/api/`, store -- `api:sync`, `activos`, `renombrar`, `archivar`, mensajes.
- [ ] Web `ProyectosView.vue` y los tres componentes -- renombrar, archivar con confirmación, archivados aparte, selectores solo con activos (Hallmark vigente, claro y oscuro).
- [ ] Web tests y `e2e/proyectos.spec.ts` -- renombrar y archivar de punta a punta.

**Acceptance Criteria:**
- Given un proyecto «Casa» con una tarea activa, when la persona lo archiva, then ve el aviso de tareas activas y «Casa» sigue ofrecido.
- Given «Casa» sin tareas activas, when lo archiva y confirma, then pasa a «Archivados», ya no aparece al crear una tarea ni en el filtro, y su tarea completada conserva el nombre.

## Implementation Notes

Implementado directamente, sin subagente: la memoria del proyecto limita los subagentes a revisión. Bases: api ab04471, web 86d8af8. El contrato de la tarea sigue con `proyecto: {id, nombre}`; solo el proyecto lleva `archivado`.

## Plan Change Log

## Review Triage Log

Pasada 1 (quick): high 0, medium 2, low 4, false 1, maybe-false 1.

| Hallazgo | Veredicto | Ruta | Evidencia |
|---|---|---|---|
| Un id como «12abc» se leía como 12 en renombrar y archivar | medium | patch | Rails convierte el texto al entero inicial; guarda `id_entero!` y spec. |
| Sin pruebas de que el archivado no se ofrece en los tres puntos | medium | patch | Vitest en `NuevaTarea`, `EditarTarea` y `TareasView`; e2e comprueba que sigue ofrecido tras el rechazo. |
| `Editar` rechazaba por archivado antes que por estado o versión | low | patch | La comprobación va ahora tras `version_vigente!`. |
| Comentario de `Renombrar` contradecía el código | low | patch | Reescrito. |
| La confirmación seguía abierta tras un error | low | patch | `confirmando` se limpia al fallar. |
| Orden por `localeCompare` distinto del servidor | low | reject | Mismo patrón que `crear`; arreglarlo exige duplicar el orden del servidor. |
| Reflujo de formato en dos specs | false | reject | Prettier del repo; una aserción. |
| Sin prueba de concurrencia archivar/asignar | maybe-false | defer | Hace falta un test con dos conexiones para decidirlo; entrada en deferred-work. |

## Design Notes

El bloqueo compartido en `Crear` y `Editar` cierra la carrera entre archivar y asignar: `FOR UPDATE` del archivado espera a las asignaciones en curso y el recuento de activas ya las ve.

## Verification

**Commands:**
- API `docker compose exec api bundle exec rspec` -- sin fallos.
- Web `docker compose exec web npm run test:unit -- --run`, `npm run lint`, `npm run type-check`, `npm run api:check` -- sin errores.
- Web `docker compose run --rm e2e --project=chromium --workers=2` -- todo pasa.
