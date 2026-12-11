---
type: initiative
title: "Productivity_Master — planificar, ejecutar y cerrar el día con responsabilidad"
parent: none
covers: [FR-1, FR-2, FR-3, FR-4, FR-5, FR-6, FR-7, FR-8, FR-9, FR-11, FR-12, FR-13]
after: []
assignee: ""
status: in-progress
risk: high
---

# Productivity_Master — planificar, ejecutar y cerrar el día con responsabilidad

## Description

Aplicación web personal donde cada compromiso diario se completa, cancela o reprograma con justificación antes de cerrar el día, conservando la planificación original, los avances reales y el historial. El alcance vigente es la **Entrega 1 (ciclo diario)** y su extensión **1.1 (correcciones históricas)**, aprobadas el 2026-12-05.

## Outcome

El propietario usa la aplicación cada día para abrir su jornada, trabajar sus compromisos y cerrarla sabiendo qué hizo, qué no y por qué; la señal es la visión del [product brief](../../docs/discovery/product-brief.md).

## Requirements

La fuente numerada es el PRD: FR-1 a FR-13 y sus criterios CA, más los supuestos S-01 a S-08 de la Entrega 1. Cada épica cita en `covers` los FR que le pertenecen.

## Done when

1. Un día completo funciona en la aplicación (en local mientras el despliegue esté diferido): abrir, incorporar tareas, registrar avances, resolver cada compromiso y cerrar.
2. Ningún compromiso queda sin resolver al cerrar, y cancelar o reprogramar siempre conserva categoría, explicación y, si corresponde, fecha destino.
3. Lo planificado, los avances y su historial se conservan sin doble conteo tras reprogramar, descansar, regularizar o corregir.
4. Todos los criterios CA de los FR cubiertos tienen pruebas automatizadas que los citan.

## Boundaries

Sigue el alcance de [entrega-1-propuesta.md](prd-productivity-master/entrega-1-propuesta.md); lo que queda fuera (objetivos, hitos, períodos, hábitos, estadísticas) no tiene épica todavía.

- Touch point: repo `productivity-master-api` — todas las épicas cambian la API y su contrato; owner: la épica de cada historia.
- Touch point: repo `productivity-master-web` — todas las épicas cambian pantallas y tipos generados; owner: la épica de cada historia.
- Tracer path: la épica 1 ya conecta navegador → web → API → PostgreSQL con login y la jornada de hoy.

## References

- prd — _bmad-output/initiative-productivity-master/prd-productivity-master/prd-productivity-master.md
- alcance — _bmad-output/initiative-productivity-master/prd-productivity-master/entrega-1-propuesta.md
- architecture — _bmad-output/initiative-productivity-master/architecture-entrega-1/architecture-entrega-1.md
- constraint — docs/discovery/requirements-baseline.md, RNF-001 y RNF-002

## Notes

- Decision: alcance de la Entrega 1, Entrega 1.1 y supuestos S-01 a S-08 aprobados por el PO (2026-12-05).
- Decision: front y back en repos separados; `Productivity_Master` solo para producto y documentación (2026-12-05).
- Decision: todo desarrollo va en una rama nueva desde `develop` con PR a `develop`; el PO prueba, aprueba y hace el merge (2026-12-05).
- Decision: el esqueleto se construyó antes de existir épicas e historias; se registra como historia hecha de la épica 1 (2026-12-05).
- Decision: el despliegue a producción está diferido en la arquitectura; mientras tanto, cada épica se verifica en local con su suite e2e y la CI. Antes de cerrar la iniciativa se agrega una épica de despliegue (2026-12-05).
- Decision: no hay épica de plataforma separada; la plataforma es la historia 1 de epic-jornada-de-hoy (2026-12-05).
- Decision: el catálogo de categorías (FR-11) vive en epic-tareas-y-compromisos; las épicas 4, 5 y 6 esperan a esa épica.
- Decision: no habrá épica de despliegue; la aplicación se usa en local. Reemplaza la decisión de agregarla antes de cerrar la iniciativa (2026-12-10).
- Decision: se agrega la épica 7 con tema claro u oscuro, edición de tareas, resumen con recuentos y sumas y registro de usuarios; revisa el «sin registro público» de S-01 (2026-12-10).
- Parked: objetivos/hitos, planificación y revisión semanal/mensual, hábitos y estadísticas con fórmulas, fuera de la Entrega 1 por decisión del PO.
- Decision: iniciativa cerrada. Las 7 épicas están mergeadas y cada criterio CA del alcance está citado en un test; el límite de zona en sesiones registradas tras viajar queda en [deferred-work.md](deferred-work.md) (2026-12-11).
- Decision: se reabre la iniciativa con la épica 8, Focus: enfocar un compromiso en modo Pomodoro o libre y registrar su tiempo real como avance. Sale de una sesión de party mode (PO, 2026-12-11).
- Parked: épica 9, proyectos de un usuario: una tarea pertenece a un solo proyecto y los miembros llevan rol (`lider` o `miembro`) desde el inicio (PO, 2026-12-11).
- Parked: varios usuarios en un proyecto, como iniciativa aparte. El líder ve la categoría de cada justificación; la explicación es privada salvo que la persona marque compartirla con el líder, desmarcado por defecto (PO, 2026-12-11).
