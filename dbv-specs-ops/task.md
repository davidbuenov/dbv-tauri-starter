# Backlog - dbv-tauri-starter (referencia común de las apps de escritorio DBV)

## Contexto del Proyecto (Context Snapshot)
* **Objetivo**: Plantilla de inicio de Tauri v2 + dbv-specs-ops con la IA opcional (local, nube con clave en el almacén del SO y agentes por suscripción vía ACP) que sirve de **implementación de referencia** para todas las apps DBV.
* **Estado actual**: `template-v0.9.0` publicada el 2026-12-19: adjuntos y ganchos de la app (RF-19, RF-20). Framework `dbv-specs-ops` 3.4.0 en nivel Recomendado.
* **Última decisión técnica**: una sola guía de IA y una sola conexión a IAs para todas las apps (ADR-036 de `memory.md`).
* **Próximo paso**: David actualiza las apps una por una, cada una por su cuenta.

## 🗂️ Pendiente, por orden (2026-12-12)

> **Objetivo:** este starter es la referencia de todas las apps de escritorio DBV. La IA y el menú «Temas y colores» son comunes y ajenos a cada proyecto: deben ser **exactamente iguales** en todas.

- [x] **Framework 3.3.1**, nivel **Recomendado**, con los comandos de fase en la raíz y sin los ficheros propios del repositorio del framework: pre-commit (`.githooks/`) y CI (`dbv-checks.yml`).
- [x] **Nivel de autonomía del agente** (de `dbv-unreal-ai` y `dbv-md-reader`): probado el 2026-12-12 en la app real con Claude Code, los cinco niveles y una escritura fuera del proyecto, y fusionado en `master` local. «Solo lectura» no edita, «Automático» pregunta antes de ejecutar y «Total» tampoco escribe fuera. Con los demás agentes no se ha probado.
- [ ] **Menús nativos en macOS** (de `dbv-md-reader` RF-65, `dbv-typst-editor` RF-125 y `dbv-combinar-correspondencia` REQ-13): `native_menu.rs`, `macos_menu.rs`, `nativeMenu.js` y `xattr -cr` en el README. Norma: `docs/NATIVE_DESKTOP_APPS.md` §6, puntos 10 y 10bis.
- [x] **Menú «Temas y colores» común** en el starter (RF-10 a RF-12, pasos 1 a 4 de `implementation_plan.md`), con tests y banco e2e.
- [x] **Publicar `template-v0.6.0`** (2026-12-12).
- [x] **Publicar `template-v0.7.0`** (RF-13 y RF-14), después de `dbv-specs-ops` 3.4.0.
- [x] **La IA mientras trabaja** (RF-15..RF-18, 2026-12-17): traído de `dbv-unreal-ai` 0.10.0. Cola de mensajes y `_session/steering`, indicador de estado, actividad agrupada, fallos escritos como respuesta, agente que sigue tras cerrar el turno y modelo en uso. Cuatro ficheros canónicos nuevos (`agentModels.js`, `agentFailure.js`, `workStatus.js`, `activityLog.js`). Vitest 272/272 (32 nuevos en `tests/ai/agentTurn.test.js`) y los tres bancos e2e en verde. `dbv-unreal-ai` queda idéntica en los canónicos (`sync-ai --check` OK). **Sin probar en el starter con agentes reales**: se probó en vivo en `dbv-unreal-ai`.
- [x] **Publicar `template-v0.8.0`** (2026-12-17).
- [x] **Publicar `template-v0.9.0`** (RF-19 y RF-20, 2026-12-19).
- [ ] **Propagar la 0.8.0 y la 0.9.0 juntas** (lo hace David, app por app), con sus tests y su versión: `dbv-md-reader`, `dbv-typst-editor` y `dbv-combinar-correspondencia`. A mano `aiApp.js`, `chatPanel.js`, `agentLoop.js`, `acpView.js`, traducciones y estilos (ver «Para llevarlo a otra app» del CHANGELOG). `dbv-unreal-ai` ya tiene los adjuntos: le falta cambiar su copia por `attachments.js` y `attachments.rs`.
- [x] **Lo común que quedaba en `dbv-unreal-ai`** (2026-12-19): adjuntos, `checkPath`, `domain`/`agentPreamble`, `contextNotes`, `is_markdown`, `fnv1a` y los arreglos del banco e2e. Se quedan allí por ser de Unreal o no tener otra app que los use: Play, caja negra, recetas, captura del viewport, deshacer por turno, herramientas propias (`extraTools`) y `mcpServers` del host, y «Mejorar con IA» (`askAside`). **Sin probar con un modelo con visión ni un agente reales en el starter.**
- [ ] **Probar con un lector de pantalla** (NVDA o Narrador): es lo que falta para poder decir «cumple» y no «revisada».
- [ ] **Accesibilidad, app por app:** propagar, adaptar `a11y.e2e.mjs` y arreglar lo que salga. `dbv-unreal-ai` ya está revisada, pero conserva la casilla dentro del desplegable en `src/ai/reviewView.js` y no activa `zoomHotkeysEnabled`.
- [ ] **Adoptar el menú, una app por ciclo:** `dbv-md-reader`, `dbv-combinar-correspondencia` (le faltan 6 de los 18 colores y usa `data-theme` como claro/oscuro), `dbv-typst-editor` y `dbv-unreal-ai`. Cada una con su migración, sus tests y su versión.
- [ ] **`os error 17` al conectar una IA en `dbv-typst-editor`: arreglado, falta probarlo en el equipo que falla** (visto por David en otro PC con Antigravity y Claude Code; en el mismo equipo `dbv-md-reader` funciona).
  - Causa probable, por lectura del código y sin reproducir: la 0.15.1 guarda con `std::fs::rename` a secas (`src-tauri/src/ai/connections.rs:197` y `ai/store.rs:49`), que falla con `%APPDATA%` virtualizado en MSIX. El starter usa `replace_file` desde la `template-v0.5.0`.
  - Confirmado por David: está instalada desde la Store y antes lo estuvo con el instalador directo, así que conviven la carpeta real y la redirigida.
  - Arreglo en el `master` local de `dbv-typst-editor` (`2c800d2`): `replace_file` en `connections.rs`, `store.rs` y `universe_index.rs`. Se prueba en ese equipo al publicar la próxima versión.
- [ ] **Propagar la IA** (`sync-ai.mjs --check` del 2026-12-12, contra la 0.5.2): `dbv-typst-editor` con 9 ficheros distintos y sin las traducciones de Cursor y OpenCode (**no usar `--apply` tal cual**: borraría `ai_check_proposal`, `ai_release` y `acp_running`, que son suyos y viven en ficheros canónicos; antes hay que sacarlos a un fichero propio); `dbv-unreal-ai` con 3 (`acpSession.js` y dos tests; mirar si son mejoras que deben subir aquí antes de pisarlas); `dbv-md-reader` y `dbv-combinar-correspondencia`, al día.

## Histórico
* **template-v0.2.0 (2026-10-03)**: subsistema de IA de tres niveles (resultó ser un esqueleto: ver ADR-035).
* **template-v0.3.0 (2026-10-19)**: la IA real de `dbv-md-reader` 0.18.0, demo de punta a punta y banco e2e.
* **template-v0.4.0 (2026-10-29)**: lo de abajo.

## Checklist de Tareas — template-v0.4.0

- [x] **Revisión de lo heredado de `dbv-unreal-ai` 0.2.2** (categorías del asistente, ⚙️ modelo y razonamiento, resumen junto al agente, `sync-ai.mjs` con 9 ficheros). Hallazgos: el `task.md` describía comandos y clases que no existían, el script copiaba ficheros que dependían de otros que no copiaba, y los ficheros canónicos citaban requisitos de `dbv-unreal-ai`.
- [x] **Ventana en blanco en `tauri dev`**: BOM en `src/index.html` (servido como `application/octet-stream`). Quitado de `index.html`, `main.js`, `i18n.js` y `README.md`.
- [x] **Agentes, uno a uno en la app real**:
  - [x] Antigravity: `agy` no habla ACP → `agy_acp_server` (registro ACP), carpetas de búsqueda e instrucciones; `authenticate` cuando el agente lo pide.
  - [x] Codex: adaptador `@agentclientprotocol/codex-acp` y `CODEX_CONFIG` en vez de `-c`.
  - [x] Copilot: el lanzador de VS Code no tapa a la CLI de verdad.
  - [x] Claude Code y Ollama: sin cambios, funcionan.
- [x] **Guía**: plantilla común en `dbv-specs-ops` 3.2.0 (publicada), `docs/IA*.md` generadas, guía dentro de la app (`guide.js`, `markdown.js` con anclas y listas con bloques dentro, botón *Copiar*).
- [x] **`scripts/sync-ai.mjs`**: ficheros canónicos (ahora con `guide.js`, `markdown.js` y sus tests), guías y `guideContent.js` generados, y avisos `[REVISAR]` (traducciones, comandos de `lib.rs`, `appInfo.js`, puente de `aiApp.js`, estilos).
- [x] **Aspecto**: `styles.css` reescrito (fuente del sistema a 13 px, tokens comunes con `ai.css`), panel con la clase `ai-panel` (la barra de contexto ya no se corta), logo de DBV como icono.
- [x] **Framework**: `git subtree pull` de `dbv-specs-ops` v3.2.0 (conflictos resueltos según `UPGRADE_PROMPT`), `Framework Version` 3.2.0, `AGENTS.md` en la raíz.
- [x] **Entrega**: versión 0.4.0 en `package.json`, `package-lock.json`, `Cargo.toml`, `Cargo.lock` y `tauri.conf.json`; `CHANGELOG.md`; README con tecnologías y GIF de la configuración de IA; commit, tag `template-v0.4.0` y push.

## Deuda / Pendiente
- **Regla Store para MCP / subprocesos externos (ADR-037):** Al empaquetar una app para Microsoft Store que exponga un modo CLI o servidor MCP secundario (`--mcp`) para agentes como Antigravity o Claude Code, es obligatorio declarar `appExecutionAliases` en `gen/windows/bundle.config.json` y resolver el comando a `%LOCALAPPDATA%\Microsoft\WindowsApps\<alias>.exe` con `symlink_metadata` para evitar `Acceso denegado` en `C:\Program Files\WindowsApps`.
- Sin verificar en Linux y macOS (módulos ES con `import()` en WebKitGTK/WKWebView) ni dentro de un paquete MSIX.
- Copilot: el primer mensaje tras instalar la CLI respondió *Internal error* y los siguientes funcionaron; si se repite tras elegir modelo con ⚙️, revisar si su modo ACP acepta `--model`.
- Las lecciones 33-35 de `dbv-md-reader` siguen en la lista de la cosecha del `task.md` de `dbv-specs-ops`, para su próxima versión.
- Trazabilidad: `dbv-lint.py` avisa de que los 21 requisitos del starter no tienen `@spec` en tests. Los tests de la IA son canónicos (compartidos con otras apps, cuya numeración difiere) y ya no citan requisitos (ADR-036); el starter necesita sus propios tests de recorrido (p. ej. el banco e2e) etiquetados con sus IDs.

---

## 🔄 Context Snapshot / Snapshot de Contexto

> **Last update / Última actualización:** 2026-12-19
> **Exact point / Punto exacto:** `template-v0.9.0` publicada.
> **Pending / Pendiente:** ver «Pendiente, por orden» y «Deuda / Pendiente».
> **Next step / Próximo paso:** David actualiza las demás apps una por una.
