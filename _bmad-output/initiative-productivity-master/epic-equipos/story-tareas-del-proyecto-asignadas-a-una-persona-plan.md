---
title: 'Tareas del proyecto asignadas a una persona'
type: 'feature'
ticket: '3'
created: '2026-12-14'
status: 'in-review'
baseline_revision: '8b2cda3'
route: 'full'
route_source: 'auto'
risk: 'high'
review: 'quick'
review_source: 'pinned'
lenses_ran: []
context:
  - '{project-root}/_bmad-output/initiative-productivity-master/epic-equipos/epic-equipos.md'
  - '{project-root}/_bmad-output/initiative-productivity-master/architecture-entrega-1/architecture-entrega-1.md'
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** un proyecto de equipo existe (10.2) pero su tablero está vacío: las tareas son siempre de una persona (`tareas.user_id`) y solo un proyecto personal propio las admite (R3, R4 de la épica 10).

**Approach:** corte vertical API + web. El líder y los miembros crean tareas en un proyecto grupal; una tarea se asigna a una persona del equipo (o queda sin asignar) y esa persona la trabaja en su jornada con los compromisos y avances de siempre. La asignación vive en la tabla `tarea_asignaciones` (índice único por tarea ahora; 10.4 lo relaja). En una tarea grupal `tareas.user_id` es quien la creó; el trabajo es de la persona asignada.

## Decisions (PO, 2026-12-14)

- La asignación es una tabla `tarea_asignaciones`, no una columna.
- Cualquier miembro asigna a cualquier miembro del equipo, y reasigna mientras la tarea esté ACTIVA y sin compromisos ni avances.
- La persona asignada hace todo el trabajo (incorporar a su jornada, compromisos, avances, finalizar, cancelar). Título y meta los edita quien creó la tarea o el líder. Los demás miembros solo ven.
- Se puede crear sin asignar: queda «sin asignar» en el tablero hasta que un miembro la asigne; sin asignar no se trabaja.
- Una tarea grupal se crea siempre sin jornada; la persona asignada la incorpora con `Tareas::Incorporar`.

## Boundaries & Constraints

**Always:** acceso por membresía, nunca `Tarea.find(id)` suelto (AD-7, R6): una tarea de un equipo ajeno o un id inexistente responde 404. Una operación por caso de uso, en una transacción y con el orden de bloqueos de AD-10. Errores con código estable (AD-9) y contrato aditivo por rswag (AD-8). Ningún endpoint de lectura con N+1 (`sin_n_mas_uno_spec`). Una tarea pertenece a un solo proyecto (R3). Las tareas individuales siguen usando solo proyectos personales propios.

**Never:** asignar a varias personas (10.4); avance por persona o justificaciones para el líder (10.5); borrar tareas; mover una tarea entre proyecto personal y de equipo ni entre proyectos de equipo; desasignar; que la persona que creó una tarea grupal la trabaje sin estar asignada.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Crear asignada | miembro o líder, `proyecto_id` de equipo, `asignado_id` miembro | 201; tarea con `asignado`, sin compromiso | asignado que no es del equipo → `ASIGNADO_NO_MIEMBRO` |
| Crear sin asignar | igual, sin `asignado_id` | 201; `asignado: null` | — |
| Crear con jornada | proyecto de equipo y `planificar_hoy` o `fecha` | nada se crea | `TAREA_GRUPAL_SIN_JORNADA` (422) |
| Crear en proyecto ajeno | no miembro o id inexistente | nada se crea | 404 `NO_ENCONTRADO` |
| Crear en archivado | proyecto archivado | nada se crea | `PROYECTO_ARCHIVADO` |
| Asignar / reasignar | miembro o líder, tarea ACTIVA sin compromisos ni avances | 200 con la nueva persona; misma persona: 200 sin cambio | con compromisos o avances → `TAREA_CON_TRABAJO`; no ACTIVA → `TAREA_NO_ACTIVA`; asignado ajeno → `ASIGNADO_NO_MIEMBRO`; ajeno al equipo → 404; versión vieja → conflicto existente |
| Asignar tarea individual | tarea personal | nada cambia | 404 |
| Ver tablero | miembro, líder | tareas con `asignado`, en las columnas de siempre | ajeno → 404 |
| Trabajar | persona asignada: incorporar, comprometer, avanzar, finalizar, cancelar | como una tarea propia, en su jornada | cualquier otro, incluida quien la creó: 404 |
| Editar título y meta | quien la creó o el líder | 200 | otro miembro (incluida la persona asignada) → 403 `SOLO_CREADOR_O_LIDER`; ajeno → 404; `proyecto_id` distinto del actual → 422 `TAREA_GRUPAL_NO_SE_MUEVE` |
| Mis tareas activas | persona asignada | incluye sus tareas grupales con su proyecto y equipo | las asignadas a otra persona no aparecen |
| Archivar proyecto con tareas | proyecto con tarea ACTIVA | `PROYECTO_CON_TAREAS_ACTIVAS`, como hoy | — |

</frozen-after-approval>

## Code Map

API (`../productivity-master-api`):
- `db/migrate/` -- `tarea_asignaciones` (`tarea_id` FK, `user_id` FK, `created_at`; índice único en `tarea_id`). `db/schema.rb` solo con las líneas de la migración (el dump reescribe tablas ajenas; revertir el resto).
- `app/models/tarea_asignacion.rb` (nuevo), `tarea.rb` (`has_one :asignacion`, scopes `trabajables_por(user)`: personales propias o asignadas a `user`; y `visibles_para(user)`: las anteriores más las de proyectos de `Proyecto.accesibles_para`), `user.rb` (`tareas_de_trabajo`; `tareas` se queda para crear las personales).
- `app/operations/tareas/datos.rb` -- `proyecto_para!(id)`: personal propio o de un equipo del que es miembro (`Proyecto.accesibles_para`); `crear.rb`: con proyecto de equipo, `asignado_id` opcional validado contra `EquipoMiembro`, sin jornada, crea la asignación en la misma transacción.
- Sustituir `@user.tareas` por `@user.tareas_de_trabajo` (con 404 de siempre) en `editar.rb:37` (más el permiso creador-o-líder y el rechazo de mover), `incorporar.rb:18,24`, `compromisos/destino.rb:18`, `cierre_con_resoluciones.rb:16`, `queries/tareas_activas.rb:14`; revisar `compromisos/*` y `avances/*` por si leen la tarea por otra vía.
- `app/operations/tareas/asignar.rb` (nuevo) + `tareas_controller#asignacion` y ruta `POST tareas/:id/asignacion` (`user_id`, `lock_version`); bloquea la tarea y comprueba compromisos y avances bajo el bloqueo (AD-10).
- `app/queries/tarea_json.rb` -- suma `asignado` (id, email) y `creada_por_id`; `tablero.rb` y `tareas_activas.rb` precargan asignación y usuario (sin N+1). `app/domain/errores.rb` -- códigos nuevos de la matriz.
- `spec/` -- request y operación por endpoint con líder, miembro, asignado y ajeno; carrera Asignar contra Incorporar con dos conexiones; `sin_n_mas_uno_spec` con tareas grupales; contrato rswag y `swagger/v1/openapi.yaml` regenerado.

Web (`../productivity-master-web`):
- `npm run api:sync`; `src/api/endpoints.ts` (`asignacion`, `asignado_id` al crear); `src/stores/tareas.ts` y `proyectos.ts`.
- Tablero del proyecto grupal en `src/views/ProyectosView.vue`: crear tarea con selector de persona («Sin asignar» incluido), etiqueta de la persona en cada tarjeta, «Asignar» para miembros mientras no haya trabajo; `NuevaTarea.vue` y `EditarTarea.vue` solo para quien puede (creador, líder). Confirmar de dónde salen los miembros del equipo (`equipos.ts`) y el id de la sesión.
- `HoyView.vue`/lista de tareas: las asignadas aparecen con su proyecto y equipo y se incorporan igual que una propia.
- `src/__tests__/` y `e2e/tareas-equipo.spec.ts` -- líder crea y asigna, la persona la incorpora y la trabaja, un tercero no la ve; citan R3, R4 y R6.

## Tasks & Acceptance

**Execution:**
- [ ] API: migración, modelos y scopes `trabajables_por` / `visibles_para` -- base del acceso por asignación
- [ ] API: `Crear` con proyecto de equipo y `Asignar`, y sus specs -- R3 y R4
- [ ] API: cambiar los siete puntos de `@user.tareas` al ámbito de trabajo y `Editar` con permisos, y sus specs -- la persona asignada trabaja, nadie más
- [ ] API: JSON, controller, ruta, errores, N+1, carrera y contrato -- exposición y AD-8
- [ ] Web: `api:sync`, endpoints, stores y tablero grupal (crear, asignar, ver) -- R3 y R4
- [ ] Web: Vitest y e2e con tres usuarios -- R3, R4 y R6 citados en sus pruebas

**Acceptance Criteria:**
- Given un miembro del equipo, when crea «Empacar cocina» en un proyecto del equipo y la asigna a otra persona, then ven la tarea en el tablero con esa persona.
- Given la persona asignada, when abre Hoy, then puede incorporar la tarea a su jornada, avanzarla y finalizarla como una propia.
- Given una tarea con compromisos o avances, when alguien la reasigna, then `TAREA_CON_TRABAJO` y nada cambia.
- Given un usuario ajeno al equipo, when pide la tarea, el tablero o asignarla, then 404.
- Given quien creó la tarea sin estar asignado, when intenta incorporarla o finalizarla, then 404.

## Verification

**Commands:**
- `bin/docker-test` (api) -- expected: RSpec verde, contrato versionado igual al generado
- `docker compose run --rm e2e --project=chromium --workers=2` (web) -- expected: e2e verde
- `npm run type-check && npm run lint && npx vitest run` (web) -- expected: sin errores

**Manual checks (if no CLI):**
- Ver el tablero grupal y Hoy en claro, oscuro y 375 px con el contenedor e2e.

## Implementation Notes

Baselines de los otros repos: api `85d31fb`, web `923efbe`. Implementado directo, sin subagente de código. Commits: api `c6ae710` y el de la prueba del resumen; web `970d61a`.

Cambios respecto al plan:
- No eran siete los puntos de `@user.tareas`: además, `Avances::Registrar`, `Avances::Anular`, `Compromisos::{Completar,Cancelar,Reprogramar}`, `Focos::{Iniciar,Detener}` y `Correcciones::Historica` filtraban por `tareas.user_id`. Ahora el dueño de un compromiso es el de su jornada (`jornadas.user_id`) y el de un avance es `avances.user_id`; para tareas individuales es lo mismo.
- `Resumen` (por proyecto) leía solo `@user.proyectos`: con trabajo en un proyecto de equipo habría fallado; ahora usa `Proyecto.accesibles_para` y los roles. Spec de request lo cubre.
- `EquipoJson` suma `user_id` a cada miembro (aditivo) para poder asignar por id.
- Con proyecto de equipo, el API exige `planificar_hoy: false` explícito (el valor por defecto es true y daría `TAREA_GRUPAL_SIN_JORNADA`); la web lo envía.
- Web: el tablero del proyecto de equipo crea, asigna y edita; `TareasView` oculta «Editar» en una tarea de equipo que no creó la persona.
- No hay forma de desasignar (Never); asignar exige una persona.

Verificación: RSpec 711 verdes (incluida la carrera Asignar contra Incorporar con dos conexiones y `sin_n_mas_uno_spec` con tareas de equipo), rubocop limpio, Vitest 227, type-check y lint limpios, e2e completo (44) verde con `tareas-equipo.spec.ts`. Revisión visual (tablero de equipo en claro a 375 px y en oscuro a 1100 px) con el contenedor e2e.

## Plan Change Log

## Review Triage Log

Revisión del diff hecha en línea, sin subagente de revisión (la sesión no tenía permiso para lanzar uno).

| Hallazgo | Veredicto | Evidencia |
|----------|-----------|-----------|
| `cambia_proyecto &&= ...` en `Editar` no llamaba al permiso cuando no se enviaba proyecto | high, corregido | lo detectó la spec «solo quien la creó o el líder edita»; ahora se llama siempre |
| `NOT IN` con `proyecto_id` nulo habría sacado las tareas sin proyecto de `trabajables_por` | high, corregido | reescrito con `IS NULL OR NOT IN`; cubierto por la suite existente de tareas individuales |
| Operaciones de compromisos, avances y foco filtraban por `tareas.user_id` | high, corregido | la persona asignada no podía registrar avances; ahora por jornada |
| `Resumen` fallaba con un proyecto de equipo en `por_proyecto` | medium, corregido | spec de request con avance de la persona asignada |
| Una reasignación y una incorporación simultáneas | medium, cubierto | `asignar_carrera_spec.rb`; `Asignar` solo bloquea la tarea, sin orden cruzado con la jornada |
| Una tarea con trabajo de B queda de B aunque deje el equipo | low, diferido | no hay baja de miembros en la épica |

