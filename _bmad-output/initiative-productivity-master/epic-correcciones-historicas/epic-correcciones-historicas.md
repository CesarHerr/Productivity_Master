---
type: epic
title: "Corregir jornadas cerradas con justificación y auditoría (Entrega 1.1)"
parent: initiative-productivity-master
covers: [FR-12]
after: [epic-reprogramacion-y-continuidad, epic-descanso-y-regularizacion]
assignee: ""
risk: high
---

# Corregir jornadas cerradas con justificación y auditoría (Entrega 1.1)

## Description

La persona corrige tiempo registrado, resultado de un compromiso o justificación de una jornada cerrada, sin reabrirla, con justificación y auditoría. Corregir COMPLETADO a REPROGRAMADO crea o vincula su destino en una sola operación.

## Outcome

Los errores pasados se corrigen sin falsear la historia: queda el valor anterior, el nuevo y el motivo.

## Requirements

- R1 (FR-12): ámbitos de corrección con justificación y auditoría, sin reapertura. CA-DEC69-01 a 04, CA-JOR-16, CA-JOR-17, CA-JOR-25, CA-DEC65-09/10.
- R2: COMPLETADO erróneo a CANCELADO o REPROGRAMADO. CA-DEC69-05 a 07.
- R3: destino de la corrección a REPROGRAMADO, aplicado junto con el origen. CA-DEC69-08 a 14.

## Done when

1. Cada corrección guarda el valor anterior, el nuevo, la justificación y el momento, y la jornada sigue CERRADA.
2. Una corrección a REPROGRAMADO con coincidencia sin resolver no se aplica.

## Boundaries

Las revisiones periódicas que deberían conservarse (RF-032) están fuera de la Entrega 1.

## References

- prd — _bmad-output/initiative-productivity-master/prd-productivity-master/prd-productivity-master.md, FR-12
- architecture — _bmad-output/initiative-productivity-master/architecture-entrega-1/architecture-entrega-1.md, AD-2, AD-3, AD-10

## Notes

- Waits on epic-reprogramacion-y-continuidad because: reutiliza reprogramación y coincidencias.
- Waits on epic-descanso-y-regularizacion because: corrige jornadas históricas cerradas.
- Assumption (2026-12-10): corte en cinco historias: cancelado (tracer), reprogramado, justificación, tiempo o cantidad y refactor sweep. Revisable por el PO.
- Assumption (2026-12-10): corregir tiempo o cantidad permite anular, reemplazar o agregar un avance de la fecha de la jornada, sin solapes ni horas futuras; el original se conserva. Revisable.
- Assumption (2026-12-10): el destino de una corrección a REPROGRAMADO es hoy o una fecha futura, como en la reprogramación ordinaria. Revisable.
- Assumption (2026-12-10): solo se corrigen las justificaciones de compromisos CANCELADOS o REPROGRAMADOS, no el motivo de reapertura. Revisable.
