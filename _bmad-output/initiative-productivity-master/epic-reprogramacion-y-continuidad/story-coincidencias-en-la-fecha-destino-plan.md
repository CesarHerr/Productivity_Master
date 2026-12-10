---
title: 'Coincidencias en la fecha destino'
type: 'feature'
ticket: '2'
created: '2026-12-10'
status: 'built'
baseline_revision: 'c415c158bc70b749f194ee2be17f2accb1596b66'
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

**Problem:** si la fecha destino ya tiene un compromiso de la tarea, la reprogramación se rechaza sin mostrar cuál ni dejar decidir (R3, FR-13).

**Approach:** el rechazo `COINCIDENCIA_EN_DESTINO` entrega todos los candidatos con su estado; un `vincular_a` opcional en la misma petición enlaza un candidato PENDIENTE como continuación. La web muestra los candidatos en el formulario y pide vincular uno o cambiar la fecha.

## Boundaries & Constraints

**Always:** ante una coincidencia nada cambia sin una decisión explícita; vincular solo cambia el origen (REPROGRAMADO, con categoría, explicación y `continuacion_id`); el candidato conserva estado, planificado, avances y `lock_version`; solo un PENDIENTE es elegible y se verifica bajo los bloqueos de AD-10; los resueltos se muestran como antecedente; varios orígenes pueden compartir continuación; la web no preselecciona candidato, ni aunque haya uno solo.

**Never:** crear una continuación habiendo candidatos; sumar o recalcular lo planificado del candidato; reabrir o modificar un antecedente resuelto; proponer lo restante (historia 3); mostrar procedencia o destino (4); migraciones.

## I/O & Edge-Case Matrix

Cuerpo de 4.1 más `vincular_a?` (id de compromiso). `candidatos` son compromisos (esquema `Compromiso`) de la tarea en destino, por id.

| Scenario | Input / State | Expected | Error |
|---|---|---|---|
| Coincidencia sin decisión | destino con uno o varios, en cualquier estado | nada cambia; `details.candidatos` con todos | `COINCIDENCIA_EN_DESTINO` |
| Vincular | `vincular_a` = PENDIENTE de la tarea en destino, con o sin resueltos al lado | 201 `{ compromiso, continuacion }`; `continuacion` es el candidato; no se crea otro | — |
| Dos orígenes | ambos vinculan el mismo candidato | los dos REPROGRAMADO, una sola continuación | — |
| No vinculable | `vincular_a` resuelto, de otra tarea, fecha o persona, inexistente, no entero, o dejó de ser PENDIENTE; o destino sin candidatos | nada cambia; `details.candidatos` actuales (puede ser vacío) | `CANDIDATO_NO_VINCULABLE` |
| Vincular con cantidad | `vincular_a` y `planificado` | nada cambia | `META_INVALIDA` |
| Resto | reglas de 4.1 (fecha, versión, categoría, jornadas) | sin cambios; se evalúan antes que la coincidencia | los de 4.1 |

</frozen-after-approval>

## Code Map

API (`productivity-master-api`):
- `app/operations/compromisos/reprogramar.rb` -- `comprobar!` (línea del `exists?`) y `call`: ya bloquea ambas jornadas y la tarea; resolver los candidatos ahí y reutilizar `resolver` con el candidato. Serializar `details` dentro de la transacción (el rollback deshace la jornada creada por `Jornada.para`).
- `app/queries/compromiso_json.rb` -- `call` para cada candidato, sin forma nueva.
- `app/domain/errores.rb` -- `CODIGOS`; `falla!` ya admite details.
- `app/controllers/api/v1/compromisos_controller.rb` -- pasar `vincular_a`.
- `spec/swagger_helper.rb` -- `ContratoErrores.de` deja `details` libre; admitir propiedades declaradas (`candidatos`) para tiparlas.
- `spec/operations/compromisos/reprogramar_spec.rb` (el test "CA-DEC67-03" se amplía), `spec/requests/api/v1/compromisos_spec.rb`.

Web (`productivity-master-web`):
- `src/components/ListaCompromisos.vue` -- `error` guarda `codigo`; añadir `candidatos` desde `ApiRequestError.error.details`; `volver` y `abrir` ya limpian.
- `src/components/FormularioReprogramacion.vue` -- conserva lo escrito entre envíos; aquí van los candidatos.
- `src/api/endpoints.ts` (`DatosReprogramacion` deriva del contrato), `src/api/mensajes.ts` (exhaustivo por código), `src/stores/hoy.ts` (sin cambios: `reprogramar` ya recarga).
- `src/__tests__/HoyView.spec.ts` (bloque "reprogramar"), `e2e/reprogramacion.spec.ts`. El pendiente en destino se prepara planificando la tarea para mañana desde la web.

## Tasks & Acceptance

**Execution:**
- [x] `app/domain/errores.rb` -- `CANDIDATO_NO_VINCULABLE`.
- [x] `app/operations/compromisos/reprogramar.rb`, `compromisos_controller.rb` -- candidatos y `vincular_a`.
- [x] `spec/operations/…`, `spec/requests/…`, `spec/swagger_helper.rb`, `swagger/v1/openapi.yaml` -- la matriz, CA-DEC67-01 a 12 y el contrato.
- [x] web `npm run api:sync`, `mensajes.ts` -- tipos y mensajes.
- [x] `ListaCompromisos.vue`, `FormularioReprogramacion.vue` -- lista de candidatos (estado, planificado, avance), elección solo entre PENDIENTES, y envío con `vincular_a` sin `planificado`.
- [x] `src/__tests__/HoyView.spec.ts`, `e2e/reprogramacion.spec.ts` -- vincular, solo resueltos, cambio de fecha, candidato que cambió.

**Acceptance Criteria:**
- Given un pendiente de la tarea mañana, when reprogramo a mañana, then veo el candidato con su estado, nada ha cambiado y «Confirmar» está deshabilitado hasta elegirlo o cambiar la fecha.
- Given ese candidato elegido, when confirmo, then el origen queda REPROGRAMADO y mañana sigue habiendo un solo compromiso de la tarea, sin cambios.
- Given candidatos todos resueltos, then no hay nada elegible y se pide otra fecha.
- Given candidatos a la vista, when cambio la fecha, then desaparecen, se descarta la elección y el nuevo envío evalúa la nueva fecha.
- Given un candidato elegido, then el campo de cantidad se deshabilita y se indica que el candidato conserva su planificación.
- Given el teclado, then el foco llega a la lista de candidatos al aparecer.

## Implementation Notes

- Implementado directamente, sin subagente de código (preferencia del PO). `baseline_revision` es la de la API; la web partió de 785514d.
- La API serializa los candidatos dentro de la transacción; la web los guarda en la lista y los descarta al cambiar la fecha.
- Verificado: 367 RSpec, 105 Vitest, 17 Playwright, type-check, lint, rubocop y brakeman.

## Plan Change Log

## Review Triage Log

Pasada 1 (quick): medium 1, low 1, false 0, maybe-false 0.

- medium, patch: una versión obsoleta con coincidencia respondía el rechazo de la coincidencia y no 409; ahora se comprueba antes (matriz, «Resto»).
- low, patch: un reenvío fallido (red, 409) borraba candidatos y elección; solo un rechazo con candidatos los reemplaza.

## Design Notes

La decisión viaja en la misma petición, sin endpoint de consulta previa: la API evalúa la coincidencia bajo bloqueo en el mismo momento en que aplica, así que no hay ventana entre mirar y vincular. No se pide el `lock_version` del candidato porque vincular no lo modifica y lo único que lo hace inelegible, su estado, se vuelve a leer bajo bloqueo. `planificado` junto a `vincular_a` se rechaza en vez de ignorarse, para no descartar nada en silencio.

## Verification

**Commands:**
- API: `bin/docker-test` -- verde; `swagger/v1/openapi.yaml` sin diferencias tras regenerar.
- Web: `npm run type-check && npm run lint && npm run test:unit -- --run` -- verde.
- Web: `docker compose run --rm e2e` -- verde.
