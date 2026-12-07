---
type: epic
title: "Los avances se registran en su fecha real sin doble conteo"
parent: initiative-productivity-master
covers: [FR-1, FR-6, FR-8]
after: [epic-tareas-y-compromisos]
assignee: ""
risk: medium
---

# Los avances se registran en su fecha real sin doble conteo

## Description

La persona registra tiempo o cantidad sobre los compromisos de una jornada abierta. Cada avance pertenece a la fecha local de inicio de su sesión y el progreso acumulado de la tarea se calcula sin duplicar esfuerzo.

## Outcome

El propietario ve cuánto avanzó cada tarea y cada día, y esas cifras coinciden con el trabajo que hizo realmente.

## Requirements

- R1 (RF-016, S-03, S-04): registrar tiempo o cantidad sobre un compromiso de una jornada ABIERTA; meta opcional en minutos o cantidad. CA-DEC60-02, CA-DEC60-04.
- R2 (FR-1, RF-017): avances atribuidos a su fecha real; progreso acumulado por tarea sin doble conteo. CA-DEC62-05, CA-DEC62-06, CA-DEC62-16, CA-DEC62-39 (la parte de avances).
- R3 (FR-8): sesiones que cruzan medianoche o cambian de zona se atribuyen a la fecha de inicio. CA-DEC68-11 a 19.
- R4 (S-05): solo recuentos y sumas por día y por tarea, sin porcentajes.

## Done when

1. Una sesión 23:40–00:20 suma 40 minutos a la fecha de inicio y a ningún otro día.
2. En SIN_ABRIR no se puede registrar avance; tras abrir, sí.
3. El progreso acumulado de una tarea es igual a la suma de sus avances.

## Boundaries

Sin reprogramación: conservar avances al reprogramar es de epic-reprogramacion-y-continuidad.

## References

- prd — _bmad-output/initiative-productivity-master/prd-productivity-master/prd-productivity-master.md, FR-1, FR-6 y secciones DEC-68 sobre avances y sesiones
- alcance — _bmad-output/initiative-productivity-master/prd-productivity-master/entrega-1-propuesta.md, S-03, S-04, S-05
- architecture — _bmad-output/initiative-productivity-master/architecture-entrega-1/architecture-entrega-1.md, AD-4, AD-5

## Notes

- Waits on epic-tareas-y-compromisos because: los avances pertenecen a compromisos.
- Decision: recibe de epic-tareas-y-compromisos CA-DEC62-16 y la parte de avances de CA-DEC62-39 (2026-12-06).
