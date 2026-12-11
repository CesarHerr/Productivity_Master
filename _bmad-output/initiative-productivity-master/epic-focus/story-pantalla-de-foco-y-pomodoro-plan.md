---
title: 'Pantalla de foco y Pomodoro'
type: 'feature'
ticket: '3'
created: '2026-12-11'
status: 'built'
baseline_revision: 'api 80d881e968f6f9053d4db5484f59c753f7cd3bc2; web f7cba9adb117f6b9e368801d77d6bff26da378a0'
route: 'full'
route_source: 'auto'
risk: 'medium'
review: 'quick'
review_source: 'pinned'
lenses_ran: ['quick']
review_loop_iteration: 0
context:
  - '{project-root}/_bmad-output/initiative-productivity-master/architecture-entrega-1/architecture-entrega-1.md'
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** A focus can only be started in free mode and is shown as a one-line indicator: there is no Pomodoro, no countdown, no sound and no sign in the tab, so the focus neither works as a ritual to start nor splits work into blocks (epic 8, R1/R2).

**Approach:** The person chooses Pomodoro 25/5 or free when focusing. A focus screen shows the title, the running time (countdown in Pomodoro), the phase and what is left of the planned time; the tab title carries the countdown and a short sound marks each phase change. The Pomodoro cycle is computed by the API from the focus's start: each finished work block becomes a session avance through `Avances::Registrar`, settled when any tab asks for it or when the focus is stopped, so a block that ended with the tab closed is still recorded with its real instants.

## Boundaries & Constraints

**Always:** Block settlement is an API operation (AD-1/AD-2) under the user lock, reusing `Avances::Registrar` and the 8.2 focus rules; `iniciado_en` is always the start of the current or next work block, so the 8.2 crossing check (`iniciado_en < fin`) still protects every unrecorded block; durations fixed at 25 work / 5 break; contract regenerated and synced (AD-8); specs cite R1/R2.

**Never:** Configurable durations, long breaks, pauses, distraction notes or system notifications (epic boundaries); recording break time; a GET that writes; «¿Qué sigue?» (8.4); changing the free mode's behaviour from 8.1/8.2.

**Decisions (PO, 2026-12-11):** Blocks chain on their own (work 25, break 5, work 25… until stopped), with no new column. The focus screen is the Hoy indicator grown into a panel, not a route of its own. «Enfocar» opens an inline choice in the row: «Pomodoro 25/5» or «Libre».

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|---|---|---|---|
| Start Pomodoro | `modo: POMODORO` on a pending commitment | Focus in work phase, block 1 | 8.1 rules |
| Settle, none due | Work block under 25 min, or in break | Nothing recorded, focus unchanged | — |
| Settle, one due | `iniciado_en + 25 min <= now` | Avance `[iniciado_en, +25]`; `iniciado_en += 30 min` (break until then) | Registrar's 422 passes through, nothing changes |
| Settle, several due | Tab closed for 70 min | One avance per finished block, breaks excluded | Same, all or nothing |
| Settle free focus | `modo: LIBRE` | Nothing | — |
| Stop in work phase | Pomodoro, block running | Due blocks settled, then the partial block as in 8.2 (< 1 min: nothing) | 8.2 |
| Stop in break | `now < iniciado_en` | Due blocks settled, focus deleted, no extra avance | — |
| Stop with `fin_en` | Earlier end | Only blocks ending by `fin_en` count, plus the partial one | 8.2 |
| No focus | — | — | 422 `SIN_FOCO` |

</frozen-after-approval>

## Code Map

API — `/home/cherrego/proyectos/Octatech/productivity-master-api`:
- `app/operations/focos/detener.rb` -- today: lock user, find foco, clamp `fin_en`, destroy, `< 60 s` → `[compromiso, false]`, else `registrar!` (HH:MM in `foco.zona`, `< 24 h`). Extract `registrar!` so settlement reuses it; for POMODORO settle blocks ending by `fin_real` first, then treat `[iniciado_en, fin_real]` as today (break → nothing). `registrado` is true when any avance was recorded.
- `app/operations/focos/` -- new `asentar_bloques.rb` (`Focos::AsentarBloques`): lock user, foco or `SIN_FOCO`, loop due blocks → Registrar, `update!(iniciado_en:)`; returns `[foco, registrados]`. Shared block math in a small module (e.g. `app/domain/pomodoro.rb`: `TRABAJO = 25.minutes`, `DESCANSO = 5.minutes`, `bloques_vencidos(inicio, hasta)`).
- `app/operations/application_operation.rb` -- `sin_cruce_con_foco!` stays as is (it reads `iniciado_en`).
- `app/controllers/api/v1/focos_controller.rb`, `config/routes.rb` -- `post "foco/bloques"` → `focos#asentar`, 200 `{foco, registrados}` (`foco` null never happens here; keep `FocoJson`).
- `app/queries/foco_json.rb` -- unchanged: the web finds the focused commitment (and its `restante_minutos`) in `/hoy`.
- `spec/operations/focos/*_spec.rb`, `spec/requests/api/v1/focos_spec.rb`, `spec/swagger_helper.rb` -- `travel_to` patterns; regenerate `swagger/v1/openapi.yaml`.
- `config/initializers/e2e.rb` `retroceder_foco!` -- enough for e2e.

Web — `/home/cherrego/proyectos/Octatech/productivity-master-web`:
- `src/api/endpoints.ts:267-289` -- `focoApi`: add `asentar()`; `iniciar(id, modo)` already takes the mode.
- `src/stores/hoy.ts:179-206` -- `enfocar(compromiso, modo)`; add `asentarBloques()` (reloads `/hoy` when `registrados > 0`).
- New `src/domain/pomodoro.ts` (or `src/api/`, follow where `progreso.ts` lives) -- pure `fase(foco, ahora)`: `{tipo: 'trabajo'|'descanso'|'libre', restanteMs|transcurridoMs, vencido}`; title text.
- New `src/composables/useRelojFoco.ts`, mounted once in `src/App.vue` -- 1 s tick while a focus exists; sets `document.title` (restores it after); on a due block or on `visibilitychange` calls `hoy.asentarBloques()`; plays a Web Audio beep on phase change (AudioContext created on the «Enfocar» click).
- `src/components/IndicadorFoco.vue` -- becomes the focus panel: phase, big clock (`aria-live` off; a separate polite status only on phase change), block number, «Te faltan X de lo planificado» from the commitment's `restante_minutos` minus the running block; keeps Detener / Terminé antes / Descartar.
- `src/components/ListaCompromisos.vue:327-336` -- «Enfocar» opens an inline choice «Pomodoro 25/5» / «Libre», like the existing inline confirmations; `JornadasAnteriores.vue` passes it through.
- `src/views/HoyView.vue:182-206,248-256` -- `enfocar(compromiso, modo)`.
- `src/__tests__/` -- Vitest for `pomodoro.ts`, `useRelojFoco`, the panel; `e2e/foco.spec.ts` + `fixtures.ts:64` (`retrocederFoco`), `page.clock`.

## Tasks & Acceptance

**Execution:**
- [ ] API `app/domain/pomodoro.rb`, `focos/asentar_bloques.rb`, refactor `focos/detener.rb` -- per the matrix.
- [ ] API controller + route `POST /foco/bloques`; specs for every matrix row (one due, two due across a break, block crossing midnight, rejection rolls back, stop in break, stop with `fin_en` mid-cycle); swaggerize.
- [ ] Web `npm run api:sync`, `endpoints.ts`, `stores/hoy.ts`.
- [ ] Web `pomodoro.ts`, `useRelojFoco.ts`, `App.vue`.
- [ ] Web `ListaCompromisos.vue`, `JornadasAnteriores.vue`, `HoyView.vue` -- mode choice.
- [ ] Web `IndicadorFoco.vue` -- focus panel, Hallmark Refract.
- [ ] Web Vitest -- phases, several blocks due on return, title text, mode choice, the panel's restante.
- [ ] Web `e2e/foco.spec.ts` -- Pomodoro: start, backdate 55 min, reload, see two avances of 25 min and the break; existing tests choose «Libre».

**Acceptance Criteria:**
- Given a Pomodoro focus whose blocks ended while no tab was open, when Hoy opens, then each finished block appears as its own avance and the panel shows the current phase.
- Given a focus in any mode, when the tab is in the background, then its title shows the remaining (Pomodoro) or elapsed (free) time and the title comes back when the focus ends.
- Given the whole change, when RSpec, Vitest, contract check and Playwright run, then all pass.

## Implementation Notes

Implemented directly (subagents only review, by the user's standing choice). API: `Pomodoro.bloques_terminados` (domain), `Focos::AsentarBloques` (moves `iniciado_en` before each Registrar call, so the block does not cross its own focus), `Focos::RegistrarTramo` (the HH:MM conversion extracted from `Detener`), and `Detener` settling blocks up to its end first; `POST /foco/bloques` answers 200 `{foco, registrados}`. An end in a break is accepted, with nothing more recorded, when a block precedes it: `Iniciar` sets `created_at` to the first block's start and `E2e.retroceder_foco!` moves both, so `iniciado_en >= created_at + 30 min` means a block was settled. Web: `src/pomodoro.ts` (phase, clock, title, Web Audio tone), `src/relojFoco.ts` mounted in `App.vue` (title, tone, settling with a 5 s retry, an error kept until the tab returns), panel in `IndicadorFoco.vue` with its own second tick; «Terminé antes» is hidden during a break. The panel shows the phase instead of a block number: the API does not count blocks. After review: logout clears the hoy store, so the global clock stops; the first click or key in any tab prepares the tone. Verified: RSpec 578, rubocop, Vitest 178, type-check, lint, `api:check`, Playwright 34 in Docker with `--workers=2` (with 5 workers the machine, at load 18 from other containers, left random pages loading past 5 s).

## Plan Change Log

## Review Triage Log

Pase 1 (lente quick): 5 hallazgos. 4 se corrigen como parches y 1 se rechaza.

| Hallazgo | Veredicto | Ruta | Evidencia / acción |
|---|---|---|---|
| Tras cerrar sesión, el reloj global sigue: título con la tarea en /login, tono y `POST /foco/bloques` sin sesión | medium | patch | Comprobado: `sesion.cerrar()` no limpiaba el store `hoy`. Ahora vacía `estado`, `avisoFoco` y `errorBloques`. Hay un test que cubre el título devuelto. |
| El tono solo suena en la pestaña donde se pulsó «Enfocar» y hasta recargar | medium | patch | Es real: el `AudioContext` se creaba solo en ese clic. Ahora el primer `pointerdown` o `keydown` de cualquier pestaña lo prepara. |
| `fin_en` en un descanso asentado antes, con el bloque siguiente vencido, daba `HORARIO_INVALIDO` | low | patch | La fila de la matriz lo admite. `created_at` marca el inicio del primer bloque y `descanso?` lo usa; hay un spec que cubre el caso. |
| El panel no muestra el número de bloque del Code Map | low | reject | Es cosmético: la intención pide fase, tiempo y lo que falta, y lo cumple. Contarlo exigiría un campo nuevo en el contrato. |
| Algunos tests no citan R1/R2 | low | patch | Renombrados los cinco. |

## Design Notes

Moving `iniciado_en` forward by 30 min per settled block keeps the focus row as the only state: work phase when `now >= iniciado_en`, break when `now < iniciado_en`. A Pomodoro left running for days settles until a block falls before yesterday; Registrar then rejects (`INICIO_FUERA_DE_RANGO`) and the panel already offers «Descartar» (8.2).

## Verification

**Commands:**
- API: `bin/docker-test` -- all green; `RAILS_ENV=test bin/rails rswag:specs:swaggerize && git diff --stat swagger/` -- contract updated.
- Web: `npm run type-check && npm run test:unit -- --run && npm run lint && npm run api:check` -- all green.
- E2E: API and web stacks up, `docker compose run --rm e2e` -- all specs pass.
