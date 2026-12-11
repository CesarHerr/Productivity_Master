---
type: epic
title: "Enfocar un compromiso y medir su tiempo real"
parent: initiative-productivity-master
covers: []
after: [epic-uso-diario-resumen-y-registro]
assignee: ""
risk: high
---

# Enfocar un compromiso y medir su tiempo real

## Description

La persona empieza a trabajar un compromiso de hoy con un toque, en modo Pomodoro (25/5) o libre, y al detener el tiempo real queda registrado como avance sin escribir horas a mano. El foco sirve para empezar (ritual y cuenta regresiva) y para medir (cada bloque de trabajo es un avance con sus instantes reales).

## Outcome

Los avances de tiempo salen del foco en vez de reconstruirse de memoria; la señal es que el cierre del día compara lo planificado con tiempo medido.

## Requirements

- R1 (decisión del PO, 2026-12-11): enfocar un compromiso PENDIENTE de una jornada ABIERTA en modo libre o Pomodoro; un solo foco activo por persona, que sobrevive a recargas y se ve igual en otra pestaña.
- R2 (decisión del PO, 2026-12-11; RF de avances, CA-DEC68-14/15): al detener, el tiempo real queda como avance de sesión en su fecha de inicio; en Pomodoro cada bloque de trabajo es un avance y el descanso no cuenta; menos de un minuto no se registra.
- R3 (decisión del PO, 2026-12-11): con un foco activo no se cierra la jornada, no se declara descanso ni se resuelve ese compromiso o su tarea, y se rechaza un avance manual que se cruce con el foco.
- R4 (decisión del PO, 2026-12-11): «¿Qué sigue?» en la jornada de hoy propone el compromiso pendiente con más tiempo por cubrir y lo enfoca con un toque.

## Done when

1. Enfocar un compromiso de hoy, recargar y detener deja un avance con las horas reales, visible en la jornada y en el resumen.
2. Un Pomodoro de dos bloques deja dos avances y no cuenta el descanso.
3. Con un foco activo, cerrar la jornada, declarar descanso, resolver el compromiso o registrar un avance que se cruce se rechaza con un mensaje que ofrece detener el foco.
4. Un segundo foco no arranca mientras hay uno activo, tampoco desde otra pestaña.
5. Cada R tiene pruebas automatizadas que lo citan, y la suite e2e pasa.

## Boundaries

El foco sobre la jornada y sus avances, en los repos `productivity-master-api` y `productivity-master-web`. No incluye pausas (pausar es detener; en Pomodoro el descanso es la pausa), notas de distracción, notificaciones del sistema, duraciones configurables ni proyectos (épica 9).

## References

- prd — _bmad-output/initiative-productivity-master/prd-productivity-master/prd-productivity-master.md, avances
- decision — _bmad-output/initiative-productivity-master/prd-productivity-master/decision-dec-68.md, CA-DEC68-14 a 19
- architecture — _bmad-output/initiative-productivity-master/architecture-entrega-1/architecture-entrega-1.md, AD-3, AD-7, AD-10
- party — _bmad-output/party-mode/memories/installed/.memlog.md, sesión 4

## Notes

- Decision: el foco sirve para empezar y para medir; dos modos, Pomodoro 25/5 y libre (PO, 2026-12-11).
- Decision: Focus va antes que proyectos; proyectos es la épica 9 y varios usuarios una iniciativa aparte (PO, 2026-12-11).
- Decision: tracer = enfocar y detener en modo libre a través de API, web y avance; luego las reglas de borde, que son el mayor riesgo. Las historias van en serie porque comparten la operación de foco y la jornada de hoy (PO, 2026-12-11).
- Assumption (2026-12-11): el servidor guarda solo el foco activo (compromiso, modo, inicio); Pomodoro, sonido y título de la pestaña viven en el navegador. Detener registra el avance con `Avances::Registrar` en la misma transacción. Revisable.
- Assumption (2026-12-11): con un foco activo, la API se niega a cerrar, descansar o resolver y la web ofrece «Detener foco»; no se detiene solo. Revisable.
- Assumption (2026-12-11): al detener se puede adelantar la hora de fin (nunca atrasarla ni pasar de ahora) para corregir un foco olvidado; sin ajuste, más de 24 h se rechaza como hoy. Revisable.
- Note: `Avances::Valores` trunca a minutos enteros y recibe horas HH:MM; un foco de menos de un minuto daría `HORARIO_INVALIDO`, y uno que se cruce con un avance manual, `AVANCE_SOLAPADO` (Amelia, party mode).
- Waits on epic-uso-diario-resumen-y-registro because: el resumen es donde Done when 1 comprueba el avance del foco.
