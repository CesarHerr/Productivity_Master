# Trabajo diferido

- source_plan: none
  summary: Al proxy de desarrollo de Vite, en productivity-master-web, agregar una opción opt-in, solo de desarrollo, que inyecte la cookie de sesión. Así el render de Hallmark (`sloplint --url`, `capture.mjs`) puede revisar las pantallas que requieren login, y no solo `/login`.
  evidence: |
    Pedido por el PO el 2026-12-06. Asignado a la historia 1.6 ("Sistema visual de la web con Hallmark").
    Motivo: el render de Hallmark abre un navegador sin sesión, y toda ruta salvo `/login` redirige al login. Por ahora las pantallas con sesión se revisan con el lint estático (`sloplint src/views --scope app`) y con el navegador de Playwright MCP.
    Restricciones para implementarlo:
    - Desactivada por defecto. Solo se activa con una variable de entorno, por ejemplo `HALLMARK_SESSION_COOKIE`.
    - Vive solo en `server.proxy` de `vite.config.ts`: nunca en el build ni en producción.
    - Solo agrega la cookie si la petición no trae una.
    - La API sigue validando la sesión (AD-7). El valor se obtiene iniciando sesión con las credenciales de `.env`, y nunca se commitea.
    - Verificación: `sloplint --scope app --url http://localhost:5173/` renderiza la vista de hoy y no el login.

- source_plan: `_bmad-output/initiative-productivity-master/epic-jornada-de-hoy/story-reabrir-la-jornada-de-hoy-con-justificacion-plan.md`
  summary: Exigir `lock_version` en `POST /jornadas/:fecha/cierre` y `POST /jornadas/:fecha/reapertura` (AD-10); hoy es opcional y sin él no hay control de concurrencia.
  evidence: `Cerrar` y `Reabrir` solo asignan `lock_version` cuando llega, y el contrato no lo marca como requerido. La web siempre lo envía. Encontrado en la revisión de la 1.4; candidato para el refactor 1.5.

- source_plan: `_bmad-output/initiative-productivity-master/epic-jornada-de-hoy/story-refactor-sweep-plan.md`
  summary: Centralizar los códigos de error de negocio en `app/domain/errores.rb` y nombrarlos en el contrato, como pide AD-9 ("se definen en `app/domain/errores.rb` y se documentan en el contrato").
  evidence: Hoy solo `ZONA_REQUERIDA` vive en `Errores`; el resto (`JORNADA_NO_CERRABLE`, `JUSTIFICACION_REQUERIDA`, `VERSION_REQUERIDA`, …) son literales en las operaciones, y el contrato describe los 422 solo con el esquema `Error`, sin enumerar códigos. Encontrado en la revisión de la 1.5.

- source_plan: `_bmad-output/initiative-productivity-master/epic-tareas-y-compromisos/story-codigos-de-error-de-negocio-centralizados-plan.md`
  summary: Actualizar `productivity-master-web/CLAUDE.md` (Design work, 4.º punto). Hoy dice que se entra a las pantallas con sesión "con las credenciales de `.env`"; desde la 2.1 corresponde usar un usuario desechable de `POST /api/v1/e2e/usuarios`, como ya hace el README.
  evidence: La 2.1 vació `web/.env.example` (ya no tiene `E2E_EMAIL`/`E2E_PASSWORD`), pero `CLAUDE.md:10` sigue igual. Se difiere porque corregirlo edita un archivo de contexto de agente. Los `.env` locales que ya existen conservan sus credenciales, así que no rompe nada todavía.

- source_plan: `_bmad-output/initiative-productivity-master/epic-tareas-y-compromisos/story-tracer-crear-una-tarea-en-la-jornada-de-hoy-abierta-plan.md`
  summary: Pedir la meta de la tarea (S-04: sin meta, minutos, o cantidad con unidad) en el formulario de la web. El PO la asignó a la historia 5 (Tareas activas y planificar hoy sin abrir).
  evidence: En la 2.2 la API acepta, valida y copia la meta como valores planificados del compromiso, pero el formulario pide solo el título. Ninguna historia de la épica 2 incluía la meta en la interfaz (party mode, 2026-12-07).

- source_plan: `_bmad-output/initiative-productivity-master/epic-tareas-y-compromisos/story-tracer-crear-una-tarea-en-la-jornada-de-hoy-abierta-plan.md`
  summary: `Errores.justificacion!` usa `String#strip`, que no quita espacios Unicode (NBSP, U+3000); una justificación hecha solo de esos espacios se acepta. Recortar con `[[:space:]]`, como `Tareas::Crear#titulo!` desde la 2.2.
  evidence: `" 　".strip.empty?` da `false` en Ruby. Lo encontró la revisión de la 2.2; es previo a esa historia (1.4/2.1). La 4 y la 7 reutilizan el helper, así que conviene corregirlo antes o dentro de la 4.
