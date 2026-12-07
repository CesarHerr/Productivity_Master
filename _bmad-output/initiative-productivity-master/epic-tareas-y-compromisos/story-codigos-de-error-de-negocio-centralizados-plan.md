---
title: 'Códigos de error centralizados, helper de justificación y e2e aislado'
type: 'refactor'
ticket: '1'
created: '2026-12-06'
status: 'built'
baseline_revision: 'api 35e31d5e01e0984fabcd3d4f1f1b9e05791bdfae; web d0a4c5a8ba882ab120114bfd31df624d566b0049'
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

**Problem:** los códigos de error son literales repartidos en operaciones y controllers, y el contrato describe los 422 solo con `Error`, sin decir qué códigos puede devolver cada uno (AD-9, diferido de la 1.5). La validación de texto no vacío vive inline en `Jornadas::Reabrir`, y la épica la necesita en la 4 y la 7. El e2e corre sobre el usuario único y su jornada de hoy real, así que su resultado depende de corridas anteriores.

**Approach:** un registro de códigos en `app/domain/errores.rb` que usan operaciones, controllers y el contrato; un helper de justificación en dominio; y datos de e2e aislados por test. Sin cambios de comportamiento para la persona usuaria.

## Boundaries & Constraints

**Always:** se conservan los mismos códigos, mensajes, status HTTP y `details`. El contrato cambia solo de forma aditiva (AD-8): se agrega `enum` a `code`. La API y el web se sincronizan con `npm run api:sync`. El PR de la API se mergea antes que el del web, porque la CI del web compara contra la API en `develop`.

**Never:** códigos nuevos de reglas de la épica (llegan con sus historias); cambiar textos de `mensajes.ts`; dejar cualquier ayuda de e2e accesible en producción; borrar datos del usuario real.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Justificación válida | `"  Olvidé  "` | helper devuelve `"Olvidé"` | — |
| Justificación vacía | `nil`, `""`, `"   "`, número | `JUSTIFICACION_REQUERIDA` con el mensaje de cada acción | 422 igual que hoy |
| Código desconocido | `falla!(:NO_EXISTE)` | error de programación en desarrollo/test | `KeyError`, nunca un 422 |
| Ayuda de e2e apagada | producción, o `E2E_HABILITADO` distinto de `1` | `POST /api/v1/e2e/usuarios` no existe | 404 |
| e2e dos veces seguidas | jornada de hoy ya CERRADA por la corrida anterior | el test parte de SIN_ABRIR y pasa | — |

**Decisión (PO, 2026-12-06):** aislar el e2e con un usuario nuevo por test. `POST /api/v1/e2e/usuarios` existe solo en development/test y solo con `E2E_HABILITADO=1`; crea un usuario `e2e-<aleatorio>@example.test` con clave aleatoria y devuelve sus credenciales. `rake e2e:limpiar` borra los usuarios `e2e-*`. Plan de unas 2000 tokens aceptado por el PO.

</frozen-after-approval>

## Code Map

- `api app/domain/errores.rb` -- hoy solo `ReglaNegocio` y `ZonaRequerida`. Pasa a ser el registro: `CODIGOS` (código → mensaje por defecto y status) y `Errores.falla!(codigo, details)`. Mantener `ZonaRequerida` (lo usa `Calendario`).
- `api app/operations/application_operation.rb:13-25` -- `falla!` y `version_requerida!` con literal `VERSION_REQUERIDA`.
- `api app/operations/jornadas/{abrir,cerrar,reabrir}.rb`, `preferencias/adoptar_zona.rb` -- literales `APERTURA_FUERA_DE_HOY`, `JORNADA_NO_ABRIBLE`, `JORNADA_NO_CERRABLE`, `JUSTIFICACION_REQUERIDA`, `REAPERTURA_FUERA_DE_HOY`, `JORNADA_NO_REABRIBLE`, `ZONA_INVALIDA`. El mensaje de `JUSTIFICACION_REQUERIDA` es propio de cada acción ("Escribe por qué reabres la jornada.").
- `api app/controllers/application_controller.rb:8-31`, `api/v1/jornadas_controller.rb:26`, `api/v1/sessions_controller.rb:6,18`, `concerns/authentication.rb:21` -- `NO_ENCONTRADO`, `CONFLICTO_VERSION`, `TIPO_CONTENIDO_NO_SOPORTADO`, `FECHA_INVALIDA`, `DEMASIADOS_INTENTOS`, `CREDENCIALES_INVALIDAS`, `NO_AUTENTICADO`.
- `api spec/swagger_helper.rb` -- esquema `Error` compartido; los 422 en `spec/requests/api/v1/{jornadas,preferencias,reapertura}_spec.rb` usan `$ref Error`. rswag guarda una sola respuesta por status y por path: todos los bloques 422 de un path deben declarar el mismo esquema.
- `web src/api/mensajes.ts` -- `Record<string, string>` por código.
- `web e2e/vue.spec.ts` -- un solo test con `E2E_EMAIL`/`E2E_PASSWORD` y condicionales según el estado de hoy (eslint-disable). `playwright.config.ts` corre chromium, firefox y webkit en paralelo localmente sobre el mismo usuario.
- `web .github/workflows` (job e2e) -- copia `api/.env.example` y `web/.env.example`, levanta la API (entorno development) y corre `docker compose run e2e`.

## Tasks & Acceptance

**Execution:**
- [ ] `api app/domain/errores.rb` -- registro `CODIGOS` con todos los códigos de arriba, helper `Errores.justificacion!(texto, mensaje:)` que hace `strip` y falla con `JUSTIFICACION_REQUERIDA` -- una sola fuente (AD-9) y la validación que reutilizan la 4 y la 7.
- [ ] `api app/operations/**`, `app/controllers/**` -- reemplazar los literales por el registro; `Reabrir` usa el helper -- ningún literal fuera de `errores.rb`.
- [ ] `api spec/domain/errores_spec.rb` -- matriz del helper y un código desconocido -- casos borde.
- [ ] `api spec/swagger_helper.rb` + specs de request -- `enum` de códigos en `Error.code`, y cada 422 con un esquema que enumera solo los códigos de ese endpoint -- el contrato dice qué devuelve cada 422.
- [ ] `api spec/**` -- un spec que recorre `app/` y falla si aparece un literal `SCREAMING_SNAKE` de error fuera de `errores.rb` -- el verify como chequeo ejecutable.
- [ ] `api config/routes.rb`, `app/controllers/api/v1/e2e/usuarios_controller.rb`, `lib/tasks/e2e.rake`, `.env.example` (`E2E_HABILITADO=1`) -- ruta montada solo si `Rails.env.local?` y la variable vale `1`; sin sesión previa -- aislamiento por test sin tocar al usuario real.
- [ ] `api spec/requests/api/v1/e2e_usuarios_spec.rb` -- crea un usuario que puede iniciar sesión; sin la variable, 404 -- prueba de la compuerta (no entra al contrato).
- [ ] `web e2e/fixtures.ts`, `e2e/vue.spec.ts`, `.env.example`, `docker-compose.yml` -- fixture que crea un usuario por test vía la API e inicia sesión; se retiran `E2E_EMAIL`/`E2E_PASSWORD` -- cada test parte de SIN_ABRIR.
- [ ] `web src/api/openapi.yaml`, `schema.d.ts` (`npm run api:sync`), `src/api/mensajes.ts` tipado con el union de códigos -- un código sin mensaje no compila.
- [ ] `web e2e/vue.spec.ts` -- sin condicionales ni eslint-disable: parte de SIN_ABRIR.

**Acceptance Criteria:**
- Given el código de la API, when corre RSpec, then el spec de literales pasa y todos los specs existentes pasan sin cambiar sus expectativas.
- Given `swagger/v1/openapi.yaml` regenerado, when se lee cualquier 422, then su esquema enumera los códigos que ese endpoint puede devolver.
- Given el e2e ya ejecutado una vez, when se ejecuta otra vez (y en paralelo en los tres navegadores), then pasa, y los datos del usuario de `ADMIN_EMAIL` no cambian.
- Given un build de producción, when se pide cualquier ruta de ayuda de e2e, then responde 404.

## Implementation Notes

- Implementado directamente, sin subagente: la memoria del proyecto limita los subagentes a revisión.
- API: `Errores::CODIGOS` tiene 16 códigos, cada uno con su constante (`Errores::JORNADA_NO_CERRABLE`), su status y su mensaje. `ReglaNegocio.new(code, details, mensaje:)` y `falla!(code, mensaje: nil, **details)`. `render_error(code, details:, mensaje:)` toma el status y el mensaje del registro. El spec de literales se probó con una mutación (detecta `"JORNADA_NO_CERRABLE"` en `cerrar.rb`).
- Contrato: nuevo componente `CodigoError` (enum de los 16); `Error.code` lo referencia; cada 422 usa `ContratoErrores.de(...)` con los códigos de su endpoint. El endpoint de e2e no entra al contrato.
- e2e: el módulo `E2e` (`config/initializers/e2e.rb`) tiene `habilitado?` y `limpiar!`. La ruta se dibuja solo si está habilitado, y el controller repite la compuerta. `limpiar!` borra las tablas a mano: cuando la épica agregue tareas y compromisos, hay que sumarlas ahí.
- Web: `mensajes.ts` es `Record<CodigoError, string>`. Los cinco códigos que no tenían mensaje (`APERTURA_FUERA_DE_HOY`, `FECHA_INVALIDA`, `NO_AUTENTICADO`, `NO_ENCONTRADO`, `TIPO_CONTENIDO_NO_SOPORTADO`) usan el mismo genérico de antes; `APERTURA_FUERA_DE_HOY` se corrigió en la revisión. `.env.example` del web ya no tiene variables, y el README de Hallmark usa un usuario desechable.
- Incidente: un `git checkout` sobre `config/initializers/e2e.rb`, que estaba marcado con `git add -N`, lo dejó vacío. Se reescribió desde el diff y se volvió a verificar todo.
- Verificado: RSpec 60 ejemplos, rubocop, brakeman, Vitest 22, lint, type-check y api:check; e2e en Docker dos veces seguidas, y chromium + firefox + webkit en paralelo; `rake e2e:limpiar` borró 6 usuarios desechables y dejó los reales.

## Plan Change Log

## Review Triage Log

**Pasada 1 (quick), 2026-12-06:** high 0 · medium 1 · low 2 · false 0 · maybe-false 0 · rechazados 1.

| # | Hallazgo | Veredicto | Ruta | Evidencia / acción |
|---|---|---|---|---|
| 1 | `web CLAUDE.md:10` pide entrar con las credenciales de `.env`, que `.env.example` ya no trae | low | defer | Real: la línea sigue igual. Corregirla edita un archivo de contexto de agente, así que va a deferred-work para que decida el PO. |
| 2 | `mensajes.ts`: `APERTURA_FUERA_DE_HOY` cambia el texto visible y la intención congelada no lo permite | medium | patch | Real: antes caía en el genérico. Se volvió a `GENERICO`. |
| 3 | El spec de literales solo detecta códigos que ya están en el registro | low | rechazado | Real pero improbable. Un código fuera del registro falla con `KeyError` en `ReglaNegocio` y `render_error`; solo se escapa un JSON de error armado a mano. Ampliar el patrón obliga a mantener una lista blanca de estados (`SIN_ABRIR`, …): más complejidad que el defecto. |
| 4 | El criterio de producción no se probaba con un request | low | patch | Real: la ruta se dibujaba antes del stub. Ahora el stub va antes de `reload_routes!` y un POST responde 404. La prueba de mutación (compuerta forzada a `true`) la hace fallar. |

## Verification

**Commands:**
- `bin/docker-test` (api) -- expected: verde, incluidos los specs nuevos.
- `bin/rails rswag:specs:swaggerize && git diff --stat swagger/` (api) -- expected: solo cambios aditivos en `Error` y los 422.
- `bin/rubocop` (api), `npm run lint && npm run type-check && npm run test:unit -- --run` (web) -- expected: verdes.
- `docker compose run --rm e2e` dos veces seguidas, y `npx playwright test` local con los tres navegadores (web) -- expected: verdes.
