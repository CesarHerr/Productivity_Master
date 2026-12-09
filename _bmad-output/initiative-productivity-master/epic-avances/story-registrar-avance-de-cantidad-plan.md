---
title: 'Registrar avance de cantidad'
type: 'feature'
ticket: '3'
created: '2026-12-09'
status: 'built'
baseline_revision: '27fcc315f2971e833c71c34865f3627484ec8173'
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

**Problem:** solo se registra tiempo; una tarea con meta de cantidad ("30 páginas") no puede anotar cuánto avanzó (R1).

**Approach:** `Avances::Registrar` y `POST /compromisos/:id/avances` aceptan también una cantidad, en la unidad de la meta de la tarea, fechada hoy o ayer (por defecto hoy), sin inicio ni fin. La fila del compromiso muestra la suma con su unidad.

## Boundaries & Constraints

**Always:** solo si la tarea tiene meta de cantidad (decisión PO); el tiempo sigue disponible en esas tareas; solo compromiso PENDIENTE en jornada ABIERTA, sin cambiar estados, solo inserción; "hoy" y "ayer" los decide `Calendario` y la zona es la vigente (AD-5); la unidad la copia el servidor de la tarea, el cliente no la envía; la cantidad se redondea a 2 decimales y respeta el mismo máximo que la meta; la suma sale de `AvancesVigentes` (AD-4).

**Never:** anulación (4), acumulado por tarea ni totales por día (5), porcentajes, comparación con la meta, registrar desde el detalle de una fecha, tabla o migración nueva.

## I/O & Edge-Case Matrix

Cuerpo de cantidad: `{ fecha?: "YYYY-MM-DD", cantidad: number }`.

| Scenario | Input / State | Expected | Error |
|---|---|---|---|
| Hoy | meta "páginas", `12.5` | 201, `fecha_ejecucion` hoy, suma 12.5 | — |
| Ayer | `fecha` de ayer | `fecha_ejecucion` de ayer | — |
| Varias | 10 y luego 5 | suma 15; no hay regla de solape | — |
| No positiva o no número | `0`, `-1`, `0.001`, `"5"`, `null` | no se guarda | `CANTIDAD_INVALIDA` |
| Sin meta de cantidad | meta en minutos o sin meta | no se guarda | `CANTIDAD_NO_ADMITIDA` |
| Mezcla | `cantidad` con `inicio` o `fin` | no se guarda | `CANTIDAD_INVALIDA` |
| Fecha fuera de rango | anteayer o mañana | no se guarda | `INICIO_FUERA_DE_RANGO` |
| Resuelto o cerrada | cualquier cantidad | no se guarda | `AVANCE_NO_REGISTRABLE` |
| Sin zona | — | no se guarda | `ZONA_REQUERIDA` |

</frozen-after-approval>

## Code Map

- API `app/operations/avances/registrar.rb` -- bloqueos, 404 ajeno y estado ya sirven para ambos; `fecha_de_inicio` ya valida hoy/ayer.
- API `app/operations/tareas/crear.rb` (`meta!`, `CANTIDAD_MAXIMA`) -- patrón de validación de cantidad.
- API `app/queries/{avances_vigentes,compromiso_json}.rb` -- añadir la suma de cantidad.
- API `app/domain/errores.rb`, `avances_controller.rb`, `spec/swagger_helper.rb`; la tabla `avances` ya admite cantidad (check `avances_tiempo_o_cantidad`).
- Web `src/components/ListaCompromisos.vue` -- acciones por fila, un formulario abierto, selector hoy/ayer del de tiempo.
- Web `src/{stores/hoy.ts,api/endpoints.ts,api/mensajes.ts}`, `views/HoyView.vue`, `components/JornadasAnteriores.vue` (pasan `registrar` y `hoy`).

## Tasks & Acceptance

**Execution:**
- [x] API `errores.rb`, `registrar.rb`, `avances_controller.rb` -- rama de cantidad y los dos códigos nuevos.
- [x] API `avances_vigentes.rb`, `compromiso_json.rb` -- `avance_cantidad` (número, 0 sin avances).
- [x] API specs de operación y request (la matriz), `swagger_helper.rb`, `openapi.yaml`.
- [x] Web `api:sync`, `endpoints.ts`, `mensajes.ts`, `stores/hoy.ts`.
- [x] Web `ListaCompromisos.vue`, `HoyView.vue`, `JornadasAnteriores.vue` -- botón "Registrar cantidad" solo con meta de cantidad; campos "Fecha" (Hoy/Ayer) y "Cantidad (unidad)"; la fila muestra "12.5 páginas" junto a los minutos. Con Hallmark.
- [x] Web Vitest del formulario y Playwright.

**Acceptance Criteria:**
- Given una tarea de hoy con meta de cantidad, when registra una cantidad, then la fila muestra la suma con su unidad, también tras recargar, y sigue PENDIENTE.
- Given una tarea sin meta de cantidad, when ve su fila, then no hay "Registrar cantidad".

## Implementation Notes

- Implementado directamente (sin subagente de implementación). Base api `a88127b`, web `cd99a2f`.
- Comprobación visual a 375 px con un test temporal, sin auditoría de Hallmark: se reutilizan las clases del formulario de tiempo.
- Prettier reformatea cuatro archivos ajenos en la web; se revirtieron.

## Plan Change Log

## Review Triage Log

Revisión rápida (2026-12-09): 0 high, 1 medium, 2 low, 0 false, 0 maybe-false.

| Hallazgo | Veredicto | Ruta | Evidencia |
|---|---|---|---|
| Un título largo estrecha la columna derecha y parte "PENDIENTE" | medium | patch | La columna vuelve a `flex-shrink: 0` con `max-width: 50%`; solo se parte una unidad larga. Visto a 375 px. |
| `CANTIDAD_INVALIDA` no describe una cantidad sobre el máximo o que redondea a 0 | low | patch | Ambos mensajes dan ahora el rango. |
| Hallmark no se usó en un cambio de estilos | low | patch | `sloplint --scope app` sobre `ListaCompromisos.vue`: sus avisos de foco, activo y deshabilitado son estilos globales (`app.css`, `base.css`) y las comillas son atributos. Sin auditoría completa. |

## Design Notes

El mismo endpoint y la misma operación, porque los bloqueos y las reglas de estado son idénticos. Los mensajes web de `INICIO_FUERA_DE_RANGO` y `AVANCE_NO_REGISTRABLE` hablan de tiempo; el formulario de cantidad los sustituye con `propios`.

## Verification

**Commands:**
- `bin/docker-test` (api) -- 0 fallos; `openapi.yaml` regenerado.
- `npm run test:unit -- --run`, `type-check`, `lint`, `api:check`, `test:e2e` (web) -- en verde.
