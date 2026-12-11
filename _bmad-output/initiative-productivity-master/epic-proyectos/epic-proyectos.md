---
type: epic
title: "Agrupar tareas en proyectos personales y verlas en un tablero"
parent: initiative-productivity-master
covers: []
after: []
assignee: ""
risk: medium
---

# Agrupar tareas en proyectos personales y verlas en un tablero

## Description

La persona agrupa tareas en proyectos propios, ve cada proyecto en un tablero simple y sabe cuánto planificó y trabajó en él. Una tarea puede seguir siendo individual, sin proyecto.

## Outcome

El propietario sigue el avance de cada proyecto sin buscar sus tareas una por una.

## Requirements

- R1 (PO, 2026-12-11): crear y renombrar proyectos propios; quien crea un proyecto queda como su líder.
- R2 (PO, 2026-12-11): una tarea es individual o de un solo proyecto; se asigna al crearla y se puede cambiar o quitar después.
- R3 (PO, 2026-12-11): un tablero por proyecto muestra sus tareas en columnas.
- R4 (PO, 2026-12-11): filtrar las tareas por proyecto y ver en el resumen lo planificado y el tiempo real de cada uno.
- R5 (PO, 2026-12-11): archivar un proyecto sin tareas activas; deja de ofrecerse al crear tareas y conserva sus tareas e historial.

## Done when

1. Crear un proyecto, crear en él una tarea, trabajarla y verla cambiar de columna en el tablero.
2. Una tarea individual se crea y se trabaja igual que hoy.
3. El resumen separa lo planificado y el tiempo real por proyecto y para las tareas individuales, y suma lo mismo que el total.
4. Un usuario no ve ni usa los proyectos de otro.
5. Cada R tiene pruebas automatizadas que lo citan, y la suite e2e pasa.

## Boundaries

Proyectos de una sola persona, en `productivity-master-api` y `productivity-master-web`. No incluye invitar ni asignar a otras personas (épica 10), estados nuevos de tarea, columnas configurables, arrastrar y soltar ni borrar proyectos.

## References

- architecture — _bmad-output/initiative-productivity-master/architecture-entrega-1/architecture-entrega-1.md, AD-1, AD-3, AD-6, AD-7, AD-8
- party — _bmad-output/party-mode/memories/installed/.memlog.md, sesión 4

## Notes

- Decision: alcance «proyecto con tablero» y ciclo de vida «archivar» (PO, 2026-12-11).
- Decision: los miembros llevan rol (`lider` o `miembro`) desde el inicio, aunque en esta épica solo exista el líder (PO, 2026-12-11).
- Decision: aprobadas las seis historias; las columnas del tablero se calculan sin estados nuevos: Sin planificar (activa, sin compromiso pendiente ni avances), Planificada (compromiso pendiente sin avances), En curso (activa con avances o foco), Terminada (completada); las canceladas definitivamente no aparecen (PO, 2026-12-11).
