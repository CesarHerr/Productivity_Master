---
title: 'Resumen por proyecto'
type: 'feature'
ticket: '5'
created: '2026-12-11'
status: 'built'
baseline_revision: '933b331'
route: 'full'
route_source: 'auto'
risk: 'low'
review: 'quick'
review_source: 'auto'
lenses_ran: ['self']
review_loop_iteration: 0
context: []
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** El resumen suma todo junto; la persona no sabe cuánto planificó ni cuánto trabajó en cada proyecto (épica 9, R4).

**Approach:** `GET /resumen` añade `planificado` (total del período) y `por_proyecto`: una fila por proyecto con actividad y una para las tareas individuales, cada una con `planificado` y `registrado` en la forma de `Totales`. Las filas suman el total. La web las muestra en una sección «Por proyecto».

## Boundaries & Constraints

**Always:**
- Registrado = avances vigentes por `fecha_ejecucion` en el período (lo que ya suma `totales`); planificado = `planificado_*` de los compromisos de las jornadas del período en estado `PENDIENTE` o `COMPLETADO` (un `REPROGRAMADO` continúa en otro compromiso y un `CANCELADO` no se hará, así nada se cuenta dos veces).
- Cada fila agrupa por el proyecto de la tarea; `proyecto: null` son las tareas individuales. Solo hay fila con planificado o registrado distinto de cero; un proyecto archivado aparece si tuvo actividad.
- Suma de `por_proyecto[].registrado` = `totales`; suma de `por_proyecto[].planificado` = `planificado` (minutos y cada unidad). Cantidades de unidades distintas no se mezclan.
- Todo se calcula en lectura (AD-4), solo del usuario; sin porcentajes.

**Never:** columnas o tablas nuevas, filtrar el resumen por un proyecto, comparar planificado con registrado en porcentaje, resumen por día dentro de cada proyecto, miembros ajenos.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Dos proyectos e individual | avances y compromisos planificados en cada uno | una fila por proyecto y una `proyecto: null`; la suma iguala el total | — |
| Sin actividad | período sin planificado ni registrado | `por_proyecto: []`, `planificado` en cero | — |
| Avance anulado | su único avance está anulado | no suma en su fila | — |
| Compromiso cancelado o reprogramado | con `planificado_*` | no suma como planificado | — |
| Fuera del período | avance o compromiso de otra semana | no aparece | — |
| Proyecto archivado | con actividad en el período | su fila aparece, `archivado: true` | — |
| Otro usuario | proyectos y tareas ajenos | no aparecen | — |
| Unidades distintas | km y páginas en un proyecto | una cantidad por unidad, sin mezclar | — |

</frozen-after-approval>

## Code Map

API (`/home/cherrego/proyectos/Octatech/productivity-master-api`):
- `app/queries/resumen.rb` -- añade `planificado` y `por_proyecto` a la respuesta; reutiliza `rango`/`dias`.
- `app/queries/avances_vigentes.rb` -- `sin_anular` (privado) y `totales`: nuevo `por_proyecto(user, fechas)` junto a ellos, para que el criterio de avance vigente siga en un solo lugar (AD-4).
- `app/queries/proyecto_json.rb` -- se reutiliza para la fila.
- `spec/requests/api/v1/resumen_spec.rb`, `spec/swagger_helper.rb` (`Resumen`) -- pruebas citando R4; regenerar `swagger/v1/openapi.yaml`.

Web (`/home/cherrego/proyectos/Octatech/productivity-master-web`):
- `npm run api:sync` -- `src/api/openapi.yaml`, `schema.d.ts`.
- `src/api/progreso.ts` -- `textoTotales` ya da el texto de cada cifra; se reutiliza.
- `src/components/ResumenPorProyecto.vue` (nuevo), `src/views/ResumenView.vue` -- sección «Por proyecto» con tabla (Proyecto, Planificado, Registrado), cifras en palabras.
- `src/__tests__/ResumenPorProyecto.spec.ts`, `e2e/proyectos.spec.ts` -- pruebas.

## Tasks & Acceptance

**Execution:**
- [ ] API `AvancesVigentes.por_proyecto`, `Resumen` -- agrupar registrado y planificado por proyecto.
- [ ] API `spec/` y `swagger_helper.rb` -- matriz completa citando R4; regenerar `openapi.yaml`.
- [ ] Web `ResumenPorProyecto.vue`, `ResumenView.vue` -- sección en claro y oscuro (Hallmark vigente).
- [ ] Web Vitest y e2e -- el resumen de la semana separa lo de un proyecto y lo individual.

**Acceptance Criteria:**
- Given una tarea en un proyecto y otra individual, ambas con compromiso planificado y trabajo registrado esta semana, when la persona abre el resumen de la semana, then ve una fila por cada una con su planificado y su registrado, y las filas suman lo mismo que las cifras generales.

## Implementation Notes

- API: `AvancesVigentes.por_proyecto` (registrado) y `Resumen#por_proyecto` (planificado y filas); `swagger_helper` usa `allOf` + `nullable` para `proyecto`, porque un `$ref` con `nullable` se ignora. 629 pruebas y rubocop verdes.
- Web: `ResumenPorProyecto.vue` bajo las cifras, antes de «Por día». Vitest 213 verdes, type-check y lint limpios; e2e de proyectos y resumen en chromium verdes.
- El plan no se detuvo en el checkpoint de aprobación (el usuario pidió «sigue con la 9.5»). El criterio de planificado (excluye `CANCELADO` y `REPROGRAMADO`) es decisión de diseño de esta historia, ver Design Notes.
- Revisión visual hecha el 2026-12-11 (Playwright en Docker, respuesta simulada): claro, oscuro y móvil de 375 px sin desbordes ni problemas de lectura.

## Design Notes

El planificado excluye `CANCELADO` y `REPROGRAMADO` por decisión de diseño de esta historia (el épico no lo fija); es un solo filtro en `Resumen` si el PO prefiere otro criterio.

## Verification

**Commands:**
- API: `bundle exec rspec` y `bundle exec rubocop` -- expected: verde.
- Web: `npm run type-check`, `npm run lint`, `npm run test:unit` -- expected: verde; e2e en Docker (chromium).
