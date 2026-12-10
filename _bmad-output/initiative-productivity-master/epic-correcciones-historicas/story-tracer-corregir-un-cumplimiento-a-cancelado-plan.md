---
title: 'Tracer: corregir un cumplimiento a cancelado'
type: 'feature'
ticket: '1'
created: '2026-12-10'
status: 'built'
baseline_revision: 'api 1f4f02f6c4001f8f6c473dce2cbda19ceb066982, web 208132e2970131f51f54b8261941c0252ccfdb91'
route: 'full'
route_source: 'auto'
risk: 'high'
review: 'quick'
review_source: 'pinned'
lenses_ran: ['quick']
review_loop_iteration: 0
context: []
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** un compromiso marcado COMPLETADO por error en una jornada cerrada no se puede corregir, así que el historial queda falseado (FR-12).

**Approach:** una corrección justificada lo pasa a CANCELADO sin reabrir la jornada, guarda en un registro de solo agregar el valor anterior, el nuevo, la justificación y el momento, y la vista del día muestra esa auditoría.

## Boundaries & Constraints

**Always:** solo jornada CERRADA de una fecha anterior a hoy (decisión del PO, 2026-12-10) y compromiso COMPLETADO; categoría del catálogo, explicación de la cancelación y justificación de la corrección, las dos no vacías (CA-DEC65-09); `lock_version`; lock de la jornada (AD-10); una transacción que cambia el estado, agrega la transición (AD-3) y agrega la corrección; la jornada no cambia (estado, momentos, descanso); la tarea y los avances no cambian; el contrato solo agrega.

**Never:** reabrir; otras transiciones (REPROGRAMADO es la historia 2); agregar COMPLETADO → CANCELADO al mapa ordinario de transiciones; editar o borrar transiciones o correcciones; corregir justificaciones o tiempo (historias 3 y 4).

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected | Error |
|---|---|---|---|
| Corregir | CERRADA, COMPLETADO | 201, CANCELADO, una transición y una corrección; jornada intacta | — |
| Jornada no cerrada | ABIERTA | nada cambia | `CORRECCION_NO_PERMITIDA` |
| Hoy | CERRADA de hoy | nada cambia | `CORRECCION_NO_PERMITIDA` |
| Otro estado | PENDIENTE, CANCELADO, REPROGRAMADO | nada cambia | `CORRECCION_NO_PERMITIDA` |
| Otro destino | `estado` distinto de CANCELADO | nada cambia | `CORRECCION_NO_PERMITIDA` |
| Sin categoría | falta o fuera del catálogo | nada cambia | `CATEGORIA_REQUERIDA` |
| Texto vacío | explicación o justificación en blanco | nada cambia | `JUSTIFICACION_REQUERIDA` |
| Versión | sin `lock_version` / obsoleta | nada cambia | `VERSION_REQUERIDA` / 409 |
| Ajeno | compromiso de otro usuario | nada cambia | 404 |

</frozen-after-approval>

## Code Map

API (`productivity-master-api`):
- `db/migrate/` -- tabla nueva `correcciones`: `compromiso_id`, `user_id`, `tipo`, `anterior` y `nuevo` (jsonb, sirven a las historias 2 a 4), `justificacion`, `ocurrido_en`. En `db/schema.rb` dejar solo las líneas de la migración.
- `app/models/compromiso_transicion.rb` -- patrón `readonly?`; `compromiso.rb` -- `has_many`.
- `app/operations/compromisos/cancelar.rb` -- patrón de lock, versión y validaciones.
- `app/domain/transiciones.rb` -- mapa aparte para correcciones; `errores.rb` -- código nuevo.
- `app/queries/compromiso_json.rb` -- `correcciones` en la salida y en `PRECARGA`.
- `config/routes.rb`, `controllers/api/v1/compromisos_controller.rb`, `spec/swagger_helper.rb`.
- `config/initializers/e2e.rb` -- `limpiar!` borra la tabla nueva; reiniciar `api`.

Web (`productivity-master-web`):
- `src/views/DiaView.vue`, `src/stores/dia.ts` -- hoy pasan `abierta=false` a la lista.
- `src/components/ListaCompromisos.vue` -- fila, foco y errores; reutilizar `CamposJustificacion.vue`.
- `src/api/{endpoints,mensajes}.ts`, `src/__tests__/DiaView.spec.ts`, `e2e/`.

## Tasks & Acceptance

**Execution:**
- [x] migración, `correccion.rb`, `compromiso.rb`, `e2e.rb` -- registro de solo agregar.
- [x] `correcciones/corregir_resultado.rb`, `transiciones.rb`, `errores.rb` -- la operación (AD-2).
- [x] ruta `POST compromisos/:id/correccion`, controller, `compromiso_json.rb`, `swagger_helper.rb`, `openapi.yaml`.
- [x] specs de operación y de request -- la matriz, citando CA-DEC69-02, 04, 05, 07, CA-JOR-16, 17, 25 y CA-DEC65-09.
- [x] web `api:sync`, `endpoints.ts`, `mensajes.ts`, `stores/dia.ts`.
- [x] `FormularioCorreccion.vue`, `ListaCompromisos.vue`, `DiaView.vue` -- «Corregir» en un COMPLETADO de un día cerrado y la auditoría en la fila.
- [x] `DiaView.spec.ts`, `e2e/correcciones.spec.ts`.

**Acceptance Criteria:**
- Given un día cerrado con un compromiso completado, when lo corrijo a cancelado desde `/dia/:fecha`, then veo CANCELADO, la jornada sigue CERRADA y la fila muestra estado anterior y nuevo, categoría, explicación, justificación y momento.
- Given el formulario con algún campo vacío, then no se puede confirmar.

## Implementation Notes

## Plan Change Log

## Review Triage Log

Pasada 1 (quick): medium 0, low 1, false 0, maybe-false 0.

- low, patch: si otra pestaña ya había corregido el compromiso, el rechazo desmontaba el formulario junto con su mensaje; el mensaje queda fuera del formulario y el foco va a la auditoría, con test.

## Verification

**Commands:**
- API: `bin/docker-test` -- verde; contrato regenerado.
- Web: `npm run type-check && npm run lint && npm run test:unit -- --run` -- verde.
- Web: `docker compose run --rm e2e` -- verde.
