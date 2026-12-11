---
title: 'Tablero'
type: 'feature'
ticket: '4'
created: '2026-12-11'
status: 'built'
baseline_revision: 'e2fc890'
route: 'full'
route_source: 'auto'
risk: 'medium'
review: 'quick'
review_source: 'auto'
lenses_ran: ['self']
review_loop_iteration: 0
context: []
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** El propietario no ve el avance de un proyecto sin abrir sus tareas una por una (épica 9, R3).

**Approach:** `GET /proyectos/:id/tablero` devuelve las tareas del proyecto repartidas en cuatro columnas calculadas en lectura, sin estados nuevos. La web añade `/proyectos/:id/tablero`, enlazada desde cada proyecto.

## Boundaries & Constraints

**Always:**
- Columnas (decididas en la épica): Sin planificar = `ACTIVA` sin compromiso `PENDIENTE` ni avances vigentes; Planificada = `ACTIVA` con compromiso `PENDIENTE` y sin avances vigentes ni foco; En curso = `ACTIVA` con algún avance vigente o con foco activo sobre un compromiso suyo; Terminada = `COMPLETADA`.
- Las `CANCELADA_DEFINITIVAMENTE` no aparecen. Orden dentro de cada columna: id descendente.
- Un proyecto ajeno, inexistente o con id no entero responde `NO_ENCONTRADO` (AD-7).
- Un proyecto archivado también se ve (solo lectura).
- Cada tarjeta usa `TareaJson`; el tablero es una lectura, no escribe nada.

**Never:** estados nuevos, arrastrar y soltar, columnas configurables, acciones sobre la tarjeta, resumen por proyecto (9.5), miembros ajenos.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Sin planificar | tarea activa sin compromisos | columna `sin_planificar` | — |
| Planificada | activa con compromiso pendiente, sin avances | `planificada` | — |
| En curso por avance | activa con un avance vigente | `en_curso`, aunque ya no tenga pendiente | — |
| En curso por foco | activa con foco sobre su compromiso pendiente | `en_curso` | — |
| Avance anulado | su único avance está anulado | vuelve a `planificada` o `sin_planificar` | — |
| Terminada | `COMPLETADA` | `terminada` | — |
| Cancelada | `CANCELADA_DEFINITIVAMENTE` | no aparece | — |
| Otras tareas | tareas de otro proyecto o individuales | no aparecen | — |
| Ajeno o no entero | id de otro usuario, `12abc` | 404 | `NO_ENCONTRADO` |
| Vacío | proyecto sin tareas | cuatro columnas vacías | — |

</frozen-after-approval>

## Code Map

API (`/home/cherrego/proyectos/Octatech/productivity-master-api`):
- `app/queries/tablero.rb` (nuevo) -- lectura: tareas del proyecto, `AvancesVigentes.acumulados`, ids con compromiso `PENDIENTE` y con `Foco`; reparte por columna.
- `app/queries/tareas_activas.rb` -- patrón de la lectura con `TareaJson`; no se toca.
- `app/controllers/api/v1/proyectos_controller.rb`, `config/routes.rb` -- `tablero` (member GET).
- `spec/requests/api/v1/proyectos_spec.rb`, `spec/swagger_helper.rb` (esquema `Tablero`) -- rswag; regenerar `swagger/v1/openapi.yaml`.

Web (`/home/cherrego/proyectos/Octatech/productivity-master-web`):
- `src/api/endpoints.ts` -- `proyectosApi.tablero(id)`; `npm run api:sync`.
- `src/views/TableroView.vue` (nuevo), `src/router/index.ts` -- ruta `tablero`.
- `src/views/ProyectosView.vue` -- enlace «Tablero» por proyecto (también archivados).
- `src/__tests__/TableroView.spec.ts`, `e2e/proyectos.spec.ts` -- pruebas.

## Tasks & Acceptance

**Execution:**
- [ ] API `Tablero`, controlador, ruta -- lectura y exposición.
- [ ] API `spec/` -- matriz completa citando R3; regenerar `openapi.yaml`.
- [ ] Web cliente, ruta y `TableroView.vue` -- cuatro columnas con estado en palabras, claro y oscuro (Hallmark vigente).
- [ ] Web `ProyectosView.vue` -- enlace al tablero.
- [ ] Web Vitest y e2e -- una tarea cambia de columna al planificarla, trabajarla y terminarla.

**Acceptance Criteria:**
- Given un proyecto con una tarea sin planificar, when la persona la planifica hoy, then el tablero la muestra en Planificada.
- Given esa tarea planificada, when registra un avance, then pasa a En curso; when la termina, then pasa a Terminada.

## Implementation Notes

Implementado directamente, sin subagente: la memoria del proyecto limita los subagentes a revisión. Bases: api e2fc890-8e75bb5, web 9f552bc. El contrato añade `GET /proyectos/:id/tablero` con `columnas: [{clave, tareas[]}]`, siempre las cuatro en orden. La web reparte en una columna con 4 de ancho desde 48rem. El e2e usa la zona Etc/GMT para que 10:00 ya haya pasado.

## Plan Change Log

## Review Triage Log

Pasada 1 (autorrevisión del diff, sin subagente): high 0, medium 0, low 1.

| Hallazgo | Veredicto | Ruta | Evidencia |
|---|---|---|---|
| Un tablero sin cambios de lista no recarga solo al volver de otra pantalla | low | defer | Se recarga al montar la vista; no hay vistas que lo cambien a la vez. Sin acción. |

## Verification

**Commands:**
- API `docker compose exec api bundle exec rspec` -- sin fallos.
- Web `docker compose exec web npm run test:unit -- --run`, `npm run lint`, `npm run type-check`, `npm run api:check` -- sin errores.
- Web `docker compose run --rm e2e --project=chromium --workers=2` -- todo pasa.
