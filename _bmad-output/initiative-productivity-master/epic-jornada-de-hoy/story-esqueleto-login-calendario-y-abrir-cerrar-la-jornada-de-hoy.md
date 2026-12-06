---
id: 1
type: story
title: "Esqueleto: login, Calendario y abrir/cerrar la jornada de hoy"
parent: epic-jornada-de-hoy
covers: [R1, R2, R5]
after: []
hitl: true
risk: medium
---

# Esqueleto: login, Calendario y abrir/cerrar la jornada de hoy

## Description

Repos api y web con CI y contrato OpenAPI, login de un usuario, Calendario por X-Time-Zone y apertura/cierre de la jornada de hoy sin compromisos.

## Acceptance Criteria

Verify: Playwright entra, abre y cierra la jornada de hoy; RSpec cubre CA-JOR-02/03/08/09/19 y CA-DEC68-01/20/23/26/27.

## References

- parent — _bmad-output/initiative-productivity-master/epic-jornada-de-hoy/epic-jornada-de-hoy.md

## Notes

- Decision: construida el 2026-12-05 antes de que existiera la épica, con commits directos a develop (api 1d777b5, web f401dd2); desde entonces todo va por rama y PR (2026-12-05).
- Decision: la apertura solo acepta la fecha de hoy (APERTURA_FUERA_DE_HOY); la histórica es de epic-descanso-y-regularizacion (2026-12-05).
- Decision: el cierre aún no bloquea por compromisos PENDIENTES (CA-JOR-06); es de epic-tareas-y-compromisos, R4 (2026-12-05).
- Decision: la UI muestra un aviso cuando falta zona, pero no ofrece elegirla; la selección es la historia 2 (2026-12-05).
