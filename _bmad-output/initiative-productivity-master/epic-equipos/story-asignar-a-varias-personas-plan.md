---
title: 'Asignar a varias personas'
type: 'feature'
ticket: '4'
created: '2026-12-14'
status: 'built'
baseline_revision: 'd17d863f038cf0e25811f29c36a8e6ee8d8bbfd2'
route: 'full'
route_source: 'auto'
risk: 'high'
review: 'quick'
review_source: 'pinned'
lenses_ran: []
review_loop_iteration: 0
context:
  - '{project-root}/_bmad-output/initiative-productivity-master/epic-equipos/epic-equipos.md'
  - '{project-root}/_bmad-output/initiative-productivity-master/epic-equipos/story-tareas-del-proyecto-asignadas-a-una-persona-plan.md'
  - '{project-root}/_bmad-output/initiative-productivity-master/architecture-entrega-1/architecture-entrega-1.md'
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** una tarea de equipo solo admite una persona (`tarea_asignaciones` único por tarea), pero el trabajo compartido lo hacen varias, cada una con su ritmo (R4 de la épica 10).

**Approach:** corte vertical API + web. Una tarea tiene una asignación por persona, cada una con su estado (ACTIVA, COMPLETADA, CANCELADA), sus compromisos y sus avances. El estado de la tarea se deriva de sus asignaciones y se guarda en la misma transacción que las cambia.

## Decisions (PO, 2026-12-14)

- Cualquier miembro añade personas a una tarea ACTIVA, haya o no trabajo de otras. Se quita una asignación solo si no tiene compromisos ni avances, y nunca la última.
- La meta de la tarea es de cada persona: cada asignación planifica la meta completa; los totales suman lo registrado por cada persona, sin dividir.
- Cada persona finaliza la suya (resoluciones de sus compromisos pendientes) o la cancela con justificación; esa parte queda CANCELADA y sale del cálculo.
- La tarea pasa a COMPLETADA cuando ninguna asignación sigue ACTIVA y al menos una está COMPLETADA; a CANCELADA_DEFINITIVAMENTE si todas se cancelaron. Con una sola asignación ACTIVA que termina, igual que hoy.
- El líder puede cerrar la tarea entera (finalizar o cancelar con justificación) para todas las asignaciones ACTIVAS. No resuelve compromisos de otra persona: si alguna asignación tiene compromisos PENDIENTES, se rechaza y se nombra a quién.

## Boundaries & Constraints

**Always:** acceso por membresía y por asignación, nunca `Tarea.find(id)` suelto (AD-7, R6). Una operación por caso de uso, en una transacción y con el orden de bloqueos de AD-10 (jornadas en orden de id, luego la tarea, luego sus asignaciones). Códigos de error estables (AD-9), contrato aditivo por rswag (AD-8), sin N+1 en lecturas. El dueño de un compromiso o avance sigue siendo quien lo planificó (su jornada). Las tareas con una sola persona se comportan como en 10.3.

**Never:** avance por persona o justificaciones para el líder (10.5); desasignar a quien tiene trabajo; dividir metas; que el líder o un miembro resuelva compromisos de la jornada de otra persona; borrar tareas.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Añadir persona | miembro o líder, tarea ACTIVA, persona del equipo sin asignación | 200; nueva asignación ACTIVA, aunque otra ya tenga trabajo | ya asignada: 200 sin cambio; ajena al equipo → `ASIGNADO_NO_MIEMBRO`; no ACTIVA → `TAREA_NO_ASIGNABLE` |
| Quitar persona | asignación ACTIVA sin compromisos ni avances, y no la única | 200 | con trabajo → `TAREA_CON_TRABAJO`; la única → `TAREA_SIN_ASIGNADOS`; no es ACTIVA → `ASIGNACION_CERRADA` |
| Finalizar su parte | persona con asignación ACTIVA, resoluciones | su asignación COMPLETADA; si era la última ACTIVA, la tarea COMPLETADA | otro usuario, incluida quien creó la tarea sin asignación → 404 |
| Cancelar su parte | igual, con justificación | su asignación CANCELADA; la tarea sigue ACTIVA si quedan otras; si no, COMPLETADA o CANCELADA según haya alguna COMPLETADA | justificación vacía → error existente |
| Líder cierra la tarea | líder, asignaciones ACTIVAS sin compromisos PENDIENTES | todas pasan a COMPLETADA (o CANCELADA con justificación); tarea en su estado final | compromisos pendientes → `ASIGNACIONES_CON_PENDIENTES` con las personas; miembro que no es líder → 403 `SOLO_LIDER`; ajeno → 404 |
| Trabajar tras terminar su parte | persona con asignación COMPLETADA o CANCELADA | no incorpora, compromete ni avanza más | `ASIGNACION_CERRADA` |
| Totales del proyecto | tarea con dos personas con avances | el resumen y el tablero suman los avances de cada una una vez | — |
| Mis tareas activas | persona con asignación ACTIVA | la tarea aparece; con la suya terminada ya no | las de otras no aparecen |

</frozen-after-approval>

## Code Map

API (`../productivity-master-api`):
- `db/migrate/` -- `tarea_asignaciones`: `estado` (default ACTIVA, check), `justificacion`, `cerrada_en`; quitar el índice único por `tarea_id` y crear único `(tarea_id, user_id)`. `db/schema.rb` solo con las líneas de la migración.
- `app/models/tarea.rb` -- `has_many :asignaciones`; `trabajables_por` solo cuenta asignaciones ACTIVAS de la persona (las cerradas siguen visibles para ella en el historial, vía `visibles_para`). `tarea_asignacion.rb` -- estados y scopes.
- `app/operations/tareas/asignar.rb` -- pasa de «reasignar» a «añadir» (`POST tareas/:id/asignacion`); nuevo `quitar_asignacion.rb` (`DELETE tareas/:id/asignaciones/:user_id`).
- `app/operations/tareas/cierre_con_resoluciones.rb`, `completar.rb`, `cancelar_definitivamente.rb` -- con tarea de equipo actúan sobre la asignación de quien llama y solo sobre `tarea.compromisos` de su jornada; tarea individual sin cambios. Nuevo `cerrar_por_lider.rb` para el cierre del líder. Derivar y guardar el estado de la tarea en un único método compartido, con su transición.
- `incorporar.rb:18,24`, `compromisos/destino.rb:18`, `avances/registrar.rb`, `foco*` -- exigir asignación ACTIVA.
- `app/queries/tarea_json.rb` -- `asignado` pasa a `asignados` (lista con id, email y estado; aditivo, `asignado` se conserva como el primero hasta 10.6); `tablero.rb`, `tareas_activas.rb`, `compromiso_json.rb` precargan `asignaciones: :user`.
- `app/queries/avances_vigentes.rb`, `resumen.rb` -- comprobar que `por_proyecto` y los acumulados suman por avance, no por asignación (sin doble conteo).
- `app/domain/errores.rb`, `config/initializers/e2e.rb` -- códigos nuevos; la tabla ya está en `limpiar!`.
- `spec/` -- operación y request por endpoint con líder, miembro, dos asignados y ajeno; carrera de dos finalizaciones simultáneas de las últimas dos asignaciones (dos conexiones); `sin_n_mas_uno_spec`; contrato rswag y `openapi.yaml`.

Web (`../productivity-master-web`):
- `npm run api:sync`; `src/views/TableroView.vue:154-166` -- varias etiquetas con su estado, «Añadir persona» y «Quitar» donde cabe; `TareasView.vue:171` -- `asignado` pasa a `asignados`; `FinalizarTarea.vue` y `CancelarTarea.vue` -- «mi parte» en tareas de equipo; botón de cierre para el líder.
- `src/__tests__/` y `e2e/tareas-equipo.spec.ts` -- dos personas trabajan una tarea, una termina y la tarea sigue activa, la segunda termina y se completa; cita R4 y R6.

## Tasks & Acceptance

**Execution:**
- [ ] API: migración, modelo y estado derivado de la tarea -- base de varias asignaciones
- [ ] API: `Asignar` (añadir), `QuitarAsignacion` y sus specs -- R4
- [ ] API: `Completar`/`CancelarDefinitivamente` por asignación, `CerrarPorLider`, y exigir asignación ACTIVA en incorporar, compromisos, avances y foco -- cada una trabaja la suya
- [ ] API: JSON `asignados`, precargas, totales sin doble conteo, carrera, errores y contrato -- exposición, AD-8
- [ ] Web: `api:sync`, tablero con varias personas, finalizar/cancelar «mi parte», cierre del líder
- [ ] Web: Vitest y e2e con tres usuarios -- R4 y R6 citados

**Acceptance Criteria:**
- Given una tarea con dos personas, when la primera finaliza su parte, then la tarea sigue ACTIVA y la segunda puede seguir trabajando.
- Given la segunda persona, when finaliza la suya, then la tarea queda COMPLETADA.
- Given dos personas con avances en la misma tarea, when se ve el resumen por proyecto, then cada avance cuenta una vez.
- Given una tarea cuyas asignaciones se cancelaron todas, when se consulta, then queda CANCELADA_DEFINITIVAMENTE.
- Given un usuario ajeno al equipo, when pide, añade o quita una asignación, then 404.

## Implementation Notes

Baselines de los otros repos: api `b1a5e2f`, web `970d61a`. Implementado directo, sin subagente de código. Commits: api `d24c523` y `36e3f50`; web `ef1b815`.

Cambios respecto al plan:
- Avances, foco y compromisos no necesitaron cambios: su dueño ya es el de la jornada y una parte cerrada no deja compromisos pendientes. Solo `Incorporar` y `Compromisos::Destino` exigen asignación ACTIVA (`ASIGNACION_CERRADA`).
- `TareasActivas` filtra los compromisos sin resolver y el acumulado por la persona; el acumulado de la tarea en el tablero suma a todas (`AvancesVigentes.acumulados(user:)`).
- `TareaJson` conserva `asignado` (la primera persona) y suma `asignados` con el estado de cada parte, aditivo.
- Cada persona que finaliza o cancela cambia `tareas.lock_version` (touch); quien lo hace a la vez que otra recibe un conflicto y reintenta (cubierto en `finalizar_carrera_spec.rb`).
- La carrera de 10.3 (reasignar contra incorporar) pasó a ser quitar contra incorporar.

Verificación: RSpec 738 verdes, rubocop limpio, Vitest 231, type-check y lint limpios, e2e completo (45) verde con `tareas-equipo-varias.spec.ts`. Revisión visual del tablero no hecha.

## Plan Change Log

## Review Triage Log

Revisión del diff hecha en línea, sin subagente de revisión (la sesión no tenía permiso para lanzarlo).

| Hallazgo | Veredicto | Evidencia |
|----------|-----------|-----------|
| Faltaba el spec de carrera de dos finalizaciones simultáneas | medium, corregido | `finalizar_carrera_spec.rb`: una gana, la otra recibe conflicto y reintenta |
| `pendientes_por_tarea` mostraba a cada persona los compromisos de las demás | high, corregido | filtrado por `jornadas.user_id`; lo cubre `TareasActivas` con dos personas |
| Reprogramar/corregir tras cerrar su parte crearía compromisos | medium, corregido | `Destino` exige asignación ACTIVA |
| Un líder que cierra con compromisos ajenos pendientes | medium, cubierto | `ASIGNACIONES_CON_PENDIENTES` nombra a las personas |
| Una persona que deja el equipo conserva su asignación | low, diferido | no hay baja de miembros en la épica |

## Design Notes

- El estado de la tarea se guarda, no se calcula al leer: el tablero, el archivado de proyectos y las listas ya filtran por `tareas.estado`. Una sola función lo recalcula bajo el bloqueo de la tarea después de cada cambio de asignación.
- El cierre del líder no toca compromisos ajenos porque `Compromisos::Completar/Cancelar` validan por dueño de jornada; abrir esa puerta rompe AD-7.

## Verification

**Commands:**
- `bin/docker-test` (api) -- expected: RSpec verde, contrato versionado igual al generado
- `docker compose run --rm e2e --project=chromium --workers=2` (web) -- expected: e2e verde
- `npm run type-check && npm run lint && npx vitest run` (web) -- expected: sin errores

**Manual checks (if no CLI):**
- Tablero grupal y Hoy en claro, oscuro y 375 px con el contenedor e2e.
