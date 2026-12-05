---
title: Alcance de la Entrega 1 y supuestos de trabajo
status: APROBADO
created: 2026-12-05
approved: 2026-12-05
---

# Propuesta — Alcance de la Entrega 1 (ciclo diario) y supuestos de trabajo

**Estado:** APROBADO por el Product Owner el 2026-12-05 (alcance, Entrega 1.1, exclusiones y supuestos S-01 a S-08). Los supuestos siguen siendo revisables y no resuelven las decisiones pendientes que cubren. No modifica decisiones CONFIRMADAS del PRD ni del descubrimiento; el stack vigente se mantiene (Vue 3 + TypeScript, Rails API-only, PostgreSQL — RNF-001/DEC-35).

## Motivo

El PRD acumula 161 criterios CONFIRMADOS, casi todos sobre el ciclo diario, y quedan abiertos DEC-63, DEC-66 y DEC-70 a DEC-75, además de los pendientes parciales de DEC-62 y DEC-67. Resolver todos antes de implementar retrasa indefinidamente la primera versión usable. Se propone:

1. Congelar el alcance de una **Entrega 1** que ya está suficientemente especificada (corresponde a la entrega incremental (1) PROPUESTA en DEC-48).
2. Cubrir los huecos que la afectan con **SUPUESTOS** explícitos, simples y revisables, en lugar de decisiones definitivas.
3. Pasar a arquitectura e implementación de esa entrega; los casos que aparezcan al usarla vuelven al PRD como decisiones.

## Alcance propuesto — Entrega 1

### Incluido

| Capacidad | Base en PRD / línea base |
|---|---|
| Tareas: crear, editar, meta opcional, identidad persistente, tarea activa, cancelación definitiva justificada | FR-1, FR-2, FR-4; RF-010, RF-012 |
| Jornadas: SIN_ABRIR → ABIERTA → CERRADA, apertura y cierre manuales, jornada vacía, descanso | FR-5; RF-011, RF-015, RF-025 |
| Planificación en SIN_ABRIR; avances y cumplimiento solo en ABIERTA | FR-6 |
| Incorporación automática de tarea nueva a jornada abierta | FR-3 |
| Compromisos: completar (confirmación explícita), cancelar, reprogramar con categoría + texto + fecha destino | FR-1, FR-11; RF-018, RF-026, RF-027 |
| Avances de tiempo y cantidad atribuidos a su fecha real, sin doble conteo | FR-1; RF-016, RF-017, RF-019 |
| Coincidencias en la fecha destino y fechas admisibles de reprogramación | FR-13 (incl. CA-DEC67-13 a 15 si se aprueban) |
| Día calendario según zona del navegador | FR-8 |
| Días pasados vacíos nunca abiertos; regularización individual de jornadas antiguas | FR-9; RF-028 |
| Reapertura justificada del mismo día | FR-7 |
| Historial de cambios de compromisos y jornadas | RNF-002; RF-012 |
| Inicio de sesión de un usuario | ver S-01 |

### Entrega 1.1 (inmediatamente después, ya especificada)

- Correcciones históricas auditadas sin reapertura — FR-12 (DEC-69). Se separa porque agrega un procedimiento completo propio y no es necesario para empezar a usar el ciclo diario.

### Fuera de la Entrega 1

| Capacidad | Motivo |
|---|---|
| Áreas, objetivos e hitos (RF-004 a RF-007) | Sin especificación PRD; DEC-71 y DEC-74 pendientes. Las tareas independientes ya están permitidas (RF-004). |
| Planificación y revisión semanal/mensual (RF-008, RF-029, RF-031) y FR-10 | DEC-73 pendiente; FR-10 solo aplica cuando existan revisiones periódicas. |
| Hábitos y recurrencias (RF-021 a RF-024) | DEC-66 y DEC-75 pendientes. |
| Estadísticas y fórmulas (RF-034 a RF-036) | DEC-63 pendiente; ver S-05. |
| Retiro de tareas de una jornada (RF-013) | Encaje con resoluciones pendiente en DEC-62. |
| Porcentaje como magnitud de avance | DEC-74 pendiente; ver S-04. |
| Personalización temporal (DEC-72) | Se usan los valores confirmados de RF-002. |

## Supuestos de trabajo propuestos

Cada supuesto se identifica como S-nn, es revisable y no reemplaza la decisión pendiente que cubre.

| ID | Cubre | Supuesto |
|---|---|---|
| S-01 | DEC-70 | Un usuario con email y contraseña y sesión del lado del servidor. Todo dato pertenece a un usuario desde el primer día (preparación multiusuario, RF-001); sin registro público ni roles. |
| S-02 | DEC-62 (asignaciones futuras) | Una tarea puede tener fecha prevista. Los compromisos diarios solo nacen al incorporar la tarea a una jornada (FR-3, planificación FR-6) o como continuación de una reprogramación (FR-1). No se generan compromisos futuros por otros medios. |
| S-03 | DEC-62 (avance sin compromiso) | En la Entrega 1 todo avance se registra sobre un compromiso de una jornada ABIERTA. Registrar trabajo sin compromiso previo queda fuera. |
| S-04 | DEC-74 (metas) | Meta opcional de tarea: tiempo en minutos o cantidad con unidad libre, o sin meta. Sin porcentaje, sin agregación hacia objetivos. |
| S-05 | DEC-63 (fórmulas) | La Entrega 1 solo muestra recuentos por estado de compromiso y sumas de tiempo/cantidad registrados por día y por tarea. No calcula porcentajes de cumplimiento. |
| S-06 | DEC-62/DEC-67 (duplicados generales) | Al incorporar una tarea a una jornada donde ya tiene un compromiso PENDIENTE, no se crea otro: se muestra el existente. Los demás casos de coincidencia siguen FR-13. |
| S-07 | DEC-67 (reprogramación al mismo día) | No se permite reprogramar a la misma fecha del compromiso de origen. |
| S-08 | DEC-62 (finalizar tarea vs. resolver compromiso) | Completar un compromiso no completa la tarea; finalizar una tarea es una acción explícita aparte, que exige no dejar compromisos sin resolver (análogo a FR-4). |

## Decisiones del PO (2026-12-05)

1. CA-DEC67-13 a CA-DEC67-15 aprobados sin cambios ([nota DEC-67](decision-dec-67.md)).
2. Alcance de Entrega 1, Entrega 1.1 y exclusiones aprobados.
3. Supuestos S-01 a S-08 aprobados como supuestos de trabajo revisables.
4. Autorizado el inicio de la arquitectura de la Entrega 1 (`bmad-architecture`, modo rápido).
