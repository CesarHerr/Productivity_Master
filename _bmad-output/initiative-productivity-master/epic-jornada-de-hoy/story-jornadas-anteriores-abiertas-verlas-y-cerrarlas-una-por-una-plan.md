---
title: 'Jornadas anteriores abiertas: verlas y cerrarlas una por una'
type: 'feature'
ticket: '3'
created: '2026-12-06'
status: 'built'
baseline_revision: 'api 2078cb2fd9afb08643b36c7b862f9a55e588c6b0; web a2b5276ed83494450848154f1c0ad5652c662a3b'
route: 'full'
route_source: 'auto'
risk: 'low'
review: 'quick'
review_source: 'pinned'
lenses_ran: ['quick']
review_loop_iteration: 0
context: []
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** Si una jornada de un día ya pasado quedó ABIERTA (por ejemplo, tras un cambio de zona o porque no se cerró), la vista de hoy no la muestra y la persona no puede cerrarla desde la web. La API ya permite cerrarla (`POST /jornadas/:fecha/cierre`), pero nada la lista.

**Approach:** Añadir a `EstadoHoy` la lista `jornadas_anteriores_abiertas` (fecha < hoy, estado ABIERTA, de la más antigua a la más reciente) y publicarla en el contrato. En la vista de hoy, mostrar esa lista bajo la jornada de hoy, cada una con su fecha, zona y un botón para cerrarla con el endpoint de cierre que ya existe.

## Boundaries & Constraints

**Always:** solo `Calendario` decide "hoy" (AD-5) y la web no compara fechas (AD-1); el cierre envía `lock_version` (AD-10); errores por `code` (AD-9); tipos de la web con `npm run api:sync` (AD-8); specs citan el ID del criterio; la UI usa el sistema visual de 1.6 (`src/styles/app.css`, tokens) y se revisa con Hallmark.

**Never:** cerrar o modificar jornadas anteriores de forma automática (CA-JOR-27, CA-DEC64-05); cambiar la fecha o la zona de una jornada al cerrarla (CA-DEC64-06); bloquear la apertura de hoy por jornadas anteriores abiertas (CA-JOR-26); abrir jornadas pasadas (CA-JOR-20, otra épica); listar jornadas ABIERTA con fecha futura (pendiente en el PRD); bloqueos por compromisos o revisiones (CA-JOR-06, CA-JOR-28).

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Sin anteriores | solo hoy, o anteriores todas CERRADA | `jornadas_anteriores_abiertas: []`; la web no muestra la sección | — |
| Ayer abierta, hoy sin abrir | jornada D-1 ABIERTA | `GET /hoy` da hoy SIN_ABRIR y la lista con D-1; abrir hoy funciona y D-1 sigue ABIERTA | — |
| Cerrar una anterior | `POST /jornadas/D-1/cierre` con su `lock_version` | D-1 CERRADA con su fecha y zona originales, `cerrada_en` = momento real, transición ABIERTA→CERRADA; las demás no cambian | — |
| Varias anteriores | D-3 y D-1 ABIERTA | lista ordenada D-3, D-1; cerrar D-3 deja D-1 en la lista | — |
| Versión vieja | `lock_version` desactualizado | nada cambia | 409 `CONFLICTO_VERSION`, la web muestra el mensaje |
| Sin zona | `zona_requerida: true` | `jornadas_anteriores_abiertas: []` (sin "hoy" no hay "anterior") | — |
| Jornada futura abierta | ABIERTA con fecha > hoy (cambio de zona hacia atrás) | no aparece en la lista | — |
| Cancelar el cierre | pulsa "Cerrar" en D-1 y luego "Cancelar" | no se envía ninguna petición; la fila vuelve a su estado inicial | — |

## Decisions (PO, 2026-12-06)

- Cerrar una jornada anterior pide confirmación, porque no se puede reabrir (la reapertura de DEC-61 es solo para hoy). La confirmación va dentro de la propia fila ("Confirmar" / "Cancelar"), sin `window.confirm`.
- La sección "Jornadas anteriores abiertas" va debajo de la tarjeta de hoy.

</frozen-after-approval>

## Code Map

API (`~/proyectos/Octatech/productivity-master-api`, base `develop` 2078cb2):
- `app/queries/estado_hoy.rb` -- devuelve `fecha`, `zona`, `zona_requerida`, `jornada`. Añadir la lista aquí, en las dos ramas (con y sin zona).
- `app/queries/jornada_json.rb` -- serializa una jornada; reutilizar para cada elemento de la lista.
- `app/operations/jornadas/cerrar.rb` -- ya cierra cualquier fecha con `lock!`, `lock_version` y transición. No cambiar.
- `app/models/jornada.rb` -- `ESTADOS`; la consulta usa `user.jornadas.where(estado: "ABIERTA").where(fecha: ...hoy).order(:fecha)`.
- `spec/swagger_helper.rb` -- esquema `EstadoHoy`: añadir `jornadas_anteriores_abiertas` (array de `Jornada`, requerido).
- `spec/requests/api/v1/jornadas_spec.rb` -- spec rswag de `GET /hoy`; `spec/requests/api/v1/cambio_zona_spec.rb` -- patrón con `travel_to` y `hoy_con`; `spec/support/sesion_helpers.rb` -- `iniciar_sesion`, `abrir_jornada(fecha, zona:)` (solo abre hoy: para crear jornadas pasadas, abrir dentro de un `travel_to` anterior).

Web (`~/proyectos/Octatech/productivity-master-web`, base `develop` a2b5276):
- `src/stores/hoy.ts` -- `cerrar()` usa `estado.jornada`; añadir `cerrarAnterior(jornada)` que cierra con su `fecha` y `lock_version` y recarga.
- `src/views/HoyView.vue` -- `ejecutar()` maneja `ocupado` y `error`; la tarjeta de hoy no cambia. La nueva sección va después de la tarjeta.
- `src/components/` -- nuevo `JornadasAnteriores.vue` (props `jornadas`, `ocupado`; emite `cerrar`).
- `src/api/mensajes.ts` -- ya tiene `JORNADA_NO_CERRABLE` y `CONFLICTO_VERSION`.
- `src/__tests__/HoyView.spec.ts` -- `conZona()` y `sinZona` construyen `EstadoHoy`: añadir el nuevo campo; patrón de `fetch` simulado.
- `e2e/vue.spec.ts` -- usa `getByRole('button', { name: 'Cerrar jornada' })`, que en Playwright coincide por subcadena. El botón de cada anterior no puede contener "Cerrar jornada" en su nombre accesible.
- `src/styles/app.css` -- clases comunes (`.btn`, `.tarjeta`, `.alerta`); `.claude/skills/hallmark/` -- sloplint.

## Tasks & Acceptance

**Execution:**
- [ ] `api: app/queries/estado_hoy.rb` -- añadir `jornadas_anteriores_abiertas` (vacía sin zona) -- R3.
- [ ] `api: spec/swagger_helper.rb` -- campo requerido en `EstadoHoy` -- contrato.
- [ ] `api: spec/requests/api/v1/jornadas_anteriores_spec.rb` (nuevo) -- filas 1 a 4, 6 y 7 de la matriz con `travel_to`: lista y orden, abrir hoy con D-1 abierta (CA-JOR-26/27), cerrar D-1 conserva fecha y zona y registra `cerrada_en` y la transición (CA-DEC64-05/06), y no crea otras transiciones ni cambia otras jornadas (CA-DEC64-07, sin efecto lateral: aún no hay indicadores) -- pruebas.
- [ ] `api: swagger/v1/openapi.yaml` -- `bin/rails rswag:specs:swaggerize`.
- [ ] `web: src/api/openapi.yaml`, `src/api/schema.d.ts` -- `npm run api:sync`.
- [ ] `web: src/stores/hoy.ts` -- `cerrarAnterior(jornada)`.
- [ ] `web: src/components/JornadasAnteriores.vue` (nuevo) + `src/views/HoyView.vue` -- sección "Jornadas anteriores abiertas" solo si la lista no está vacía; cada fila con fecha, zona y botón "Cerrar" con `aria-label="Cerrar la jornada del <fecha>"`; al pulsarlo, la fila pide confirmación ("Confirmar" / "Cancelar", aviso de que no se podrá reabrir) y solo "Confirmar" emite `cerrar`; botones deshabilitados con `ocupado`; el error de un cierre se muestra en su fila (`role="alert"`), no en la alerta general; diseño con Hallmark sobre el sistema de 1.6.
- [ ] `web: src/__tests__/HoyView.spec.ts` -- lista visible con D-1; "Cerrar" sin confirmar no envía nada y "Cancelar" lo deja como estaba; confirmar envía `POST /jornadas/D-1/cierre` con su `lock_version` y la fila desaparece tras recargar; 409 muestra el mensaje de `CONFLICTO_VERSION` en la fila; lista vacía no muestra la sección.

**Acceptance Criteria:**
- Given una jornada de ayer ABIERTA, when la persona entra hoy, then ve la jornada de hoy SIN_ABRIR, puede abrirla, y ve ayer en "Jornadas anteriores abiertas".
- Given esa lista, when cierra la jornada de ayer, then desaparece de la lista, la de hoy no cambia y en la base queda CERRADA con su fecha original y su momento real de cierre.
- Given el e2e existente, when corre con jornadas anteriores abiertas en la base, then sigue pasando.

## Implementation Notes

- Implementado directamente en esta sesión, sin subagente de implementación. La revisión sí usó un subagente, con autorización del usuario.
- Ramas `feat/1-3-jornadas-anteriores` en api y web.
- API: `EstadoHoy#anteriores_abiertas` usa `fecha: ...hoy` y `order(:fecha)`. `Cerrar` no cambió.
- Spec nuevo `jornadas_anteriores_spec.rb`. En el caso "sin zona" se borra la preferencia, porque abrir una jornada adopta la zona. Las jornadas pasadas se crean abriéndolas dentro de un `travel_to`.
- Web: `JornadasAnteriores.vue` recibe la función `cerrar` como prop, en lugar de emitir un evento. Así el componente maneja su propio estado de cierre y el error de su fila. `HoyView` envuelve esa función para marcar `ocupado` y bloquear también los botones de hoy.
- Foco: "Cerrar" pasa el foco a "Cancelar", "Cancelar" lo devuelve a "Cerrar", y tras un cierre exitoso el foco pasa a la siguiente fila. Cuando la lista queda vacía, el foco vuelve a `body`.
- Verificado: RSpec 32/32, rubocop limpio, contrato regenerado, `api:check`, Vitest 15/15, type-check y lint. El e2e en Docker pasa con dos jornadas anteriores abiertas en la base. `sloplint --scope app --render` en `/` con la cookie de desarrollo da 0 FAIL, 0 REFLEX y 0 WARN. Revisión manual con el navegador de Playwright MCP a 1280 px en claro y a 375 px en oscuro. Se cerró de verdad la jornada del 2026-12-04: en la base queda CERRADA, con fecha y zona originales, `cerrada_en` real y transición ABIERTA→CERRADA.
- Datos de prueba en la base de desarrollo: hay jornadas pasadas abiertas para `admin@example.com` (2026-12-02) y para el usuario e2e (2026-12-02 y 2026-12-04).

## Plan Change Log

## Review Triage Log

Pase 1 (lente quick): 7 hallazgos. Dos son falsos y cinco reales (0 high, 0 medium, 5 low). Cuatro se corrigen como parches y uno se rechaza.

| Hallazgo | Veredicto | Ruta | Evidencia / acción |
|---|---|---|---|
| Cerrar una anterior no bloquea los botones de hoy, y dos recargas de `GET /hoy` pueden competir | low | patch | Pasa de verdad si se pulsan las dos acciones a la vez. `HoyView.cerrarAnterior` ahora marca `ocupado` durante el cierre. |
| Si el POST funciona y falla la recarga, la fila muestra un error aunque la jornada ya está cerrada | low | reject | Exige que la red falle justo entre dos peticiones. El cierre de hoy ya tiene el mismo patrón desde 1.1. Arreglarlo añadiría ramas. |
| El error de la fila no se borra al cancelar | low | patch | `cancelar()` ahora limpia `error`. El test del 409 lo comprueba. |
| El foco se pierde tras un cierre exitoso | low | patch | El foco pasa al "Cerrar" de la siguiente fila. Si la lista queda vacía, la sección desaparece y el foco vuelve a `body`. |
| El spec no comprueba que el cierre cree una sola transición | low | patch | Ahora se compara la secuencia completa: SIN_ABRIR→ABIERTA y ABIERTA→CERRADA. |
| No se comprueba la fecha original | false | reject | `find_by!(fecha: 2026-12-03)` devuelve la fila CERRADA: si el cierre cambiara la fecha, la búsqueda fallaría. |
| No hay evidencia de Hallmark ni del e2e | false | reject | Se ejecutaron. La evidencia está en Implementation Notes (sloplint 0 FAIL, e2e 1 passed). |

## Design Notes

La lista vive en `EstadoHoy`, no en un endpoint nuevo: la épica decidió que 1.2–1.4 cambian esa consulta, y así la vista recarga todo con un solo `GET /hoy`. "Anterior" lo decide la API con `fecha < hoy` del `Calendario`; la web solo pinta. Sin zona no hay "hoy", por eso la lista viene vacía hasta elegir zona.

Una jornada ABIERTA con fecha futura (abierta en una zona adelantada, por ejemplo Tokio, y vista de vuelta en Santiago) no se pierde: queda oculta hasta que su fecha sea "hoy" y entonces aparece en la tarjeta principal. El PRD deja las fechas futuras pendientes.

El error de cada fila vive en `JornadasAnteriores.vue`. Por eso el componente necesita saber cuál fila falló: `HoyView` pasa el mensaje y la fecha que falló, o el componente recibe una función que devuelve una promesa. Elegir la forma más simple que mantenga `ejecutar()` para la tarjeta de hoy.

## Verification

**Commands:**
- `cd ../productivity-master-api && bin/docker-test && bin/rails rswag:specs:swaggerize && git diff --exit-code swagger/` -- expected: verde y contrato commiteado.
- `cd ../productivity-master-api && bin/rubocop` -- expected: sin ofensas.
- `cd ../productivity-master-web && npm run api:check && npx vitest run && npm run type-check && npm run lint` -- expected: todo verde.
- `cd ../productivity-master-web && docker compose run --rm e2e` -- expected: pasa.
- `node .claude/skills/hallmark/scripts/sloplint.mjs src --scope app --genre modern-minimal --render --url http://localhost:5173/` (con `HALLMARK_SESSION_COOKIE`) -- expected: 0 FAIL.

**Manual checks:**
- Con una jornada de ayer abierta en la base, ver la vista de hoy en el navegador de Playwright MCP a 1280 y 375 px, en claro y oscuro; cerrar la de ayer.
