---
title: 'Corregir un cumplimiento a reprogramado'
type: 'feature'
ticket: '2'
created: '2026-12-10'
status: 'built'
baseline_revision: 'api 2abbf7897a8e25dfb563b58b6c7ca9a4d2b0e233, web 8c37cd906112d83b3c7cddab9cf07a9ac2eddf4b'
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

**Problem:** un compromiso marcado COMPLETADO por error en un día cerrado solo se puede corregir a cancelado; si en realidad el trabajo se movió a otra fecha, el historial no puede decirlo (FR-12).

**Approach:** la corrección admite también REPROGRAMADO con fecha de destino: crea la continuación, o vincula un PENDIENTE que la persona elija, y aplica origen, destino y auditoría en una sola transacción.

## Boundaries & Constraints

**Always:** lo de la historia 1 (CERRADA anterior a hoy, COMPLETADO, categoría, explicación, justificación, `lock_version`, solo agregar, la jornada no cambia); destino hoy o futuro y no CERRADO; tarea ACTIVA; coincidencias como en la reprogramación ordinaria (CA-DEC67-01 a 12): se muestran todas, solo un PENDIENTE se vincula, por decisión explícita y sin alterarlo; `planificado` opcional, rechazado al vincular; locks de AD-10 (jornadas por id, luego tarea); un fallo o abandono no deja nada, tampoco la jornada de destino (CA-DEC69-11 a 14); el contrato solo agrega.

**Never:** reabrir jornadas, ni la de destino; mover o sumar avances; cambiar la tarea; agregar la transición al mapa ordinario; corregir justificaciones o tiempo (historias 3 y 4).

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected | Error |
|---|---|---|---|
| Sin coincidencia | fecha hoy o futura | 201, REPROGRAMADO, continuación PENDIENTE, transición y corrección | — |
| Coincidencia sin decidir | tarea ya en destino | nada cambia | `COINCIDENCIA_EN_DESTINO` con `candidatos` |
| Vincular | `vincular_a` PENDIENTE | 201, el candidato no cambia | — |
| Candidato no válido | resuelto, ajeno u otra fecha | nada cambia | `CANDIDATO_NO_VINCULABLE` |
| Cantidad al vincular | `vincular_a` y `planificado` | nada cambia | `META_INVALIDA` |
| Fecha mala | falta, mal formada o pasada | nada cambia | `FECHA_INVALIDA` / `FECHA_PASADA` |
| Destino cerrado | hoy CERRADA | nada cambia | `JORNADA_NO_PLANIFICABLE` |
| Tarea no ACTIVA | finalizada o cancelada | nada cambia | `CORRECCION_NO_PERMITIDA` |
| Campos de destino con CANCELADO | `fecha`, `planificado` o `vincular_a` | nada cambia | `CORRECCION_NO_PERMITIDA` |

</frozen-after-approval>

## Code Map

API (`productivity-master-api`):
- `app/operations/compromisos/reprogramar.rb` -- `candidato_elegido!`, `coincidencia!`, `planificado!`, `meta_invalida!` y el orden de locks: moverlos a un módulo compartido, sin cambiar su comportamiento. Versión obsoleta se comprueba antes de las coincidencias.
- `app/operations/correcciones/corregir_resultado.rb` -- parámetros opcionales `fecha`, `planificado`, `vincular_a`; devuelve `[origen, continuacion]`.
- `app/domain/transiciones.rb` (`CORRECCION`), `errores.rb` -- el mensaje de `CORRECCION_NO_PERMITIDA` hoy solo dice «a cancelado».
- `app/controllers/api/v1/compromisos_controller.rb#corregir`, `spec/swagger_helper.rb` -- request nuevo, `continuacion` opcional en la respuesta, `fecha` en `Correccion.nuevo`.
- `app/queries/compromiso_json.rb` -- `reprogramacion` y `origenes` ya salen del enlace y la transición; no cambia.
- `correcciones` -- `nuevo` es jsonb: sin migración.

Web (`productivity-master-web`):
- `src/components/FormularioReprogramacion.vue` -- fecha, cantidad y candidatos; reutilizar con un modo corrección (justificación, textos).
- `src/components/CorreccionCompromiso.vue` -- elegir cancelado o reprogramado; la auditoría muestra la fecha; guarda `candidatos` del rechazo como `ListaCompromisos.vue`.
- `src/views/DiaView.vue`, `ListaCompromisos.vue` -- pasar `hoy`; `FECHA_PASADA` relee el día.
- `src/stores/dia.ts#corregir`, `src/api/{endpoints,mensajes}.ts`.

## Tasks & Acceptance

**Execution:**
- [x] módulo de destino y `reprogramar.rb` -- extraer; sus specs pasan sin cambios.
- [x] `corregir_resultado.rb`, `transiciones.rb`, `errores.rb` -- la rama REPROGRAMADO.
- [x] controller, `swagger_helper.rb`, `openapi.yaml` -- contrato.
- [x] specs de operación y request -- la matriz, citando CA-DEC69-06 y 08 a 14 y CA-DEC67-01 a 12, más un fallo a mitad sin cambios parciales.
- [x] web `api:sync`, formulario, corrección, vista y mensajes.
- [x] `DiaView.spec.ts`, `e2e/correcciones.spec.ts`.

**Acceptance Criteria:**
- Given un día cerrado con un compromiso completado de una tarea activa, when lo corrijo a reprogramado, then la fila muestra REPROGRAMADO con destino y justificación, la jornada sigue CERRADA y la continuación está en la fecha destino.
- Given la fecha destino ya tiene un PENDIENTE de la tarea, then no puedo confirmar sin elegirlo o cambiar la fecha.
- Given el formulario a medias, when vuelvo, then nada cambia.

## Implementation Notes

- La lógica de destino quedó en `app/operations/compromisos/destino.rb`.
- `FECHA_PASADA` no necesita refresco aparte: `dia.corregir` ya relee el día tras cualquier rechazo.

## Plan Change Log

## Review Triage Log

Pasada 1 (quick): medium 2, low 2, false 0, maybe-false 0. Los cuatro corregidos como patch.

- low, patch: los dos ejemplos 201 se pisaban y el contrato perdía la descripción general; ahora comparten descripción.
- low, patch: la respuesta a REPROGRAMADO no se validaba contra el contrato; los dos ejemplos declaran el mismo esquema.
- medium, patch: los specs de request no cubrían `vincular_a`, `planificado` ni `candidatos`; añadidos, con `details` en el contrato del 422.
- medium, patch: se ofrecía «Reprogramado» para una tarea no ACTIVA, que la API siempre rechaza; la web ya no lo ofrece, con test.

## Verification

**Commands:**
- API: `bin/docker-test` -- verde; contrato regenerado.
- Web: `npm run type-check && npm run lint && npm run test:unit -- --run` -- verde.
- Web: `docker compose run --rm e2e` -- verde.
