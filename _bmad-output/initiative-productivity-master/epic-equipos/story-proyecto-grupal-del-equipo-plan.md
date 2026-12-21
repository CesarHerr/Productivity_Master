---
title: 'Proyecto grupal del equipo'
type: 'feature'
ticket: '2'
created: '2026-12-13'
status: 'in-review'
baseline_revision: 'c63ce2d'
route: 'full'
route_source: 'auto'
risk: 'high'
review: 'quick'
review_source: 'pinned'
context:
  - '{project-root}/_bmad-output/initiative-productivity-master/epic-equipos/epic-equipos.md'
  - '{project-root}/_bmad-output/initiative-productivity-master/architecture-entrega-1/architecture-entrega-1.md'
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** un equipo existe (10.1) pero no tiene nada que seguir: hoy un proyecto es siempre de una sola persona (R2 y R6 de la épica 10).

**Approach:** corte vertical API + web. Un proyecto puede ser personal o de un equipo (`proyectos.equipo_id`, nulo si es personal). Lo crea el líder del equipo; lo ven todos los miembros; solo el líder lo renombra o archiva. El rol sale del equipo, sin escribir `proyecto_miembros`. El acceso pasa de «mis proyectos» a «mis proyectos personales más los de mis equipos». Aún sin tareas grupales (10.3): el tablero de un proyecto grupal se ve vacío.

## Boundaries & Constraints

**Always:** el acceso es por membresía, nunca `Proyecto.find(id)` suelto: un proyecto de un equipo ajeno o un id inexistente responde 404 (AD-7, R6). El rol es el del equipo: líder administra, miembro solo ve. Una operación por caso de uso, en una transacción (AD-2). Errores con código estable (AD-9) y contrato aditivo por rswag (AD-8). El nombre es único por equipo, sin distinguir mayúsculas, decidido por el índice. Las tareas individuales siguen usando solo proyectos personales propios. Ningún endpoint de lectura con N+1 (`sin_n_mas_uno_spec`).

**Never:** tareas de proyectos grupales ni asignaciones (10.3 y 10.4); avance o justificaciones del equipo (10.5); escribir `proyecto_miembros` para proyectos grupales; mover un proyecto entre personal y equipo; borrar proyectos; que una tarea individual caiga en un proyecto grupal.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Crear proyecto de equipo | líder, `equipo_id`, nombre válido | 201; proyecto con `equipo` y `rol: lider` | nombre vacío o largo → códigos de proyecto existentes; repetido en el equipo → `PROYECTO_DUPLICADO` |
| Crear sin ser líder | miembro del equipo | nada se crea | 403 `SOLO_LIDER` |
| Crear en equipo ajeno | no miembro, o id inexistente | nada se crea | 404 `NO_ENCONTRADO` |
| Listar | miembro o líder | personales propios y de sus equipos, cada uno con `equipo` (o nulo) y `rol` | — |
| Listar como ajeno | no miembro | no aparece ningún proyecto del equipo | — |
| Ver tablero | miembro, líder | tablero del proyecto del equipo (sin tareas todavía) | ajeno o id inexistente → 404 |
| Renombrar / archivar | líder | 200 | miembro → 403 `SOLO_LIDER`; ajeno → 404; archivado → `PROYECTO_ARCHIVADO` |
| Tarea individual en proyecto grupal | `proyecto_id` de un proyecto de equipo | no se crea ni se mueve | 404, como cualquier proyecto no propio |
| Mismo nombre personal y de equipo | la misma persona | ambos permitidos | — |

</frozen-after-approval>

## Code Map

API (`../productivity-master-api`):
- `db/migrate/` -- `proyectos.equipo_id` (FK, nulo); el índice único de nombre pasa a dos parciales: `(user_id, lower(nombre))` donde `equipo_id IS NULL` y `(equipo_id, lower(nombre))` donde no es nulo. `db/schema.rb` solo con las líneas de la migración (el dump reescribe tablas ajenas; revertir).
- `app/models/proyecto.rb` -- `belongs_to :equipo, optional: true`, scopes `personales` y `accesibles_para(user)`; `user.rb` usa `proyectos` solo como personales (`-> { where(equipo_id: nil) }`) para que `proyecto_propio!`, `Resumen` y la edición de tareas no vean los grupales.
- `app/operations/proyectos/crear.rb` -- acepta `equipo_id` opcional; con él, exige líder (`SOLO_LIDER`, 404 si no es miembro). `renombrar.rb` y `archivar.rb` buscan en `accesibles_para` y exigen líder si es de equipo.
- `app/queries/proyecto_json.rb` -- suma `equipo` (id, nombre) y `rol`; `tablero.rb` y `ProyectosController#index` usan `accesibles_para` con `includes(:equipo)` y el rol precargado (sin N+1).
- `spec/` -- request specs de líder, miembro y ajeno por endpoint, spec de operación de la carrera de nombre, `sin_n_mas_uno_spec` con proyectos de equipo, contrato rswag; `swagger/v1/openapi.yaml` regenerado.

Web (`../productivity-master-web`):
- `src/api/openapi.yaml` y `schema.d.ts` con `npm run api:sync`; `src/api/endpoints.ts` acepta `equipo_id` al crear.
- `src/stores/proyectos.ts`, `src/views/ProyectosView.vue` -- selector «Personal / equipo» (solo equipos donde es líder), etiqueta del equipo, renombrar y archivar solo si `rol` es líder. `ProyectoView`/tablero muestra el equipo.
- `src/__tests__/ProyectosView.spec.ts`, `e2e/proyectos-equipo.spec.ts` -- líder crea, miembro lo ve sin poder administrar, tercero no lo ve.

## Tasks & Acceptance

**Execution:**
- [ ] API: migración, modelo, scopes y `User#proyectos` personal -- base del acceso por membresía
- [ ] API: `Crear`, `Renombrar`, `Archivar` y `Tablero` con rol del equipo, y sus specs -- reglas de R2
- [ ] API: JSON, controller, specs de request, N+1 y contrato -- exposición y AD-8
- [ ] Web: `api:sync`, endpoints, store y vista -- crear y ver proyectos de equipo
- [ ] Web: Vitest y e2e con tres usuarios -- R2 y R6 citados en sus pruebas

**Acceptance Criteria:**
- Given un líder con equipo, when crea «Mudanza» en el equipo, then ve el proyecto con la etiqueta del equipo.
- Given un miembro del equipo, when abre Proyectos, then ve «Mudanza», su tablero, y no puede renombrarlo ni archivarlo.
- Given un usuario ajeno al equipo, when pide la lista o el tablero por id, then no aparece y responde 404.
- Given un proyecto de equipo, when alguien crea una tarea individual con su id, then 404.

## Verification

**Commands:**
- `bin/docker-test` (api) -- expected: RSpec verde, contrato versionado igual al generado
- `docker compose run --rm e2e --project=chromium --workers=2` (web) -- expected: e2e verde
- `npm run type-check && npm run lint && npx vitest run` (web) -- expected: sin errores

**Manual checks (if no CLI):**
- Ver `/proyectos` en claro, oscuro y 375 px con Playwright MCP.

## Implementation Notes

Baselines de los otros repos: api `44cd05d`, web `82a823f`. Implementado directo, sin subagente de código. Commits: api `85d31fb`.

Cambios respecto al plan: `ProyectoJson.call` recibe `roles` (un hash `equipo_id => rol` leído una vez) para no hacer una consulta por proyecto; los selectores de proyecto de las tareas usan `proyectos.paraTareas` (solo personales); `PROYECTO_DUPLICADO` dice «Ya existe un proyecto con ese nombre.» porque ahora también puede ser del equipo.

Verificación: RSpec 673 verdes, rubocop limpio, Vitest 221, type-check y lint limpios, e2e completo (43) verde con `proyectos-equipo.spec.ts`. Revisión visual hecha (claro, oscuro, 1100 y 375 px, líder y miembro) con el contenedor e2e, porque el navegador del MCP no está instalado: a 375 px el selector aplastaba el campo del nombre; el formulario se apila en pantallas estrechas (web `923efbe`).

## Plan Change Log

## Review Triage Log
