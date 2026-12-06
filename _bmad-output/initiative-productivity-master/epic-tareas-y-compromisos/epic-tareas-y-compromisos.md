---
type: epic
title: "Las tareas se asumen como compromisos y se resuelven antes de cerrar"
parent: initiative-productivity-master
covers: [FR-3, FR-4, FR-6, FR-11]
after: [epic-jornada-de-hoy]
assignee: ""
risk: high
---

# Las tareas se asumen como compromisos y se resuelven antes de cerrar

## Description

La persona crea tareas y las asume como compromisos de una jornada, los completa por confirmación explícita o los cancela con categoría y explicación, y no puede cerrar el día con compromisos pendientes. Incluye finalizar y cancelar definitivamente una tarea.

## Outcome

Al cerrar el día, cada compromiso asumido quedó resuelto de forma explícita y justificada.

## Requirements

- R1 (catálogos): estados de tarea y compromiso, iniciales y separados. CA-DEC62-34 a 41.
- R2 (FR-3): crear una tarea en una jornada abierta crea su compromiso de forma conjunta. CA-DEC62-10 a 17.
- R3 (FR-6, S-02, S-06): planificar en SIN_ABRIR sin abrir; sin compromisos PENDIENTES duplicados de una tarea en el mismo día. CA-DEC60-01, CA-DEC60-03.
- R4 (FR-5, RF-018): completar solo por confirmación explícita en jornada ABIERTA; el cierre exige no tener compromisos PENDIENTES. CA-JOR-04 a 07.
- R5 (FR-11): cancelar con categoría del catálogo y explicación no vacía. CA-DEC65-01 a 06.
- R6 (FR-4, S-08): tarea activa, finalización explícita y cancelación definitiva con resoluciones preparadas, aplicadas en conjunto. CA-DEC62-18 a 33; justificación de la cancelación definitiva según CA-DEC65-07, reutilizando la validación creada en epic-jornada-de-hoy (historia 4).

## Done when

1. Una tarea creada en la jornada abierta aparece como compromiso PENDIENTE sin pasos extra.
2. Cerrar con un compromiso PENDIENTE se rechaza; tras completarlo o cancelarlo con justificación, el cierre funciona.
3. Cancelar definitivamente una tarea con compromisos sin resolver solo se aplica completo, nunca a medias.
4. Todos los CA de R1 a R6 tienen pruebas que los citan.

## Boundaries

Sin avances (epic-avances) ni reprogramación (epic-reprogramacion-y-continuidad); reprogramar dentro de la cancelación definitiva implica desistir de ella (CA-DEC62-33).

## References

- prd — _bmad-output/initiative-productivity-master/prd-productivity-master/prd-productivity-master.md, FR-3, FR-4, FR-6, FR-11 y Catálogos
- alcance — _bmad-output/initiative-productivity-master/prd-productivity-master/entrega-1-propuesta.md, S-02, S-06, S-08
- architecture — _bmad-output/initiative-productivity-master/architecture-entrega-1/architecture-entrega-1.md, AD-2, AD-3, AD-4, AD-6

## Notes

- Waits on epic-jornada-de-hoy because: necesita jornadas abiertas y Calendario.
- Decision: CA-JOR-06 (no cerrar con PENDIENTES) quedó sin implementar en el esqueleto; es parte de R4 (2026-12-05).
