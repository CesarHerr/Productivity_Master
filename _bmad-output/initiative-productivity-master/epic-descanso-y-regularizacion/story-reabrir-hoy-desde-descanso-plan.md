---
title: 'Reabrir hoy desde descanso'
type: 'feature'
ticket: '3'
created: '2026-12-10'
status: 'built'
baseline_revision: 'api 969778b4c62036ea4ac0f7758004c8d9e65d3aad, web ca4faa299fa4dddb9b650d38701d77420e74a244'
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

**Problem:** una jornada declarada descanso hoy no se puede reabrir, aunque DEC-61 lo permite retirando la marca (R4, CA-DEC61-09 a 14).

**Approach:** la reapertura de hoy acepta un descanso cuando la petición pide retirar la marca (`retirar_descanso: true`), con la justificación de siempre y en una sola operación. La web lo ofrece en la tarjeta de hoy, avisando que se quitará la marca.

## Boundaries & Constraints

**Always:** solo la jornada de hoy; justificación y `lock_version` como hoy; retirar la marca y reabrir van en la misma transacción, y si algo falla sigue CERRADA como descanso; los cierres anteriores, incluido el que fue descanso, no se tocan; el contrato solo agrega.

**Never:** reabrir fechas pasadas; quitar la marca sin reabrir; quitarla sin petición explícita; crear, resolver o cambiar compromisos al reabrir; estadísticas.

## I/O & Edge-Case Matrix

Cuerpo: `{ justificacion, lock_version, retirar_descanso? }`.

| Scenario | Input / State | Expected | Error |
|---|---|---|---|
| Descanso de hoy | `retirar_descanso: true` | 200, ABIERTA, `es_descanso: false`, `cerrada_en: null` | — |
| Sin pedir el retiro | ausente, `false` o no booleano | nada cambia; `details.es_descanso: true` | `JORNADA_NO_REABRIBLE` |
| Sin justificación | en blanco | nada cambia | `JUSTIFICACION_REQUERIDA` |
| Versión | ausente / obsoleta | nada cambia | `VERSION_REQUERIDA` / 409 |
| Descanso anterior | fecha pasada | nada cambia | `REAPERTURA_FUERA_DE_HOY` |
| Cierre normal | con o sin `retirar_descanso` | reabre como hoy | — |

</frozen-after-approval>

## Code Map

API (`productivity-master-api`):
- `app/operations/jornadas/reabrir.rb` -- rechaza `es_descanso`; admitirlo con `retirar_descanso == true` y poner `es_descanso: false` en el mismo `update!`. La transición de reapertura no cambia.
- `app/controllers/api/v1/jornadas_controller.rb` (`reabrir`) -- pasa el parámetro.
- `app/domain/errores.rb` -- el mensaje de `JORNADA_NO_REABRIBLE` sigue siendo válido.
- `spec/requests/api/v1/reapertura_spec.rb` -- contrato rswag; el test «CA-DEC61-09 … until its epic» pasa a la matriz. `swagger/v1/openapi.yaml`.

Web (`productivity-master-web`):
- `src/api/endpoints.ts` (`jornadasApi.reabrir`), `src/stores/hoy.ts` (`reabrir`: envía `retirar_descanso` si `jornada.es_descanso`).
- `src/components/ReaperturaJornada.vue` -- recibe si es descanso: nota y botón propios.
- `src/views/HoyView.vue` -- ofrece «Reabrir» también en un descanso; la confirmación dice «Después no se podrá reabrir», que deja de ser cierto para hoy (la de «Cerrar» en jornadas anteriores no cambia).
- `src/__tests__/HoyView.spec.ts` (caso «CA-JOR-10 … without a reopen action»), `e2e/descanso.spec.ts` (espera cero «Reabrir»).

## Tasks & Acceptance

**Execution:**
- [x] `reabrir.rb`, `jornadas_controller.rb` -- parámetro y retiro de la marca.
- [x] `reapertura_spec.rb`, `openapi.yaml` -- la matriz, el historial y el contrato.
- [x] web `api:sync`, `endpoints.ts`, `stores/hoy.ts`.
- [x] `ReaperturaJornada.vue`, `HoyView.vue` -- en un descanso, nota «Se quitará la marca de día de descanso» y botón «Quitar descanso y reabrir»; confirmación: «¿Declarar hoy como día de descanso? Podrás reabrirlo hoy escribiendo por qué.»
- [x] `HoyView.spec.ts`, `e2e/descanso.spec.ts` -- envío, error y recorrido.

**Acceptance Criteria:**
- Given hoy declarado descanso, when escribo por qué y confirmo «Quitar descanso y reabrir», then queda ABIERTA sin la marca y puedo agregar una tarea (CA-DEC61-09, 12).
- Given hoy declarado descanso, when cancelo el formulario o la API rechaza, then sigue CERRADA con «Día de descanso» (CA-DEC61-10, 13).
- Given un descanso reabierto, then el historial conserva el cierre como descanso, y un cierre normal posterior queda aparte (CA-DEC61-11, 14).

## Implementation Notes

- Implementado directamente, sin subagente de código (preferencia del PO). Verificado: RSpec 411, Vitest 133, Playwright 23, rubocop, type-check, lint y Prettier.

## Plan Change Log

## Review Triage Log

Pasada 1 (quick): medium 0, low 1, false 0, maybe-false 0.

- low, rechazado: una pestaña desactualizada que aún muestra un cierre normal recibe «Solo se puede reabrir la jornada de hoy cuando está cerrada» si el día ya es descanso. Real, pero exige cerrar, reabrir y declarar descanso en otra pestaña; no cambia datos, y corregirlo pide una rama o un mensaje nuevo.

## Design Notes

`retirar_descanso` hace explícito el retiro en el contrato (CA-DEC61-09): una petición de reapertura corriente no borra la marca por accidente. El historial ya distingue el cierre de descanso con `jornada_transiciones.es_descanso` (historia 1), así que no hace falta migración.

## Verification

**Commands:**
- API: `bin/docker-test` -- verde; contrato regenerado.
- Web: `npm run type-check && npm run lint && npm run test:unit -- --run` -- verde.
- Web: `docker compose run --rm e2e` -- verde.
