---
title: 'Refactor sweep'
type: 'refactor'
ticket: '6'
created: '2026-12-14'
status: 'built'
route: 'oneshot'
route_source: 'auto'
risk: 'low'
review: 'quick'
review_source: 'pinned'
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** la épica 10 dejó tres cosas por cerrar: el campo `asignado` de la tarea, que solo se conservó «hasta 10.6» y duplica a `asignados`; una carrera sin probar (invitar a la misma persona dos veces a la vez); y ninguna prueba que fije el aislamiento entre dos equipos en todas las rutas.

**Approach:** retirar `asignado` de la API y de la web, y añadir una prueba de carrera con dos conexiones y una de aislamiento entre equipos. Solo cambia el contrato al quitar un campo que la web ya no lee.

</frozen-after-approval>

## Implementation Notes

API:
- `TareaJson`, `spec/swagger_helper.rb` y `swagger/v1/openapi.yaml` sin `asignado`; `tareas_equipo_spec.rb` lee `asignados`.
- `spec/operations/equipos/invitar_carrera_spec.rb` (sin transacción por ejemplo): dos `Invitar` a la vez a la misma persona terminan con una invitación `PENDIENTE` y una `INVITACION_DUPLICADA`; decide el índice único de pendientes.
- `spec/requests/api/v1/aislamiento_equipos_spec.rb`: el líder de otro equipo y un miembro de otro equipo reciben 404 en las 14 rutas que llegan a un proyecto, tarea o invitación ajenos (tablero, avance, renombrar, archivar, invitar, crear/editar/asignar/quitar/cerrar/incorporar/finalizar tarea, aceptar y rechazar) y nada cambia; las listas de cada equipo no mezclan proyectos.

Web: `TareasView.vue` decide «es de equipo» con `asignados.length`; el contrato y `schema.d.ts` se regeneran y los fixtures pierden `asignado`.

Sigue diferido: no hay baja de miembros en la épica, así que «una persona que deja el equipo conserva su asignación y sus justificaciones» (10.3, 10.4, 10.5) queda para cuando exista esa historia. Se anota en `deferred-work.md`.

## Review Triage Log

Revisión del diff hecha en línea.

| Hallazgo | Veredicto | Ruta | Evidencia |
|---|---|---|---|
| `cierre_lider` respondía 422 en la prueba de aislamiento por faltar `accion` | low | patch | el cuerpo lleva `accion: "COMPLETAR"`; el 404 de un ajeno se resuelve antes de validar |

## Verification

- API `bin/docker-test` -- 757 ejemplos, 0 fallos; `rubocop` sin ofensas; contrato regenerado.
- Web: Vitest 240, `type-check` y `lint` limpios; e2e completo (46) verde.
