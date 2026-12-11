---
title: '¿Qué sigue?'
type: 'feature'
ticket: '4'
created: '2026-12-11'
status: 'built'
baseline_revision: 'web 930fce7c130527f11e1a35e755a3080b0590c93e'
route: 'full'
route_source: 'auto'
risk: 'low'
review: 'quick'
review_source: 'pinned'
lenses_ran: ['quick']
review_loop_iteration: 0
context: []
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** With several pending commitments today, the person has to scan the list and decide what to work on before focusing; the epic asks for a suggestion that removes that decision (R4).

**Approach:** A «¿Qué sigue?» card in today's jornada proposes the pending commitment with the most planned time left to cover (`restante_minutos`), or the first pending one when none has time left, and focuses it with one tap. It is a web-only change: `/hoy` already carries everything the choice needs.

## Boundaries & Constraints

**Always:** The choice is a pure function, tested apart; ties go to the first in list order (the API's creation order, CA-DEC62-13); the card shows only for today's ABIERTA jornada with no active focus and at least one PENDIENTE; focusing goes through the existing `hoy.enfocar` and focus indicator path (8.1/8.3); Hallmark Refract styling ([[hallmark-web]]); tests cite R4.

**Decision (PO, 2026-12-11):** The card shows both buttons, «Pomodoro 25/5» and «Libre», like the row's choice: either is one tap.

**Never:** API or contract changes; suggesting commitments of earlier jornadas; ranking by quantities (`restante_cantidad`); dismissing or skipping the suggestion; the 8.5 sweep.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|---|---|---|---|
| Most time left | Pending A 20 min left, B 45 min left | B proposed | — |
| Tie | A and B both 30 min left | First in list (A) | — |
| No time anywhere | Pending without plan, with quantity plan, or fully covered | First pending | — |
| Mixed | First pending has no plan, later one has 10 min left | The one with 10 min | — |
| Non-pending | Completed / cancelled / reprogrammed with time left | Ignored | — |
| No pending | All resolved, or no commitments | No card | — |
| Focus active, or jornada SIN_ABRIR / CERRADA | — | No card | — |
| Focus rejected | API 422 (e.g. `FOCO_ACTIVO`) | Card stays, shows the message | `mensajeDeError` |

</frozen-after-approval>

## Code Map

Web — `/home/cherrego/proyectos/Octatech/productivity-master-web` (API untouched):
- `src/pomodoro.ts` -- sibling pure module; put the choice in a new `src/queSigue.ts`: `queSigue(compromisos: Compromiso[]): Compromiso | null`.
- `src/views/HoyView.vue:182-206` -- `enfocar(compromiso, modo)` already locks the page and moves keyboard focus to `IndicadorFoco.enfocar()`; reuse it for the card. Mount the card inside `section.tareas` (after `TotalDia`, before `NuevaTarea`), with `v-if` on `jornada.estado === 'ABIERTA' && !hoy.estado.foco` and a non-null choice.
- `src/components/ListaCompromisos.vue:203-219,403-438` -- `confirmarFoco` pattern to copy: `prepararSonido()` on click (tone needs a gesture), row-local error from `ApiRequestError`, buttons «Pomodoro 25/5» / «Libre», `aria-busy`.
- `src/api/progreso.ts` -- `textoPlanificado` for the card's planned text; remaining text as «te faltan N min» like `IndicadorFoco.vue`.
- `src/__tests__/pomodoro.spec.ts`, `HoyView.spec.ts` -- Vitest patterns and `/hoy` fixtures to reuse.
- `e2e/foco.spec.ts:12-25` -- how a jornada is opened and tasks added; the card's button is new, so locate it inside a `getByTestId('que-sigue')` region.

## Tasks & Acceptance

**Execution:**
- [ ] `src/queSigue.ts` -- the choice per the matrix.
- [ ] `src/components/QueSigue.vue` -- new card: heading «¿Qué sigue?», title of the task, planned/remaining text, buttons «Pomodoro 25/5» and «Libre», own error, `data-testid="que-sigue"`; props `compromiso`, `ocupado`, `enfocar`.
- [ ] `src/views/HoyView.vue` -- computed `siguiente = queSigue(hoy.estado.compromisos)`, mount the card with the visibility rules.
- [ ] `src/__tests__/queSigue.spec.ts` -- every matrix row of the choice.
- [ ] `src/__tests__/HoyView.spec.ts` -- card hidden with a focus, with SIN_ABRIR and with no pending; a tap calls `focoApi.iniciar` with the proposed id; a rejection shows in the card.
- [ ] `e2e/foco.spec.ts` -- two tasks added, the card proposes the first; tapping it shows the focus indicator and hides the card; stopping brings it back.

**Acceptance Criteria:**
- Given today's open jornada with pending commitments and no focus, when Hoy loads, then the card names the commitment the rule picks and one tap focuses it, with keyboard focus on «Detener».
- Given the whole change, when Vitest, type-check, lint and Playwright run, then all pass.

## Implementation Notes

Implemented directly (subagents only review, by the user's standing choice). Web only: `src/queSigue.ts`, `components/QueSigue.vue`, mounted in `HoyView.vue` between `TotalDia` and `NuevaTarea`. The card repeats the row's two buttons, so earlier tests and e2e that looked for «Libre» or «Pomodoro 25/5» in the whole page are now scoped to the row's choice group. Verified: type-check, lint, `api:check`, Vitest 192 (after review), Playwright 35 in Docker (chromium, 2 workers).

## Plan Change Log

## Review Triage Log

Pase 1 (lente quick): 5 hallazgos (3 medium, 2 low). Los 5 se corrigen como parches.

| Hallazgo | Veredicto | Ruta | Evidencia / acción |
|---|---|---|---|
| El título de la tarjeta usa `--color-accent-ink` y no se lee en ningún tema | medium | patch | Comprobado en `tokens.css`: es el texto sobre relleno de acento. Ahora usa `--color-accent`; el mismo fallo de la 8.3 en `.foco__fase` se corrige a la vez. |
| Enfocar desde la tarjeta con la elección de modo de una fila abierta la dejaba sin acciones | medium | patch | Comprobado: `accion` no se limpiaba. `ListaCompromisos` la cierra al aparecer un foco; hay un test. |
| Un compromiso ya cubierto no lo decía | medium | patch | La API da `restante_minutos: null` al cubrirlo. Dice «Ya cubriste…»; hay un test. |
| El test de «CERRADA» pasaba aunque faltara la guarda | low | patch | Ahora usa un compromiso pendiente. |
| El foco de teclado se perdía al rechazar desde la tarjeta | low | patch | Vuelve al botón pulsado; hay un test. La misma falta en la fila es anterior y queda en `deferred-work.md`. |

## Verification

**Commands:**
- Web: `npm run type-check && npm run test:unit -- --run && npm run lint` -- all green.
- E2E: API and web stacks up, `docker compose run --rm e2e --project=chromium --workers=2` -- all specs pass.
