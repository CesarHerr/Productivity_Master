---
title: 'Anular un avance'
type: 'feature'
ticket: '4'
created: '2026-12-09'
status: 'built'
baseline_revision: 'd813a15f714ab2a8c5c140987be6c1c0f41765c9'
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

**Problem:** un avance mal registrado queda sumando para siempre y su horario sigue ocupado (R2).

**Approach:** la persona ve los avances de un compromiso y anula uno con confirmación. La anulación es un registro nuevo que lo excluye de las sumas y del solape; el avance no se edita ni se borra (AD-3).

## Boundaries & Constraints

**Always:** solo se anula en un compromiso PENDIENTE de una jornada ABIERTA (decisión PO), sin importar la fecha del avance; anular no cambia estados; un avance se anula una sola vez; la lista se puede ver aunque ya no se pueda anular; un avance anulado sigue en la lista marcado como "Anulado" (decisión PO, 2026-12-09); qué cuenta lo decide solo `AvancesVigentes` (AD-4).

**Never:** editar un avance, deshacer una anulación, motivo de la anulación, acumulado por tarea y totales por día (5).

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected | Error |
|---|---|---|---|
| Anular sesión | PENDIENTE, ABIERTA | 201, la suma baja; el avance queda igual | — |
| Anular cantidad | igual | la suma de cantidad baja | — |
| Horario liberado | registrar el horario anulado | 201 | — |
| Dos veces | avance ya anulado | nada nuevo | `AVANCE_YA_ANULADO` |
| Resuelto o cerrada | cualquier avance | nada nuevo | `AVANCE_NO_ANULABLE` |
| Ajeno o inexistente | — | 404 | `NO_ENCONTRADO` |

</frozen-after-approval>

## Code Map

- API `app/operations/avances/registrar.rb` -- patrón de 404 ajeno, bloqueo de la jornada y `reload` (AD-10).
- API `app/queries/avances_vigentes.rb` -- sumas y `solapa?`; ambos deben ignorar lo anulado.
- API `app/queries/{compromiso_json,estado_hoy,estado_dia}.rb` -- serialización y precarga de `:avances`.
- API `app/models/avance.rb` (solo inserción), `config/routes.rb`, `app/domain/errores.rb`, `config/initializers/e2e.rb` (`limpiar!` borra tabla por tabla).
- Web `src/components/ListaCompromisos.vue` (confirmación en dos pasos de "Completar", foco), `stores/hoy.ts`, `api/{endpoints,mensajes}.ts`, `views/{HoyView,DiaView}.vue`, `components/JornadasAnteriores.vue`.

## Tasks & Acceptance

**Execution:**
- [x] API migración `avance_anulaciones` (`avance_id` único, `user_id`, `ocurrido_en`, `created_at`) y modelo de solo inserción.
- [x] API `operations/avances/anular.rb`, ruta `POST /avances/:id/anulacion` (responde el compromiso), errores, `e2e.rb`.
- [x] API `avances_vigentes.rb`, `compromiso_json.rb` -- `avances` con `id`, `fecha_ejecucion`, `inicio` y `fin` ("HH:MM" en la zona del avance), `minutos`, `cantidad`, `unidad`, `anulado`.
- [x] API specs de operación y request (la matriz y que el avance no cambia), contrato.
- [x] Web `api:sync`, `endpoints.ts`, `mensajes.ts`, `stores/hoy.ts`.
- [x] Web lista desplegable por fila ("Ver avances"), "Anular" con confirmación; usar Hallmark.
- [x] Web Vitest y Playwright (anula y la suma baja).

**Acceptance Criteria:**
- Given un compromiso con dos sesiones, when anula una y confirma, then la suma baja, también tras recargar, y sigue PENDIENTE.
- Given una jornada cerrada o un compromiso resuelto, when ve sus avances, then no hay "Anular".

## Implementation Notes

- Implementado directamente. Base api `01ebc0b`, web `8f251fa`.
- Se tomó la respuesta "A" del PO como aprobación del plan.
- `db/schema.rb` se editó a mano: el volcado local reformateaba restricciones ajenas.

## Plan Change Log

## Review Triage Log

Revisión rápida (2026-12-09): 0 high, 0 medium, 2 low, 1 false, 0 maybe-false.

| Hallazgo | Veredicto | Ruta | Evidencia |
|---|---|---|---|
| Ningún test cubre el bloqueo de la jornada en `Anular` | low | patch | Añadido el test AD-10 con el orden bloqueo, comprobación, escritura. |
| Dos cantidades iguales del mismo día comparten nombre accesible | low | patch | El nombre incluye "registro N". |
| "Ver avances" sin `:focus-visible` ni `:hover` | false (foco) | rechazado / patch | `base.css` define `:focus-visible` global; el `:hover` sí faltaba y se añadió. |

## Design Notes

Sin `lock_version`: la anulación solo agrega un registro, y el índice único impide la segunda. Las horas viajan ya convertidas para que el cliente no calcule zonas.

## Verification

**Commands:**
- `bin/docker-test` (api) -- 0 fallos; `openapi.yaml` regenerado.
- `npm run test:unit -- --run`, `type-check`, `lint`, `api:check`, `test:e2e` (web) -- en verde.
