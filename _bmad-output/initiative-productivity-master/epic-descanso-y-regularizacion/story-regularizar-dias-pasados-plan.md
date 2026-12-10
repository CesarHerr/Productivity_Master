---
title: 'Regularizar días pasados'
type: 'feature'
ticket: '2'
created: '2026-12-10'
status: 'built'
baseline_revision: 'api 2e72a5e6f9372d2696b88bf7d80e367c1cf7efc9, web 60d55122eed650a1a2a43e7ed32fded3073164d8'
route: 'full'
route_source: 'auto'
risk: 'high'
review: 'quick'
review_source: 'pinned'
lenses_ran: ['quick']
review_loop_iteration: 0
context: []
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** un día pasado que nunca se abrió no se puede abrir (`APERTURA_FUERA_DE_HOY`) ni aparece en ninguna parte, así que sus compromisos quedan sin cierre (R2, R3).

**Approach:** se permite abrir cualquier fecha pasada en su fecha original; `/hoy` entrega además las fechas pasadas SIN_ABRIR que tienen compromisos, y la web las muestra junto a las anteriores abiertas para abrirlas, resolverlas y cerrarlas o declararlas descanso una por una. `/dia/:fecha` permite abrir una fecha pasada vacía.

## Boundaries & Constraints

**Always:** pendiente de regularizar = fecha anterior a hoy y, o ABIERTA, o SIN_ABRIR con al menos un compromiso en cualquier estado (CA-DEC64-03); una vacía nunca abierta no se lista (CA-DEC64-01), pero se puede abrir; abrir guarda el momento real y la zona actual, y no cambia compromisos; cierre y descanso siguen siendo confirmaciones separadas de la apertura; el contrato solo agrega.

**Never:** abrir fechas futuras; abrir, cerrar o declarar descanso automáticamente; planificar o crear tareas en fechas pasadas; cambiar la regla de fechas de los avances (inicio hoy o ayer); reabrir fechas pasadas; correcciones de jornadas cerradas (épica 6); paginación.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected | Error |
|---|---|---|---|
| Abrir pasada | SIN_ABRIR con compromisos | 200, ABIERTA, misma fecha, `abierta_en` real, compromisos intactos | — |
| Abrir pasada vacía | sin fila | 200, ABIERTA | — |
| Futura | mañana | nada cambia, sin fila nueva | `APERTURA_FUERA_DE_HOY` |
| Ya abierta o cerrada | pasada ABIERTA / CERRADA | nada cambia | `JORNADA_NO_ABRIBLE` |
| Listado | pasada SIN_ABRIR con compromisos (pendientes o ya resueltos) | en `jornadas_sin_abrir_anteriores`, por fecha | — |
| No listadas | SIN_ABRIR vacía; CERRADA; hoy; futura | en ninguna de las dos listas | — |
| Cierre sin abrir | pasada SIN_ABRIR | nada cambia (CA-JOR-19) | `JORNADA_NO_CERRABLE` |

</frozen-after-approval>

## Code Map

API (`productivity-master-api`):
- `app/operations/jornadas/abrir.rb` -- rechaza todo lo que no sea hoy; solo debe rechazar fechas futuras.
- `app/domain/errores.rb` -- mensaje de `APERTURA_FUERA_DE_HOY` («solo hoy») queda falso.
- `app/queries/estado_hoy.rb` -- `anteriores_abiertas`; la lista nueva usa la misma forma (`JornadaAnterior`).
- `spec/swagger_helper.rb` (`EstadoHoy`), `spec/requests/api/v1/jornadas_anteriores_spec.rb`, `jornadas_spec.rb`, `spec/operations/jornadas/abrir_spec.rb`.
- `config/initializers/e2e.rb`, `controllers/api/v1/e2e/jornadas_controller.rb` -- solo crean un ayer ABIERTA.

Web (`productivity-master-web`):
- `src/components/JornadasAnteriores.vue` -- filas con «Cerrar» y «Declarar descanso»; la lista de compromisos va con `abierta` fijo en true; título «Jornadas anteriores abiertas».
- `src/views/HoyView.vue`, `src/stores/hoy.ts` (`recargarCon` recorre las listas).
- `src/views/DiaView.vue`, `src/stores/dia.ts` -- fecha pasada de solo lectura.
- `src/api/mensajes.ts` (`APERTURA_FUERA_DE_HOY` es genérico), `src/__tests__/{HoyView,DiaView}.spec.ts`, `e2e/`.

## Tasks & Acceptance

**Execution:**
- [x] `abrir.rb`, `errores.rb` -- abrir hoy o antes; mensaje «No se puede abrir una jornada futura.».
- [x] `estado_hoy.rb`, `swagger_helper.rb` -- `jornadas_sin_abrir_anteriores`.
- [x] e2e de la API -- `jornada_de_ayer!` admite crear el ayer SIN_ABRIR.
- [x] specs de operación y de request, `openapi.yaml` -- la matriz y el contrato.
- [x] web `api:sync`, `mensajes.ts`, `stores/hoy.ts` (`abrirAnterior`), `stores/dia.ts` (`abrir`).
- [x] `JornadasAnteriores.vue`, `HoyView.vue` -- una sola lista por fecha, «Jornadas anteriores sin cerrar»; en SIN_ABRIR, compromisos de solo lectura y «Abrir».
- [x] `DiaView.vue` -- «Abrir jornada» en una fecha pasada SIN_ABRIR y, abierta, enlace a «Hoy» para resolverla y cerrarla.
- [x] `src/__tests__/{HoyView,DiaView}.spec.ts`, `e2e/regularizacion.spec.ts`.

**Acceptance Criteria:**
- Given un ayer nunca abierto con un pendiente, when entro en «Hoy», lo abro, lo completo y confirmo el cierre, then desaparece de la lista y `/dia/:fecha` lo muestra CERRADA con su fecha (CA-JOR-13 a 15, 20, 24).
- Given dos días sin cerrar, then cada uno se resuelve y cierra por separado, y hoy se puede abrir sin cerrarlos (CA-JOR-26 a 28).
- Given una fecha pasada vacía, then no figura como pendiente, y desde `/dia/:fecha` la puedo abrir y luego cerrar o declarar descanso en «Hoy».

## Implementation Notes

## Plan Change Log

## Review Triage Log

Pasada 1 (quick): medium 1, low 1, false 0, maybe-false 0.

- medium, patch: en «Hoy», una recarga fallida tras abrir se mostraba como apertura fallida; la fila queda abierta con la jornada que devolvió la API, con test.
- low, patch: en `/dia`, la respuesta tardía tras abrir podía reemplazar otra fecha ya en pantalla; ahora solo se aplica a la misma fecha.

## Design Notes

La lista nueva es un campo aparte en vez de ensanchar `jornadas_anteriores_abiertas`, cuyo nombre y sentido quedan intactos (AD-8); la web las une y ordena por fecha. Riesgo alto: cambia quién puede abrir fechas pasadas y qué se le exige regularizar a la persona.

## Verification

**Commands:**
- API: `bin/docker-test` -- verde; contrato regenerado.
- Web: `npm run type-check && npm run lint && npm run test:unit -- --run` -- verde.
- Web: `docker compose run --rm e2e` -- verde.
