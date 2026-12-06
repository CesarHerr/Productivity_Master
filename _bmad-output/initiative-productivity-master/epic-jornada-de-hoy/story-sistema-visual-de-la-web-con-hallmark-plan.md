---
title: 'Sistema visual de la web con Hallmark'
type: 'feature'
ticket: '6'
created: '2026-12-06'
status: 'built'
baseline_revision: 'web 03ff683ecadd605722c037f30a5a0c90a5015860'
route: 'full'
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

**Problem:** La web no tiene sistema visual: cada vista trae su `font-family`, colores literales y espaciado sueltos, e `index.html` dice "Vite App". Las historias 1.3 y siguientes añadirían más pantallas sobre esa base, y luego habría que rehacerlas. Además, el render de Hallmark solo llega a `/login`, porque no tiene sesión.

**Approach:** Hacer un rediseño completo con Hallmark, en alcance de app (`/hallmark redesign`, `--scope app`): tema, tokens y estilos base globales, y aplicarlos a login, vista de hoy y selector de zona sin tocar su lógica. Añadir al proxy de Vite una cookie de sesión opt-in, solo de desarrollo, para que `sloplint --url` renderice las pantallas con sesión.

## Boundaries & Constraints

**Always:** todo color y fuente pasa por tokens en `:root` (Floor 1); se conservan textos, rutas, handlers, `data-testid`, labels y roles que leen Vitest y el e2e (`redesign.md` § What a redesign keeps); la web no calcula fechas ni reglas (AD-1); `:focus-visible` y `prefers-reduced-motion` en todo control; las regiones con datos muestran carga, error y contenido según la lógica que ya existe.

**Never:** cambiar comportamiento, stores, API o contrato; editar tests para que pasen; inventar cifras, textos de marketing o una barra lateral; añadir Tailwind u otra librería de UI; activar la cookie de desarrollo por defecto, ponerla fuera de `server.proxy` o commitear su valor; correr `install-hook.mjs` o `imagegen.mjs`.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Cookie de desarrollo activa | `HALLMARK_SESSION_COOKIE=<valor>`, petición a `/api` sin cookie | el proxy añade `Cookie: session_id=<valor>`; `/` renderiza hoy | — |
| Petición ya trae cookie | variable definida, navegador con sesión propia | el proxy no toca la cabecera | — |
| Variable ausente | `HALLMARK_SESSION_COOKIE` sin definir | proxy idéntico al actual; sin sesión `/` redirige a `/login` | — |
| Cookie vencida | variable con sesión inválida | la API responde 401 y la web va a `/login` (AD-7) | sin bypass |

## Decisions (PO, 2026-12-06)

- Tono utilitario, género **modern-minimal**; tema **Terrazzo** (reparto 1/3, seed `herramienta-personal-productividad-abrir-1edf·22adf0d0·2026-12-06·r0`).
- **Modo claro y oscuro** según `prefers-color-scheme`, con `references/dark-mode.md`; ambos modos pasan contraste y se revisan.
- El plan se mantiene entero, cookie de desarrollo incluida.

</frozen-after-approval>

## Code Map

Web (`~/proyectos/Octatech/productivity-master-web`, base `develop` 03ff683):
- `src/main.ts` -- importa los estilos globales; hoy no importa ninguno.
- `src/App.vue` -- solo `<RouterView />`; es el lugar del contenedor común si hace falta.
- `src/views/LoginView.vue` -- formulario; estilos scoped con `system-ui` y `#b42318`. Conservar labels "Email"/"Contraseña", botón "Entrar", `role="alert"`.
- `src/views/HoyView.vue` -- cabecera con "Hoy"/"Salir", línea `fecha · zona · estado` (gate 63: separador con punto medio), botones Abrir/Cerrar, `data-testid="estado-jornada"` y `"zona-jornada"`. Lógica `ejecutar`/visibilidad intacta. Sin estado de carga visible: se añade solo como presentación de `ocupado`/`hoy.estado === null`.
- `src/components/SelectorZona.vue` -- input con `datalist`, `role="alert"`, botón "Usar esta zona".
- `index.html` -- `lang=""`, título "Vite App": pasar a `lang="es"` y "Productivity Master".
- `vite.config.ts` -- `server.proxy['/api']`: aquí va la cookie opt-in (`configure` del proxy, `proxyReq`).
- `docker-compose.yml`, `.env.example` -- pasar `HALLMARK_SESSION_COOKIE` al servicio `web` (vacía por defecto).
- `src/__tests__/App.spec.ts`, `src/__tests__/HoyView.spec.ts`, `e2e/vue.spec.ts` -- leen textos, roles y test ids; no se editan.
- `.claude/skills/hallmark/` -- `SKILL.md`, `references/redesign.md`, `references/flow.md` § App screens, `scripts/theme.mjs scaffold <slug> --scope app --redesign full`, `scripts/sloplint.mjs`.

API (`../productivity-master-api`): la cookie es `cookies.signed[:session_id]` (`app/controllers/concerns/authentication.rb:29`); se obtiene con `POST /api/v1/sesion` y las credenciales de `.env`. No se cambia.

## Tasks & Acceptance

**Execution:**
- [ ] `.hallmark/` -- pre-flight y `sloplint src --scope app --render --before --url http://localhost:5173/login`; captura previa de `/` con la cookie -- registro del antes.
- [ ] `src/styles/tokens.css`, `src/styles/base.css` (nuevos) -- `theme.mjs scaffold terrazzo --dealt "1/3, seed …r0" --scope app --redesign full --dir src/styles`; bloque oscuro con `prefers-color-scheme: dark` según `dark-mode.md`; stamp y línea de crítica arriba -- el sistema.
- [ ] `src/styles/app.css` (nuevo) + `src/main.ts` -- importa tokens y base; controles comunes (botón primario y secundario, campo, alerta, contenedor) en los 8 estados -- reutilizable por 1.3 en adelante.
- [ ] `src/views/LoginView.vue`, `src/views/HoyView.vue`, `src/components/SelectorZona.vue` -- solo plantilla de presentación y estilos con tokens; la jornada como objeto firma de la pantalla; sin separadores con punto medio; estado de carga -- rediseño.
- [ ] `index.html` -- `lang="es"`, título y fuentes del tema (self-host o enlace, lo que indique el scaffold).
- [ ] `vite.config.ts` -- si `process.env.HALLMARK_SESSION_COOKIE` existe, `configure: (proxy) => proxy.on('proxyReq', …)` añade `session_id` solo cuando la petición no trae `cookie`.
- [ ] `docker-compose.yml`, `.env.example`, `README.md` -- variable opcional y cómo obtener su valor con curl, sin valores reales.
- [ ] `.hallmark/log.json` -- `theme.mjs log` con `scope: app`.

**Acceptance Criteria:**
- Given la variable sin definir, when se abre `/` sin sesión, then redirige a `/login` como hoy.
- Given la cookie de desarrollo, when corre `sloplint --scope app --render --url http://localhost:5173/`, then renderiza la vista de hoy y no da ningún FAIL; lo mismo para `/login`.
- Given los archivos de `src/`, when se busca un color o una fuente literal (no un `var(--…)`) fuera de `src/styles/tokens.css`, then no hay ninguno.
- Given la web rediseñada, when corren Vitest y el e2e de Playwright sin cambios, then pasan.
- Given un teclado, when se recorre login y hoy con Tab, then cada control muestra el foco.

## Implementation Notes

- Implementado directamente en esta sesión, sin subagente: el usuario no autorizó subagentes.
- Rama web `feat/1-6-sistema-visual`. Archivos: `src/styles/{tokens,base,app}.css`, `src/components/BarraApp.vue` (nuevo, barra común), las tres pantallas, `index.html`, `dev/sesion-desarrollo.ts` y su spec, `vite.config.ts`, `vitest.config.ts`, `tsconfig.node.json`, `docker-compose.yml`, `README.md`, `.hallmark/log.json` (`.env.example` quedó sin cambios tras la revisión).
- La lógica de la cookie vive en `dev/sesion-desarrollo.ts` para poder probarla. `preview.proxy` se declara sin la cookie, porque si no Vite hereda `server.proxy`.
- Vitest ya fallaba en `develop`: recogía las suites `node:test` de `.claude/skills/hallmark`. Se excluye `.claude/**` en `vitest.config.ts`.
- Modo oscuro: tokens re-derivados en `tokens.css` (bloque `[data-mode="dark"]` y media query), sin sombras, borde de tarjeta `--color-edge`, peso del cuerpo 350. Contraste calculado: todos los pares ≥ 4.5:1 (foco ≥ 3:1) en ambos modos.
- Fuentes por enlace a Google Fonts en `index.html` (Syne 700, Onest 350–500, JetBrains Mono 500).
- Con la cookie activa, `/login` redirige a hoy: el login se revisa con la cookie apagada.
- Para el owner: el texto "Abierta en <zona>" aparece también con la jornada CERRADA (lógica previa, sin cambios). El error de carga inicial no tiene botón de reintentar, porque no hay lógica para eso. Los estados se muestran con su código (`SIN_ABRIR`), como antes, porque los tests y el e2e leen ese texto.
- Matriz: filas 1 a 3 cubiertas por `dev/sesion-desarrollo.spec.ts`. La fila 4 la decide la API: un `session_id` inválido da 401 a través del proxy (verificado con curl), y `App.spec.ts` cubre la redirección al login.
- Verificado: Vitest 10/10, type-check, lint, build y e2e en Docker (1 passed). `sloplint --scope app --render` limpio en `/` (con cookie) y `/login` (sin cookie). `--kept`: handlers 5/5, test hooks 2/2. Antes: 5 FAIL y 4 REFLEX; ahora 0 y 0. Revisión manual en oscuro a 945 y 375 px: foco visible y error de login correcto.

## Plan Change Log

## Review Triage Log

Pase 1 (lente quick): 8 hallazgos. Uno es falso; los otros siete son reales (0 high, 2 medium, 5 low). Los siete se corrigen como parches y no se difiere ninguno.

| Hallazgo | Veredicto | Ruta | Evidencia / acción |
|---|---|---|---|
| El grep del AC encuentra 5 `font-family` fuera de `tokens.css` | false | reject | Los cinco son `font-family: var(--font-…)`: no queda ninguna fuente ni color literal fuera de los tokens (Floor 1). El grep del plan era más amplio que el AC. Después, a pedido del PO, se corrigieron el comando y el AC para que busquen solo valores literales. |
| `.hallmark/log.json` registra `mode: build`, sin `depth` | low | patch | `theme.mjs` toma `build` por defecto. La entrada ahora dice `mode: redesign`, `depth: full`. |
| El esqueleto de carga no se anuncia (aria-label en un `div` genérico) | medium | patch | `role="status"` y texto oculto "Cargando la jornada de hoy…". |
| El placeholder del selector perdió "p. ej." | low | patch | Restaurado `p. ej. America/Santiago`. |
| Un botón deshabilitado cambia de fondo con el hover | low | patch | `:hover` y `:active` ahora llevan `:not(:disabled)`. |
| Poner la cookie en `.env` la deja siempre activa y rompe el e2e | medium | patch | El comentario de compose y el README piden ponerla solo en la línea del comando; se quitó la variable de `.env.example`. |
| La receta del README deja una sesión válida en `/tmp/pm-jar.txt` | low | patch | Ahora usa `mktemp` y la borra con `rm -f`. |
| "Salir" con la cookie activa destruye la sesión inyectada | low | patch | Es el comportamiento correcto de la API; se documentó en el README. |

## Design Notes

Es un `redesign full` en alcance de app: no hay hero, forma de página ni presupuesto de palabras; sí Floor, estados y una firma, que aquí es la jornada de hoy (fecha, zona y estado como objeto principal). El tema aporta paleta, fuentes, radio y superficies, nunca navegación ni adornos. Si el render previo no es fiable, el registro `--before` de `/` se toma con la cookie activa.

## Verification

**Commands:**
- `cd ../productivity-master-web && npx vitest run && npm run type-check && npm run lint && npm run build` -- expected: todo verde.
- `cd ../productivity-master-web && docker compose run --rm e2e` -- expected: el flujo esqueleto pasa.
- `node .claude/skills/hallmark/scripts/sloplint.mjs src --scope app --genre modern-minimal --render --url http://localhost:5173/login --url http://localhost:5173/` (con `HALLMARK_SESSION_COOKIE`) -- expected: 0 FAIL; REFLEX corregidos o con waiver.
- `grep -rnE "#[0-9a-fA-F]{3,8}\b|\b(oklch|rgba?|hsla?)\(|font-family:\s*[^v[:space:]]|font-family:\s*v[^a]" src --include='*.vue' --include='*.css' | grep -v '^src/styles/tokens.css:'` -- expected: sin resultados (código de salida 1). Busca colores (hex, `oklch()`, `rgb()`, `hsl()`) y fuentes escritos a mano; `font-family: var(--font-…)` usa un token y no cuenta.

**Manual checks:**
- Login, hoy sin abrir, abierta, cerrada, selector de zona y error, vistos con el navegador de Playwright MCP a 1280 y a 375 de ancho, en modo claro y en oscuro.
