---
type: epic
title: "Trabajar proyectos en equipo con un líder"
parent: initiative-productivity-master
covers: []
after: []
assignee: ""
risk: high
---

# Trabajar proyectos en equipo con un líder

## Description

Un usuario con perfil líder crea proyectos que ve su equipo y los asigna a una o varias personas. Cada persona trabaja tareas individuales y tareas de sus proyectos.

## Outcome

Un equipo sigue sus proyectos en la aplicación y su líder sabe qué avanzó, qué no y por qué.

## Requirements

- R1 (PO, 2026-12-11): crear un equipo; quien lo crea es su líder. Invitar por email a usuarios registrados, que aceptan o rechazan.
- R2 (PO, 2026-12-11): un proyecto grupal pertenece a un equipo, lo ven sus miembros y lo administra el líder.
- R3 (PO, 2026-12-11): el líder y los miembros crean tareas en un proyecto grupal; una tarea pertenece a un solo proyecto.
- R4 (PO, 2026-12-11): una tarea se asigna a una persona; después a varias, con compromisos, avances y estado propios de cada asignación.
- R5 (PO, 2026-12-11): el líder ve las tareas del proyecto y su avance, la categoría de cada justificación y la explicación solo si la persona la comparte.
- R6 (PO, 2026-12-11): ninguna persona ve proyectos de equipos ajenos ni las tareas individuales de otra.

## Done when

1. Crear un equipo, invitar a una persona que acepta, crear un proyecto grupal y trabajar en él una tarea asignada.
2. El líder ve el avance de las tareas del proyecto sin ver tareas individuales ni jornadas.
3. La explicación de una justificación solo se ve si se marcó compartir.
4. Un usuario ajeno al equipo no ve nada del proyecto.
5. Cada R tiene pruebas automatizadas que lo citan, y la suite e2e pasa.

## Boundaries

Equipos, perfil de líder, asignación y permisos sobre los proyectos de la épica 9.

## References

- architecture — _bmad-output/initiative-productivity-master/architecture-entrega-1/architecture-entrega-1.md, AD-7

## Notes

- Decision: un proyecto puede ser personal o grupal; el líder lo crea, lo ve su equipo y lo asigna a una o varias personas (PO, 2026-12-11).
- Decision: el líder ve la categoría de cada justificación; la explicación es privada salvo que la persona marque compartirla con el líder, desmarcado por defecto (PO, 2026-12-11).
- Decision: se forma con invitación por email que la persona acepta; el líder es quien crea el equipo, sin perfil global (PO, 2026-12-11).
- Decision: entidad `equipo`; el rol del proyecto se calcula desde el equipo, sin segunda fuente de verdad (PO, 2026-12-11).
- Decision: crean tareas el líder y los miembros; la asignación a varias personas va en la historia 10.4, que puede soltarse de la épica si crece (PO, 2026-12-11).
- Decision: aprobadas las seis historias (party, sesión 5).
- Resolved in 10.2: las tareas compartidas rompen el aislamiento por `user_id` (AD-7); el acceso pasa a ser por membresía del proyecto, nunca por id suelto (Amelia, Winston).
