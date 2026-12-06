# Trabajo diferido

- source_plan: none
  summary: Al proxy de desarrollo de Vite, en productivity-master-web, agregar una opción opt-in, solo de desarrollo, que inyecte la cookie de sesión. Así el render de Hallmark (`sloplint --url`, `capture.mjs`) puede revisar las pantallas que requieren login, y no solo `/login`.
  evidence: |
    Pedido por el PO el 2026-12-06. Se incluirá en la historia de desarrollo visual de la web cuando exista; hoy ninguna épica tiene una.
    Motivo: el render de Hallmark abre un navegador sin sesión, y toda ruta salvo `/login` redirige al login. Por ahora las pantallas con sesión se revisan con el lint estático (`sloplint src/views --scope app`) y con el navegador de Playwright MCP.
    Restricciones para implementarlo:
    - Desactivada por defecto. Solo se activa con una variable de entorno, por ejemplo `HALLMARK_SESSION_COOKIE`.
    - Vive solo en `server.proxy` de `vite.config.ts`: nunca en el build ni en producción.
    - Solo agrega la cookie si la petición no trae una.
    - La API sigue validando la sesión (AD-7). El valor se obtiene iniciando sesión con las credenciales de `.env`, y nunca se commitea.
    - Verificación: `sloplint --scope app --url http://localhost:5173/` renderiza la vista de hoy y no el login.
