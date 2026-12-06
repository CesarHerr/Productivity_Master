---
title: 'Refactor sweep: exigir lock_version en cierre y reapertura'
type: 'refactor'
ticket: '5'
created: '2026-12-06'
status: 'built'
baseline_revision: 'api 30270c524bf2ac2248fa35a70ee65e3ef7c478ae; web 7bbd6e3112d623d831349ae90617b6cc7fb44beb'
route: 'oneshot'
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

**Problem:** El único hallazgo diferido que queda abierto en la épica (`deferred-work.md`; el de la cookie de Vite ya se hizo en 1.6) es este: `POST /jornadas/:fecha/cierre` y `POST /jornadas/:fecha/reapertura` aceptan peticiones sin `lock_version`. Sin ese campo no hay control de concurrencia (AD-10), y el contrato lo declara opcional.

**Approach:** Las operaciones `Jornadas::Cerrar` y `Jornadas::Reabrir` exigen un `lock_version` entero antes de tomar el lock. Si falta o no es un entero, responden 422 `VERSION_REQUERIDA` y no cambia nada. El contrato marca el cuerpo y `lock_version` como requeridos, y la web regenera sus tipos y añade el mensaje del código nuevo. La web ya siempre lo envía, así que la persona no nota ningún cambio. Las specs que hoy no lo envían pasan a enviarlo, y una spec nueva cubre su ausencia en ambos endpoints.

</frozen-after-approval>

## Implementation Notes

Ruta oneshot: son unas 60 líneas en dos operaciones, sus specs, el contrato y un mensaje de la web.

- Implementado directamente; la revisión usó un subagente. Ramas `refactor/1-5-lock-version-requerido` en api y web.
- API: `ApplicationOperation#version_requerida!` acepta solo un `Integer` entre 0 y 2³¹−1 (la columna es de 4 bytes). `Cerrar` y `Reabrir` lo llaman antes de la transacción, así que una petición inválida no toma el lock. En `Reabrir` va después de la justificación. `lock_version:` es ahora un argumento obligatorio de ambas operaciones.
- Specs: el 422 desde SIN_ABRIR y el 404 de otro usuario ahora envían `lock_version: 0`. Dos ejemplos nuevos (AD-10) cubren cuerpo vacío, `null`, texto y un entero fuera de rango en cierre y reapertura.
- Web: `npm run api:sync` y el mensaje de `VERSION_REQUERIDA`. `endpoints.ts` ya enviaba siempre la versión.
- Verificado: RSpec 44/44, rubocop limpio, contrato regenerado, `api:check`, Vitest 19/19, type-check, lint y el e2e en Docker contra la API con el cambio.

## Review Triage Log

Pase 1 (lente quick): 3 hallazgos (0 high, 0 medium, 2 low, 1 diferido). Dos se corrigen como parches y uno se difiere.

| Hallazgo | Veredicto | Ruta | Evidencia / acción |
|---|---|---|---|
| Un `lock_version` entero enorme pasa la guarda y da 500 (`ActiveModel::RangeError`, columna de 4 bytes) | low | patch | Reproducible con `{"lock_version": 9999999999}`; ya pasaba con `.to_i`. La guarda ahora exige el rango 0..2³¹−1 y las specs prueban `2**40`. |
| La spec nueva del cierre comprueba menos que la de reapertura | low | patch | Ahora comprueba `cerrada_en: nil` y que siga habiendo una sola transición. |
| `VERSION_REQUERIDA` no está en `app/domain/errores.rb` ni nombrado en el contrato (AD-9) | low | defer | Ya pasaba antes del cambio: ningún código salvo `ZONA_REQUERIDA` vive en `Errores`, y el contrato documenta los 422 por estado con el esquema `Error`, sin listar códigos. Se anota en deferred-work. |

Tras los parches: RSpec 44/44, rubocop limpio y el contrato sin cambios.

## Verification

**Commands:**
- `cd ../productivity-master-api && bin/docker-test && bin/rails rswag:specs:swaggerize && bin/rubocop` -- expected: verde y contrato regenerado.
- `cd ../productivity-master-web && npm run api:check && npx vitest run && npm run type-check && npm run lint` -- expected: todo verde.
- `cd ../productivity-master-web && docker compose run --rm e2e` -- expected: pasa.
