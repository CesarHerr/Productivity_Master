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
