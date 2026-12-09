---
title: 'Finalizar una tarea'
type: 'feature'
ticket: '9'
created: '2026-12-09'
status: 'in-review'
baseline_revision: 'api a315ea4; web eb55f47'
route: 'full'
route_source: 'auto'
risk: 'medium'
review: 'quick'
review_source: 'auto'
context: []
---

## Intent

**Problem:** una tarea ACTIVA solo podía terminar cancelada; no había forma de finalizarla (S-08, R6).

**Approach:** `Tareas::Completar` pasa la tarea de ACTIVA a COMPLETADA con el mismo mecanismo de la cancelación definitiva: una resolución preparada por cada compromiso PENDIENTE, aplicadas juntas en una transacción. La web añade `FinalizarTarea`, que reutiliza `PreparacionResoluciones` (story 8).

## Contract

`POST /api/v1/tareas/:id/finalizacion` con `{ lock_version, resoluciones }` (las mismas que la cancelación definitiva, sin justificación). Responde `{ tarea }` con estado COMPLETADA. Código nuevo `TAREA_NO_COMPLETABLE` (422). Los demás errores son los de la cancelación: `RESOLUCIONES_FALTANTES`, `RESOLUCION_INVALIDA`, `CATEGORIA_REQUERIDA`, `VERSION_REQUERIDA`, 404 y 409.

## Decisions

- Finalizar no pide justificación: CA-DEC65-07 la exige solo para la cancelación definitiva. La transición queda registrada sin explicación.
- Completar un compromiso solo no completa la tarea (CA-DEC62-19); está cubierto por un spec.
- Un compromiso de un día SIN_ABRIR solo se puede cancelar dentro del procedimiento, igual que en la 8; en la web la fila lo explica y trae la cancelación elegida.
- En `/tareas` solo hay un formulario abierto a la vez (cancelar o finalizar); mientras uno está abierto los demás botones se desactivan.
- Se duplicó la estructura de bloqueo de `CancelarDefinitivamente` en lugar de extraerla: queda anotado para el refactor sweep (historia 10).

## Verification

API: RSpec 267 y rubocop (api #17), contrato regenerado con solo adiciones. Web: Vitest 78, type-check, lint y Playwright (chromium, Docker, 10 pruebas) incluida la finalización con un PENDIENTE preparado como cumplido (web #16). La revisión con subagentes no se ejecutó.
