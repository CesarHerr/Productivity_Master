---
title: 'Cancelar un compromiso con categoría y explicación'
type: 'feature'
ticket: '4'
created: '2026-12-07'
status: 'built'
baseline_revision: 'api bb9bfd8c81c2f24d95a3c37e5fd9c0dd0449f0ce; web f9e82d11b02ac591cdc5db1357a623c4d039e990'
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

**Problem:** un compromiso PENDIENTE solo se puede resolver completándolo; si la persona no lo hizo, no tiene cómo cerrar el día (CA-DEC62-14), y no existe el catálogo de categorías de FR-11.

**Approach:** catálogo `CategoriasJustificacion` en el dominio, `Compromisos::Cancelar` y `POST /api/v1/compromisos/:id/cancelacion` con `lock_version`, categoría y explicación, solo en jornada ABIERTA, que escribe la transición con categoría y explicación; en la web, cada PENDIENTE de una jornada ABIERTA ofrece "Cancelar" con un formulario en la fila. La 7 reutiliza la validación.

## Boundaries & Constraints

**Always:** mismo orden que `Completar`: `version_requerida!`, categoría y explicación validadas antes de buscar; búsqueda por `Current.user` (404); transacción con `lock!` de la jornada antes de recargar y leer el estado (AD-10). Categoría: una clave del catálogo (los siete valores de DEC-65); falta o desconocida → `CATEGORIA_REQUERIDA`. Explicación con `Errores.justificacion!` (strip, sin longitud mínima, CA-DEC65-04 a 06). Transición `PENDIENTE → CANCELADO` por `Transiciones.permitida?`, registrada con `categoria`, `explicacion` y el usuario como actor (AD-3). La tarea sigue ACTIVA (CA-DEC62-19, 38); la jornada no cambia, y SALUD_O_DESCANSO no la cierra ni marca descanso (CA-DEC65-03). Validación solo en la operación (arquitectura, "Justificaciones"); el web solo evita enviar lo que sabe vacío. Contrato aditivo; PR de la API antes que el del web.

**Never:** cancelar en SIN_ABRIR o CERRADA (eso es solo dentro de la 7); reprogramar; cancelar definitivamente la tarea; editar o personalizar categorías; CHECK de categoría en la base (el catálogo vive en un solo lugar).

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Cancelar | PENDIENTE, jornada ABIERTA, versión vigente, categoría válida, explicación con texto | 200 `{ compromiso }` CANCELADO; transición con categoría y explicación (sin espacios de borde); tarea ACTIVA; jornada ABIERTA | — |
| Sin categoría / desconocida | `categoria` ausente, vacía o fuera del catálogo | nada cambia (CA-DEC65-02) | 422 `CATEGORIA_REQUERIDA` |
| Explicación vacía o espacios | `""`, `"   "`, ausente, aun con categoría OTRO | nada cambia (CA-DEC65-04, 05) | 422 `JUSTIFICACION_REQUERIDA` |
| Explicación de un carácter | `"x"` | se cancela (CA-DEC65-06) | — |
| Salud o descanso | categoría `SALUD_O_DESCANSO` | CANCELADO; jornada ABIERTA, sin descanso (CA-DEC65-03) | — |
| Jornada no abierta | SIN_ABRIR (factory) o CERRADA | nada cambia | 422 `COMPROMISO_NO_CANCELABLE` |
| Ya resuelto | COMPLETADO o CANCELADO | nada cambia (CA-DEC62-41) | 422 `COMPROMISO_NO_CANCELABLE` |
| Versión | ausente o fuera de rango / distinta | nada cambia | 422 `VERSION_REQUERIDA` / 409 `CONFLICTO_VERSION` |
| Ajeno | otro usuario o id inexistente | nada cambia | 404 `NO_ENCONTRADO` |
| Cerrar tras cancelar | único PENDIENTE cancelado | el cierre funciona (CA-DEC62-14) | — |

**Decisiones (PO, 2026-12-07):** (1) la fila de un compromiso cancelado muestra solo CANCELADO; categoría y explicación quedan en el historial y el contrato de lectura no cambia; (2) el formulario es la confirmación: "Cancelar" lo abre en la fila, "Confirmar cancelación" aplica, "Volver" cierra sin cambios, sin un "¿Seguro?" adicional; (3) el plan se mantiene completo, unas 2400 tokens.

</frozen-after-approval>

## Code Map

- `api app/operations/compromisos/completar.rb` -- molde exacto de `Cancelar` (orden, lock, reload, un solo código con `details` `estado`, `estado_jornada`).
- `api app/domain/errores.rb` -- registro `CODIGOS` y `justificacion!(texto, mensaje:)`; sumar `CATEGORIA_REQUERIDA`, `COMPROMISO_NO_CANCELABLE`. Mensaje de la explicación: "Escribe por qué cancelas el compromiso.".
- `api app/domain/transiciones.rb` -- ya permite `PENDIENTE → CANCELADO`; no tocar.
- `api app/domain/categorias_justificacion.rb` (nuevo) -- `CLAVES` congeladas (`FALTA_DE_TIEMPO`, `CAMBIO_DE_PRIORIDAD`, `DEPENDENCIA_O_BLOQUEO`, `SALUD_O_DESCANSO`, `IMPREVISTO_PERSONAL`, `ERROR_DE_PLANIFICACION`, `OTRO`) y `categoria!(valor)` que devuelve la clave o falla. El spec de literales busca solo códigos del registro de errores: estas claves no lo disparan.
- `db compromiso_transiciones` -- ya tiene `categoria` (string) y `explicacion` (text); sin migración.
- `api app/controllers/api/v1/compromisos_controller.rb`, `config/routes.rb:10` -- sumar `cancelar` y `post "compromisos/:id/cancelacion"`.
- `api spec/swagger_helper.rb` -- `ContratoErrores.de(...)` por 422; sumar componente `CategoriaJustificacion` (enum de `CLAVES`).
- `api spec/requests/api/v1/compromisos_spec.rb`, `spec/operations/compromisos/completar_spec.rb`, `spec/factories/*` -- patrón y factories (`jornada` SIN_ABRIR por defecto, `:abierta`, `:cerrada`; `compromiso`).
- `web src/components/ListaCompromisos.vue` -- fila con "Completar" en dos pasos; la función `cancelar(id)` actual cierra la confirmación: renombrarla para no chocar con la acción nueva. Lo usan `HoyView.vue` y `JornadasAnteriores.vue` (prop `completar`), así que cancelar llega a hoy y a las anteriores abiertas.
- `web src/components/ReaperturaJornada.vue` -- patrón de formulario con texto: `trim` para deshabilitar, foco al campo, error con `mensajeDeError`.
- `web src/stores/hoy.ts#completar` -- patrón para `cancelar` (recarga; si falla, reemplaza el compromiso devuelto en hoy y en las anteriores): extraer la parte común.
- `web src/api/endpoints.ts`, `mensajes.ts` (`Record<CodigoError, string>`) -- tipos desde `npm run api:sync`; etiquetas de categoría como `Record<CategoriaJustificacion, string>` en un módulo propio.
- `web e2e/vue.spec.ts` -- tercer test de la 2.3 como molde.

## Tasks & Acceptance

**Execution:**
- [ ] `api app/domain/categorias_justificacion.rb`, `errores.rb` -- catálogo y códigos.
- [ ] `api app/operations/compromisos/cancelar.rb` -- la operación según Always.
- [ ] `api app/controllers/api/v1/compromisos_controller.rb`, `config/routes.rb` -- endpoint.
- [ ] `api spec/domain/categorias_justificacion_spec.rb`, `spec/operations/compromisos/cancelar_spec.rb`, `spec/requests/api/v1/compromisos_spec.rb`, `spec/swagger_helper.rb` -- la matriz citando CA-DEC65-01 a 06, CA-DEC62-14, 19 y 38; el lock antes de leer; cerrar tras cancelar; contrato regenerado.
- [ ] `web src/api/*` (`npm run api:sync`), `mensajes.ts`, `categorias.ts` -- tipos, mensajes y etiquetas.
- [ ] `web src/stores/hoy.ts` -- `cancelar(compromiso, categoria, explicacion)`.
- [ ] `web src/components/ListaCompromisos.vue`, `JornadasAnteriores.vue`, `src/views/HoyView.vue` -- "Cancelar" junto a "Completar"; formulario en la fila con un select sin opción elegida (las siete categorías) y la explicación; "Confirmar cancelación" deshabilitado sin categoría o con texto en blanco; "Volver" cierra sin cambios; un solo formulario o confirmación abierto a la vez; error por fila; foco como en completar.
- [ ] `web src/__tests__/*` -- Vitest: acción solo en PENDIENTE y ABIERTA; siete categorías; botón deshabilitado sin categoría o con espacios; Volver no llama a la API; error por código.
- [ ] `web e2e/vue.spec.ts` -- crear tarea, cancelar con categoría y texto, ver CANCELADO, cerrar el día.

**Acceptance Criteria:**
- Given hoy ABIERTA con un PENDIENTE, when la persona lo cancela con categoría y explicación, then lo ve CANCELADO y puede cerrar el día.
- Given el formulario de cancelación, when falta la categoría o la explicación está en blanco, then no puede confirmar y nada cambia.
- Given un PENDIENTE de una jornada anterior ABIERTA, when lo cancela desde su fila, then esa jornada se puede cerrar.
- Given el e2e ya ejecutado, when corre otra vez en los tres navegadores, then pasa.

## Implementation Notes

- Implementado directamente, sin subagente: la memoria del proyecto limita los subagentes a revisión.
- API: `CategoriasJustificacion::CLAVES` y `categoria!`; `Compromisos::Cancelar` copia el orden de `Completar` y valida versión, categoría y explicación antes de buscar. Códigos nuevos `CATEGORIA_REQUERIDA` y `COMPROMISO_NO_CANCELABLE` (`details`: `estado`, `estado_jornada`). Contrato: componente `CategoriaJustificacion` y el path `cancelacion`; el diff de `openapi.yaml` son solo adiciones (95 líneas).
- Web: etiquetas en `src/api/categorias.ts` (`Record<CategoriaJustificacion, string>`). `mensajeDeError(e, propios)` admite un texto por acción: cancelar muestra "Escribe por qué cancelas el compromiso." para `JUSTIFICACION_REQUERIDA` y reabrir conserva el suyo. `ListaCompromisos` tiene un solo estado `accion` (completar o cancelar) por lista; las funciones locales que cerraban confirmaciones pasan a `volver` (en la lista y en `JornadasAnteriores`) para no chocar con la prop `cancelar`. El store comparte `recargarCon` entre completar y cancelar.
- Mutación: sin `jornada.lock!` en `Cancelar`, el spec de AD-10 falla.
- Verificado (tras la revisión): RSpec 153 ejemplos, rubocop, brakeman, swaggerize; Vitest 51, lint, type-check, api:check; e2e en Docker dos veces seguidas (4 pruebas); local chromium, firefox y webkit, uno por vez con pausas de 3 minutos por el límite de logins. PRs: api #12, web #12.

## Plan Change Log

## Review Triage Log

**Pasada 1 (quick), 2026-12-07:** high 0 · medium 2 · low 3 · false 0 · maybe-false 0 · rechazados 1.

| # | Hallazgo | Veredicto | Ruta | Evidencia / acción |
|---|---|---|---|---|
| 1 | `JornadasAnteriores.vue`: el botón que descarta la confirmación de cierre dice "Cancelar", junto a los "Cancelar" de cada compromiso de esa jornada | medium | patch | Real: tras `JORNADA_CON_PENDIENTES` se ven los dos con sentidos opuestos. El de la confirmación pasa a "No", como en completar; los Vitest de la 2.2 que lo buscaban por texto se actualizaron. |
| 2 | `ListaCompromisos.vue#enviar`: tras un rechazo el foco queda en `<body>` porque los controles estaban deshabilitados | medium | patch | Real: `ReaperturaJornada` sí lo devuelve. Ahora vuelve al campo a corregir (explicación ante `JUSTIFICACION_REQUERIDA`, si no la categoría) o al "No" de completar. Vitest ampliado. |
| 3 | `aria-invalid` marca la explicación ante cualquier error de la fila | low | patch | Real. El error guarda su código y solo se marca el campo rechazado (`CATEGORIA_REQUERIDA` → select, `JUSTIFICACION_REQUERIDA` → texto). |
| 4 | "Un formulario a la vez" vale por lista: hoy y una jornada anterior pueden tener cada una el suyo abierto | low | rechazado | Real pero raro, y ya pasaba con la confirmación de completar de la 2.3. Arreglarlo exige estado compartido entre listas: más complejidad que el defecto. |
| 5 | El Vitest de la jornada anterior no prueba que se cierre después de cancelar (AC 3) | low | patch | Real: se detenía al limpiar el error. Ahora vuelve a confirmar el cierre y la jornada sale de la lista. |

## Verification

**Commands:**
- `bin/docker-test` (api) -- expected: verde, con los specs nuevos.
- `bin/rails rswag:specs:swaggerize && git diff swagger/` (api) -- expected: solo adiciones.
- `bin/rubocop`, `bin/brakeman` (api); `npm run lint && npm run type-check && npm run test:unit -- --run && npm run api:check` (web) -- expected: verdes.
- `docker compose run --rm e2e` dos veces seguidas; `npx playwright test` local, un navegador por vez si choca con el límite de logins (web) -- expected: verdes.
