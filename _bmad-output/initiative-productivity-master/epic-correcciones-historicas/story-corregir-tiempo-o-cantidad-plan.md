---
title: 'Corregir tiempo o cantidad registrados'
type: 'feature'
ticket: '4'
created: '2026-12-10'
status: 'built'
baseline_revision: 'api 0bfa04f, web 6de7116'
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

**Problem:** el tiempo o la cantidad registrados en un día cerrado pueden estar mal y no se pueden corregir (FR-12, CA-DEC69-01).

**Approach:** una corrección justificada anula un avance, lo reemplaza o agrega uno que faltaba, sin reabrir la jornada; el original se conserva, el registro de solo agregar guarda el valor anterior y el nuevo, y los totales y el progreso usan los vigentes.

## Boundaries & Constraints

**Always:** jornada CERRADA de una fecha anterior a hoy; compromiso de cualquier estado; justificación no vacía; `lock_version`; el avance agregado es de la fecha de la jornada y el que reemplaza conserva la fecha del reemplazado; sin solapes ni horas futuras; cantidad solo con meta de cantidad; una transacción; estado, jornada y tarea no cambian; el contrato solo agrega respecto de `develop`.

**Never:** editar o borrar avances; reabrir; mover un avance a otra fecha o compromiso.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected | Error |
|---|---|---|---|
| Anular | `avance_id` solo | 201, anulación y corrección | — |
| Reemplazar | `avance_id` y valores | 201, anulación, avance nuevo y corrección | — |
| Agregar | solo valores | 201, avance de la fecha de la jornada y corrección | — |
| Nada o igual | sin `avance_id` ni valores, o los mismos | nada cambia | `CORRECCION_SIN_CAMBIOS` |
| Ya anulado | `avance_id` anulado | nada cambia | `AVANCE_YA_ANULADO` |
| Avance ajeno | de otro compromiso o usuario | nada cambia | 404 |
| Horario | incompleto o fin no posterior / futuro / cruzado | nada cambia | `HORARIO_INVALIDO` / `HORARIO_FUTURO` / `AVANCE_SOLAPADO` |
| Cantidad | sin meta / fuera de rango o con horario | nada cambia | `CANTIDAD_NO_ADMITIDA` / `CANTIDAD_INVALIDA` |
| No permitida | jornada ABIERTA o de hoy | nada cambia | `CORRECCION_NO_PERMITIDA` |
| Versión | sin `lock_version` / obsoleta | nada cambia | `VERSION_REQUERIDA` / 409 |

</frozen-after-approval>

## Code Map

API: `avances/valores.rb` (sacado de `registrar.rb`); `correcciones/corregir_avance.rb`; `correccion.rb` (tipo `AVANCE`); ruta `POST compromisos/:id/correccion_avance`, controller, `compromiso_json.rb`, `swagger_helper.rb`, `openapi.yaml`. Sin migración.

Web: `CorreccionAvance.vue`, `CorreccionCompromiso.vue` (auditoría), `ListaCompromisos.vue`, `stores/dia.ts` (releer el día por los totales), `api/endpoints.ts`, `DiaView.spec.ts`, `e2e/correcciones.spec.ts`.

## Tasks & Acceptance

**Execution:**
- [x] valores compartidos, operación, ruta y contrato.
- [x] specs de operación y request -- la matriz, citando CA-DEC69-01 y 04.
- [x] web `api:sync`, formulario, auditoría y totales.
- [x] `DiaView.spec.ts`, `e2e/correcciones.spec.ts`.

**Acceptance Criteria:**
- Given un día cerrado con tiempo registrado, when reemplazo un avance, then el original queda anulado, el total del día muestra el nuevo y la auditoría muestra ambos y la justificación.

## Implementation Notes

- Decisión revisable por el PO: el avance agregado lleva la fecha de la jornada; el reemplazo conserva la del reemplazado, para que corregir una hora no mueva el trabajo de día.

## Plan Change Log

## Review Triage Log

Revisión propia del diff: medium 1.

- medium, patch: el reemplazo leía las horas en la zona actual y no en la del avance, así que tras cambiar de zona se movía un inicio que no se había tocado; ahora usa la del avance, con test.

## Verification

**Commands:**
- API: `bin/docker-test` -- verde; contrato regenerado.
- Web: `npm run type-check && npm run lint && npm run test:unit -- --run` -- verde.
- Web: `docker compose run --rm e2e` -- verde.
