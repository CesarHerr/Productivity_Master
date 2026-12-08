---
title: 'Completar un compromiso y bloquear el cierre con PENDIENTES'
type: 'feature'
ticket: '3'
created: '2026-12-07'
status: 'built'
baseline_revision: 'api 9082b9d4d9c90986ae802c6e1d6bac82e956480d; web 333907e97a92c873f5c458f0cd53d8e2f3692616'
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

**Problem:** un compromiso creado en la 2.2 queda PENDIENTE para siempre: no se puede completar, y la jornada se cierra igual con compromisos sin resolver (CA-JOR-06 quedó sin implementar en el esqueleto).

**Approach:** `Compromisos::Completar` y `POST /api/v1/compromisos/:id/cumplimiento` con `lock_version` obligatorio, solo en jornada ABIERTA, que escribe su transición; `Jornadas::Cerrar` rechaza con `JORNADA_CON_PENDIENTES` mientras quede algún PENDIENTE; la vista de hoy ofrece completar cada compromiso PENDIENTE de la jornada abierta. La 7 reutiliza la operación.

## Boundaries & Constraints

**Always:** una transacción con `lock!` de la jornada del compromiso al inicio, antes de leer su estado (AD-10); `lock_version` del compromiso obligatorio y `409 CONFLICTO_VERSION` si no coincide. Transición `PENDIENTE → COMPLETADO` validada por `Transiciones.permitida?` y registrada en `compromiso_transiciones` con el usuario como actor (AD-3). El POST es la confirmación explícita: nada completa un compromiso por sí solo (RF-018, CA-DEC60-04). Completar no cambia la tarea (sigue ACTIVA) ni la jornada. El acceso parte de `Current.user`: un compromiso ajeno o inexistente es `404` (AD-7). Códigos nuevos en `errores.rb` y `mensajes.ts`; contrato solo aditivo (AD-8); PR de la API antes que el del web.

**Never:** cancelar o reprogramar compromisos (historias 4 y reprogramación); finalizar la tarea (9); completar en SIN_ABRIR o CERRADA; cerrar ni abrir la jornada como efecto de completar (CA-JOR-07); que abrir toque los compromisos (CA-JOR-04); reglas en el web (AD-1).

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Completar | compromiso PENDIENTE, jornada ABIERTA, `lock_version` vigente | 200 `{ compromiso }` COMPLETADO; transición escrita; jornada sigue ABIERTA (CA-JOR-07) | — |
| Jornada no abierta | jornada SIN_ABRIR (factory) o CERRADA | nada cambia (CA-DEC60-03) | 422 `COMPROMISO_NO_COMPLETABLE` |
| Ya resuelto | compromiso COMPLETADO | nada cambia (CA-DEC62-41) | 422 `COMPROMISO_NO_COMPLETABLE` |
| Versión | sin `lock_version`, no entero o fuera de rango | nada cambia | 422 `VERSION_REQUERIDA` |
| Versión vieja | `lock_version` distinta | nada cambia | 409 `CONFLICTO_VERSION` |
| Ajeno | compromiso de otro usuario o id inexistente | nada cambia | 404 `NO_ENCONTRADO` |
| Cerrar con pendiente | jornada ABIERTA con un PENDIENTE | sigue ABIERTA (CA-JOR-06) | 422 `JORNADA_CON_PENDIENTES` con `pendientes` en `details` |
| Abrir con compromiso | SIN_ABRIR con un PENDIENTE (factory) | ABIERTA; compromiso intacto (CA-JOR-04); luego se puede completar (CA-DEC60-04) | — |

**Decisiones (PO, 2026-12-07):** (1) completar se confirma en dos pasos en la misma fila: "Completar" → "¿Confirmar? Sí / No", como cerrar una jornada anterior; (2) cada jornada anterior abierta lista sus compromisos (campo aditivo en `GET /hoy`) con la misma acción de completar, para que ningún día quede sin poder cerrarse; (3) el plan se mantiene completo, unas 2100 tokens.

</frozen-after-approval>

## Code Map

- `api app/operations/jornadas/cerrar.rb` -- deja el comentario de CA-JOR-06 en el lugar del chequeo: tras `lock!` y el mapa, contar `jornada.compromisos.where(estado: "PENDIENTE")`.
- `api app/operations/jornadas/reabrir.rb`, `tareas/crear.rb` -- patrón: `lock.find_by`, `falla!` con `details`, `version_requerida!` (en `ApplicationOperation`), `jornada.lock_version = …` antes de `update!`.
- `api app/domain/errores.rb`, `transiciones.rb` -- agregar `COMPROMISO_NO_COMPLETABLE`, `JORNADA_CON_PENDIENTES`; el mapa ya permite `PENDIENTE → COMPLETADO`.
- `api app/controllers/application_controller.rb` -- ya traduce `RecordNotFound` a 404 y `StaleObjectError` a 409; no tocar.
- `api app/queries/compromiso_json.rb` -- respuesta del POST; `GET /hoy` ya incluye `lock_version` de cada compromiso.
- `api spec/factories/users.rb` -- única factory; la 3 agrega `jornada`, `tarea` y `compromiso` (la 7 y la 5 las reutilizan).
- `api spec/requests/api/v1/jornadas_spec.rb` -- bloque rswag de `cierre`: sumar `JORNADA_CON_PENDIENTES` a su `ContratoErrores.de`.
- `web src/stores/hoy.ts`, `src/api/endpoints.ts` -- `completar(compromiso)` llama a la API y recarga.
- `web src/components/CompromisosHoy.vue` -- lista; recibe si la jornada está ABIERTA para mostrar la acción solo en PENDIENTES.
- `web src/components/JornadasAnteriores.vue` -- patrón de confirmación en dos pasos (pedir → confirmar/cancelar, foco, error por fila); también muestra los compromisos de cada jornada anterior.
- `api app/queries/estado_hoy.rb` -- `anteriores_abiertas` usa `JornadaJson`; cada ítem suma `compromisos` (esquema que extiende `Jornada`, aditivo).
- `web src/api/mensajes.ts` -- `CONFLICTO_VERSION` dice "La jornada cambió…"; pasa a un texto que sirva también para compromisos.

## Tasks & Acceptance

**Execution:**
- [ ] `api app/domain/errores.rb` -- `COMPROMISO_NO_COMPLETABLE` y `JORNADA_CON_PENDIENTES`.
- [ ] `api app/operations/compromisos/completar.rb` -- versión, compromiso del usuario, `lock!` de su jornada, chequeos de estado de jornada y mapa, `lock_version` y `update!`, transición.
- [ ] `api app/operations/jornadas/cerrar.rb` -- rechazo con PENDIENTES.
- [ ] `api app/controllers/api/v1/compromisos_controller.rb`, `config/routes.rb` -- `POST /api/v1/compromisos/:id/cumplimiento`.
- [ ] `api app/queries/estado_hoy.rb`, `spec/swagger_helper.rb` -- `compromisos` en cada jornada anterior abierta.
- [ ] `api spec/factories/*.rb` -- `jornada` (SIN_ABRIR por defecto), `tarea`, `compromiso`.
- [ ] `api spec/requests/api/v1/compromisos_spec.rb`, `spec/operations/compromisos/completar_spec.rb`, `spec/requests/api/v1/jornadas_spec.rb` -- la matriz, citando CA-JOR-04 a 07, CA-DEC60-03 y 04; el lock antes de leer, como en la 2.2.
- [ ] `web src/api/*` (`npm run api:sync`), `src/api/mensajes.ts` -- tipos y mensajes.
- [ ] `web src/stores/hoy.ts`, `src/components/CompromisosHoy.vue`, `src/components/JornadasAnteriores.vue`, `src/views/HoyView.vue` -- completar en dos pasos en cada PENDIENTE de una jornada ABIERTA, hoy y anteriores; el rechazo del cierre se muestra donde ya se muestran los errores de cada cierre.
- [ ] `web src/__tests__/*` -- Vitest de la lista (acción solo en PENDIENTE y ABIERTA; dos pasos; No no llama a la API; mensaje por código).
- [ ] `web e2e/vue.spec.ts` -- crear tarea, cerrar (rechazado), completar, sigue ABIERTA, cerrar.

**Acceptance Criteria:**
- Given hoy ABIERTA con un compromiso PENDIENTE, when la persona intenta cerrar, then ve que tiene pendientes y la jornada sigue ABIERTA.
- Given ese compromiso, when la persona lo completa y confirma, then aparece COMPLETADO, la jornada sigue ABIERTA, y cerrar funciona.
- Given una jornada anterior ABIERTA con un PENDIENTE, when la persona lo completa desde su fila, then esa jornada se puede cerrar.
- Given el e2e ya ejecutado, when corre otra vez en los tres navegadores, then pasa.

## Implementation Notes

- Implementado directamente, sin subagente: la memoria del proyecto limita los subagentes a revisión.
- API: `Compromisos::Completar` exige la versión antes de buscar, busca el compromiso por `user_id` de su tarea (404 sin locks), y en la transacción bloquea la jornada, recarga el compromiso y valida jornada ABIERTA y mapa con un solo código, `COMPROMISO_NO_COMPLETABLE` (`details`: `estado`, `estado_jornada`), al estilo de `JORNADA_NO_CERRABLE`. La ruta no restringe `:id`: un id no numérico responde 404 con el sobre de error.
- `Jornadas::Cerrar` cuenta los PENDIENTES bajo el lock de la jornada y responde `JORNADA_CON_PENDIENTES` con `details.pendientes`.
- `GET /hoy`: cada ítem de `jornadas_anteriores_abiertas` es ahora `JornadaAnterior` (`allOf` de `Jornada` más `compromisos`). Es el único `-` del diff del contrato: el ítem pasa de `Jornada` a un superconjunto.
- Factories nuevas `jornada` (SIN_ABRIR por defecto, rasgos `:abierta` y `:cerrada`), `tarea` y `compromiso` (tarea y jornada del mismo usuario).
- Web: `CompromisosHoy.vue` pasa a `ListaCompromisos.vue`, reutilizada por hoy y por cada jornada anterior; confirma en dos pasos con foco y error por fila, como `JornadasAnteriores`. `CONFLICTO_VERSION` y `VERSION_REQUERIDA` dejan de nombrar la jornada.
- Mutación: sin `jornada.lock!` en `Completar`, el spec de AD-10 falla.
- Verificado: RSpec 126 ejemplos, rubocop, brakeman, contrato regenerado; Vitest 41 (tras la revisión), lint, type-check, api:check; e2e en Docker dos veces seguidas (3 pruebas). La corrida local con tres navegadores chocó con el límite de logins de la API (10 cada 3 minutos, 429) al ir justo después de las de Docker; se repitió navegador por navegador, cada uno solo: chromium, firefox y webkit pasan.

## Plan Change Log

## Review Triage Log

**Pasada 1 (quick), 2026-12-07:** high 0 · medium 1 · low 2 · false 0 · maybe-false 0 · rechazados 0.

| # | Hallazgo | Veredicto | Ruta | Evidencia / acción |
|---|---|---|---|---|
| 1 | `stores/hoy.ts#completar`: si la recarga falla después de un POST exitoso, la fila muestra un error y sigue PENDIENTE; reintentar da `COMPROMISO_NO_COMPLETABLE` | medium | patch | Real: `cargar()` sin guarda propaga el error a `ListaCompromisos.confirmar`. Como en `crearTarea`, ante el fallo se reemplaza el compromiso por el que devolvió la API, en hoy y en las anteriores. Vitest nuevo. |
| 2 | `HoyView.vue#completar`: la alerta de `JORNADA_CON_PENDIENTES` sigue en pantalla después de completar | low | patch | Real: `completar` no limpiaba `error`. Ahora lo limpia tras completar. Vitest nuevo. |
| 3 | `JornadasAnteriores.vue`: el error de cierre de una jornada anterior sigue tras completar su compromiso | low | patch | Real: el error por `fecha` no se limpiaba. `completarEn` lo limpia tras completar en esa fila. Vitest nuevo. |

## Design Notes

Orden en `Completar`: buscar el compromiso por `Current.user` (404 sin tomar locks), bloquear su jornada, recargar el compromiso y validar. Así `Cerrar` y `Completar` sobre la misma jornada se serializan por el mismo lock, y un cierre no puede pasar entre la lectura del estado y la escritura.

```ruby
compromiso = Compromiso.joins(:tarea).where(tareas: { user_id: @user.id }).find(@id)
transaction do
  compromiso.jornada.lock!
  compromiso.reload  # estado vigente bajo el lock
  ...
end
```

## Verification

**Commands:**
- `bin/docker-test` (api) -- expected: verde, con los specs nuevos.
- `bin/rails rswag:specs:swaggerize && git diff swagger/` (api) -- expected: solo adiciones.
- `bin/rubocop`, `bin/brakeman` (api); `npm run lint && npm run type-check && npm run test:unit -- --run && npm run api:check` (web) -- expected: verdes.
- `docker compose run --rm e2e` dos veces seguidas, y `npx playwright test` local con los tres navegadores (web) -- expected: verdes.
