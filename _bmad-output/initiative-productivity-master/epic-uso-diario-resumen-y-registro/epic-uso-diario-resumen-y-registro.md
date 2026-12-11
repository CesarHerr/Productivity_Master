---
type: epic
title: "Ajustes de uso diario, resumen y registro"
parent: initiative-productivity-master
covers: []
after: [epic-correcciones-historicas]
assignee: ""
risk: medium
---

# Ajustes de uso diario, resumen y registro

## Description

La persona elige el tema claro u oscuro, edita sus tareas, ve un resumen de su día, semana y mes con recuentos y sumas, y alguien nuevo puede crear su cuenta.

## Outcome

La aplicación se usa a diario sin tropiezos y muestra qué se hizo en un período sin reconstruirlo a mano.

## Requirements

- R1 (decisión del PO, 2026-12-10): cambiar entre tema claro y oscuro.
- R2 (RF-010, RF-012): editar una tarea activa, registrando los cambios.
- R3 (RF-034, parcial; S-05): recuentos por estado y sumas por día, semana y mes, sin porcentajes.
- R4 (decisión del PO, 2026-12-10; revisa S-01): registro de usuarios nuevos.

## Done when

1. El tema elegido se mantiene al recargar.
2. Una tarea editada conserva lo planificado en sus compromisos y el historial del cambio.
3. El resumen de un período coincide con lo que muestran sus días, también después de una corrección.
4. Una persona nueva crea su cuenta y no ve datos de otra.

## Boundaries

Sin porcentajes ni fórmulas de cumplimiento (DEC-63). Sin despliegue, y por tanto sin servicio de correo: no hay verificación de email ni recuperación de contraseña. Sin roles.

## References

- prd — _bmad-output/initiative-productivity-master/prd-productivity-master/prd-productivity-master.md
- alcance — _bmad-output/initiative-productivity-master/prd-productivity-master/entrega-1-propuesta.md, S-01 y S-05
- architecture — _bmad-output/initiative-productivity-master/architecture-entrega-1/architecture-entrega-1.md, AD-3, AD-4, AD-7

## Notes

- Decision: no habrá épica de despliegue; la aplicación se usa en local (PO, 2026-12-10).
- Assumption (2026-12-10): el tema tiene tres opciones (sistema, claro, oscuro) y se recuerda en el navegador. Revisable.
- Assumption (2026-12-10): no se puede cambiar el tipo ni la unidad de la meta de una tarea con cantidades registradas. Revisable.
- Assumption (2026-12-10): la semana va de lunes a domingo. Revisable.
- Assumption (2026-12-10): el registro es abierto, con email y contraseña de al menos 8 caracteres y límite de intentos; al no haber despliegue no se agrega invitación. Revisable.
