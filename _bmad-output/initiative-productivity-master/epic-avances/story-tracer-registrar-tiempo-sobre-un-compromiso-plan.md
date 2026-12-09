---
title: 'Registrar tiempo sobre un compromiso'
type: 'feature'
ticket: '1'
created: '2026-12-09'
status: 'built'
baseline_revision: 'e678649f1d0cc99fa32c4f030c42ccc897d54769'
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

**Problem:** no hay forma de registrar el tiempo trabajado en un compromiso (R1, R2).

**Approach:** tabla `avances` de solo inserción, `Avances::Registrar` y `POST /compromisos/:id/avances` con hora de inicio y fin de hoy; la vista de hoy tiene el formulario en la fila y muestra los minutos sumados.

## Boundaries & Constraints

**Always:** solo compromiso PENDIENTE en jornada ABIERTA; instantes y `fecha_ejecucion` los calcula `Calendario` con la zona vigente; los avances nunca se editan ni borran; las sesiones de una persona no se solapan; registrar no cambia ningún estado (CA-DEC62-39).

**Never:** inicio ayer o cruce de medianoche (historia 2), cantidad (3), anulación (4), acumulado por tarea o totales por día (5), cronómetro.

## I/O & Edge-Case Matrix

Cuerpo: `{ inicio: "HH:MM", fin: "HH:MM" }`.

| Scenario | Input / State | Expected | Error |
|---|---|---|---|
| Registro válido | 10:00–10:30, PENDIENTE, ABIERTA | 201 `{ compromiso }` con `avance_minutos: 30` | — |
| Contiguas | 10:30–11:00 tras 10:00–10:30 | 201, suma 60 | — |
| Solape | 10:15–10:45, en cualquier compromiso de la persona | no se guarda | `AVANCE_SOLAPADO` |
| Horario inválido | formato, hora inexistente, fin ≤ inicio | no se guarda | `HORARIO_INVALIDO` |
| Futuro | fin posterior a ahora | no se guarda | `HORARIO_FUTURO` |
| No registrable | resuelto, o jornada SIN_ABRIR/CERRADA | no se guarda | `AVANCE_NO_REGISTRABLE` |
| Sin zona | sin zona reportada ni conocida | no se guarda | `ZONA_REQUERIDA` |
| Ajeno | compromiso de otra persona | 404 | `NO_ENCONTRADO` |

</frozen-after-approval>

## Code Map

- API `app/operations/compromisos/completar.rb` -- patrón: dueño → 404, `jornada.lock!`, `reload`, regla.
- API `app/domain/{calendario,errores}.rb` -- zona y códigos; el contrato enumera `CODIGOS`.
- API `app/queries/{compromiso_json,estado_hoy,estado_dia}.rb` -- serialización; `includes` de las listas.
- API `spec/swagger_helper.rb` (esquema Compromiso), módulo `E2e` (`limpiar!` lista cada tabla a mano).
- Web `src/components/ListaCompromisos.vue` -- una acción abierta por fila; la usan Hoy, anteriores y Día.
- Web `src/stores/hoy.ts` (`recargarCon`), `src/api/{endpoints,mensajes}.ts`, `src/views/HoyView.vue`.

## Tasks & Acceptance

**Execution:**
- [x] `db/migrate` + `app/models/avance.rb` -- `compromiso_id`, `user_id`, `minutos`, `cantidad`, `unidad`, `inicio_en`, `fin_en`, `zona`, `fecha_ejecucion`, `created_at`; CHECK: tiempo (minutos > 0 con inicio y fin) o cantidad (> 0 con unidad, sin horas); modelo de solo lectura una vez guardado.
- [x] `app/domain/calendario.rb` -- convertir "HH:MM" de hoy en instante de la zona efectiva.
- [x] `app/operations/avances/registrar.rb` -- `lock!` de la persona (serializa el solape) y de la jornada, reglas de la matriz.
- [x] `app/queries/avances_vigentes.rb` -- única suma de avances; `CompromisoJson` añade `avance_minutos`.
- [x] ruta, `AvancesController`, `errores.rb`, `E2e.limpiar!`, specs y `openapi.yaml`.
- [x] Web `api:sync`, `endpoints.ts`, `mensajes.ts`, `stores/hoy.ts`.
- [x] `ListaCompromisos.vue` -- acción "Registrar tiempo" (solo si recibe `registrar`, hoy) y minutos de la fila.
- [x] Vitest del formulario y Playwright del registro.

**Acceptance Criteria:**
- Given un compromiso PENDIENTE de hoy, when registra 30 minutos, then la fila muestra 30 min, también tras recargar, y sigue PENDIENTE.
- Given una jornada SIN_ABRIR, when se abre, then ya admite el registro (CA-DEC60-04).

## Implementation Notes

- Implementado directamente (sin subagente de implementación). Commits en la rama `epic/3-avances` de api y web; base api `42984e6`, web `82e4cec`.
- La persona se bloquea con `FOR NO KEY UPDATE`: un `FOR UPDATE` chocaría con la FK `user_id` de los historiales que Completar y Cancelar escriben bajo el bloqueo de jornada (deadlock).
- Una hora que el reloj repite por cambio de horario se toma en su primera aparición; una que se salta es `HORARIO_INVALIDO`.
- Las acciones de cada fila pasan a una línea propia: con tres botones no cabían junto al título.
- Verificación (2026-12-09): RSpec 286/0, rubocop limpio; Vitest 80/80, type-check, lint, `api:check` y Playwright chromium 11/11.
- Revisión rápida con subagente hecha (2026-12-09); tras los parches, RSpec 289/0 y rubocop limpio.

## Plan Change Log

- 2026-12-09: el login quedó exento del límite (10 cada 3 min) para los usuarios desechables `e2e-*@example.test`, solo con E2E habilitado en development/test. Con el test nuevo la suite hace 11 logins y fallaba.

## Review Triage Log

| Hallazgo | Veredicto | Ruta | Evidencia |
|---|---|---|---|
| CA-DEC68-27/28 sin test que los cite | low | patch | El `verify` del ticket los exige y solo había un `Calendario.new(nil)`. Añadido en `avances_spec.rb`. |
| La exención del límite de login no tenía test | medium | patch | No había ningún spec del límite. Añadido en `sessions_spec.rb`. |
| Una hora repetida por cambio de horario se lee como su primera aparición | low | rechazado | Real en `Calendario#instante`; ocurre una hora al año y distinguirla exige preguntar cuál era. |

## Design Notes

Registrar no pide `lock_version`: crea un registro y no modifica el compromiso; el bloqueo de la jornada lo serializa con cerrar y completar. El e2e fija `timezoneId` a la zona `Etc/GMT±N` donde ahora es mediodía y registra 10:00–10:30, así no depende de la hora en que corra.

## Verification

**Commands:**
- `bin/docker-test` (api) -- 0 fallos; `openapi.yaml` regenerado.
- `npm run test:unit -- --run`, `type-check`, `lint`, `test:e2e` (web) -- en verde.
