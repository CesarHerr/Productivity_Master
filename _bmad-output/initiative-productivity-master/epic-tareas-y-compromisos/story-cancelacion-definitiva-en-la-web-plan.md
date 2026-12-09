---
title: 'Cancelación definitiva en la web'
type: 'feature'
ticket: '8'
created: '2026-12-09'
status: 'in-review'
baseline_revision: 'api 0394620; web e4278db'
route: 'full'
route_source: 'auto'
risk: 'medium'
review: 'quick'
review_source: 'auto'
context: []
---

## Intent

**Problem:** la API ya cancela definitivamente una tarea (story 7), pero la web no tiene cómo mostrar los compromisos sin resolver, preparar una resolución por cada uno y confirmar (R6).

**Approach:** en `/tareas`, cada tarea activa abre un formulario con los compromisos sin resolver, una resolución preparada por cada uno (sin efectos) y la justificación; solo la confirmación final llama a la API. `PreparacionResoluciones` es un componente aparte que la historia 9 reutiliza.

## Contract

`GET /api/v1/tareas` añade a cada tarea `compromisos_sin_resolver`: `[{ id, fecha, jornada_estado, lock_version, acciones }]`, sus PENDIENTES por fecha. `acciones` es `[CUMPLIR, CANCELAR]` en una jornada ABIERTA y `[CANCELAR]` en una SIN_ABRIR: la regla vive en la API (AD-1). La web envía `POST /tareas/:id/cancelacion_definitiva` (story 7).

## Decisions

- Faltaba en la API quién dice las acciones permitidas, que el ticket da por existente: se añadió en la lista de tareas activas (api #16), sin endpoint nuevo.
- Una fila de un día sin abrir muestra "solo se puede cancelar" y trae la cancelación ya elegida; en una jornada abierta la persona elige "Cumplido" o "Cancelar" y no hay valor por defecto (CA-DEC62-27).
- "Volver sin cambios" y "Prefiero reprogramar" hacen lo mismo por ahora: cierran el formulario sin aplicar nada (CA-DEC62-30, 33, decisión de la épica). El enlace a reprogramar llega con su épica.
- El botón de confirmar queda desactivado sin justificación o con alguna resolución incompleta; la API vuelve a validar (CA-DEC62-22, 28).
- Un solo formulario abierto a la vez. Tras confirmar se recarga la lista; si la recarga falla, la fila se quita localmente.

## Verification

Web: Vitest 71 (CA-DEC62-26, 27, 29, 30, 31, 33 y 40), type-check, lint y Playwright (chromium, Docker): abandonar con todo preparado no cambia nada y confirmar cancela la tarea, cumple el compromiso de hoy y cancela el futuro. API: RSpec 240, contrato regenerado con solo adiciones. La revisión con subagentes no se ejecutó.
