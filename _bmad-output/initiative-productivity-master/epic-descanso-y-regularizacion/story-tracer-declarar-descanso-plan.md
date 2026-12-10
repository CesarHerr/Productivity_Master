---
title: 'Declarar descanso'
type: 'feature'
ticket: '1'
created: '2026-12-10'
status: 'built'
baseline_revision: '7f6f1b0e4025015b552cbfb2527cc5557a390abc'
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

**Problem:** una jornada solo se puede cerrar normal; no hay forma de declarar un día de descanso (R1), aunque la columna `jornadas.es_descanso` ya existe.

**Approach:** `Jornadas::DeclararDescanso` y `POST /jornadas/:fecha/descanso` cierran una jornada ABIERTA marcándola como descanso, y el historial lo conserva. La web lo ofrece con confirmación en hoy y en las jornadas anteriores abiertas, e identifica el descanso en las vistas de día.

## Boundaries & Constraints

**Always:** solo una jornada ABIERTA, de hoy o anterior, sin compromisos PENDIENTES; el resultado es CERRADA con `es_descanso`; la transición guarda que ese cierre fue descanso; declararlo no crea, resuelve ni cambia compromisos ni tareas; mismo bloqueo y `lock_version` que el cierre.

**Never:** declarar desde SIN_ABRIR o CERRADA; resolver o reprogramar automáticamente; reabrir desde descanso (historia 3; la web no ofrece «Reabrir» en un descanso); regularizar días SIN_ABRIR (historia 2); fórmulas o estadísticas.

## I/O & Edge-Case Matrix

Cuerpo: `{ lock_version }`.

| Scenario | Input / State | Expected | Error |
|---|---|---|---|
| Válida, hoy | ABIERTA, vacía o todo resuelto | 200 `{ jornada }`: CERRADA, `es_descanso: true`, `cerrada_en` real | — |
| Anterior | ABIERTA de ayer sin pendientes | igual, conserva su fecha | — |
| Pendientes | algún PENDIENTE | nada cambia; `details.pendientes` | `JORNADA_CON_PENDIENTES` |
| No abierta | SIN_ABRIR o CERRADA | nada cambia | `JORNADA_NO_CERRABLE` |
| Futura | ABIERTA con fecha posterior a hoy (cambio de zona) | nada cambia | `DESCANSO_FUTURO` |
| Versión | ausente / obsoleta | nada cambia | `VERSION_REQUERIDA` / 409 |
| Sin fila o ajena | | 404 | `NO_ENCONTRADO` |
| Sin zona, fecha mal escrita | | nada cambia | `ZONA_REQUERIDA` / `FECHA_INVALIDA` |

</frozen-after-approval>

## Code Map

API (`productivity-master-api`):
- `app/operations/jornadas/cerrar.rb` -- toda la lógica de cierre; el descanso la reutiliza (subclase o gancho) con `es_descanso`.
- `app/operations/jornadas/reabrir.rb` -- ya rechaza descanso; no cambia.
- `app/models/jornada_transicion.rb`, `db/schema.rb` -- la transición no tiene dónde guardar el descanso.
- `app/domain/errores.rb`, `config/routes.rb`, `app/controllers/api/v1/jornadas_controller.rb`; `app/queries/jornada_json.rb` ya expone `es_descanso`.
- `spec/operations/jornadas/cerrar_spec.rb`, `spec/requests/api/v1/jornadas_spec.rb` -- patrón y contrato rswag.

Web (`productivity-master-web`):
- `src/api/endpoints.ts` (`jornadasApi.cerrar` como patrón), `src/api/mensajes.ts`, `src/stores/hoy.ts` (`cerrar`, `cerrarAnterior`).
- `src/views/HoyView.vue` -- botones de la tarjeta de hoy; `ReaperturaJornada` aparece con cualquier CERRADA.
- `src/components/JornadasAnteriores.vue` -- confirmación en línea con foco; solo conoce «Cerrar».
- `src/views/DiaView.vue` -- estado de la jornada de otra fecha.
- `e2e/reprogramacion.spec.ts`, `e2e/fixtures.ts`.

## Tasks & Acceptance

**Execution:**
- [x] `db/migrate/*_add_es_descanso_to_jornada_transiciones.rb` -- booleano `null: false, default: false`; en `schema.rb` solo las líneas de la migración.
- [x] `app/domain/errores.rb` -- `DESCANSO_FUTURO`.
- [x] `app/operations/jornadas/declarar_descanso.rb` (y `cerrar.rb`) -- la operación.
- [x] `config/routes.rb`, `jornadas_controller.rb` -- endpoint.
- [x] `spec/operations/jornadas/declarar_descanso_spec.rb`, `spec/requests/api/v1/jornadas_spec.rb`, `swagger/v1/openapi.yaml` -- la matriz y el contrato.
- [x] web `npm run api:sync`, `endpoints.ts`, `mensajes.ts`, `stores/hoy.ts`.
- [x] `HoyView.vue`, `JornadasAnteriores.vue` -- «Declarar descanso» con confirmación; sin «Reabrir» en un descanso.
- [x] `HoyView.vue`, `DiaView.vue` -- mostrar «Descanso» junto al estado.
- [x] `src/__tests__/HoyView.spec.ts`, `DiaView.spec.ts`, `e2e/descanso.spec.ts` -- envío, errores y recorrido.

**Acceptance Criteria:**
- Given hoy con un pendiente, when lo resuelvo o reprogramo y confirmo el descanso, then la jornada queda CERRADA y marcada «Descanso», sin pendientes (CA-JOR-10, 11, 22).
- Given una jornada anterior abierta sin pendientes, when declaro descanso, then desaparece de la lista y `/dia/:fecha` la muestra como descanso.
- Given un pendiente, when intento declarar descanso, then veo el motivo y nada cambia.

## Implementation Notes

- Implementado directamente, sin subagente de código (preferencia del PO). `baseline_revision` es la de la API; la web partió de `origin/develop` (dfc6a65).
- `DeclararDescanso` es una subclase de `Cerrar`. Verificado: RSpec 397, Vitest 125, Playwright 21, rubocop, type-check y lint.

## Plan Change Log

## Review Triage Log

Pasada 1 (quick): medium 1, low 3, false 0, maybe-false 0.

- medium, patch: la confirmación de hoy no decía que el descanso no se puede reabrir; el texto lo dice ahora (la historia 3 debe actualizarlo).
- low, patch: la confirmación abierta sobrevivía al cambio de día; ahora va atada a la fecha, con test.
- low, patch: el foco caía en `body` tras declarar; pasa a la marca «Día de descanso».
- low, patch: el botón de jornadas anteriores decía «Descanso»; ahora «Declarar descanso».

## Design Notes

El historial distingue el cierre de descanso con una columna en `jornada_transiciones`, porque la historia 3 retira la marca de la jornada y el cierre anterior debe seguir diciendo que fue descanso (CA-DEC61-14). Los códigos de error del cierre se reutilizan; solo la fecha futura necesita uno propio.

## Verification

**Commands:**
- API: `bin/docker-test` -- verde; contrato regenerado y versionado.
- Web: `npm run type-check && npm run lint && npm run test:unit -- --run` -- verde.
- Web: `docker compose run --rm e2e` (tras reiniciar `api`) -- verde.
