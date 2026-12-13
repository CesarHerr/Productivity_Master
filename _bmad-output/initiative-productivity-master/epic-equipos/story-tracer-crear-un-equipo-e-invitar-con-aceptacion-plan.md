---
title: 'Tracer: crear un equipo e invitar con aceptación'
type: 'feature'
ticket: '1'
created: '2026-12-11'
status: 'built'
baseline_revision: 'b611bb33562f7e507b73438e05279319e803acce'
route: 'full'
route_source: 'auto'
risk: 'high'
review: 'quick'
review_source: 'pinned'
lenses_ran: [quick]
review_loop_iteration: 0
context:
  - '{project-root}/_bmad-output/initiative-productivity-master/epic-equipos/epic-equipos.md'
  - '{project-root}/_bmad-output/initiative-productivity-master/architecture-entrega-1/architecture-entrega-1.md'
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** hoy cada persona trabaja sola: no existe el equipo, ni forma de que un líder junte a otras personas registradas (R1 de la épica 10).

**Approach:** corte vertical API + web. Entidad `equipo` con miembros y rol, e invitación por email a un usuario registrado, que la acepta o la rechaza. Quien crea el equipo queda como líder. Sin proyectos ni tareas todavía (10.2).

## Boundaries & Constraints

**Always:** el acceso a un equipo es por membresía (`Current.user.equipos`), nunca `Equipo.find(id)` suelto; un equipo ajeno o una invitación de otra persona responde 404 (AD-7, R6). Una operación por caso de uso, en una transacción (AD-2). Errores con código estable en `Errores` (AD-9) y contrato por rswag, aditivo (AD-8). Solo el líder invita. Aceptar es atómico: la invitación se bloquea y la unicidad de miembro la decide el índice. El email se normaliza igual que en el registro.

**Never:** proyectos grupales, tareas o asignaciones (10.2 a 10.4); enviar emails; salir del equipo, expulsar, revocar invitaciones, renombrar o borrar equipos, ceder el liderazgo; un rol global de líder; tocar `proyecto_miembros` ni el aislamiento de tareas (10.2).

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Crear equipo | nombre «Casa» (1 a 80, recortado) | 201; el creador es miembro con rol `lider` | vacío → `EQUIPO_NOMBRE_REQUERIDO`; >80 → `EQUIPO_NOMBRE_INVALIDO` |
| Invitar | líder, email de un usuario registrado | 201; invitación `PENDIENTE` | email sin cuenta → `EMAIL_NO_REGISTRADO`; a sí mismo → `INVITACION_A_UNO_MISMO`; ya miembro → `YA_ES_MIEMBRO`; ya pendiente → `INVITACION_DUPLICADA` |
| Invitar sin ser líder | miembro del equipo | no se crea nada | 403 `SOLO_LIDER` |
| Invitar a equipo ajeno | no miembro, o id inexistente | no se crea nada | 404 `NO_ENCONTRADO` |
| Aceptar | la persona invitada, `PENDIENTE` | 200; pasa a `ACEPTADA` y es miembro con rol `miembro`; ve el equipo | otra persona o id ajeno → 404; ya resuelta → `INVITACION_NO_PENDIENTE` |
| Rechazar | la persona invitada, `PENDIENTE` | 200; `RECHAZADA`, no es miembro; el líder puede volver a invitar | igual que aceptar |
| Dos aceptaciones a la vez | misma invitación | una gana; un solo miembro | la otra → `INVITACION_NO_PENDIENTE` |

</frozen-after-approval>

## Code Map

API (`../productivity-master-api`):
- `db/migrate/` -- nueva migración `equipos`, `equipo_miembros` (único [equipo, user], `rol IN ('lider','miembro')`), `equipo_invitaciones` (invitado, invitado_por, `estado` con check; único parcial [equipo, invitado] donde `PENDIENTE`). Modelo: `20261211200000_create_proyectos.rb`; `db/schema.rb` solo con las líneas de la migración.
- `app/models/` -- `equipo.rb`, `equipo_miembro.rb`, `equipo_invitacion.rb`; `user.rb` suma `equipo_miembros` y `has_many :equipos, through:`. Modelo: `proyecto.rb`, `proyecto_miembro.rb`.
- `app/operations/equipos/` -- `crear.rb`, `invitar.rb`, `aceptar_invitacion.rb`, `rechazar_invitacion.rb`. Modelo: `operations/proyectos/crear.rb` (transacción, `RecordNotUnique`, `Datos`); email como `usuarios/registrar.rb#email!`; bloqueo como `proyectos/archivar.rb`.
- `app/domain/errores.rb` -- códigos nuevos; el 403 va en «Other statuses».
- `app/queries/equipo_json.rb`, `invitacion_json.rb` -- el equipo con su rol, miembros (email, rol) y, solo al líder, sus invitaciones pendientes.
- `app/controllers/api/v1/equipos_controller.rb`, `invitaciones_controller.rb`; `config/routes.rb`: `GET/POST /equipos`, `POST /equipos/:id/invitaciones`, `GET /invitaciones` (las pendientes propias), `POST /invitaciones/:id/aceptacion`, `.../rechazo`.
- `config/initializers/e2e.rb` -- `limpiar!` borra las tres tablas nuevas a mano, antes de `User`.
- `spec/swagger_helper.rb` -- esquemas `Equipo`, `Invitacion`; `spec/requests/api/v1/equipos_spec.rb`, `invitaciones_spec.rb`, `spec/operations/equipos/aceptar_carrera_spec.rb` (modelo: `proyectos/archivar_carrera_spec.rb`); `swagger/v1/openapi.yaml` regenerado.

Web (`../productivity-master-web`):
- `src/api/openapi.yaml` y `schema.d.ts` -- con `npm run api:sync`, nunca a mano; `src/api/endpoints.ts` suma `equiposApi`.
- `src/api/mensajes.ts` -- textos de los códigos nuevos (el 403 incluido).
- `src/stores/equipos.ts` -- modelo: `stores/proyectos.ts`.
- `src/views/EquiposView.vue`, ruta `equipos` en `src/router/index.ts`, enlace «Equipos» en `BarraApp.vue`. Reusa clases de `ProyectosView.vue`; sin estilos nuevos salvo necesidad.
- `src/__tests__/EquiposView.spec.ts`, `e2e/equipos.spec.ts` (dos usuarios; el segundo con `POST /api/v1/e2e/usuarios` y otro contexto del navegador).

## Tasks & Acceptance

**Execution:**
- [ ] API: migración, modelos y `Errores` (con su spec de catálogo si lo hay) -- base de datos y códigos
- [ ] API: las cuatro operaciones y sus specs de operación, con la carrera de aceptar -- reglas de R1
- [ ] API: queries, controllers, rutas, `limpiar!`, specs de request y contrato -- exposición y AD-8
- [ ] Web: `api:sync`, endpoints, mensajes, store, vista, ruta y enlace -- pantalla de equipos e invitaciones
- [ ] Web: Vitest de la vista y e2e con dos usuarios -- cada R1 citado en sus pruebas
- [ ] Docs: marcar el plan `in-review` al terminar y registrar la historia en `tickets.toml` si el flujo lo pide -- trazabilidad

**Acceptance Criteria:**
- Given una persona sin equipos, when crea «Casa», then la lista muestra el equipo con ella como líder.
- Given un líder, when invita a otra persona registrada y esta acepta con su propia sesión, then ambas ven el equipo y la segunda con rol miembro.
- Given una invitación pendiente de A, when B intenta aceptarla, then 404 y nada cambia.
- Given un usuario ajeno, when pide `GET /equipos`, then no aparece el equipo ni sus miembros.

## Implementation Notes

Baselines de los otros repos: api `b9a1f1259228cdb8474bf831eea9e9da287ed2a1`, web `caca7c12f10d6a0917f52baddd6051c8f9a071a5`. Se implementa directo, sin subagente de código (regla del proyecto).

Por petición del usuario, ningún endpoint de lectura puede tener N+1: `spec/requests/api/v1/sin_n_mas_uno_spec.rb` mide las consultas con 1 y con 4 registros. Encontró un N+1 previo en `GET /hoy` (una precarga por jornada anterior): `CompromisoJson.listas` precarga todas a la vez.

## Plan Change Log

## Review Triage Log

Pase 1 (quick, un revisor). 0 high, 2 medium, 2 low rechazados, 1 false, 1 low.

| Hallazgo | Veredicto | Ruta | Evidencia |
|---|---|---|---|
| `db/schema.rb` reescribe constraints de tablas ajenas | medium | patch | El dump cambió de formato; reviertes hechas, solo quedan las líneas de la migración. |
| `Invitar` validaba el email antes de buscar el equipo | medium | patch | Un no miembro con email inválido recibía 422 en vez de 404; se reordenó y se añadió spec (equipo ajeno, id no numérico, id 0). |
| Faltan specs de operación por operación | low | rechazado | Los request specs cubren cada fila de la matriz y la carrera tiene spec propia; añadirlas duplica pruebas. |
| `recargar()` del store traga el error de recarga | low | rechazado | Es el mismo patrón de `stores/proyectos.ts`; el peor caso es un clic repetido que muestra «ya fue respondida». |
| `tickets.toml` sin actualizar | false | rechazado | El flujo prohíbe escribir en los tickets (`pull` y `mark` son del usuario). |
| N+1 en `GET /equipos` | low | patch (revertido el rechazo) | El usuario pidió cero N+1 en el proyecto: `EquipoJson` ya precarga. |

## Design Notes

- Un email sin cuenta responde `EMAIL_NO_REGISTRADO`: así lo pide la verificación de la historia y revela si un email existe. Se acepta porque el registro es abierto y local; si el producto se publica, se revisa.
- `proyecto_miembros` (épica 9) queda intacto: en 10.2 el rol del proyecto se calcula desde el equipo (decisión de la épica).
- Una invitación `RECHAZADA` no impide invitar de nuevo; solo la `PENDIENTE` es única.

## Verification

**Commands:**
- `bin/docker-test` (api) -- expected: RSpec verde, contrato versionado igual al generado
- `docker compose run --rm e2e --project=chromium --workers=2` (web) -- expected: e2e verde, incluido `equipos.spec.ts`
- `npm run type-check && npm run lint && npx vitest run` (web) -- expected: sin errores

**Manual checks (if no CLI):**
- Ver `/equipos` en claro, oscuro y 375 px con el navegador de Playwright MCP y un usuario desechable.
