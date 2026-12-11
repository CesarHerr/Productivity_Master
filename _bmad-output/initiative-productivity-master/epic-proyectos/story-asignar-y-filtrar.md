---
title: 'Asignar y filtrar'
type: 'feature'
ticket: '2'
created: '2026-12-11'
status: 'built'
route: 'full'
risk: 'low'
review: 'quick'
---

## Intent

**Problem:** Una tarea solo podía entrar a un proyecto al crearla (épica 9, R2 y R4).

**Approach:** `PATCH /tareas/:id` acepta `proyecto_id` opcional (ausente conserva, `null` quita); el cambio entra en el historial de ediciones como `proyecto_id`. La pantalla Tareas filtra en el cliente por proyecto o «Sin proyecto».

## Decisiones

- Solo un cambio real de proyecto se registra en `tarea_ediciones`; enviar el mismo no registra nada.
- El filtro no llama a la API: la lista de activas ya está cargada.
- El selector de edición envía `proyecto_id` solo si cambió.
- Un proyecto ajeno o un id no entero responde `NO_ENCONTRADO` (AD-7).

## Hallazgo

Al reasignar con el filtro activo la fila se desmonta antes de emitir `cerrar`; `confirmarEdicion` cierra ahora el formulario por sí misma. Lo encontró el e2e.

## Verification

- API: rspec 594 ejemplos, 0 fallos; contrato regenerado.
- Web: Vitest 202, lint, type-check, api:check; e2e `proyectos.spec.ts` pasa (la suite completa pasó salvo ese test, antes de la corrección).
