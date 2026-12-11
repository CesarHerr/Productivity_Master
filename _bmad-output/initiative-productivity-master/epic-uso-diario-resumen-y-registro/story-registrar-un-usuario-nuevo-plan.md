---
title: 'Registrar un usuario nuevo'
type: 'feature'
ticket: '5'
created: '2026-12-10'
status: 'built'
route: 'oneshot'
route_source: 'auto'
risk: 'high'
review: 'quick'
review_source: 'pinned'
lenses_ran: ['quick']
review_loop_iteration: 0
context: []
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** solo existen las cuentas creadas a mano.

**Approach:** `POST /api/v1/usuarios` crea la cuenta e inicia la sesión; formulario en `/registro`, enlazado desde el login. La zona horaria se pide como hoy.

</frozen-after-approval>

## Implementation Notes

- Registro abierto, sin invitación. Contraseña de 8 a 72 caracteres (72 bytes es el límite de bcrypt), escrita dos veces.
- Límite: 5 intentos cada 10 minutos por IP. Los emails desechables de e2e quedan exentos solo donde E2E está habilitado.
- El índice único de `users` decide el email repetido, también con dos registros a la vez.
- El marco del login pasó a `PantallaAcceso.vue`, compartido con el registro.

## Riesgos conocidos

- Sin servicio de correo: no se verifica el email ni se recupera la contraseña. El formulario lo advierte.
- `EMAIL_EN_USO` revela que un email tiene cuenta; el límite de intentos solo lo frena.

## Review Triage Log

Revisión propia del diff y de capturas del login y del registro.
