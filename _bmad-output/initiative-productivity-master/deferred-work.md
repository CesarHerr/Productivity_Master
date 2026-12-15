# Trabajo diferido

## Zona de las sesiones registradas tras viajar (CA-DEC68-17 y 19)

Las sesiones se registran después de trabajarlas y sus horas se leen en la zona que tenga el navegador al registrar. Si la zona cambió entre el trabajo y el registro, los instantes guardados no son los reales: 10:00-11:00 trabajado en Santiago y registrado desde Madrid queda como 10:00 de Madrid. La fecha de inicio indicada se conserva y la sesión no se divide ni se duplica.

Aceptado por el PO como límite (2026-12-11). Si llega a molestar, la salida es permitir elegir la zona al registrar una sesión, como historia nueva.

- source_plan: `epic-focus/story-tracer-enfocar-y-detener-en-modo-libre-plan.md`
  summary: Story 8.2 must leave no focus stuck: a focus whose commitment was resolved some other way (completed, cancelled, rescheduled, task finished or cancelled definitively), whose jornada was closed or declared rest, or that ran more than 24 h must still be stoppable or discardable.
  evidence: In 8.1 `Focos::Detener` goes through `Avances::Registrar` (PENDIENTE + ABIERTA, < 24 h). A rejection keeps the focus, and while it exists `Iniciar` answers FOCO_ACTIVO, so the person can never focus again (quick review, 2026-12-11).
  resolved: story 8.2 (blocks every way out and adds «Descartar»).

- source_plan: `_bmad-output/initiative-productivity-master/epic-focus/story-que-sigue-plan.md`
  summary: A rejected focus from a commitment row loses keyboard focus.
  evidence: `confirmarFoco` in `ListaCompromisos.vue` disables the clicked button and never returns focus to it, unlike `enviar`; it predates story 8.4.
  resolved: story 8.5.

- source_plan: `_bmad-output/initiative-productivity-master/epic-focus/story-refactor-sweep-plan.md`
  summary: Choosing «Libre» in a commitment row marks the «Pomodoro 25/5» button as busy.
  evidence: In `ListaCompromisos.vue` only the Pomodoro button has `aria-busy`, true for either mode; `QueSigue.vue` tracks it per mode (quick review, 2026-12-11).

- source_plan: `_bmad-output/initiative-productivity-master/epic-proyectos/story-renombrar-y-archivar-plan.md`
  summary: No test exercises the archive-versus-assign race (shared lock in `Tareas::Crear`/`Editar` against `FOR UPDATE` in `Proyectos::Archivar`).
  evidence: All specs are sequential (quick review, 2026-12-11); a two-connection spec would settle that the lock order holds. Unverified, medium if it fails.
  resolved: story 9.6 (`spec/operations/proyectos/archivar_carrera_spec.rb`, two connections; it fails if `Archivar` loses its row lock).

- source_plan: `_bmad-output/initiative-productivity-master/epic-equipos/story-refactor-sweep-plan.md`
  summary: A person who leaves a team keeps their task assignments and their justifications visible to the leader.
  evidence: The epic has no member removal (reviews of 10.3, 10.4 and 10.5). When that story exists, decide whether the work and the shared explanations stay with the task or go with the person.
