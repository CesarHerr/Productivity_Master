---
title: 'Refactor sweep'
type: 'refactor'
ticket: '6'
created: '2026-12-11'
status: 'done'
route: 'oneshot'
route_source: 'auto'
risk: 'low'
review: 'quick'
review_source: 'pinned'
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** lo diferido durante la épica 9 es una prueba que falta: nada ejercita la carrera entre archivar un proyecto y asignarle una tarea (diferido en la 9.3).

**Approach:** una prueba con dos conexiones reales que fije el orden de bloqueo, y cerrar la entrada en `deferred-work.md`. Sin cambios de comportamiento.

</frozen-after-approval>

## Implementation Notes

API: `spec/operations/proyectos/archivar_carrera_spec.rb` (sin transacción por ejemplo, limpia lo que crea). Una conexión toma `FOR SHARE` sobre el proyecto como `Tareas::Crear` y guarda una tarea activa; `Archivar` en otra debe esperar y, al soltar, rechazar con `PROYECTO_CON_TAREAS_ACTIVAS`. Comprobado a mano: sin el `lock` de `Archivar` la prueba falla. Rubocop limpio y 630 ejemplos verdes.

Fuera de alcance, sigue abierto: el `aria-busy` de «Libre» en `ListaCompromisos.vue` (viene de la 8.3, épica 8). El recargado del tablero se descartó en la 9.4 sin acción.

## Review Triage Log

Pasada 1 (autorrevisión del diff): 1 hallazgo low.

| Hallazgo | Veredicto | Ruta | Evidencia |
|---|---|---|---|
| El `after` fallaba con `destroy` por la asociación en memoria y dejaba datos en la base de pruebas | low | patch | Borra con SQL; la base de pruebas queda sin usuarios tras la suite. |

## Verification

- API `docker compose exec api bundle exec rspec` -- 630 ejemplos, 0 fallos; `rubocop` sin ofensas.
