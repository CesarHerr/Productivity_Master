---
title: 'CI del web y e2e en CI'
type: 'chore'
ticket: '7'
created: '2026-12-06'
status: 'built'
baseline_revision: 'web 3f7cf428babd1243e7ac85cfc98251442bf2f2c2; api 35e31d5e01e0984fabcd3d4f1f1b9e05791bdfae'
route: 'oneshot'
route_source: 'auto'
risk: 'medium'
review: 'quick'
review_source: 'pinned'
lenses_ran: ['quick']
review_loop_iteration: 0
context: []
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** La épica no puede cerrarse porque su punto 5 de "Done when" pide CI en ambos repos, incluida la verificación del contrato, y `productivity-master-web` no tiene `.github/workflows`. El e2e de Playwright solo corre a mano en Docker, y se salta en silencio cuando faltan `E2E_EMAIL`/`E2E_PASSWORD`.

**Approach:** Añadir `.github/workflows/ci.yml` al web, con disparadores iguales a los de la API (`pull_request` y `push` a `main`/`develop`). Un job `check` corre en Node 24 con npm 11: `npm ci`, lint sin `--fix` (falla si hay cambios), type-check, Vitest, build y `api:check`. Un job `e2e` hace checkout de `productivity-master-api` (rama `develop`) junto al web, comprueba que `src/api/openapi.yaml` sea idéntico a `swagger/v1/openapi.yaml` de la API (AD-8), crea los `.env` de ambos desde sus `.env.example`, levanta la API con su `docker compose up -d --wait` y luego corre `docker compose run --rm e2e` en el web, que reutiliza el mismo stack que en local. Las credenciales de prueba se pasan de forma explícita para que el test no se salte. Si falla, el reporte de Playwright se sube como artefacto.

**Decisiones (PO, 2026-12-06):** versión completa, con el e2e en la CI (no solo el job rápido). El job `e2e` lee el repo privado de la API con una deploy key SSH de solo lectura, registrada en `productivity-master-api` y guardada como secret `API_DEPLOY_KEY` en el web. No se usa un PAT ni una imagen en GHCR.

</frozen-after-approval>

## Implementation Notes

Ruta oneshot: un workflow de unas 90 líneas y, como mucho, retoques en `package.json`/README del web.

- Implementado directamente, con la revisión en un subagente. Rama `ci/1-7-ci-web-y-e2e` en el web; la API no cambia.
- `.github/workflows/ci.yml` tiene dos jobs:
  - `check`: Node 24 con caché de npm. `oxlint .` y `eslint .` corren sin `--fix` porque `npm run lint` corrige. Siguen type-check, `vitest run`, `build-only` y `api:check`.
  - `e2e`: checkouts en `web/` y `api/`, el segundo con `ssh-key: secrets.API_DEPLOY_KEY`. Hace `diff` del contrato y exporta `UID`/`GID` del runner (1001) por `$GITHUB_ENV`, para que la imagen de la API y el servicio `e2e` escriban en el checkout como su dueño. Sigue `docker compose up -d --build --wait` en la API y `docker compose run --rm -e CI=true e2e` en el web. Si falla, guarda los logs de los contenedores y sube como artefacto `playwright-report/` y `test-results/`.
- `e2e/vue.spec.ts`: con `CI` definido, la falta de credenciales falla en vez de saltar el test. En local nada cambia.
- README: sección CI con los comandos para crear la deploy key y el secret. Esto es un paso manual del PO, y sin él el job `e2e` falla en el checkout de la API.
- Verificado en local: todos los pasos de `check` en verde. Los pasos de `e2e` corrieron desde checkouts limpios en el scratchpad: contrato idéntico, API sana y `1 passed`. Con `E2E_EMAIL` vacío falla con "E2E_EMAIL and E2E_PASSWORD are required in CI". La simulación se desmontó con `down -v`.

## Review Triage Log

Pase 1 (lente quick): 1 hallazgo (0 high, 1 medium, 0 low). Se corrige como parche.

| Hallazgo | Veredicto | Ruta | Evidencia / acción |
|---|---|---|---|
| `cancel-in-progress: true` también aplica a los push a `develop`/`main`: dos merges seguidos cancelan la CI del primero, que queda sin resultado | medium | patch | Confirmado: el grupo `ci-${{ github.ref }}` es el mismo para ambos push. Ahora solo se cancela en `pull_request`. La CI de la API no tiene `concurrency`. |

## Verification

**Commands:**
- `cd ../productivity-master-web && npx npm@11 ci && npx eslint . && npx oxlint . && npm run type-check && npx vitest run && npm run build && npm run api:check` -- expected: verde, igual que el job `check`.
- `actionlint .github/workflows/ci.yml` (si está disponible) -- expected: sin errores.
- PR en el web -- expected: los jobs `check` y `e2e` de GitHub Actions pasan, y el log del e2e muestra `1 passed` (no `skipped`).
