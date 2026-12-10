---
title: 'Ver de dónde viene y a dónde fue un compromiso'
type: 'feature'
ticket: '4'
created: '2026-12-10'
status: 'built'
baseline_revision: '210858dbe828b614f6f9ae4f42d1071ee172cf1c'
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

**Problem:** un compromiso REPROGRAMADO no dice a qué fecha fue ni por qué, y una continuación no dice de dónde viene. Además, «Prefiero reprogramar» solo cierra el formulario de cancelación definitiva (R1, CA-DEC62-09, CA-DEC62-33).

**Approach:** la API entrega con cada compromiso su reprogramación y las fechas de sus orígenes, y la fila las muestra en todas las vistas de día. «Prefiero reprogramar» lleva a la vista de hoy.

## Boundaries & Constraints

**Always:** destino, categoría y explicación se leen de lo ya guardado (`continuacion_id` y la transición a REPROGRAMADO); `origenes` son solo los inmediatos, en orden de fecha; la categoría se muestra con su etiqueta, nunca con la clave; «Prefiero reprogramar» no aplica ninguna resolución preparada y la tarea sigue ACTIVA.

**Never:** migraciones ni almacenar datos nuevos; mostrar el motivo de una cancelación; recorrer la cadena completa en una fila; enlaces o navegación desde las fechas; abrir solo el formulario de reprogramación al llegar a hoy.

## I/O & Edge-Case Matrix

`Compromiso` gana `reprogramacion` (`{ fecha, categoria, explicacion }` o null) y `origenes` (lista de fechas, vacía si no los hay).

| Scenario | Input / State | Expected | Error |
|---|---|---|---|
| Origen | REPROGRAMADO | `reprogramacion` con la fecha de la continuación; la fila dice «Reprogramado al AAAA-MM-DD · Falta de tiempo» y la explicación | — |
| Continuación | un origen | `origenes` con su fecha; «Viene del AAAA-MM-DD» | — |
| Dos orígenes | vinculados al mismo destino | dos fechas, la más antigua primero: «Viene del A y del B» | — |
| Cadena A→B→C | B continúa y fue reprogramado | B muestra «Viene del A» y «Reprogramado al C»; C solo «Viene del B» | — |
| Sin vínculo | cualquier otro | null y `[]`; la fila no añade nada | — |
| Prefiero reprogramar | hay un pendiente con jornada ABIERTA | cierra el formulario y navega a `/` | — |
| Prefiero reprogramar | pendientes solo en jornadas SIN_ABRIR, o ninguno | solo cierra el formulario | — |

</frozen-after-approval>

## Code Map

API (`productivity-master-api`):
- `app/models/compromiso.rb` -- `belongs_to :continuacion` ya existe; falta `has_many :origenes` (`class_name: "Compromiso"`, `foreign_key: :continuacion_id`).
- `app/queries/compromiso_json.rb` -- `lista` precarga lo que serializa (añadir `:transiciones`, `continuacion: :jornada`, `origenes: :jornada`); `call` gana los dos campos. La transición es la de `estado_nuevo == "REPROGRAMADO"`.
- `app/operations/compromisos/reprogramar.rb` -- sin cambios; devuelve origen y continuación ya serializados por `CompromisoJson`.
- `spec/swagger_helper.rb` (hash `compromiso`, `required`; `$ref` a `CategoriaJustificacion`), `swagger/v1/openapi.yaml`.
- `spec/operations/compromisos/continuar_con_lo_restante_spec.rb` -- patrón de `reprogramar`/`serializar` con `travel_to`.

Web (`productivity-master-web`):
- `src/components/ListaCompromisos.vue` -- fila bajo `compromiso__acumulado`; la usan hoy, jornadas anteriores y `/dia/:fecha`, así que no hay que tocar las vistas.
- `src/api/categorias.ts` -- `ETIQUETAS` es privado; exportar la etiqueta de una clave.
- `src/components/CancelarTarea.vue` -- los dos botones secundarios emiten `cerrar`; `tarea.compromisos_sin_resolver[].jornada_estado` ya dice si hay pendiente reprogramable.
- `src/views/TareasView.vue` -- ya tiene `router`; `{ name: 'hoy' }`.
- `src/__tests__/CancelarTarea.spec.ts` (≈125 prueba ambos botones juntos), `HoyView.spec.ts` y `DiaView.spec.ts` (objetos de prueba necesitan los campos nuevos), `FormularioReprogramacion.spec.ts`.
- `e2e/reprogramacion.spec.ts` -- recorridos de reprogramación existentes.

## Tasks & Acceptance

**Execution:**
- [x] API `compromiso.rb`, `compromiso_json.rb` -- `origenes`, `reprogramacion`, precarga sin N+1.
- [x] API `spec/operations/compromisos/ver_origen_y_destino_spec.rb` -- la matriz de datos y CA-DEC62-09 con tres compromisos: relación reconstruible y avance contado una vez.
- [x] API `swagger_helper.rb`, `openapi.yaml` -- contrato.
- [x] Web `npm run api:sync`, `categorias.ts`, `ListaCompromisos.vue` -- textos de destino, motivo y procedencia.
- [x] Web `CancelarTarea.vue`, `TareasView.vue` -- «Prefiero reprogramar» emite su propio evento y navega.
- [x] Web specs de Vitest y `e2e/reprogramacion.spec.ts` -- textos, ambos casos del botón y recorrido.

**Acceptance Criteria:**
- Given un compromiso de hoy reprogramado a mañana, when miro hoy y `/dia/:mañana`, then el origen muestra destino, categoría y explicación, y la continuación la fecha de hoy.
- Given dos reprogramaciones sucesivas, when miro cada fecha, then cada fila muestra solo su vínculo inmediato.
- Given una tarea con un pendiente en una jornada abierta y resoluciones preparadas, when pulso «Prefiero reprogramar», then llego a la vista de hoy y la tarea sigue ACTIVA con el compromiso PENDIENTE.

## Implementation Notes

- Implementado directamente, sin subagente de código (preferencia del PO). `baseline_revision` es la de la API; la web partió de 6753cd0.
- La matriz se prueba en `spec/operations/compromisos/ver_origen_y_destino_spec.rb`, `src/__tests__/ListaCompromisos.spec.ts` y `CancelarTarea.spec.ts`.
- «Prefiero reprogramar» cierra el formulario antes de navegar.

## Plan Change Log

## Review Triage Log

Pasada 1 (quick): medium 0, low 3, false 0, maybe-false 0.

- low, patch: dos orígenes de la misma fecha vinculados al mismo destino repetían la fecha; `origenes` quita repetidos, con spec.
- low, patch: los candidatos de una coincidencia se serializaban sin precargar los campos nuevos; usan la misma `PRECARGA` que la lista.
- low, patch (solo comentario) y rechazado el comportamiento: una jornada ABIERTA con fecha posterior a hoy (cambio de zona) cuenta para «Prefiero reprogramar» y hoy no la lista; es un caso raro y exige guardas nuevas. Se corrigió el comentario que lo negaba.

## Design Notes

Los campos viajan en `Compromiso`, como `restante_*`: la lista ya está cargada y no hace falta otra consulta desde la web. Las fechas se muestran en ISO, como el resto de la interfaz.

## Verification

**Commands:**
- API: `bin/docker-test` -- verde; `swagger/v1/openapi.yaml` sin diferencias tras regenerar.
- Web: `npm run type-check && npm run lint && npm run test:unit -- --run` -- verde.
- Web: `docker compose run --rm e2e` (tras reiniciar `api`) -- verde.
