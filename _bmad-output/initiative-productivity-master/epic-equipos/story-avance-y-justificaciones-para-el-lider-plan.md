---
title: 'Avance y justificaciones para el líder'
type: 'feature'
ticket: '5'
created: '2026-12-14'
status: 'built'
baseline_revision: 'b3bad44'
route: 'full'
route_source: 'auto'
risk: 'high'
review: 'quick'
review_source: 'pinned'
lenses_ran: []
review_loop_iteration: 0
context:
  - '{project-root}/_bmad-output/initiative-productivity-master/epic-equipos/epic-equipos.md'
  - '{project-root}/_bmad-output/initiative-productivity-master/epic-equipos/story-asignar-a-varias-personas-plan.md'
  - '{project-root}/_bmad-output/initiative-productivity-master/architecture-entrega-1/architecture-entrega-1.md'
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** el líder administra el proyecto grupal pero no sabe qué avanzó cada persona ni por qué cancelaron o reprogramaron; hoy solo ve los totales de la tarea (R5 de la épica 10).

**Approach:** corte vertical API + web. Un endpoint de solo lectura para el líder del equipo (`GET proyectos/:id/avance`) con, por tarea y por persona, el estado de su parte, su avance acumulado, los compromisos por estado y las justificaciones con su categoría. La explicación solo viaja si quien la escribió marcó «compartir con el líder», desmarcado por defecto.

## Decisions (PO, 2026-12-14)

- La marca de compartir va en cada justificación: casilla al cancelar o reprogramar un compromiso, al cancelar su parte de una tarea de equipo y al corregir una justificación. Se guarda con la justificación; corregirla puede cambiar la marca.
- El líder ve solo justificaciones de tareas del proyecto grupal de su equipo: compromisos CANCELADOS o REPROGRAMADOS y la cancelación de la parte de cada persona. Nunca tareas individuales, jornadas ni justificaciones de cierre de jornada.
- Por persona y tarea ve: estado de su parte, minutos y cantidad acumulados (avances vigentes, sin anulados) y el conteo de compromisos por estado. No ve fechas de jornada ni la lista de avances.
- Sin marca, la justificación llega con la categoría y `explicacion: null`; la cancelación de una parte no tiene categoría, llega con `categoria: null`.
- Solo el líder ve el avance: un miembro que no es líder recibe 403 `SOLO_LIDER`; ajeno al equipo o proyecto personal, 404.

## Boundaries & Constraints

**Always:** acceso por membresía y rol, nunca `Proyecto.find(id)` suelto (AD-7, R6). La explicación se omite en el servidor, no en el cliente: sin marca no sale del serializador del líder. Lecturas sin N+1 (precargas), códigos de error estables (AD-9), contrato aditivo por rswag (AD-8). Las operaciones existentes siguen aceptando peticiones sin la marca (equivale a falso).

**Never:** mostrar al líder tareas individuales, jornadas, avances sueltos o explicaciones no compartidas; que el líder o un miembro cambie la marca de otra persona; escribir la marca fuera de la persona dueña de la justificación; cambios retroactivos masivos (lo ya escrito queda sin compartir); borrar justificaciones.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Líder pide el avance | líder, proyecto grupal con dos personas con avances | 200; por tarea y persona estado, acumulados y conteo de compromisos | — |
| Justificación sin compartir | compromiso cancelado, marca falsa | aparece categoría y `explicacion: null` | — |
| Justificación compartida | misma, marca verdadera | aparece categoría y explicación | — |
| Corrección de justificación | persona corrige y cambia la marca | el líder ve la vigente con su marca | marca ausente → falsa |
| Parte cancelada | persona cancela su parte, con o sin marca | `categoria: null`; explicación solo si marca | justificación vacía → error existente |
| Miembro no líder | miembro pide el avance | — | 403 `SOLO_LIDER` |
| Ajeno o proyecto personal | usuario de otro equipo, id suelto o proyecto personal | — | 404 |
| Tareas individuales de un miembro | el miembro tiene tareas sin proyecto | no aparecen | — |
| Anulado | avance anulado | no suma | — |

</frozen-after-approval>

## Code Map

API (`../productivity-master-api`):
- `db/migrate/` -- `compartida_con_lider boolean not null default false` en `compromiso_transiciones` y `tarea_asignaciones`; en las correcciones va en `nuevo` (jsonb). `db/schema.rb` solo con las líneas de la migración.
- `app/operations/compromisos/cancelar.rb`, `reprogramar.rb`, `correcciones/corregir_justificacion.rb`, `tareas/aplicar_resoluciones.rb`, `cierre_con_resoluciones.rb`, `cancelar_definitivamente.rb` -- parámetro `compartir_con_lider` (por defecto falso) que se guarda con la justificación; controladores y `openapi.yaml` lo documentan.
- `app/models/compromiso.rb` -- `justificacion_vigente` incluye `compartida` (la de la última corrección, o la de la transición).
- `app/queries/avance_equipo.rb` (nuevo) -- `AvanceEquipo.new(user:, id:)`: proyecto accesible, equipo, rol de líder; tareas del proyecto con `asignaciones: :user`; conteos de compromisos por estado y persona, acumulados por persona (`AvancesVigentes`), justificaciones del proyecto con la explicación recortada por la marca. Precargas fijas, sin N+1.
- `app/controllers/api/v1/proyectos_controller.rb`, `config/routes.rb` -- `GET proyectos/:id/avance`.
- `app/domain/errores.rb` -- reutiliza `SOLO_LIDER`.
- `spec/` -- query y request con líder, miembro, ajeno y proyecto personal; explicación compartida y privada en las cuatro fuentes (cancelar, reprogramar, corrección, parte cancelada); `sin_n_mas_uno_spec`; contrato rswag y `openapi.yaml`.

Web (`../productivity-master-web`):
- `npm run api:sync`; `src/components/CamposJustificacion.vue` -- casilla «Compartir la explicación con el líder» solo cuando la tarea es de un proyecto de equipo, desmarcada; la usan cancelar, reprogramar, corregir y cancelar mi parte.
- `src/views/AvanceEquipoView.vue` (nueva) y ruta `proyectos/:id/avance`; enlace «Avance del equipo» en `TableroView.vue` solo para el líder. Por tarea y persona: estado, acumulados, compromisos y justificaciones con «Explicación privada» cuando no se compartió.
- `src/__tests__/` y `e2e/avance-lider.spec.ts` -- líder y miembro: el miembro cancela un compromiso sin y con marca, el líder ve la categoría siempre y la explicación solo con marca; el miembro no ve el enlace; ajeno 404. Cita R5 y R6.

## Tasks & Acceptance

**Execution:**
- [ ] API: migración y parámetro `compartir_con_lider` en las operaciones que escriben una justificación -- base de R5
- [ ] API: `AvanceEquipo`, endpoint, errores y specs con líder, miembro y ajeno -- R5, R6
- [ ] API: sin N+1, contrato rswag y `openapi.yaml` -- AD-8
- [ ] Web: `api:sync`, casilla de compartir y vista de avance del líder
- [ ] Web: Vitest y e2e con líder, miembro y ajeno -- R5 y R6 citados

**Acceptance Criteria:**
- Given un miembro que cancela un compromiso sin marcar compartir, when el líder ve el avance, then ve la categoría y no la explicación.
- Given la misma cancelación con la marca, when el líder la ve, then ve la explicación.
- Given dos personas con avances, when el líder ve el avance, then cada persona muestra lo suyo y los avances anulados no suman.
- Given un miembro que no es líder o un usuario ajeno, when pide el avance, then 403 o 404 y no recibe datos.
- Given tareas individuales o jornadas de un miembro, when el líder ve el avance, then no aparecen.

## Implementation Notes

Baselines de los otros repos: api `36e3f50`, web `ef1b815`. Implementado directo, sin subagente. Commits: api `f1c6b61`, `5f2bd3f` y `24ded2d`; web `2e777dd`.

Cambios respecto al plan:
- La marca se guarda en `compromiso_transiciones.compartida_con_lider` y `tarea_asignaciones.compartida_con_lider`; en las correcciones va en `nuevo["compartida"]` solo cuando es verdadera, para no cambiar la forma de lo ya registrado.
- También `CorregirResultado` acepta la marca (escribe una justificación nueva); el plan solo nombraba `CorregirJustificacion`.
- `CompromisoJson` suma `compartida` a `cancelacion` y `reprogramacion` (aditivo) para que corregir parta de la marca vigente; `AvanceEquipo` suma `meta_unidad` para leer la cantidad.
- «Es de equipo» en la web se decide por `tarea.asignados.length > 0`; no hizo falta tocar `TareaJson`.
- En cancelar tarea y finalizar tarea una sola casilla vale para la justificación de la parte y para todas las cancelaciones preparadas.
- Cuando el líder cierra una tarea con cancelación, su justificación queda compartida (es suya).

Commits posteriores a la revisión: api `fabeeae`, web `aea5a2d`.

Verificación: RSpec 753 verdes, rubocop limpio, Vitest 240, type-check y lint limpios, e2e completo (46) verde con `avance-lider.spec.ts`. Revisión visual hecha con el contenedor e2e en claro, oscuro y 375 px (vista del líder y casilla de compartir).

## Plan Change Log

## Review Triage Log

Revisión del diff hecha en línea, sin subagente de revisión.

| Hallazgo | Veredicto | Evidencia |
|----------|-----------|-----------|
| Los specs de correcciones comparaban la forma exacta de `anterior`/`nuevo` | medium, corregido | la marca se guarda solo si es verdadera |
| Corregir una justificación compartida la habría descompartido sin avisar | medium, corregido | `compartida` en el JSON y casilla precargada |
| Etiqueta «Compartir la explicación…» choca con `getByLabel('Explicación')` | low, cubierto | el e2e usa `exact: true` |
| La casilla se partía en dos líneas en escritorio y la etiqueta de estado quedaba sangrada en móvil | low, corregido | revisión visual; casilla a ancho completo de la rejilla y nombre en flex |
| Faltaba probar la casilla de cancelar tarea y el parámetro por HTTP | low, corregido | `CancelarTarea.spec.ts` y `proyectos_avance_spec.rb` |
| Una persona que deja el equipo conserva sus justificaciones visibles | low, diferido a 10.6 | no hay baja de miembros en la épica |

## Design Notes

- El recorte de la explicación vive en `AvanceEquipo`, único serializador del líder; ningún otro endpoint expone justificaciones ajenas, así que no hay otra puerta que cerrar.
- La parte cancelada ya guarda su justificación en `tarea_asignaciones.justificacion` sin categoría (10.4); solo se añade la marca.

## Verification

**Commands:**
- `bin/docker-test` (api) -- expected: RSpec verde, contrato versionado igual al generado
- `docker compose run --rm e2e --project=chromium --workers=2` (web) -- expected: e2e verde
- `npm run type-check && npm run lint && npx vitest run` (web) -- expected: sin errores

**Manual checks (if no CLI):**
- Vista de avance del líder y casilla de compartir en claro, oscuro y 375 px con el contenedor e2e.
