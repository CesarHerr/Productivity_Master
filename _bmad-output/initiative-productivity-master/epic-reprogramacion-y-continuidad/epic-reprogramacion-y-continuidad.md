---
type: epic
title: "Reprogramar continúa la misma tarea conservando lo planificado y lo avanzado"
parent: initiative-productivity-master
covers: [FR-1, FR-2, FR-13]
after: [epic-tareas-y-compromisos, epic-avances]
assignee: ""
risk: high
---

# Reprogramar continúa la misma tarea conservando lo planificado y lo avanzado

## Description

La persona reprograma un compromiso a hoy o a una fecha futura con categoría, explicación y fecha destino. El origen queda REPROGRAMADO, intacto, y en el destino nace una continuación de la misma tarea; si ya existe un compromiso de esa tarea ahí, se decide explícitamente.

## Outcome

Postergar trabajo nunca pierde lo planificado, lo avanzado ni el motivo.

## Requirements

- R1 (FR-1): identidad de la tarea entre reprogramaciones, origen conservado y continuación con lo restante. CA-DEC62-01 a 04, CA-DEC62-07 a 09.
- R2 (FR-2): continuar sin meta cuantitativa.
- R3 (FR-13): coincidencias en el destino, candidatos PENDIENTES o resueltos, varios candidatos. CA-DEC67-01 a 12.
- R4 (fechas admisibles, S-07): hoy o posterior, nunca hacia una CERRADA sin reapertura y nunca a la misma fecha. CA-DEC67-13 a 15.

## Done when

1. El caso 60/35/25 del PRD funciona de punta a punta en la web.
2. Reprogramar sobre un PENDIENTE existente pide una decisión explícita y no duplica.
3. Una reprogramación a una fecha pasada o a una jornada CERRADA se rechaza con su código.

## Boundaries

Solo reprogramación ordinaria; las correcciones a REPROGRAMADO son de epic-correcciones-historicas.

## References

- prd — _bmad-output/initiative-productivity-master/prd-productivity-master/prd-productivity-master.md, FR-1, FR-2, FR-13
- alcance — _bmad-output/initiative-productivity-master/prd-productivity-master/entrega-1-propuesta.md, S-06, S-07
- architecture — _bmad-output/initiative-productivity-master/architecture-entrega-1/architecture-entrega-1.md, AD-2, AD-4, AD-10

## Notes

- Waits on epic-tareas-y-compromisos because: necesita compromisos y categorías.
- Waits on epic-avances because: conserva y acumula avances.
