---
title: 'Zona horaria: selección explícita y cambio con jornada abierta'
type: 'feature'
ticket: '2'
created: '2026-12-05'
status: 'built'
baseline_revision: 'api 50c3865af3961980ccbe5768bb92aa4d7a4f170a; web f401dd27ae7aff559fa66eb05bf914564680f911'
route: 'full'
route_source: 'auto'
risk: 'low'
review: 'quick'
review_source: 'pinned'
lenses_ran: ['quick']
review_loop_iteration: 0
context: []
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** Cuando el navegador no informa zona y no hay una última zona válida, la vista de hoy solo muestra un aviso: no hay forma de elegir zona, así que no se puede abrir la jornada. El cambio de zona con jornada abierta ya funciona en el servidor, pero no está probado ni es visible en la web.

**Approach:** Publicar en el contrato la selección de zona (`PUT /api/v1/preferencias/zona`, ya existente), añadir en la web un selector de zona IANA que aparece cuando `zona_requerida` es verdadero, y cubrir con specs las reglas de cambio de zona (CA-DEC68-05 a 10, 21, 22, 24, 25, 27, 28).

## Boundaries & Constraints

**Always:** solo `Calendario` decide "hoy" (AD-5); la web no calcula fechas ni zonas efectivas (AD-1); errores por `code` (AD-9); tipos de la web generados con `npm run api:sync` (AD-8); specs citan el ID del criterio.

**Never:** zona por defecto inventada (CA-DEC68-24); que elegir zona abra la jornada (CA-DEC68-28); reasignar fecha o zona de jornadas abiertas o históricas; listar jornadas anteriores abiertas (historia 1.3).

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Sin zona alguna | sin `X-Time-Zone` válido, sin preferencia | `GET /hoy` → `zona_requerida: true`; web muestra selector, no botón Abrir | — |
| Elegir zona | `PUT /preferencias/zona {zona_horaria: "Asia/Tokyo"}` | 200, preferencia guardada, ninguna jornada creada; hoy se recarga con esa zona | — |
| Zona elegida inválida | `zona_horaria: "Nada/Nada"` | 422 `ZONA_INVALIDA`, preferencia sin cambios | web muestra mensaje por código |
| Cambio de zona, mismo día local | jornada ABIERTA en zona A; request con zona B | jornada sigue ABIERTA con fecha y zona A; `hoy.zona` = B; se puede cerrar | — |
| Cambio de zona, otro día local | jornada ABIERTA el día D en A; con B "hoy" es D+1 | `GET /hoy` da D+1 SIN_ABRIR; jornada D intacta (ABIERTA, zona A); abrir D+1 guarda zona B | — |
| Zona inválida con preferencia | `X-Time-Zone: Nada/Nada`, preferencia A | se usa A; la preferencia no cambia | — |

</frozen-after-approval>

## Code Map

API (`~/proyectos/Octatech/productivity-master-api`):
- `app/domain/calendario.rb` -- resuelve zona efectiva y `hoy`; ya cumple CA-DEC68-23/24. No cambiar.
- `app/controllers/concerns/zona_horaria.rb` -- adopta zona válida distinta en cada request (CA-DEC68-20). No cambiar.
- `app/operations/preferencias/adoptar_zona.rb` -- guarda la zona; `build_preferencia` + `update!` puede chocar con el índice único en requests concurrentes.
- `app/controllers/api/v1/preferencias_controller.rb`, `config/routes.rb` -- `PUT /api/v1/preferencias/zona` existe pero no tiene spec ni está en el contrato.
- `app/operations/jornadas/{abrir,cerrar}.rb` -- abrir guarda `zona` del calendario; cerrar no toca fecha ni zona. Reutilizar.
- `spec/swagger_helper.rb` -- esquemas compartidos; `spec/support/sesion_helpers.rb` -- `iniciar_sesion`, `abrir_jornada`.
- `spec/requests/api/v1/jornadas_spec.rb` -- patrón rswag a seguir; `spec/domain/calendario_spec.rb` -- patrón con `travel_to`.

Web (`~/proyectos/Octatech/productivity-master-web`):
- `src/api/endpoints.ts` -- añadir `preferenciasApi`; `src/api/mensajes.ts` -- mensajes por código.
- `src/stores/hoy.ts` -- store de hoy; `src/views/HoyView.vue` -- hoy muestra aviso cuando `zona_requerida`.
- `src/__tests__/App.spec.ts` -- patrón de pruebas con `fetch` simulado.

## Tasks & Acceptance

**Execution:**
- [ ] `api: app/operations/preferencias/adoptar_zona.rb` -- obtener la preferencia con `PreferenciaUsuario.create_or_find_by!(user:)` -- evita 500 por carrera en el índice único.
- [ ] `api: spec/requests/api/v1/preferencias_spec.rb` -- spec rswag de `PUT /preferencias/zona`: 200 (CA-DEC68-24/28, sin jornadas creadas) y 422 `ZONA_INVALIDA` -- publica el endpoint en el contrato.
- [ ] `api: spec/requests/api/v1/cambio_zona_spec.rb` -- escenarios de cambio de zona de la matriz con `travel_to` (CA-DEC68-05 a 10, 21, 22, 25) -- prueba que nada se reasigna.
- [ ] `api: spec/domain/calendario_spec.rb` -- caso de zona inválida con preferencia que no altera la preferencia (CA-DEC68-23/25).
- [ ] `api: swagger/v1/openapi.yaml` -- regenerar con `bin/rails rswag:specs:swaggerize`.
- [ ] `web: src/api/openapi.yaml`, `src/api/schema.d.ts` -- `npm run api:sync`.
- [ ] `web: src/api/endpoints.ts`, `src/api/mensajes.ts` -- `preferenciasApi.elegirZona(zona)`; mensaje para `ZONA_INVALIDA`.
- [ ] `web: src/stores/hoy.ts` -- acción `elegirZona(zona)` que llama a la API y recarga hoy.
- [ ] `web: src/components/SelectorZona.vue` (nuevo) + `src/views/HoyView.vue` -- selector con zonas de `Intl.supportedValuesOf('timeZone')` y botón "Usar esta zona", mostrado cuando `zona_requerida`; si la jornada mostrada tiene zona distinta de `hoy.zona`, mostrar "abierta en <zona>"; recargar hoy cuando la pestaña vuelve a estar visible.
- [ ] `web: src/__tests__/HoyView.spec.ts` (nuevo) -- con `fetch` simulado: sin zona se ve el selector y no "Abrir jornada"; elegir envía el PUT y luego aparece "Abrir jornada"; error `ZONA_INVALIDA` se muestra.

**Acceptance Criteria:**
- Given que el navegador no informa zona y no hay preferencia, when la persona abre la web, then ve el selector y no puede abrir la jornada hasta elegir una zona.
- Given que la persona elige una zona, when vuelve la vista de hoy, then la jornada sigue SIN_ABRIR y aparece "Abrir jornada".
- Given una jornada abierta en una zona A, when la web se usa con zona B el mismo día local, then la vista muestra la jornada con su zona A y el cierre funciona.

## Implementation Notes

- Implementado directamente en esta sesión, sin subagente de implementación.
- `Calendario` y `ZonaHoraria` no cambiaron: ya cumplían CA-DEC68-20/23/24 desde la historia 1.1.
- `SelectorZona.vue` lee `Intl.supportedValuesOf` mediante un tipo local, porque la `lib` de TS no incluye ES2022. Si el navegador no lo soporta, la lista queda vacía y el campo acepta texto libre.
- `PreferenciasController` usa `params[:zona_horaria]`: si falta la zona, responde 422 `ZONA_INVALIDA` según AD-9, en lugar de un 400 en HTML.
- El caso de zona inválida con preferencia se prueba en dos lugares: el dominio (`calendario_spec`) y una request spec (`cambio_zona_spec`).

## Plan Change Log

## Review Triage Log

Pase 1 (lente quick): 6 hallazgos. Ninguno falso; 0 high, 2 medium, 4 low. Los seis se corrigen como parches y no se difiere ninguno.

| Hallazgo | Veredicto | Ruta | Evidencia / acción |
|---|---|---|---|
| Falta el caso de dominio en `calendario_spec.rb` | low | patch | Se añadió el caso CA-DEC68-23/25 al spec de dominio. |
| `params.require` da un 400 en HTML sin el formato de error (AD-9) | medium | patch | Reproducido por el revisor. Ahora se usa `params[:zona_horaria]` y hay spec del 422 `ZONA_INVALIDA`. |
| El contrato del PUT no declara `X-Time-Zone` | low | patch | `preparar_calendario` lee la cabecera en todas las requests. Parámetro añadido y contrato regenerado. |
| `create_or_find_by!` hace un INSERT fallido en cada adopción | medium | patch | El método siempre intenta el INSERT primero. Ahora se usa `@user.preferencia ||` antes. |
| Un test web no cita el ID del criterio | low | patch | Renombrado a CA-DEC68-24. |
| Al volver a la pestaña se borra el error y se puede perder la recarga | low | patch | Ahora es una recarga silenciosa que no toca `error` ni depende de `ocupado`. Test añadido. |

## Design Notes

El caso "otro día local" deja la jornada anterior abierta fuera de la vista de hoy; la historia 1.3 la lista y permite cerrarla. Aquí solo se prueba en la API que queda intacta.

## Verification

**Commands:**
- `cd ../productivity-master-api && bundle exec rspec && bin/rails rswag:specs:swaggerize && git diff --exit-code swagger/` -- expected: verde y contrato regenerado commiteado.
- `cd ../productivity-master-api && bin/rubocop` -- expected: sin ofensas.
- `cd ../productivity-master-web && npm run api:check && npx vitest run && npm run type-check && npm run lint` -- expected: todo verde.
