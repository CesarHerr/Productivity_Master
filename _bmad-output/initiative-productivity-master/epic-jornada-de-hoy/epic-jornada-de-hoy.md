---
type: epic
title: "La persona entra y gestiona la jornada de hoy"
parent: initiative-productivity-master
covers: [FR-5, FR-7, FR-8]
after: []
assignee: ""
status: done
risk: medium
---

# La persona entra y gestiona la jornada de hoy

## Description

La persona inicia sesión y ve su día local según la zona del navegador. Puede abrir y cerrar manualmente la jornada de hoy, cerrar individualmente jornadas anteriores que quedaron abiertas y reabrir con justificación la de hoy. Incluye la base de la plataforma: repos, CI, contrato de API y login.

## Outcome

El propietario abre y cierra su día en la aplicación sin ambigüedad sobre qué fecha es, aunque cambie de zona horaria.

## Requirements

- R1 (FR-8): fecha local y cambio de día según la zona del navegador; adopción, respaldo y selección de zona; cambios de zona sin reasignar historial. CA-DEC68-01 a 10, CA-DEC68-20 a 28.
- R2 (FR-5): ciclo SIN_ABRIR → ABIERTA → CERRADA con apertura y cierre manuales, jornada vacía y momentos reales. CA-JOR-01 a 03, 07 a 09, 18, 19, 21, 23, 24.
- R3 (FR-5, jornadas abiertas simultáneas): abrir hoy aunque haya anteriores abiertas y cerrarlas individualmente. CA-JOR-26, CA-JOR-27, CA-DEC64-05 a 07.
- R4 (FR-7): reapertura justificada del mismo día con historial de acciones. CA-DEC61-01 a 08, CA-DEC68-03, CA-DEC65-07/08 (justificación sin categoría).
- R5 (S-01): un único usuario con login, sin registro público.

## Done when

1. Con el navegador en dos zonas distintas, "hoy" y la fecha de una jornada abierta se comportan como R1, verificado por pruebas.
2. Un día vacío se abre y cierra desde la web, y el historial guarda ambas acciones con su momento real.
3. Una jornada anterior abierta se cierra individualmente sin bloquear la apertura de hoy.
4. La jornada de hoy se reabre con justificación y vuelve a cerrarse; el historial distingue las cuatro acciones.
5. La CI de ambos repos pasa, incluida la verificación del contrato.

## Boundaries

Jornadas sin compromisos. Bloquear el cierre por compromisos pendientes (CA-JOR-06) es de epic-tareas-y-compromisos; abrir jornadas pasadas para regularizar (CA-JOR-20) y el descanso son de epic-descanso-y-regularizacion; la revisión periódica (CA-JOR-28, FR-10) está fuera de la Entrega 1.

## References

- prd — _bmad-output/initiative-productivity-master/prd-productivity-master/prd-productivity-master.md, FR-5, FR-7, FR-8 y secciones DEC-61, DEC-64, DEC-68
- architecture — _bmad-output/initiative-productivity-master/architecture-entrega-1/architecture-entrega-1.md, AD-5, AD-6, AD-7, AD-8, AD-10
- repo — productivity-master-api, productivity-master-web

## Notes

- Decision: tracer bullet = historia 1 (navegador → web → API → PostgreSQL con login y jornada de hoy), ya construida (2026-12-05).
- Decision: las historias 2, 3 y 4 van en serie porque las tres cambian la vista de hoy, el controlador de jornadas y la consulta EstadoHoy (2026-12-05).
- Handoff: la historia 4 crea la validación de justificación de texto no vacío (CA-DEC65-04/07/08); epic-tareas-y-compromisos la reutiliza y le agrega categorías.
- Decision: la historia 1 (esqueleto) se construyó antes de existir esta épica; se registra a posteriori (2026-12-05).
- Decision: por ahora la apertura solo acepta la fecha de hoy (código APERTURA_FUERA_DE_HOY); la apertura histórica llega con epic-descanso-y-regularizacion (2026-12-05).
- Decision: la historia 6 (sistema visual con Hallmark) va antes de la 3, para que las pantallas siguientes se construyan sobre ese sistema y no haya que rehacerlas. El PO eligió esta opción (2026-12-06).
- Decision: la historia 7 (CI del web con e2e de Playwright contra la API) se agregó para cumplir el punto 5 de "Done when" (2026-12-06).
- Cierre: historias 1 a 7 construidas y mergeadas; la CI de api y web pasa, incluida la verificación del contrato. Épica cerrada (2026-12-06).
