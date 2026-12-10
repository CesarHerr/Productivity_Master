---
title: 'Corregir una justificación'
type: 'feature'
ticket: '3'
created: '2026-12-10'
status: 'built'
baseline_revision: 'api 6ebf443, web 38a10cc'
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

**Problem:** la categoría o la explicación de un compromiso cancelado o reprogramado en un día cerrado puede estar mal escrita y no se puede corregir (FR-12, CA-DEC69-03).

**Approach:** una corrección justificada guarda la categoría y explicación nuevas en el registro de solo agregar, sin tocar la transición original; las vistas muestran el valor vigente y, debajo, el anterior.

## Boundaries & Constraints

**Always:** jornada CERRADA de una fecha anterior a hoy; compromiso CANCELADO o REPROGRAMADO; categoría del catálogo, explicación y justificación no vacías (CA-DEC65-09); `lock_version`, que sube con cada corrección; lock de la jornada (AD-10); estado, jornada, tarea, destino y avances no cambian; el contrato solo agrega.

**Never:** editar transiciones o correcciones; corregir el motivo de reapertura; reabrir.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected | Error |
|---|---|---|---|
| Corregir | CERRADA, CANCELADO o REPROGRAMADO | 201, una corrección `JUSTIFICACION`, transiciones intactas | — |
| Sin cambios | misma categoría y explicación vigentes | nada cambia | `CORRECCION_SIN_CAMBIOS` |
| No permitida | jornada ABIERTA o de hoy, PENDIENTE o COMPLETADO | nada cambia | `CORRECCION_NO_PERMITIDA` |
| Categoría o texto mal | falta o en blanco | nada cambia | `CATEGORIA_REQUERIDA` / `JUSTIFICACION_REQUERIDA` |
| Versión | sin `lock_version` / obsoleta | nada cambia | `VERSION_REQUERIDA` / 409 |
| Ajeno | otro usuario | nada cambia | 404 |

</frozen-after-approval>

## Code Map

API: `correcciones/corregir_justificacion.rb`; `correccion.rb` (tipo `JUSTIFICACION`); `compromiso_json.rb` (valor vigente, campo nuevo `cancelacion`); ruta `POST compromisos/:id/correccion_justificacion`, controller, `errores.rb`, `swagger_helper.rb`, `openapi.yaml`. Sin migración.

Web: `CorreccionCompromiso.vue` (segundo formulario y auditoría), `ListaCompromisos.vue` (motivo de la cancelación en la fila), `stores/dia.ts`, `api/{endpoints,mensajes}.ts`, `DiaView.spec.ts`, `e2e/correcciones.spec.ts`.

## Tasks & Acceptance

**Execution:**
- [x] operación, JSON, ruta y contrato.
- [x] specs de operación y request -- la matriz, citando CA-DEC69-03, 04 y CA-DEC65-09.
- [x] web `api:sync`, formulario, fila, auditoría y mensajes.
- [x] `DiaView.spec.ts`, `e2e/correcciones.spec.ts`.

**Acceptance Criteria:**
- Given una cancelación de un día cerrado, when corrijo su explicación, then la fila muestra la nueva y la auditoría muestra ambas y la justificación; la jornada sigue CERRADA.
- Given el formulario sin cambios o sin justificación, then no se puede confirmar.

## Implementation Notes

- El valor vigente está en `Compromiso#justificacion_vigente`: el de la última corrección o, si no hay, el de la transición.
- La cancelación ordinaria no mostraba su motivo en la fila; ahora sí, con el campo nuevo `cancelacion`.
- Añadido sin que la historia lo pidiera: `CORRECCION_SIN_CAMBIOS`. Revisable por el PO.

## Plan Change Log

## Review Triage Log

Revisión propia del diff, sin hallazgos que corregir.

## Verification

**Commands:**
- API: `bin/docker-test` -- verde; contrato regenerado.
- Web: `npm run type-check && npm run lint && npm run test:unit -- --run` -- verde.
- Web: `docker compose run --rm e2e` -- verde.
