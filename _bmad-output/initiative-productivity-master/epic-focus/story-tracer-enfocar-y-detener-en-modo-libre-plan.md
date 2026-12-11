---
title: 'Tracer: enfocar y detener en modo libre'
type: 'feature'
ticket: '1'
created: '2026-12-11'
status: 'built'
baseline_revision: 'api ae74bfdc7603b84bc25903ec3386a1530147ccb8; web b7aa2affc83d13f0084d9fd61b54f5b703ff9966'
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

**Problem:** Time on a commitment is typed by hand after the fact; there is no way to start work with one tap and have the real time recorded (epic 8, R1/R2).

**Approach:** A single active focus per user stored in the API (compromiso, modo, inicio). It is started from an «Enfocar» button on each pending commitment of any open jornada shown on the Hoy screen, returned inside `GET /hoy` so it survives reloads and other tabs, and stopped from an indicator with «Detener»; stopping records a time avance with the real start/end instants in the same transaction and removes the focus.

## Boundaries & Constraints

**Always:** Rules live only in API operations (AD-1/AD-2); ownership via `Current.user` and 404 for another user's compromiso (AD-7); stable error codes in `Errores::CODIGOS` (AD-9); contract regenerated with rswag and synced to web, no hand-written types (AD-8); the avance's `fecha_ejecucion` is the local start date in the zone stored when the focus started (CA-DEC68-14..17); specs cite R1/R2.

**Decisions (PO, 2026-12-11):** Any ABIERTA jornada can be focused, today's or an earlier one still open; the avance still goes to the focus's local start date, even when that differs from the jornada's date. The plan is kept whole despite exceeding 1600 tokens.

**Never:** Pomodoro timer, focus screen, countdown, sound or tab title (8.3); blocking close/rest/resolve or overlapping manual avances, sub-minute handling, adjusting the end time (8.2); «¿Qué sigue?» (8.4); pauses.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|---|---|---|---|
| Start | PENDIENTE compromiso of an ABIERTA jornada (today or earlier), no focus | 201 `{foco}`; `/hoy.foco` returns it | — |
| Second focus | User already has a focus (any compromiso, any tab) | Nothing changes | 422 `FOCO_ACTIVO` |
| Other user | Compromiso of another user | Nothing changes | 404 `NO_ENCONTRADO` |
| Not pending | Compromiso COMPLETADO/CANCELADO/REPROGRAMADO | Nothing changes | 422 `FOCO_NO_INICIABLE` |
| Jornada not open | Jornada SIN_ABRIR or CERRADA | Nothing changes | 422 `FOCO_NO_INICIABLE` |
| Stop | Active focus ≥ 1 min | 201 `{compromiso}` with the new avance; focus gone; `/hoy.foco` is null | — |
| Stop without focus | No active focus | Nothing changes | 422 `SIN_FOCO` |
| Stop rejected by Registrar | e.g. < 1 min (`HORARIO_INVALIDO`) | Focus stays active (transaction rolled back) | Registrar's 422 code passes through |

</frozen-after-approval>

## Code Map

API — `/home/cherrego/proyectos/Octatech/productivity-master-api`:
- `config/routes.rb:7-32` -- `get "hoy"`, compromiso actions as POST sub-resources (`compromisos/:id/cumplimiento`), `compromisos/:id/avances`.
- `app/operations/application_operation.rb:12` -- `falla!(code, **details)`, `transaction(&)`; reuse.
- `app/operations/avances/registrar.rb` + `valores.rb` -- `Registrar.new(user:, calendario:, id:, inicio: "HH:MM", fin: "HH:MM", fecha: "YYYY-MM-DD")`; locks `User ... FOR NO KEY UPDATE` then `jornada.lock!`; checks PENDIENTE+ABIERTA, `HORARIO_INVALIDO`, `HORARIO_FUTURO`, `AVANCE_SOLAPADO`; `fecha` must be today/yesterday; joins an outer transaction. Do not change it.
- `app/domain/calendario.rb` -- only source of "today" and of local↔UTC conversion; `Calendario#instante(fecha, "HH:MM")`.
- `app/domain/errores.rb` -- `CODIGOS` hash + constants; add new codes here.
- `app/queries/estado_hoy.rb` -- `/hoy` hash, two return branches (no-zone ~l.14, main ~l.20-31); `CompromisoJson` for compromiso payloads.
- `app/controllers/api/v1/avances_controller.rb:5-14` -- thin controller pattern to copy.
- `app/models/avance.rb`, schema l.26 -- `inicio_en`, `fin_en`, `zona`, `fecha_ejecucion`, `minutos`.
- `spec/swagger_helper.rb:279-293` -- `EstadoHoy` schema (`required` list), `ContratoErrores.de(...)`; one 422 schema per path.
- `spec/requests/api/v1/avances_spec.rb` -- rswag request spec to mirror (travel_to, `iniciar_sesion`, `Preferencias::AdoptarZona`).
- `spec/factories/` -- jornada traits `:abierta/:cerrada`, compromiso factory; `spec/support/sesion_helpers.rb`.
- E2E support: existing `POST /api/v1/e2e/usuarios` and `/e2e/jornadas` (find its controller and `config/initializers/e2e.rb`).
- Latest migration `db/migrate/20261210220000_create_tarea_ediciones.rb`; bigint ids, DB `CHECK` for enums.

Web — `/home/cherrego/proyectos/Octatech/productivity-master-web`:
- `src/api/endpoints.ts` -- namespaces; aliases from `components['schemas']`; add `focoApi`.
- `src/api/mensajes.ts` -- exhaustive `MENSAJES: Record<CodigoError,string>`.
- `npm run api:sync` -- copies the API contract and regenerates `src/api/schema.d.ts`.
- `src/stores/hoy.ts` -- `recargarCon(cambiado)` (~l.100), `registrarTiempo` (~155) as the mutation pattern.
- `src/views/HoyView.vue` -- action wrappers (~107-165) with `ocupado`; `<ListaCompromisos ...>` ~l.331; `visibilitychange` refresh already covers other tabs.
- `src/components/JornadasAnteriores.vue` -- earlier open jornadas on Hoy (`jornadas_anteriores_abiertas`); check how it renders their compromisos so «Enfocar» appears there too.
- `src/components/ListaCompromisos.vue:299-356` -- per-row buttons (`btn btn--quiet`, `aria-label` with «título», `v-if abierta && PENDIENTE`).
- `src/styles/app.css` -- `.tarjeta`, `.btn`, `.alerta--error`, `.codigo`; design with the project-local Hallmark skill (Refract theme).
- `e2e/fixtures.ts`, `e2e/avances.spec.ts` -- `credenciales`, `iniciarSesion`, `timezoneId` pinning.
- `src/__tests__/HoyView.spec.ts`, `ListaCompromisos.spec.ts` -- Vitest patterns.

## Tasks & Acceptance

**Execution:**
- [ ] Both code repos -- `git switch develop && git pull && git switch -c epic/8-focus`; confirm local git identity CesarHerr.
- [ ] `db/migrate/<ts>_create_focos.rb` -- table `focos`: `user_id` (unique index), `compromiso_id`, `modo` (CHECK `LIBRE|POMODORO`), `iniciado_en` timestamptz, `zona`, `created_at`; model `app/models/foco.rb`, `User has_one :foco`.
- [ ] `app/domain/errores.rb` -- add `FOCO_ACTIVO`, `FOCO_NO_INICIABLE`, `SIN_FOCO` (422).
- [ ] `app/operations/focos/iniciar.rb` -- scoped find (404) → transaction → lock user → `jornada.lock!` → checks from the matrix → create; rescue `RecordNotUnique` as `FOCO_ACTIVO`.
- [ ] `app/operations/focos/detener.rb` -- transaction → lock user → find foco or `SIN_FOCO` → convert `iniciado_en` and now to `fecha`+HH:MM in the foco's `zona` → `Avances::Registrar` with a calendario for that zona → destroy foco.
- [ ] `app/queries/foco_json.rb` + `estado_hoy.rb` -- `foco: {compromiso_id, titulo, modo, iniciado_en}` or `null`, in both branches.
- [ ] `config/routes.rb`, `app/controllers/api/v1/focos_controller.rb` -- `post "compromisos/:id/foco"` (body `{modo}`) → 201 `{foco}`; `post "foco/detencion"` → 201 `{compromiso}`.
- [ ] E2E support controller -- add `POST /api/v1/e2e/foco/retroceso` (`{minutos}`) that moves the current user's `iniciado_en` back, test/e2e env only, so Playwright need not wait a minute.
- [ ] `spec/operations/focos/*_spec.rb`, `spec/requests/api/v1/focos_spec.rb`, `jornadas_spec.rb`, `spec/swagger_helper.rb` -- the matrix rows, `/hoy.foco`, a focus on an earlier open jornada whose avance gets today's `fecha_ejecucion`, a midnight-crossing stop attributed to the start date (CA-DEC68-14); regenerate `swagger/v1/openapi.yaml`.
- [ ] Web `npm run api:sync`; `src/api/endpoints.ts` (`focoApi.iniciar(id, modo)`, `focoApi.detener()`), `src/api/mensajes.ts`.
- [ ] `src/stores/hoy.ts` -- `enfocar(id)`, `detenerFoco()` via `recargarCon`.
- [ ] `src/components/ListaCompromisos.vue` -- prop `enfocar`; «Enfocar» button (`aria-label="Enfocar «título»"`) on PENDIENTE rows of every open jornada (today's list and earlier open jornadas), hidden while any focus is active.
- [ ] `src/components/IndicadorFoco.vue` + `HoyView.vue` -- when `hoy.estado.foco`: «Enfocado en «título»» since local start time, «Detener» button; errors via `mensajeDeError`.
- [ ] `src/__tests__/` -- Vitest for button visibility, indicator, stop wiring.
- [ ] `e2e/foco.spec.ts` + `e2e/fixtures.ts` helper -- focus, reload (indicator persists), backdate 25 min, stop, see the avance on the row, then see it counted on the resumen screen.

**Acceptance Criteria:**
- Given a focus started in one tab, when another tab becomes visible, then it shows the same indicator and no «Enfocar» buttons.
- Given a stopped focus, when the jornada and the resumen are viewed, then the new time avance counts there with the real start/end.
- Given the whole change, when RSpec, Vitest, contract check and Playwright run, then all pass.

## Design Notes

The focus row is transient state, not history: deleting it on stop does not break AD-3, because the avance is the record. Converting instants to HH:MM truncates seconds, the same as manual avances; < 1 min fails with `HORARIO_INVALIDO` until 8.2 handles it. Using the foco's own `zona` for the conversion keeps CA-DEC68-17 when the browser zone changes mid-focus. For an earlier open jornada, the start date passed to `Registrar` is today (or yesterday after midnight), which its today/yesterday range accepts; if `Registrar` turns out to tie `fecha` to the jornada's date, stop and report instead of changing it.

## Verification

**Commands:**
- API: `bin/docker-test` -- all green; `RAILS_ENV=test bin/rails rswag:specs:swaggerize && git diff --stat swagger/` -- contract updated and committed.
- Web: `npm run type-check && npm run test:unit -- --run && npm run lint` -- all green.
- E2E: API and web stacks up, `docker compose run --rm e2e` -- all specs pass, including `foco.spec.ts`.

## Review Triage Log

Pase 1 (lente quick): 7 hallazgos. 3 se corrigen como parches, 1 se difiere a la 8.2 y 3 se rechazan.

| Hallazgo | Veredicto | Ruta | Evidencia / acción |
|---|---|---|---|
| Un foco puede quedar atascado: compromiso resuelto, jornada cerrada o más de 24 h hacen fallar `Detener` para siempre y bloquean otro foco | medium | defer | Es real: Registrar exige PENDIENTE+ABIERTA y el rollback conserva el foco. El intent deja bloquear cerrar/resolver y adelantar la hora de fin para la 8.2 (Never); queda en deferred-work.md como requisito de la 8.2. |
| El cambio de horario (fall-back) reconstruye HH:MM a la primera ocurrencia | low | reject | Pasa solo en la hora repetida una noche al año. Los avances manuales tienen el mismo límite, que ya está aceptado, y corregirlo exige cambiar Registrar, que el plan prohíbe. |
| `foco.spec.ts` espera exactamente 25 min y una frontera de minuto da 26 | medium | patch | Detener trunca los dos extremos. Ahora el e2e acepta 25 o 26 y comenta por qué. |
| El controller e2e hace `update!` sobre un modelo (AD-2) | low | patch | La mutación pasó a `E2e.retroceder_foco!`, que también comprueba `desechable?`, igual que `jornada_de_ayer!`. |
| Un ejemplo de `iniciar_spec` no cita el criterio | low | patch | Renombrado con R1, AD-5. |
| `MODO_INVALIDO` no está en la lista del plan | false | reject | El cuerpo `{modo}` del plan necesita validarse con un código estable (AD-9); no rompe nada y el contrato lo declara. |
| `enfocar` no usa `recargarCon` | false | reject | `recargarCon` recibe un Compromiso y la respuesta de iniciar trae un foco. El fallback equivalente repone `estado.foco`. |
