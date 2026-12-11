---
title: 'Reglas de borde del foco activo'
type: 'feature'
ticket: '2'
created: '2026-12-11'
status: 'built'
baseline_revision: 'api 654dc1dde6c8b11665322685c1d2712ed0631ff4; web c909aa9ab588a75e5c220c3e348db6399533e3c1'
route: 'full'
route_source: 'auto'
risk: 'high'
review: 'quick'
review_source: 'pinned'
lenses_ran: ['quick']
review_loop_iteration: 0
context:
  - '{project-root}/_bmad-output/initiative-productivity-master/architecture-entrega-1/architecture-entrega-1.md'
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** After 8.1 an active focus can get stuck: its commitment or jornada can be resolved or closed some other way, and a focus left running past a day or a sub-minute one can never be stopped, so no new focus can start (epic 8, R2/R3; deferred-work entry from 8.1).

**Approach:** While a focus is active the API refuses, with one stable code `FOCO_EN_CURSO`, to close or rest the focused commitment's jornada, to complete, cancel or reschedule that commitment, to finish or definitively cancel its task, and to record or correct a session that crosses the focus. Stopping drops a sub-minute focus without an avance, accepts an earlier end time, and a focus can be discarded without recording time. The web shows each `FOCO_EN_CURSO` rejection with a «Detener foco» button in the same message.

## Boundaries & Constraints

**Always:** Rules only in API operations (AD-1/AD-2), checked under the locks those operations already take, so they serialize with `Focos::Iniciar` (jornada lock; user lock for sessions); codes in `Errores::CODIGOS` (AD-9); contract regenerated with rswag and synced to the web (AD-8); specs cite R2/R3.

**Never:** Stopping the focus automatically when something else is attempted (PO assumption: no se detiene solo); Pomodoro, focus screen, tab title or sound (8.3); «¿Qué sigue?» (8.4); changing how `Avances::Registrar` validates sessions beyond the focus check.

**Decisions (PO, 2026-12-11):** «Descartar» is always visible on the focus indicator, behind an inline confirmation («¿Descartar sin registrar tiempo?»). The plan is kept whole despite exceeding 1600 tokens.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|---|---|---|---|
| Close / rest | Jornada holding the focused commitment | Nothing changes; checked before pendientes | 422 `FOCO_EN_CURSO` |
| Close another jornada | Focus is on a commitment of a different jornada | Close follows its usual rules | — |
| Resolve commitment | Completar, cancelar or reprogramar the focused one | Nothing changes | 422 `FOCO_EN_CURSO` |
| Resolve task | Finalizar or cancelar definitivamente a task whose pending commitment is focused | Nothing changes | 422 `FOCO_EN_CURSO` |
| Manual session | Any commitment, session ending after the focus start | Nothing changes | 422 `FOCO_EN_CURSO` |
| Manual session before | Session ending at or before the focus start | Recorded as usual | — |
| Stop < 1 min | Real duration under 60 s | Focus deleted, no avance, `registrado: false` | — |
| Stop with end | `fin_en` (ISO instant) after the start | Avance ends there; later than now is clamped to now | Before the start: 422 `HORARIO_INVALIDO`, focus stays |
| Stop > 24 h | No `fin_en` | Focus stays | 422 `HORARIO_INVALIDO` (as 8.1) |
| Discard | Active focus | Focus deleted, no avance, 204 | No focus: 422 `SIN_FOCO` |

</frozen-after-approval>

## Code Map

API — `/home/cherrego/proyectos/Octatech/productivity-master-api`:
- `app/operations/focos/detener.rb` -- today: lock user, find foco, truncate start/now in `foco.zona`, `< 24.hours`, `Avances::Registrar`, then `foco.destroy!`. Destroy the foco before calling Registrar so the new focus-crossing check does not see it (rollback restores it on failure).
- `app/operations/avances/registrar.rb` `registrar_tiempo` -- add the focus-crossing check next to `AVANCE_SOLAPADO` (Registrar already locks the user, as Iniciar does).
- `app/operations/correcciones/corregir_avance.rb:80` -- same check next to its `solapa?`.
- `app/operations/jornadas/cerrar.rb` -- check after `jornada.lock!`, before `JORNADA_CON_PENDIENTES`; `DeclararDescanso` inherits it via `super`.
- `app/operations/compromisos/completar.rb`, `cancelar.rb` -- check after the reload under the jornada lock; they also run with `bajo_lock: true` inside `Tareas::AplicarResoluciones`, which covers finishing and cancelling a task.
- `app/operations/compromisos/reprogramar.rb` `comprobar!` -- check there (origin jornada locked by `Destino#bloquear_con_destino!`).
- `app/operations/application_operation.rb` -- home for two private helpers: `sin_foco!(compromiso)` and `sin_cruce_con_foco!(fin_en)` (`Foco.where(user_id:).where("iniciado_en < ?", fin_en)`; back-to-back is not a cross, as in `AvancesVigentes.solapa?`).
- `app/domain/errores.rb` -- add `FOCO_EN_CURSO` (422), details `{compromiso_id}`.
- `app/controllers/api/v1/focos_controller.rb`, `config/routes.rb` -- `detener` reads optional `fin_en` and renders `{compromiso, registrado}`; new `post "foco/descarte"` → `focos#descartar`, 204.
- `spec/operations/focos/detener_spec.rb`, `iniciar_spec.rb`, `spec/requests/api/v1/focos_spec.rb` -- patterns (`travel_to`, `E2e`-free factories); `spec/swagger_helper.rb` for the `detencion` response schema; regenerate `swagger/v1/openapi.yaml`.
- `config/initializers/e2e.rb` -- `retroceder_foco!` already exists; nothing to add.

Web — `/home/cherrego/proyectos/Octatech/productivity-master-web`:
- `src/api/endpoints.ts:267-282` -- `focoApi.detener(finEn?)`, add `descartar()`; `src/api/client.ts:38` already handles 204.
- `src/api/mensajes.ts` -- `FOCO_EN_CURSO` message.
- `src/stores/hoy.ts:183-195` -- `detenerFoco(finEn?)` returns `registrado`; add `descartarFoco()` and an `avisoFoco` ref for «menos de un minuto, no se registró».
- `src/components/IndicadorFoco.vue` -- add «Terminé antes» (`datetime-local`, min = start, max = now) and «Descartar» with an inline confirmation, like the rest-day one in `HoyView.vue:290-310`; error copy per code.
- Places showing a `FOCO_EN_CURSO` rejection: `HoyView.vue` page alert (`ejecutar`, close/rest today), `ListaCompromisos.vue:510` row alert (already keeps `codigo`), `JornadasAnteriores.vue:48,103` row alert, `CancelarTarea.vue`, `FinalizarTarea.vue`.
- `src/__tests__/` (`HoyView.spec.ts`, `ListaCompromisos.spec.ts`, `CancelarTarea.spec.ts`), `e2e/foco.spec.ts`, `e2e/fixtures.ts:63` (`retrocederFoco`).

## Tasks & Acceptance

**Execution:**
- [ ] API `errores.rb`, `application_operation.rb` -- `FOCO_EN_CURSO` and the two helpers.
- [ ] API `jornadas/cerrar.rb`, `compromisos/completar.rb`, `cancelar.rb`, `reprogramar.rb` -- `sin_foco!` per the matrix (close: any foco whose compromiso is in this jornada).
- [ ] API `avances/registrar.rb`, `correcciones/corregir_avance.rb` -- `sin_cruce_con_foco!` for sessions.
- [ ] API `focos/detener.rb` -- `fin_en:` (String ISO 8601 or nil; unparsable → `HORARIO_INVALIDO`), clamp to now, before start → `HORARIO_INVALIDO`, destroy first, `< 60 s` → return without avance; return `[compromiso, registrado]`.
- [ ] API `focos/descartar.rb` + controller + route -- lock user, find or `SIN_FOCO`, destroy.
- [ ] API specs -- every matrix row in operation specs; request specs for `detencion` with `fin_en`/`registrado`, `descarte` and one `FOCO_EN_CURSO` (cierre); swaggerize.
- [ ] Web `npm run api:sync`, `endpoints.ts`, `mensajes.ts`, `stores/hoy.ts`.
- [ ] Web `src/components/DetenerFocoAviso.vue` -- «Detener foco» button used inside an alert: calls `hoy.detenerFoco()`, emits `detenido` (the parent clears its error), shows its own error.
- [ ] Web -- use it in the five places above when the code is `FOCO_EN_CURSO`; registering a session uses the copy «Ese horario se cruza con el foco activo».
- [ ] Web `IndicadorFoco.vue`, `HoyView.vue` -- end-time adjustment, discard with confirmation, `avisoFoco` as `role="status"`; Hallmark Refract styles.
- [ ] Web Vitest -- the button in a row and in the page alert, the indicator's adjustment and discard, the sub-minute notice.
- [ ] Web `e2e/foco.spec.ts` -- focus, «Cerrar jornada» shows the rejection with «Detener foco», stop from it, complete the commitment, close succeeds.

**Acceptance Criteria:**
- Given an active focus, when the person tries any blocked action in the web, then the message offers «Detener foco» and pressing it stops the focus, records its time and clears the message.
- Given a focus forgotten past a day or started before yesterday, when the person adjusts the end or discards it, then the focus is gone and a new one can start.
- Given the whole change, when RSpec, Vitest, contract check and Playwright run, then all pass.

## Implementation Notes

Implemented directly (subagents only review, by the user's standing choice). API: `sin_foco!` and `sin_cruce_con_foco!` in `ApplicationOperation`; `Focos::Detener` deletes the focus before calling Registrar and returns `[compromiso, registrado]`; new `Focos::Descartar` and `POST /foco/descarte` (204, `consumes application/json` because the API rejects other content types); `FOCO_EN_CURSO` added to the 422 contract of every path that can answer it. Two 8.1 specs changed meaning (a sub-minute stop is no longer a rejection): the "Registrar rejects" cases now use INICIO_FUERA_DE_RANGO, more than 24 h, and an overlap inserted directly as older data. Web: `DetenerFocoAviso.vue` calls the hoy store, so it also works from Tareas. Verified: RSpec 561 green, rubocop clean, Vitest 160, type-check, lint, `api:check`, Playwright 33 in Docker.

## Plan Change Log

## Review Triage Log

Pase 1 (lente quick): 5 hallazgos. 4 se corrigen como parches y 1 se rechaza.

| Hallazgo | Veredicto | Ruta | Evidencia / acción |
|---|---|---|---|
| `CorreccionAvance` muestra `FOCO_EN_CURSO` sin «Detener foco» | low | patch | Es real, aunque solo pasa con una sesión de ayer que cruza la medianoche hasta el foco. Se guarda el código, se usa el texto de sesión y se monta `DetenerFocoAviso`. |
| Los errores de `DetenerFocoAviso` no llevan a descartar el foco | low | patch | Con INICIO_FUERA_DE_RANGO, AVANCE_SOLAPADO o AVANCE_NO_REGISTRABLE se veía el texto genérico. Ahora cada uno manda a Hoy a ajustar la hora de fin o a descartar el foco. |
| Un `fin_en` sin zona horaria se lee en la zona del servidor | low | patch | Comprobado: `Time.iso8601` lo acepta así. Ahora se exige `Z` o un desfase, y un spec cubre ambos casos. |
| El aviso de «menos de un minuto» no se va | low | patch | Ahora se borra con cada acción de la página y al salir de Hoy. |
| «Detener foco» desde un mensaje no marca `ocupado` | low | reject | La carrera exige un segundo clic durante la misma petición, y el peor caso es un `SIN_FOCO` inofensivo. Arreglarlo agregaría un evento más al componente compartido. |

## Design Notes

The focus invariant (its commitment is PENDIENTE in an ABIERTA jornada) holds once every way out is blocked; discard is the escape for the cases blocking cannot prevent (start before yesterday → `INICIO_FUERA_DE_RANGO`, foci left from 8.1 on resolved commitments, a crossing session from older data). The close check goes before `JORNADA_CON_PENDIENTES` so the message points at the focus; after stopping, the commitment is still pending and must be resolved before closing. Clamping a later `fin_en` to now absorbs a client clock slightly ahead.

## Verification

**Commands:**
- API: `bin/docker-test` -- all green; `RAILS_ENV=test bin/rails rswag:specs:swaggerize && git diff --stat swagger/` -- contract updated.
- Web: `npm run type-check && npm run test:unit -- --run && npm run lint` -- all green.
- E2E: API and web stacks up, `docker compose run --rm e2e` -- all specs pass.

