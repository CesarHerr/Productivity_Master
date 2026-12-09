---
title: 'Sesiones que cruzan medianoche o cambian de zona'
type: 'feature'
ticket: '2'
created: '2026-12-09'
status: 'built'
baseline_revision: '1818d6b'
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

**Problem:** solo se registra tiempo de hoy; una sesión de ayer o que cruza medianoche no se puede anotar (R3).

**Approach:** el formulario y `Avances::Registrar` admiten que la sesión empiece hoy o ayer; toda la sesión se atribuye a la fecha de inicio en la zona vigente al registrar. El formulario también aparece en las jornadas anteriores abiertas.

## Boundaries & Constraints

**Decisión (PO, 2026-12-09):** el día de fin se deduce: con inicio ayer y fin menor que inicio, termina hoy; el formulario lo avisa antes de guardar, con la duración. No hay campo de día de fin.

**Always:** reglas de la 3.1 (PENDIENTE en jornada ABIERTA, sin solapes, sin cambiar estados, solo inserción); "hoy" y "ayer" los decide `Calendario` en el servidor (AD-5); `fecha_ejecucion` es la fecha de inicio, sin dividir la sesión (CA-DEC68-14/15); la jornada conserva su fecha y zona (CA-DEC68-12); una sesión dura menos de 24 horas.

**Never:** cantidad (3), anulación (4), totales por día (5), cronómetro, cambio de zona durante una sesión (CA-DEC68-17/19), registrar desde el detalle de una fecha pasada.

## I/O & Edge-Case Matrix

Cuerpo: `{ fecha?: "YYYY-MM-DD", inicio: "HH:MM", fin: "HH:MM" }`. `fecha` es la del inicio; sin ella, hoy.

| Scenario | Input / State | Expected | Error |
|---|---|---|---|
| Cruza medianoche | ayer 23:40–00:20 | 40 min con `fecha_ejecucion` de ayer | — |
| Ayer, mismo día | ayer 10:00–11:00 | 60 min, ayer | — |
| Jornada anterior | compromiso de jornada ABIERTA antigua, sesión de hoy o ayer | 201 | — |
| Inicio fuera de rango | anteayer o mañana | no se guarda | `INICIO_FUERA_DE_RANGO` |
| Fecha mal formada | `"ayer"` | no se guarda | `FECHA_INVALIDA` |
| Duración nula | inicio = fin | no se guarda | `HORARIO_INVALIDO` |
| Hoy con fin menor | hoy 10:30–10:00 | no se guarda | `HORARIO_INVALIDO` |
| Fin futuro | ayer 23:00–13:00, ahora 12:00 | no se guarda | `HORARIO_FUTURO` |
| Solape a medianoche | 00:10–00:30 de hoy tras ayer 23:40–00:20 | no se guarda | `AVANCE_SOLAPADO` |
| Zona nueva | jornada abierta en otra zona | fecha e instantes en la zona vigente (CA-DEC68-11/18) | — |

</frozen-after-approval>

## Code Map

- API `app/operations/avances/registrar.rb` -- hoy fija `fecha = hoy` para inicio y fin; los bloqueos y el solape por instantes no cambian.
- API `app/domain/calendario.rb` -- `instante(fecha, "HH:MM")` ya sirve para cualquier fecha; `Errores.fecha!` valida el formato.
- API `app/controllers/api/v1/{avances_controller,e2e/usuarios_controller}.rb`, `config/routes.rb`, `config/initializers/e2e.rb` (`desechable?`).
- API `spec/operations/avances/registrar_spec.rb`, `spec/requests/api/v1/avances_spec.rb` -- `10:30–10:00` de hoy sigue siendo `HORARIO_INVALIDO`.
- Web `src/components/ListaCompromisos.vue` -- el formulario solo aparece si recibe `registrar`.
- Web `src/components/JornadasAnteriores.vue`, `src/views/HoyView.vue`, `src/stores/hoy.ts` (`recargarCon` ya cubre anteriores), `src/api/{endpoints,mensajes}.ts`.

## Tasks & Acceptance

**Execution:**
- [x] API `errores.rb`, `registrar.rb`, `avances_controller.rb` -- `fecha` opcional, rango hoy/ayer, fin al día siguiente.
- [x] API `e2e/jornadas_controller.rb` + ruta -- solo con E2E habilitado y usuario desechable con sesión: crea una jornada ABIERTA de ayer con un compromiso PENDIENTE; request spec, incluido el rechazo a un usuario real.
- [x] API specs con reloj fijo (matriz, CA-DEC68-11 a 16 y 18), `swagger_helper`, `openapi.yaml`.
- [x] Web `api:sync`, `endpoints.ts`, `mensajes.ts`, `stores/hoy.ts`.
- [x] Web `ListaCompromisos.vue` -- selector "Día de inicio": Hoy (por defecto) o Ayer, con sus fechas; recibe `hoy` del estado; aviso "Termina al día siguiente · N min".
- [x] Web `HoyView.vue`, `JornadasAnteriores.vue` -- pasar `registrar` y `hoy`.
- [x] Web Vitest del formulario y Playwright de la sesión que cruza medianoche.

**Acceptance Criteria:**
- Given una jornada anterior abierta, when registra ayer 23:40–00:20 en su compromiso, then la fila muestra 40 min, también tras recargar, y la jornada conserva fecha y estado.

## Implementation Notes

- Implementado directamente (sin subagente de implementación). Base api `08ee0bc`, web `51614be`.
- El aviso de minutos del formulario cuenta horas de reloj: en una noche con cambio de horario puede diferir en 60 de lo que guarda la API.
- El e2e necesitó reiniciar el contenedor `api`: `config/initializers` no se recarga.

## Plan Change Log

## Review Triage Log

Revisión rápida (2026-12-09): 0 high, 2 medium, 1 low, 0 false, 0 maybe-false.

| Hallazgo | Veredicto | Ruta | Evidencia |
|---|---|---|---|
| Una página abierta desde antes de medianoche guarda una sesión nocturna sin aviso | medium | patch | `hoy` solo se releía al volver a la pestaña. Ahora se relee al abrir el formulario. Queda el caso de un formulario que ya estaba abierto al pasar la medianoche. |
| `INICIO_FUERA_DE_RANGO` no deja corregir: opciones viejas y foco en Inicio | medium | patch | Ahora relee hoy, actualiza las opciones y enfoca el día. |
| El aviso puede diferir en 60 min de lo guardado en una noche con cambio de horario | low | rechazado | Real; una noche al año, y corregirlo exige calcular zonas en el cliente. Ya anotado en Implementation Notes. |

## Design Notes

El cliente envía la fecha concreta y no "hoy/ayer": si el formulario se envía pasada la medianoche, se guarda la fecha que la persona vio. El e2e usa el truco de zona de la 3.1 (mediodía), así ayer 23:40–00:20 siempre es pasado.

## Verification

**Commands:**
- `bin/docker-test` (api) -- 0 fallos; `openapi.yaml` regenerado.
- `npm run test:unit -- --run`, `type-check`, `lint`, `api:check`, `test:e2e` (web) -- en verde.
