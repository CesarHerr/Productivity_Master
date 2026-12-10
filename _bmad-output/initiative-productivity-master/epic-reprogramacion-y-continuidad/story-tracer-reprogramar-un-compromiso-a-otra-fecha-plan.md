---
title: 'Reprogramar un compromiso a otra fecha'
type: 'feature'
ticket: '1'
created: '2026-12-10'
status: 'built'
baseline_revision: '76ae3dfc1cf89d12b26f8ee53190e712d79cc9ef'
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

**Problem:** un compromiso pendiente solo se puede completar o cancelar; no se puede pasar a otra fecha (R1, R2, R4).

**Approach:** `Compromisos::Reprogramar` y `POST /compromisos/:id/reprogramacion` dejan el origen REPROGRAMADO y crean en el destino un PENDIENTE de la misma tarea, enlazado por `compromisos.continuacion_id` en el origen. La web lo ofrece en la fila, en hoy y en las jornadas anteriores abiertas.

## Boundaries & Constraints

**Always:** solo un PENDIENTE de una jornada ABIERTA; categoría del catálogo y explicación no vacía; destino hoy o posterior, distinto de la fecha del origen y no CERRADA; el origen conserva planificado y avances; la tarea sigue ACTIVA; todo en una transacción; nada se reabre ni se abre solo.

**Never:** vincular un candidato existente (historia 2), proponer lo restante (3), mostrar motivo, destino o procedencia (4), reprogramar desde la cancelación o finalización de una tarea, copiar avances.

## I/O & Edge-Case Matrix

Cuerpo: `{ lock_version, categoria, explicacion, fecha, planificado? }`. `planificado` va en la unidad de la meta de la tarea (minutos o cantidad).

| Scenario | Input / State | Expected | Error |
|---|---|---|---|
| Válida | PENDIENTE, ABIERTA, mañana, 25 | 201 `{ compromiso, continuacion }`: REPROGRAMADO y PENDIENTE con 25 | — |
| Sin `planificado` | omitido o null | continuación sin planificado | — |
| Hoy | origen de una jornada anterior abierta; hoy SIN_ABRIR o ABIERTA | 201 | — |
| Fecha pasada | ayer | nada cambia | `FECHA_PASADA` |
| Misma fecha | la del origen | nada cambia | `MISMA_FECHA` |
| Destino cerrado | hoy CERRADA | nada cambia | `JORNADA_NO_PLANIFICABLE` |
| Coincidencia | el destino ya tiene un compromiso de la tarea, en cualquier estado | nada cambia | `COINCIDENCIA_EN_DESTINO` |
| No reprogramable | resuelto, o jornada SIN_ABRIR o CERRADA | nada cambia | `COMPROMISO_NO_REPROGRAMABLE` |
| Justificación | sin categoría / explicación en blanco | nada cambia | `CATEGORIA_REQUERIDA` / `JUSTIFICACION_REQUERIDA` |
| Planificado inválido | ≤ 0, decimal en minutos, o tarea sin meta | nada cambia | `META_INVALIDA` |
| Fecha mal escrita, sin zona | | nada cambia | `FECHA_INVALIDA` / `ZONA_REQUERIDA` |
| Versión | ausente / obsoleta | nada cambia | `VERSION_REQUERIDA` / 409 |
| Ajeno | compromiso de otra persona | 404 | `NO_ENCONTRADO` |

</frozen-after-approval>

## Code Map

API (`productivity-master-api`):
- `app/operations/compromisos/cancelar.rb` -- patrón: categoría, `Errores.justificacion!`, ámbito por usuario, transición.
- `app/operations/tareas/incorporar.rb` -- `Jornada.para` + `lock!`, lock de la tarea después de la jornada, creación del compromiso con su transición.
- `app/operations/application_operation.rb` -- `fecha_planificable!`, `version_requerida!`, `falla!`.
- `app/operations/tareas/cierre_con_resoluciones.rb` -- bloquea jornadas por id y luego la tarea; mismo orden aquí. No cambia.
- `app/domain/errores.rb` (`fecha!`, `CODIGOS`), `app/domain/transiciones.rb` (PENDIENTE → REPROGRAMADO ya está).
- `app/controllers/api/v1/compromisos_controller.rb`, `config/routes.rb`, `app/queries/compromiso_json.rb` (reutilizar `call`).
- `spec/requests/api/v1/compromisos_spec.rb`, `spec/swagger_helper.rb` -- contrato rswag.
- `config/initializers/e2e.rb` -- `limpiar!` borra los compromisos en un solo DELETE; la FK sobre sí misma no exige cambios.

Web (`productivity-master-web`):
- `src/components/ListaCompromisos.vue` -- acciones por fila, `enviar`, foco y errores.
- `src/components/JornadasAnteriores.vue`, `src/views/HoyView.vue`, `src/stores/hoy.ts` (`recargarCon`).
- `src/api/endpoints.ts`, `src/api/mensajes.ts` (un mensaje por código del contrato), `src/api/categorias.ts`.
- `e2e/fixtures.ts`, `e2e/avances.spec.ts` -- usuario desechable y zona al mediodía.

## Tasks & Acceptance

**Execution:**
- [x] `db/migrate/*_add_continuacion_to_compromisos.rb`, `app/models/compromiso.rb` -- columna nullable con índice y FK a `compromisos`; `belongs_to :continuacion`.
- [x] `app/domain/errores.rb` -- `COMPROMISO_NO_REPROGRAMABLE`, `MISMA_FECHA`, `COINCIDENCIA_EN_DESTINO`.
- [x] `app/operations/compromisos/reprogramar.rb` -- la operación: bloquea origen y destino por id, luego la tarea; vuelve a leer el compromiso; transiciones de ambos.
- [x] `config/routes.rb`, `compromisos_controller.rb` -- endpoint.
- [x] `spec/operations/compromisos/reprogramar_spec.rb`, `spec/requests/api/v1/compromisos_spec.rb`, `swagger/v1/openapi.yaml` -- la matriz y el contrato.
- [x] web `npm run api:sync`, `endpoints.ts`, `mensajes.ts`, `stores/hoy.ts`.
- [x] `src/components/FormularioReprogramacion.vue` -- categoría, explicación, fecha y, si la tarea tiene meta, cantidad planificada opcional.
- [x] `ListaCompromisos.vue`, `JornadasAnteriores.vue`, `HoyView.vue` -- acción «Reprogramar».
- [x] `src/__tests__/HoyView.spec.ts`, `e2e/reprogramacion.spec.ts` -- envío, errores y el recorrido.

**Acceptance Criteria:**
- Given un compromiso de hoy, when lo reprogramo a mañana con categoría y explicación, then la fila muestra REPROGRAMADO y `/dia/<mañana>` muestra la tarea PENDIENTE (CA-DEC62-01, 04).
- Given el origen reprogramado, then conserva planificado y avances, no cuenta como COMPLETADO y la jornada se puede cerrar (CA-DEC62-03, 07).
- Given un fallo al escribir el historial, then no queda origen cambiado, continuación ni jornada nueva.

## Implementation Notes

- Implementado directamente, sin subagente de código (preferencia del PO). `baseline_revision` es la de la API; la web partió de 7b6df18.
- El formulario vive en `FormularioReprogramacion.vue`; verificado: 353 RSpec, 100 Vitest, 16 Playwright, rubocop y brakeman.

## Plan Change Log

## Review Triage Log

Pasada 1 (quick): medium 1, low 3, false 0, maybe-false 0.

- medium, patch: un `planificado` no numérico se omitía en silencio; se quitó `novalidate` y el navegador bloquea el envío.
- low, patch: minutos decimales mostraban un mensaje equivocado; paso entero para minutos y mensaje corregido.
- low, rechazado: si falla la recarga tras reprogramar a hoy, la continuación no aparece hasta recargar; requiere un fallo de red y otra rama.
- low, patch: `db/schema.rb` traía ruido de volcado en restricciones ajenas; se dejó solo lo de la migración.

## Design Notes

El enlace va en el origen para que la historia 2 vincule varios orígenes a una continuación (AD-4, decisión del PO). La coincidencia se rechaza aquí en cualquier estado: es el bloqueo de CA-DEC67-03 mientras no haya decisión; la historia 2 añade los candidatos en `details` y la elección. `fecha` y la zona se validan antes de tomar bloqueos.

## Verification

**Commands:**
- API: `bin/docker-test` -- verde; `swagger/v1/openapi.yaml` sin diferencias tras regenerar.
- Web: `npm run type-check && npm run lint && npm run test:unit -- --run` -- verde.
- Web: `docker compose run --rm e2e` (tras reiniciar `api`) -- verde.
