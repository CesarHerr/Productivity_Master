---
title: 'Reabrir la jornada de hoy con justificación'
type: 'feature'
ticket: '4'
created: '2026-12-06'
status: 'built'
baseline_revision: 'api 25aa8cb6cb0f825c9c6aa8ed9b251fc1e87130f5; web 16c66a89897c1106de49f3c98a1b8f85dfe19904'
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

**Problem:** Una vez cerrada, la jornada de hoy no se puede volver a abrir. DEC-61 autoriza reabrirla el mismo día, de forma explícita y con justificación, para registrar más actividad. La transición CERRADA→ABIERTA hoy no existe ni en la API ni en la web.

**Approach:** Nueva operación `Jornadas::Reabrir` y endpoint `POST /jornadas/:fecha/reapertura` con `justificacion` y `lock_version`. Solo acepta la jornada CERRADA cuya fecha es "hoy" según el `Calendario`. Guarda la transición con la justificación en `motivo`. En la tarjeta de hoy, una jornada CERRADA muestra "Reabrir jornada", que despliega un campo de justificación con "Confirmar reapertura" y "Cancelar".

## Boundaries & Constraints

**Always:** solo `Calendario` decide "hoy" (AD-5; la web no compara fechas, AD-1); la regla vive en la operación y la transición se declara en `Transiciones` (AD-2, AD-6); cada acción inserta su fila de transición con su momento real en la misma transacción, y las filas anteriores no se tocan (AD-3, CA-DEC61-05/07); `lock_version` (AD-10); errores por `code` (AD-9); tipos con `npm run api:sync` (AD-8); specs citan el ID del criterio; UI con el sistema visual de 1.6 y revisada con Hallmark.

**Never:** reabrir jornadas de fechas anteriores (CA-DEC68-03); reabrir de forma implícita al hacer otra acción (CA-DEC61-03); exigir categoría o longitud mínima (CA-DEC65-08); limitar el número de reaperturas (el PRD lo deja pendiente); retirar la marca de descanso (CA-DEC61-09 a 14, épica de descanso: por ahora una jornada con `es_descanso` no se reabre); permitir que `Abrir` pase de CERRADA a ABIERTA sin justificación.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Reabrir hoy | hoy CERRADA, `justificacion: "Olvidé un avance"`, `lock_version` vigente | 200; ABIERTA, misma fecha y zona; `cerrada_en: null`; transición CERRADA→ABIERTA con `motivo` y `ocurrido_en` | — |
| Ciclo completo | abrir, cerrar, reabrir, cerrar | cuatro transiciones en orden, cada una con su momento; la reapertura con su justificación (CA-DEC61-08) | — |
| Dos reaperturas | reabrir, cerrar, reabrir con otro texto | dos transiciones CERRADA→ABIERTA, cada una con su propio `motivo` (CA-DEC61-06) | — |
| Sin justificación | `""`, `"   "` o ausente | nada cambia | 422 `JUSTIFICACION_REQUERIDA` |
| Fecha anterior | jornada de ayer CERRADA | nada cambia | 422 `REAPERTURA_FUERA_DE_HOY` |
| No cerrada | hoy SIN_ABRIR o ABIERTA | nada cambia | 422 `JORNADA_NO_REABRIBLE` |
| Descanso | hoy CERRADA con `es_descanso` | nada cambia | 422 `JORNADA_NO_REABRIBLE` |
| Versión vieja | `lock_version` desactualizado | nada cambia | 409 `CONFLICTO_VERSION` |
| Abrir una cerrada | `POST /apertura` sobre hoy CERRADA | nada cambia | 422 `JORNADA_NO_ABRIBLE` (sin cambio) |
| Cancelar en la web | "Reabrir jornada" → escribe → "Cancelar" | no se envía nada; el texto se descarta | — |

## Decisions (PO, 2026-12-06)

- El historial solo se guarda: la API no lo expone y la web no lo muestra. Lo verifican RSpec y la base. Su presentación queda para una historia futura, como deja pendiente el PRD.
- Se mantiene el plan completo (unos 2600 tokens), porque es un solo objetivo que cruza API y web.

</frozen-after-approval>

## Code Map

API (`~/proyectos/Octatech/productivity-master-api`, base `develop` 25aa8cb):
- `app/domain/transiciones.rb` -- `JORNADA`: añadir `"CERRADA" => %w[ABIERTA]`.
- `app/operations/jornadas/abrir.rb` -- hoy usa `jornada_permitida?(estado, "ABIERTA")`; con el mapa nuevo dejaría abrir una CERRADA. Exigir `estado == "SIN_ABRIR"`, que conserva `JORNADA_NO_ABRIBLE`.
- `app/operations/jornadas/cerrar.rb` -- patrón a copiar (`lock!`, `lock_version`, transición). No cambiar.
- `app/operations/jornadas/reabrir.rb` (nuevo) -- valida la justificación (`strip` no vacío) → `@calendario.hoy == fecha` → `find_by!` + `lock!` → CERRADA, no descanso y `jornada_permitida?` → `update!(estado: "ABIERTA", cerrada_en: nil)` + transición con `motivo`.
- `app/controllers/api/v1/jornadas_controller.rb`, `config/routes.rb` -- acción `reabrir`, `post "reapertura"`.
- `db/schema.rb` -- `jornada_transiciones.motivo` (text) ya existe: no hay migración.
- `spec/requests/api/v1/jornadas_spec.rb` -- patrón rswag; `spec/support/sesion_helpers.rb` (`abrir_jornada`); `spec/requests/api/v1/jornadas_anteriores_spec.rb` -- crea jornadas pasadas con `travel_to`.

Web (`~/proyectos/Octatech/productivity-master-web`, base `develop` 16c66a8):
- `src/api/endpoints.ts` -- `jornadasApi.reabrir(fecha, lock_version, justificacion)`.
- `src/stores/hoy.ts` -- `reabrir(justificacion)` sobre `estado.jornada`, luego `cargar()`.
- `src/api/mensajes.ts` -- mensajes de los tres códigos nuevos.
- `src/views/HoyView.vue` -- la tarjeta de hoy; `ejecutar()` maneja `ocupado`/`error`. Un componente nuevo `src/components/ReaperturaJornada.vue` lleva el formulario, como `JornadasAnteriores.vue` en 1.3.
- `src/__tests__/HoyView.spec.ts` -- `conZona()` y `fetch` simulado.
- `e2e/vue.spec.ts` -- `getByRole` coincide por subcadena: "Reabrir jornada" no choca con "Abrir jornada" solo si se usa `exact: true` en el de abrir.

## Tasks & Acceptance

**Execution:**
- [ ] `api: app/domain/transiciones.rb`, `app/operations/jornadas/abrir.rb` -- transición nueva y guardia de `Abrir`.
- [ ] `api: app/operations/jornadas/reabrir.rb`, controlador y ruta -- la operación de la matriz.
- [ ] `api: spec/requests/api/v1/reapertura_spec.rb` (nuevo, rswag) -- todas las filas API de la matriz; la fila "Fecha anterior" cierra ayer dentro de `travel_to`.
- [ ] `api: swagger/v1/openapi.yaml` -- `bin/rails rswag:specs:swaggerize`.
- [ ] `web: src/api/openapi.yaml`, `src/api/schema.d.ts` -- `npm run api:sync`.
- [ ] `web: src/api/endpoints.ts`, `src/stores/hoy.ts`, `src/api/mensajes.ts`.
- [ ] `web: src/components/ReaperturaJornada.vue` (nuevo) + `src/views/HoyView.vue` -- con hoy CERRADA, botón "Reabrir jornada"; despliega un `<textarea>` etiquetado "Justificación", "Confirmar reapertura" y "Cancelar"; "Confirmar" deshabilitado con texto vacío o solo espacios; el error va en `role="alert"`; foco al campo al desplegar y de vuelta al botón al cancelar; diseño con Hallmark.
- [ ] `web: src/__tests__/HoyView.spec.ts` -- botón visible solo con CERRADA; cancelar no envía nada; confirmar envía `POST /jornadas/<hoy>/reapertura` con `justificacion` y `lock_version` y muestra ABIERTA; 422 `JUSTIFICACION_REQUERIDA` muestra su mensaje.
- [ ] `web: e2e/vue.spec.ts` -- tras cerrar hoy: reabrir con texto, ver ABIERTA, cerrar de nuevo, ver CERRADA.

**Acceptance Criteria:**
- Given hoy CERRADA, when la persona reabre con una justificación y vuelve a cerrar, then la jornada termina CERRADA con su fecha original y la base guarda apertura, cierre, reapertura (con su texto) y cierre, cada uno con su momento real.
- Given el e2e, when corre varias veces seguidas contra la misma base, then pasa cada vez.

## Implementation Notes

- Implementado directamente en esta sesión, sin subagente de implementación. La revisión usa un subagente, con autorización del usuario.
- Ramas `feat/1-4-reabrir-jornada` en api y web.
- API: `Reabrir` busca la fila con `lock.find_by`. Si hoy no tiene fila, responde `JORNADA_NO_REABRIBLE` (422) en lugar de 404, y no crea la fila. `Abrir` exige `SIN_ABRIR` además del mapa de transiciones.
- Spec nuevo `reapertura_spec.rb`: 3 respuestas rswag (200, 422, 409) y 7 ejemplos para el resto de la matriz.
- Web: `ReaperturaJornada.vue` recibe `reabrir` como prop, igual que `JornadasAnteriores` en 1.3. Lleva su propio error y foco. `HoyView` envuelve la función para marcar `ocupado`. El e2e usa `exact: true` en "Abrir jornada", para que no coincida con "Reabrir jornada".
- Verificado: RSpec 42/42, rubocop limpio, contrato regenerado, `api:check`, Vitest 19/19, type-check y lint. El e2e en Docker pasa dos veces seguidas; la base del usuario e2e guarda cada reapertura con su motivo y momento. `sloplint --scope app --render` en `/` con la cookie de desarrollo da 0 FAIL, 0 REFLEX y 0 WARN. Revisión manual con Playwright MCP a 1280 px en claro y a 375 px en oscuro: se reabrió y volvió a cerrar la jornada de hoy del usuario con sesión abierta.

## Plan Change Log

## Review Triage Log

Pase 1 (lente quick): 6 hallazgos, todos reales y de severidad baja (0 high, 0 medium, 6 low). Cuatro se corrigen como parches, uno se rechaza y uno se difiere.

| Hallazgo | Veredicto | Ruta | Evidencia / acción |
|---|---|---|---|
| La tarjeta ofrece "Reabrir jornada" en un día de descanso cerrado y la API siempre lo rechaza | low | reject | Hoy nada pone `es_descanso` en true: no hay flujo de descanso. La épica de descanso rehace este caso (CA-DEC61-09 a 14), y agregar la condición ahora pondría una regla de esa épica en la web. |
| `lock_version` es opcional en la reapertura, así que una petición sin él no tiene control de concurrencia | low | defer | La web siempre lo envía. `Cerrar` funciona igual desde 1.1. Se anota en deferred-work para exigirlo en ambos endpoints en el refactor 1.5. |
| El foco se pierde tras un error al confirmar | low | patch | Al fallar, el foco vuelve al campo de justificación. El test del 422 lo comprueba. |
| El chequeo de orden del ciclo completo siempre pasa | low | patch | Ahora toma los momentos en orden de `id` (orden de inserción) y los compara con su orden. |
| Falta el caso `""` de la fila "Sin justificación" | low | patch | El ejemplo cubre `""` y la justificación ausente. |
| El caso SIN_ABRIR no comprueba el 422 | low | patch | Se añadió `have_http_status(:unprocessable_content)`. |

Tras los parches: RSpec 42/42, rubocop limpio, contrato sin cambios, Vitest 19/19, type-check y lint. El e2e pasa.

## Design Notes

La justificación se guarda en `jornada_transiciones.motivo`, que ya existe. AD-3 habla de `categoria` + `explicacion`, pero eso es para compromisos (FR-11); la reapertura no lleva categoría (CA-DEC65-08), así que no se añade una columna.

Al reabrir, `cerrada_en` vuelve a `null`: la fila muestra el estado vigente y el historial completo vive en las transiciones, que nunca se modifican. `abierta_en` conserva la primera apertura.

El orden de las validaciones de `Reabrir` es justificación → fecha → estado, para que una petición inválida no tome el lock.

## Verification

**Commands:**
- `cd ../productivity-master-api && bin/docker-test && bin/rails rswag:specs:swaggerize && git diff --exit-code swagger/` -- expected: verde y contrato commiteado.
- `cd ../productivity-master-api && bin/rubocop` -- expected: sin ofensas.
- `cd ../productivity-master-web && npm run api:check && npx vitest run && npm run type-check && npm run lint` -- expected: todo verde.
- `cd ../productivity-master-web && docker compose run --rm e2e` -- expected: pasa dos veces seguidas.
- `node .claude/skills/hallmark/scripts/sloplint.mjs src --scope app --genre modern-minimal --render --url http://localhost:5173/` (con `HALLMARK_SESSION_COOKIE`) -- expected: 0 FAIL.

**Manual checks:**
- Navegador de Playwright MCP a 1280 y 375 px, en claro y oscuro: cerrar hoy, reabrir con texto y volver a cerrar.
