---
title: 'Tareas activas y planificar hoy sin abrir'
type: 'feature'
ticket: '5'
created: '2026-12-09'
status: 'built'
baseline_revision: 'api 68d4e60; web 21a0f32'
route: 'full'
route_source: 'auto'
risk: 'medium'
review: 'quick'
review_source: 'auto'
context: []
---

## Intent

**Problem:** una tarea solo nacía junto a un compromiso en una jornada ABIERTA; no había dónde ver las tareas activas ni planificar hoy sin abrir la jornada (R3, R6).

**Approach:** la API lista las tareas ACTIVAS con `planificada_hoy`, crea una tarea sin jornada e incorpora una tarea a hoy (SIN_ABRIR o ABIERTA) sin abrirla. La web añade `/tareas` y la meta en el formulario.

## Contract

- `GET /api/v1/tareas`: `{ tareas: [Tarea + planificada_hoy] }`, la más reciente primero; incluye tareas sin compromisos (CA-DEC62-18) y con el compromiso cancelado (CA-DEC62-20).
- `POST /api/v1/tareas` con `planificar_hoy: false`: crea solo la tarea (201 `{ tarea }`), sin jornada ni zona. Sin ese campo se mantiene el comportamiento de la 2.2.
- `POST /api/v1/tareas/:id/incorporacion_hoy`: 201 `{ compromiso, creado: true }`, o 200 `creado: false` con el PENDIENTE existente de hoy (S-06).

| Escenario | Resultado |
|---|---|
| Tarea no ACTIVA | 422 `TAREA_NO_ACTIVA` |
| Jornada de hoy CERRADA | 422 `JORNADA_NO_PLANIFICABLE` |
| Sin zona | 422 `ZONA_REQUERIDA` |
| Tarea ajena o inexistente | 404 |

## Decisions

- La jornada se obtiene con `Jornada.para` y se bloquea antes que la tarea (AD-10), igual que en la cancelación definitiva; abrir la jornada no ocurre nunca aquí (CA-DEC60-01).
- Los valores planificados del compromiso copian la meta de la tarea en ese momento (CA-DEC62-15).
- El formulario "Nueva tarea" de Hoy no cambia de reglas: sigue exigiendo jornada ABIERTA. En SIN_ABRIR se planifica desde Tareas activas, y Hoy lista lo planificado sin acciones.
- La meta (sin meta, minutos, o cantidad con unidad) se pide en ambos formularios; cierra el diferido de la 2.2.
- Fuera de alcance: planificar en fechas futuras (historia 6) y cancelar o finalizar desde Tareas activas (8).

## Verification

API: RSpec 209 ejemplos, rubocop y brakeman limpios, contrato regenerado (api #14). Web: Vitest 57, type-check, lint y Playwright (chromium) del flujo crear → planificar → Hoy SIN_ABRIR con un compromiso → abrir sin duplicar (web #13). La revisión con subagentes no se ejecutó.
