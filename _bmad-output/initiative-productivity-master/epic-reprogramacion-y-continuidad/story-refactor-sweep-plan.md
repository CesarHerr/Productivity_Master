---
title: 'Refactor sweep de la épica Reprogramación y continuidad'
type: 'refactor'
ticket: '5'
created: '2026-12-10'
status: 'built'
baseline_revision: '1807f35340ff7580a3d414b395bf08601d3b28e9'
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

**Problem:** la épica dejó copias: el nacimiento de un compromiso PENDIENTE (tres operaciones), los campos de categoría y explicación (formularios de cancelar y reprogramar), la preparación de los specs nuevos y los pasos repetidos del e2e. Ningún plan ni revisión dejó algo diferido.

**Approach:** dejar cada una en un solo sitio, sin cambiar comportamiento.

## Boundaries & Constraints

**Always:** mismas respuestas de la API, mismo DOM accesible (etiquetas, nombres, foco, `aria-invalid`) y misma apariencia; los tests existentes siguen probando lo mismo.

**Never:** cambiar `openapi.yaml`, migraciones o textos; corregir hallazgos rechazados en las revisiones (cambian comportamiento); tocar `PreparacionResoluciones.vue`, los envoltorios `ocupado` de `HoyView.vue` (anteriores a la épica) ni el fixture `E2e.jornada_de_ayer!`.

</frozen-after-approval>

## Code Map

API (`productivity-master-api`):
- `app/operations/compromisos/reprogramar.rb` (`crear_continuacion`), `tareas/incorporar.rb` y `tareas/crear.rb` (`crear_compromiso`) -- mismo bloque: estado inicial de `Transiciones::MAPAS`, `create!` y transición desde nil. Cada una conserva sus columnas planificadas.
- `app/operations/application_operation.rb` -- base de las tres; recibe el helper privado.
- `spec/operations/compromisos/{reprogramar,continuar_con_lo_restante,ver_origen_y_destino}_spec.rb` -- repiten `travel_to`, `hoy`, `user`, `calendario`, `jornada`, `tarea`, `reprogramar` y `serializar`.
- `spec/support/`, `spec/rails_helper.rb` -- ver cómo se cargan los soportes.

Web (`productivity-master-web`):
- `src/components/ListaCompromisos.vue` (form de cancelar, `.compromiso__campos`, `.compromiso__texto`) y `FormularioReprogramacion.vue` -- mismas dos etiquetas y mismos estilos. En reprogramar comparten rejilla con fecha y cantidad: el componente nuevo debe ser de varias raíces.
- `e2e/reprogramacion.spec.ts` -- fecha relativa (3 veces), abrir jornada y crear tarea (2), rellenar el formulario (3).

## Tasks & Acceptance

**Execution:**
- [x] API `application_operation.rb`, `reprogramar.rb`, `incorporar.rb`, `crear.rb` -- un helper `crear_compromiso(tarea, jornada, ahora, **planificado)`.
- [x] API `spec/support/reprogramacion_helpers.rb` y los tres specs -- contexto compartido.
- [x] Web `src/components/CamposJustificacion.vue` -- categoría y explicación con `v-model`, deshabilitado, código a marcar y foco de cada campo.
- [x] Web `ListaCompromisos.vue`, `FormularioReprogramacion.vue` -- usarlo.
- [x] Web `e2e/reprogramacion.spec.ts` -- helpers locales.

**Acceptance Criteria:**
- Given la suite anterior, when corro RSpec, Vitest y Playwright, then pasan los mismos casos sin cambiar sus aserciones.
- Given el contrato regenerado, then `openapi.yaml` no tiene diferencias.
- Given un rechazo por categoría o explicación al cancelar o reprogramar, then el foco y la marca van al mismo campo que antes.

## Implementation Notes

- Implementado directamente, sin subagente de código (preferencia del PO). `baseline_revision` es la de la API; la web partió de 8a3bb22.
- El helper es `ApplicationOperation#crear_compromiso(tarea, jornada, user:, ahora:, **planificado)`.
- Verificado: 382 RSpec, 119 Vitest, 19 Playwright, type-check, lint, rubocop, brakeman y `openapi.yaml` sin diferencias.

## Plan Change Log

## Review Triage Log

Pasada 1 (quick): medium 1, low 2, false 0, maybe-false 0.

- medium, patch: al pasar el formulario de cancelar a una fila superior, el foco acababa en `<body>` porque el desmontaje del anterior borraba la referencia; reproducido con un test, que queda en `ListaCompromisos.spec.ts`.
- low, patch: el e2e 60/35/25 seguía rellenando el formulario a mano; usa `prepararReprogramacion`.
- low, patch: el soporte de los specs no tenía el nombre del plan; renombrado a `spec/support/reprogramacion_helpers.rb`.

## Verification

**Commands:**
- API: `bin/docker-test`, rubocop y brakeman -- verdes; `swagger/v1/openapi.yaml` sin diferencias tras regenerar.
- Web: `npm run type-check && npm run lint && npm run test:unit -- --run` -- verde.
- Web: `docker compose run --rm e2e` (tras reiniciar `api`) -- verde.
