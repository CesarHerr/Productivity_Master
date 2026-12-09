---
title: 'Planificar en fechas futuras'
type: 'feature'
ticket: '6'
created: '2026-12-09'
status: 'done'
baseline_revision: 'api 2d32fd1; web 9215ecb'
route: 'full'
route_source: 'auto'
risk: 'medium'
review: 'quick'
review_source: 'auto'
context: []
---

## Intent

**Problem:** solo se podía planificar hoy; no había una vista de un día concreto ni forma de crear o incorporar tareas en una fecha futura (R3).

**Approach:** la API lee el día de cualquier fecha y planifica en hoy o fechas posteriores con las reglas y el lock de la 5; la web añade `/dia/:fecha` con selector de fecha. `/` sigue siendo hoy.

## Contract

- `GET /api/v1/jornadas/:fecha`: `{ fecha, hoy, jornada, compromisos }` de cualquier fecha (SIN_ABRIR si no hay fila); `hoy` es null sin zona conocida.
- `POST /api/v1/tareas/:id/incorporacion` con `{ fecha }`: 201 `creado: true`, o 200 `creado: false` con el PENDIENTE existente de ese día (S-06). `incorporacion_hoy` se mantiene.
- `POST /api/v1/tareas` acepta `fecha`: crea la tarea y su compromiso en esa jornada sin abrirla.

| Escenario | Resultado |
|---|---|
| Fecha anterior a hoy | 422 `FECHA_PASADA` (código nuevo) |
| Fecha ausente o mal formada | 422 `FECHA_INVALIDA` |
| Jornada CERRADA | 422 `JORNADA_NO_PLANIFICABLE` |
| Tarea no ACTIVA | 422 `TAREA_NO_ACTIVA` |
| Sin zona | 422 `ZONA_REQUERIDA` |

## Decisions

- `Tareas::IncorporarAHoy` pasó a `Tareas::Incorporar` con `fecha:` opcional; `Tareas::Crear` con `fecha:` toma la jornada con `Jornada.para` y `lock!` antes de crear la tarea (AD-10).
- Una jornada futura no se abre nunca aquí; la vista no ofrece abrirla (`Jornadas::Abrir` ya rechaza fechas distintas de hoy).
- La vista del día de hoy redirige a `/`; sin zona también, para elegirla allí. Una fecha pasada se muestra de solo lectura, sin formulario.
- La web marca "EN ESTE DÍA" a partir de los compromisos PENDIENTES del día que lista la API; la API sigue siendo quien evita duplicados.
- La épica de reprogramación reutiliza `/dia/:fecha` como destino.

## Verification

API: RSpec 239 ejemplos, rubocop y brakeman limpios, contrato regenerado (api #15). Web: Vitest 64, type-check, lint y Playwright (chromium, Docker) de planificar para mañana sin tocar hoy, incorporar una tarea activa una sola vez y rechazo de fecha pasada (web #14). La revisión con subagentes no se ejecutó.
