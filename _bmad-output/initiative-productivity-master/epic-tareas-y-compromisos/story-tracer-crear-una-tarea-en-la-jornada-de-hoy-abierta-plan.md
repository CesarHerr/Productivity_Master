---
title: 'Tracer: crear una tarea en la jornada de hoy abierta'
type: 'feature'
ticket: '2'
created: '2026-12-07'
status: 'built'
baseline_revision: 'api 4fb7b1f327062a07157f747351fb50d87304b923; web f5f3f6d3ad750625b7d817d7b05f577d7fecf218'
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

**Problem:** todavía no existen tareas ni compromisos: la jornada de hoy se abre y se cierra vacía. Es el primer corte vertical de la épica (web → API → PostgreSQL), y deja el modelo de datos sobre el que se construyen la 3 a la 10.

**Approach:** tablas `tareas`, `compromisos` y sus `*_transiciones` con catálogos cerrados en la base; mapas de transición en `app/domain/transiciones`; `Tareas::Crear` crea tarea ACTIVA y compromiso PENDIENTE juntos en la jornada ABIERTA de hoy; `POST /api/v1/tareas`; `GET /hoy` devuelve los compromisos de hoy; la vista de hoy tiene un formulario y la lista.

## Boundaries & Constraints

**Always:** una sola transacción con `lock!` de la jornada al inicio (AD-2, AD-10). La fecha la calcula `Calendario`; el cuerpo no trae fecha (la 6 la agrega de forma aditiva). Cada creación escribe una fila de transición de tarea y otra de compromiso con `estado_anterior` nulo (AD-3). Los estados se guardan como texto con `CHECK` (AD-6). Todo acceso parte de `Current.user` (AD-7). Los códigos nuevos viven en `errores.rb` y en `mensajes.ts`. Cambios del contrato solo aditivos (AD-8); PR de la API antes que el del web. Las tablas nuevas se suman a `E2e.limpiar!`.

**Never:** completar, cancelar, finalizar ni reprogramar (historias 3 a 9); crear en jornada SIN_ABRIR (historia 5) o en otra fecha (historia 6); validar reglas en el web (AD-1); estado EN_PROGRESO.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Crear | hoy ABIERTA, `titulo: " Leer "` | 201; tarea ACTIVA `"Leer"` y compromiso PENDIENTE en la jornada de hoy | — |
| Hoy no abierta | jornada SIN_ABRIR, sin fila o CERRADA | nada se crea | 422 `JORNADA_NO_ABIERTA` |
| Título vacío | `nil`, `""`, `"   "` | nada se crea | 422 `TITULO_REQUERIDO` |
| Sin zona | sin `X-Time-Zone` ni zona guardada | nada se crea | 422 `ZONA_REQUERIDA` |
| Título largo | más de 200 caracteres tras `strip` | nada se crea | 422 `TITULO_INVALIDO` |
| Falla a medias | falla el insert del compromiso | no queda la tarea (CA-DEC62-17) | el formulario dice "La tarea no se guardó. Inténtalo de nuevo." y conserva el título escrito |
| Meta inválida | minutos ≤ 0, cantidad sin unidad, minutos y cantidad juntos | nada se crea | 422 `META_INVALIDA` |
| Estado fuera de catálogo | `EN_PROGRESO` escrito directo en la base | rechazado | `CHECK` de PostgreSQL |
| Transición no aprobada | `COMPLETADO → PENDIENTE`, `ACTIVA → ACTIVA` | el mapa la rechaza (CA-DEC62-41) | — |

**Decisión (PO, 2026-12-07):** la meta de S-04 entra solo en la API. `POST /api/v1/tareas` acepta una meta opcional (`meta_minutos`, o `meta_cantidad` con `meta_unidad`, o nada) y la valida con `META_INVALIDA`; el compromiso copia esos valores como planificados al nacer. El formulario pide solo el título; la meta llega a la interfaz con la historia 5. El PO aceptó el plan completo, de unas 2100 tokens.

**Decisiones (PO, party mode, 2026-12-07):** (1) ante un fallo que no es una regla de negocio (CA-DEC62-17), el formulario muestra "La tarea no se guardó. Inténtalo de nuevo." y no borra el título; (2) la meta en el formulario es de la historia 5; (3) con la jornada de hoy SIN_ABRIR, la vista dice "Abre la jornada para agregar tareas." (la 5 lo reemplaza); (4) el título admite hasta 200 caracteres tras `strip`; más largo responde `TITULO_INVALIDO`. Las transiciones de tarea y compromiso registran la creación con `estado_anterior` nulo; la jornada no, porque una fecha sin fila ya es SIN_ABRIR (AD-6).

</frozen-after-approval>

## Code Map

- `api app/domain/transiciones.rb` -- hoy solo `JORNADA` y `jornada_permitida?`. Agregar `TAREA`, `COMPROMISO` y un `permitida?(entidad, desde, hacia)`; el inicial se declara como desde `nil`.
- `api app/domain/errores.rb` -- registro `CODIGOS` (2.1); agregar `JORNADA_NO_ABIERTA`, `TITULO_REQUERIDO`, `TITULO_INVALIDO` y `META_INVALIDA`. El spec de literales vigila que no aparezcan fuera de aquí.
- `api app/operations/jornadas/abrir.rb` -- patrón a copiar: `Jornada.para` + `lock!` + chequeo de mapa + `transiciones.create!`.
- `api app/queries/estado_hoy.rb`, `jornada_json.rb` -- `EstadoHoy` agrega `compromisos` (los de la jornada de hoy, por `id`).
- `api app/models/{jornada,user}.rb` -- `has_many` nuevos con `restrict_with_exception`; transiciones `readonly?` si persisten, como `JornadaTransicion`.
- `api spec/swagger_helper.rb` -- esquemas `Tarea`, `Compromiso`; `EstadoHoy.compromisos` requerido. `ContratoErrores.de(...)` para el 422.
- `api config/initializers/e2e.rb` -- `limpiar!` borra tabla por tabla; agregar las cuatro nuevas en orden de FK.
- `web src/stores/hoy.ts`, `src/api/endpoints.ts`, `src/api/mensajes.ts` -- store que recarga tras cada acción; tipos solo desde `schema.d.ts`.
- `web src/views/HoyView.vue`, `src/components/ReaperturaJornada.vue` -- `ReaperturaJornada` es el patrón de formulario (error propio, foco, `ocupado`). Estilos con tokens de `src/styles/` (Hallmark, Terrazzo).
- `web e2e/vue.spec.ts`, `e2e/fixtures.ts` -- usuario desechable por test.

## Tasks & Acceptance

**Execution:**
- [ ] `api db/migrate/*_create_tareas_y_compromisos.rb` -- `tareas` (`user_id`, `titulo`, `estado`, meta, `lock_version`), `compromisos` (`tarea_id`, `jornada_id`, `estado`, valores planificados, `lock_version`), `tarea_transiciones` y `compromiso_transiciones` (`estado_anterior` nulo, `estado_nuevo`, `categoria`, `explicacion`, `user_id` como actor, `ocurrido_en`); `CHECK` de estado en las cuatro y de forma de la meta (positiva; minutos o cantidad con unidad, no ambos); índice único parcial `(tarea_id, jornada_id) WHERE estado = 'PENDIENTE'` (S-06) -- el modelo de la épica.
- [ ] `api app/models/{tarea,compromiso,tarea_transicion,compromiso_transicion}.rb` -- asociaciones sin callbacks de dominio (AD-2).
- [ ] `api app/domain/transiciones.rb`, `errores.rb` -- mapas y códigos nuevos.
- [ ] `api app/operations/tareas/crear.rb` -- `Calendario.hoy`, `Jornada.para`, `lock!`, exige ABIERTA, título con `strip` y hasta 200 caracteres, valida la meta, crea los dos y sus transiciones.
- [ ] `api app/controllers/api/v1/tareas_controller.rb`, `config/routes.rb` -- `POST /api/v1/tareas`, 201 `{ tarea, compromiso }`.
- [ ] `api app/queries/estado_hoy.rb` (+ serializador) -- `compromisos` con su tarea.
- [ ] `api spec/requests/api/v1/tareas_spec.rb`, `spec/operations/tareas/crear_spec.rb`, `spec/domain/transiciones_spec.rb`, `spec/models/*` -- la matriz, citando CA-DEC62-10 a 13, 15, 17, 34 a 37, 39 y 41.
- [ ] `api config/initializers/e2e.rb` -- tablas nuevas en `limpiar!`.
- [ ] `web src/api/*` (`npm run api:sync`), `src/api/mensajes.ts` -- tipos y mensajes de los códigos nuevos.
- [ ] `web src/stores/hoy.ts`, `src/components/NuevaTarea.vue`, `src/components/CompromisosHoy.vue`, `src/views/HoyView.vue` -- formulario solo con la jornada ABIERTA (en SIN_ABRIR, la línea "Abre la jornada para agregar tareas."); lista con título y estado, también en CERRADA. Tras guardar, el campo se vacía y conserva el foco; ante un error, conserva el texto.
- [ ] `web src/__tests__/*` -- Vitest del formulario (vacío deshabilitado, mensaje por código, fallo sin código con el texto de CA-DEC62-17 y título conservado).
- [ ] `web e2e/vue.spec.ts` -- abrir hoy, crear una tarea, verla PENDIENTE.

**Acceptance Criteria:**
- Given la jornada de hoy ABIERTA, when la persona escribe un título y guarda, then el compromiso aparece PENDIENTE en la lista sin otra acción (CA-DEC62-10, 12, 13).
- Given un compromiso creado, when se lee `GET /hoy`, then está vinculado a la tarea y a la jornada de hoy, con la fecha de esa jornada y los valores planificados de su creación (CA-DEC62-11, 15).
- Given el e2e ya ejecutado, when corre otra vez en los tres navegadores, then pasa.

## Implementation Notes

- Implementado directamente, sin subagente: la memoria del proyecto limita los subagentes a revisión.
- API: migración `20261207120000_create_tareas_y_compromisos`. Las tablas de transiciones tienen `CHECK` de `estado_nuevo` y de `estado_anterior` (nulo o del catálogo); `categoria` queda sin `CHECK` hasta que la 4 traiga el catálogo de FR-11. El título tiene un `CHECK` de 1 a 200 caracteres como respaldo de la operación.
- `Transiciones.permitida?(entidad, desde, hacia)`; `jornada_permitida?` se conserva y delega. `Tareas::Crear` toma el estado inicial del mapa (`MAPAS[entidad][nil].sole`). Si no hay fila para hoy, rechaza sin crearla.
- Meta: `meta_minutos` entero de 1 a 2^31-1; `meta_cantidad` numérico, redondeado a 2 decimales, mayor que 0 y hasta 9999999999.99, con `meta_unidad` no vacía tras `strip`. Las cantidades salen en JSON como número.
- `EstadoHoy.compromisos` es requerido en el contrato (lista vacía sin jornada o sin zona). Contrato aditivo: `Tarea`, `Compromiso`, `POST /api/v1/tareas` y cuatro códigos.
- CA-DEC62-17: un fallo inesperado responde 500 sin el sobre de error; el formulario muestra "La tarea no se guardó. Inténtalo de nuevo." para todo lo que no sea un 422. Si la tarea se guardó pero la recarga falla, el store agrega a la lista el compromiso que devolvió la API, para no decir que no se guardó.
- Mutación: sin la transacción, los dos specs de CA-DEC62-17 fallan.
- Incidente: en la revisión visual, el navegador del MCP seguía con la sesión de `admin@example.com` y se abrió su jornada de hoy con dos tareas. Por decisión del PO se borró todo lo creado (jornada 31, transición 95, tareas y compromisos 8 y 9 con su historial); el usuario volvió a SIN_ABRIR sin tareas.
- Verificado: RSpec 102 ejemplos, rubocop, brakeman, contrato regenerado (solo adiciones); Vitest 31, lint, type-check, api:check; e2e en Docker dos veces seguidas y chromium + firefox + webkit en local; sloplint limpio junto con `app.css`.

## Plan Change Log

## Review Triage Log

**Pasada 1 (quick), 2026-12-07:** high 0 · medium 0 · low 4 · false 0 · maybe-false 0 · rechazados 0.

| # | Hallazgo | Veredicto | Ruta | Evidencia / acción |
|---|---|---|---|---|
| 1 | `Tareas::Crear#titulo!`: `String#strip` no quita espacios Unicode; un título de NBSP o U+3000 se guarda como tarea en blanco | low | patch | Real: `"\u00a0\u3000".strip.empty?` da `false`. Se recorta con `[[:space:]]` y se agregó el caso al spec. El mismo defecto en `Errores.justificacion!` es previo a la historia: va a deferred-work. |
| 2 | El 422 de `POST /api/v1/tareas` se describe como "la jornada de hoy no está abierta", pero enumera cinco códigos | low | patch | Real. Descripción cambiada a "regla de negocio: jornada no abierta, título, meta o zona"; contrato regenerado y sincronizado. |
| 3 | `db/schema.rb` reescribe el `CHECK` existente de `jornadas` (efecto del volcado local) | low | patch | Real. Se restauró la línea original; el diff del esquema queda solo con adiciones. |
| 4 | El spec de AD-10 solo verificaba que se llamara `.lock` en alguna relación | low | patch | Real. Ahora verifica en el SQL que el `SELECT … FOR UPDATE` sobre `jornadas` ocurre dentro de la transacción y antes del `INSERT` en `tareas`; quitar el `lock` lo hace fallar. |

## Design Notes

El compromiso copia la meta de la tarea como sus valores planificados al nacer y no los vuelve a leer: así la planificación asumida se conserva aunque la meta cambie después (CA-DEC62-15, AD-3).

Mapas (CA-DEC62-41, solo lo aprobado):

```ruby
TAREA = { nil => %w[ACTIVA], "ACTIVA" => %w[COMPLETADA CANCELADA_DEFINITIVAMENTE] }
COMPROMISO = { nil => %w[PENDIENTE], "PENDIENTE" => %w[COMPLETADO CANCELADO REPROGRAMADO] }
```

## Verification

**Commands:**
- `bin/docker-test` (api) -- expected: verde, con los specs nuevos.
- `bin/rails rswag:specs:swaggerize && git diff swagger/` (api) -- expected: solo cambios aditivos.
- `bin/rubocop`, `bin/brakeman` (api); `npm run lint && npm run type-check && npm run test:unit -- --run && npm run api:check` (web) -- expected: verdes.
- `docker compose run --rm e2e` dos veces seguidas, y `npx playwright test` local con los tres navegadores (web) -- expected: verdes.
