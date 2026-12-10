---
title: 'Progreso acumulado por tarea y totales por día'
type: 'feature'
ticket: '5'
created: '2026-12-09'
status: 'built'
baseline_revision: 'api bc35bcdff74b3dd14026fe687ce0f389f07dbc84, web ad31009efb05d432ae4329e51e7c25ae28215904'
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

**Problem:** la persona solo ve la suma de cada compromiso; no sabe cuánto lleva una tarea en total ni cuánto hizo en un día (R2, R4).

**Approach:** `queries` calcula, sin almacenarlos, el acumulado de cada tarea y el total de cada día por `fecha_ejecucion`. La web los muestra en hoy, en las jornadas anteriores abiertas, en el detalle de fecha y en la lista de tareas.

## Boundaries & Constraints

**Always:** qué avance cuenta lo decide solo `AvancesVigentes` (AD-4). El acumulado suma todos los avances vigentes de la tarea, de cualquier compromiso y fecha, también al ver una fecha pasada. El total de un día suma los avances de la persona con esa `fecha_ejecucion`, sea cual sea la jornada del compromiso. Las cantidades se agrupan por unidad (texto exacto). La suma del compromiso en su fila se mantiene.

**Never:** porcentajes, barras de progreso, totales almacenados o migraciones, totales por semana o mes, cambios en el registro o la anulación.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected | Error |
|---|---|---|---|
| Dos compromisos | 25 y 10 min de la tarea, meta 60 | acumulado 35 de 60; cada fila su suma | — |
| Fecha propia | avance de ayer en compromiso de hoy | cuenta en el total de ayer, no en el de hoy | — |
| Anulado | avance anulado | no suma en acumulado ni total | — |
| Unidades | páginas y ejercicios el mismo día | dos cantidades separadas | — |
| Registrar | avance sobre un compromiso existente | no crea compromiso (CA-DEC62-16) | — |
| Sin avances | día o tarea vacíos | total 0, sin cantidades | — |
| Ajeno | avances de otra persona | no suman | — |

</frozen-after-approval>

## Code Map

- API `app/queries/avances_vigentes.rb` -- único lugar de las sumas; agregar las agrupadas (excluir con `where.missing(:anulacion)`).
- API `app/queries/{tarea_json,compromiso_json,tareas_activas,estado_hoy,estado_dia}.rb` -- serialización; en listas calcular los acumulados en una sola consulta.
- API `spec/swagger_helper.rb` -- esquemas `Tarea`, `EstadoHoy`, `EstadoDia`, `JornadaAnterior`; `openapi.yaml` se regenera.
- Web `src/components/{ListaCompromisos,JornadasAnteriores}.vue`, `src/views/{HoyView,DiaView,TareasView}.vue`; `meta()` está en `TareasView`.
- Web `e2e/{avances.spec,fixtures}.ts` -- `POST /api/v1/e2e/jornadas` da una jornada anterior abierta con su tarea.

## Tasks & Acceptance

**Execution:**
- [x] API `avances_vigentes.rb` -- `acumulados(tarea_ids)` y `totales(user, fechas)`.
- [x] API `tarea_json.rb` -- `acumulado_minutos`, `acumulado_cantidad`.
- [x] API `estado_hoy.rb`, `estado_dia.rb` -- `totales: { minutos, cantidades: [{ unidad, cantidad }] }` del día y de cada jornada anterior.
- [x] API specs de consulta y request (la matriz) y contrato.
- [x] Web `api:sync`; nuevo `src/api/progreso.ts` con los textos.
- [x] Web `ListaCompromisos.vue` -- "Acumulado: 35 de 60 min" si la tarea tiene meta o avances.
- [x] Web hoy, jornadas anteriores y día -- "Total del día: 45 min · 12 páginas", oculto si no hay nada.
- [x] Web `TareasView.vue` -- acumulado frente a la meta. Usar Hallmark.
- [x] Web Vitest y Playwright.

**Acceptance Criteria:**
- Given una tarea con avances en dos compromisos, when la persona mira hoy o la lista de tareas, then ve el acumulado de ambos frente a la meta.
- Given avances registrados hoy, when mira hoy, then ve el total del día, también tras recargar, y baja al anular uno.

## Implementation Notes

- Implementado directamente (preferencia del usuario: subagentes solo para revisar). Aprobado por el PO en el checkpoint ("aprobar y continuar").
- `CompromisoJson.lista` unifica la lista de compromisos de `EstadoHoy` y `EstadoDia`.
- `sloplint --scope app` (estático) marca foco, :disabled y comillas en SFC porque no ve `base.css`; ninguna línea de esta historia lo causa.
- Verificado: RSpec 331/0, Vitest 97/0, type-check, lint, api:check, Playwright chromium 15/15.

## Plan Change Log

## Review Triage Log

Revisión rápida (2026-12-09): 0 high, 0 medium, 2 low, 0 false, 0 maybe-false. Ambos rechazados.

| Hallazgo | Veredicto | Ruta | Evidencia |
|---|---|---|---|
| Si falla la recarga tras registrar o anular, el total del día y el acumulado de otras filas quedan atrasados | low | rechazado | Real: `recargarCon` solo reemplaza el compromiso cambiado. Requiere que la recarga falle y se corrige en la siguiente; arreglarlo pide recalcular sumas en el cliente (contra AD-1) o más estado. |
| Los acumulados usan dos consultas por lista, una lista por jornada abierta | low | rechazado | Real, sin efecto visible: las cifras son correctas y hay pocas jornadas abiertas. Agrupar entre jornadas agrega parámetros sin beneficio notable. |

## Verification

**Commands:**
- `bin/docker-test` (api) -- 0 fallos; `openapi.yaml` regenerado.
- `npm run test:unit -- --run`, `type-check`, `lint`, `api:check`, `test:e2e` (web) -- en verde.
