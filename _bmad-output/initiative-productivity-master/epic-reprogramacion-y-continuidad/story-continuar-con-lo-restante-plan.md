---
title: 'Continuar con lo restante'
type: 'feature'
ticket: '3'
created: '2026-12-10'
status: 'built'
baseline_revision: '615a3c71a54fe1cf0a9b5b03ee1446b45ecebe4a'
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

**Problem:** al reprogramar, la persona tiene que calcular a mano cuánto le queda, y la fila no muestra lo planificado, así que no se ve que mañana quedan 25 minutos (R1, R2, CA-DEC62-05).

**Approach:** la API entrega lo restante de cada compromiso; el formulario lo propone, editable y vaciable; la fila muestra lo planificado.

## Boundaries & Constraints

**Always:** restante = planificado del compromiso menos sus avances no anulados en la misma unidad, calculado solo en la API; null si no hay planificado o si no queda nada (≤ 0); es una propuesta, se envía lo que la persona deje en el campo y vacío no planifica nada; una tarea sin meta se reprograma sin pedir cantidad; lo registrado sigue en el origen y cuenta una sola vez.

**Never:** copiar o mover avances; completar la tarea sola al llegar a la meta; usar avances de otros compromisos o lo acumulado de la tarea; enviar cantidad al vincular un candidato; mostrar motivo, destino o procedencia (historia 4); migraciones.

## I/O & Edge-Case Matrix

`Compromiso` gana `restante_minutos` (entero o null) y `restante_cantidad` (número o null).

| Scenario | Input / State | Expected | Error |
|---|---|---|---|
| Minutos | planificado 60, avances 35 | `restante_minutos` 25 | — |
| Cantidad | planificado 10 págs, avances 2.5 | `restante_cantidad` 7.5 | — |
| Anulado | planificado 60, 35 anulados | 60 | — |
| Nada queda | avances ≥ planificado | null; campo vacío | — |
| Sin planificado | continuación vacía o tarea sin meta | null | — |
| Cadena | continuación de 25 con 10 registrados | 15 | — |
| Campo sin tocar | se anula un avance con el formulario abierto | la propuesta se actualiza | — |
| Campo editado | ídem | se conserva lo escrito | — |

</frozen-after-approval>

## Code Map

API (`productivity-master-api`):
- `app/queries/avances_vigentes.rb` -- único lugar que suma avances (`minutos`, `cantidad`); aquí va el restante, en `BigDecimal`.
- `app/queries/compromiso_json.rb` -- `call`: los dos campos nuevos.
- `spec/swagger_helper.rb` (hash `compromiso`, `required`), `swagger/v1/openapi.yaml`.
- `app/operations/compromisos/reprogramar.rb`, `tareas/cierre_con_resoluciones.rb` -- sin cambios; la meta de una tarea no es editable, así que la unidad del planificado es la de la meta.
- `config/initializers/e2e.rb` (`jornada_de_ayer!`), `app/controllers/api/v1/e2e/jornadas_controller.rb` -- aceptar `meta_minutos` opcional: tarea con meta y compromiso con ese planificado, como `Tareas::Incorporar`.
- `spec/requests/api/v1/compromisos_spec.rb`, `e2e_usuarios_spec.rb`.

Web (`productivity-master-web`):
- `src/components/FormularioReprogramacion.vue` -- `planificado` (`number | ''`) parte del restante y lo sigue mientras no se edite.
- `src/components/ListaCompromisos.vue` -- fila (`compromiso__lado`): «planificado 25 min» / «planificado 7.5 págs».
- `src/api/progreso.ts` -- textos de cantidades; compartir el de lo planificado con `planDe` del formulario.
- `src/__tests__/HoyView.spec.ts`, `DiaView.spec.ts` -- los objetos de prueba necesitan los campos nuevos.
- `e2e/reprogramacion.spec.ts`; `e2e/avances.spec.ts` (zona al mediodía, jornada de ayer); `e2e/vue.spec.ts` 2.9 (finalizar desde Tareas activas).

## Tasks & Acceptance

**Execution:**
- [x] `avances_vigentes.rb`, `compromiso_json.rb` -- restante.
- [x] `e2e.rb`, `e2e/jornadas_controller.rb`, `e2e_usuarios_spec.rb` -- meta opcional.
- [x] `compromisos_spec.rb`, `swagger_helper.rb`, `openapi.yaml` -- la matriz, CA-DEC62-02, 05, 06, 08, 09, meta de cantidad, tarea sin meta y contrato.
- [x] web `npm run api:sync`, `progreso.ts`, `ListaCompromisos.vue`, `FormularioReprogramacion.vue` -- propuesta y planificado visible.
- [x] `HoyView.spec.ts`, `DiaView.spec.ts`, `e2e/reprogramacion.spec.ts` -- propuesta, vaciado, envío y recorrido 60/35/25.

**Acceptance Criteria:**
- Given 60 planificados y 35 registrados ayer, when reprogramo a hoy, then el campo propone 25, el origen queda REPROGRAMADO con 60 y 35, y hoy hay un PENDIENTE con «planificado 25 min» y acumulado «35 de 60 min».
- Given esa continuación, when registro 25, then el acumulado es 60 de 60 y sigue PENDIENTE; when finalizo la tarea, then queda COMPLETADO y el origen sigue REPROGRAMADO.
- Given la propuesta borrada, when confirmo, then la continuación no planifica nada.
- Given una tarea sin meta, then no se pide cantidad.

## Implementation Notes

- Implementado directamente, sin subagente de código (preferencia del PO). `baseline_revision` es la de la API; la web partió de a1751fa.
- La matriz se prueba en `spec/operations/compromisos/continuar_con_lo_restante_spec.rb` y `src/__tests__/FormularioReprogramacion.spec.ts`.
- Verificado: 376 RSpec, 112 Vitest, 18 Playwright, type-check, lint, rubocop y brakeman.

## Plan Change Log

## Review Triage Log

Pasada 1 (quick): medium 0, low 2, false 0, maybe-false 0.

- low, patch: al vincular un candidato, el campo deshabilitado mostraba la cantidad propuesta, que no se envía; ahora se muestra vacío.
- low, patch: ningún spec de request comprobaba un `restante` con valor en la respuesta HTTP; el caso 201 lo comprueba contra el esquema.

## Design Notes

El restante viaja en `Compromiso` y no en una consulta aparte: la lista ya está cargada y se recarga tras registrar o anular. El e2e corre el caso un día atrás (ayer → hoy) porque así los 35 y los 25 minutos son horas pasadas a cualquier hora.

## Verification

**Commands:**
- API: `bin/docker-test` -- verde; `swagger/v1/openapi.yaml` sin diferencias tras regenerar.
- Web: `npm run type-check && npm run lint && npm run test:unit -- --run` -- verde.
- Web: `docker compose run --rm e2e` (tras reiniciar `api`) -- verde.
