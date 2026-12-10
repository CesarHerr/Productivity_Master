---
type: epic
title: "Descansar y regularizar días pasados sin perder historial"
parent: initiative-productivity-master
covers: [FR-5, FR-9]
after: [epic-reprogramacion-y-continuidad]
assignee: ""
risk: medium
---

# Descansar y regularizar días pasados sin perder historial

## Description

La persona declara descanso en una jornada abierta tras resolver o trasladar sus compromisos, y regulariza una por una las jornadas pasadas que tienen compromisos sin cierre, conservando su fecha original.

## Outcome

Los días de descanso y los días olvidados quedan cerrados de forma honesta, sin penalización injusta ni pérdida de historial.

## Requirements

- R1 (FR-5, descanso): descanso solo en ABIERTA, con compromisos resueltos o trasladados. CA-JOR-10 a 12, CA-JOR-22.
- R2 (FR-5, regularización): apertura y cierre individuales de jornadas históricas en su fecha original. CA-JOR-13 a 15, CA-JOR-20.
- R3 (FR-9): fechas pasadas vacías nunca abiertas no exigen regularización. CA-DEC64-01 a 04.
- R4 (FR-7, descanso): reabrir hoy desde descanso retirando la marca en una operación conjunta. CA-DEC61-09 a 14.

## Done when

1. Un día con compromisos sin cerrar aparece para regularizar y se cierra conservando su fecha y los momentos reales.
2. Un día de descanso queda CERRADA con marca de descanso, sin compromisos PENDIENTES.
3. Los días vacíos nunca abiertos no aparecen como pendientes.

## Boundaries

Sin correcciones de jornadas cerradas (epic-correcciones-historicas).

## References

- prd — _bmad-output/initiative-productivity-master/prd-productivity-master/prd-productivity-master.md, FR-5, FR-9 y sección DEC-61 sobre descanso
- architecture — _bmad-output/initiative-productivity-master/architecture-entrega-1/architecture-entrega-1.md, AD-5, AD-6

## Notes

- Waits on epic-reprogramacion-y-continuidad because: el descanso puede trasladar compromisos reprogramándolos.
- Decision: la apertura de fechas pasadas (hoy rechazada con APERTURA_FUERA_DE_HOY) se habilita aquí, en R2 (2026-12-05).
- Decision (2026-12-10): cualquier fecha pasada se puede abrir, cerrar o declarar descanso, también una sin compromisos y nunca abierta; esta sigue sin exigir regularización (R3).
- Decision (2026-12-10): el descanso se puede declarar en cualquier jornada ABIERTA, también en una pasada que se está regularizando.
- Decision (2026-12-10): corte en cuatro historias aprobado: descanso (tracer), regularización, reapertura desde descanso y refactor sweep.
