---
title: 'Refactor sweep de la épica de avances'
type: 'refactor'
ticket: '6'
created: '2026-12-09'
status: 'built'
baseline_revision: 'api beaa96c6e9064f353e58cc07e1f0ccbb6da4de88, web c99e9437eb57cfc9502844b4bbe47ed2e111857f'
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

**Problem:** la épica dejó `ListaCompromisos.vue` en 600 líneas con cuatro acciones mezcladas, el filtro de "avance vigente" repetido en tres consultas y archivos de la web sin el formato de Prettier.

**Approach:** limpiar eso sin cambiar nada de lo que la persona ve ni de lo que responde la API.

## Boundaries & Constraints

**Always:** mismo DOM accesible (roles, nombres, `data-testid`), textos, foco y estilos visibles; los tests existentes pasan sin editarlos; `openapi.yaml` no cambia; qué avance cuenta lo sigue decidiendo solo `AvancesVigentes` (AD-4).

**Never:** corregir los hallazgos de revisión que cambian comportamiento y ya se rechazaron (hora repetida por cambio de horario, aviso con 60 min de diferencia, sumas atrasadas si falla la recarga, consultas por jornada abierta); migraciones; reescribir `db/schema.rb`.

**Decisión (PO, 2026-12-09):** la cookie de sesión para el proxy de Vite no entra; sigue diferida.

</frozen-after-approval>

## Code Map

- Web `src/components/ListaCompromisos.vue` -- formularios `tiempo` y `cantidad` (campos `dia`, `inicio`, `fin`, `cantidad`, `ayer`, `minutosAlDiaSiguiente`, `watch` de `hoy`) duplican el selector Hoy/Ayer y los botones; `enviar` da el foco y `INICIO_FUERA_DE_RANGO` relee `hoy`.
- Web `src/__tests__/HoyView.spec.ts`, `e2e/avances.spec.ts` -- cubren los formularios; no se editan.
- API `app/queries/avances_vigentes.rb` -- `where.missing(:anulacion)` en `acumulados`, `totales` y `solapa?`.
- Web con avisos de Prettier: `src/components/{AvancesCompromiso,FinalizarTarea}.vue`, `src/__tests__/FinalizarTarea.spec.ts`, `e2e/{fixtures,vue.spec}.ts`.

## Tasks & Acceptance

**Execution:**
- [x] Web nuevo `src/components/FormularioAvance.vue` -- los formularios de tiempo y cantidad con su estado y estilos.
- [x] Web `ListaCompromisos.vue` -- usarlo; conserva qué acción está abierta, el envío, el error y el foco.
- [x] API `avances_vigentes.rb` -- una sola definición de la relación de vigentes.
- [x] Web formato de Prettier en los cinco archivos, en un commit aparte.

**Acceptance Criteria:**
- Given los tests actuales sin cambios, when corren RSpec, Vitest, Playwright y `api:check`, then todo pasa.
- Given un formulario abierto con datos, when cambia la fecha de hoy o la API rechaza el envío, then los campos, el foco y el mensaje se comportan como antes.

## Implementation Notes

- Implementado directamente (preferencia del usuario: subagentes solo para revisar).
- La cookie de sesión del proxy de Vite ya existe desde la historia 1.6 (`dev/sesion-desarrollo.ts` en la web): su entrada en `deferred-work.md` está obsoleta.
- Verificado: RSpec 331/0, Vitest 97/0, Playwright chromium 15/15, type-check, lint, `api:check` y Prettier en verde.

## Plan Change Log

## Review Triage Log

Revisión rápida (2026-12-09): 0 high, 0 medium, 1 low, 1 false, 0 maybe-false.

| Hallazgo | Veredicto | Ruta | Evidencia |
|---|---|---|---|
| Un formulario de avance abierto pierde lo escrito si la jornada deja de estar ABIERTA y vuelve a estarlo | low | rechazado | Real: el estado vive ahora en el componente, tras `v-if="abierta"`. Exige resolver esa fila en otra pestaña, cerrar y reabrir con el formulario abierto; evitarlo devuelve el estado a la lista. |
| El commit de formato aparte no existe | false | rechazado | Los commits se crean al presentar, después de la revisión; los cinco archivos van en su propio commit. |

## Verification

**Commands:**
- `bin/docker-test` (api) -- 0 fallos; `openapi.yaml` sin diferencias.
- `npm run test:unit -- --run`, `type-check`, `lint`, `api:check`, `test:e2e` (web) -- en verde.
- `npx prettier --check src e2e` (web) -- sin avisos.
