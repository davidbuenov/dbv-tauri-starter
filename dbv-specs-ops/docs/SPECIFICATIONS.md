# 📋 Especificaciones: dbv-tauri-starter

> **Fase:** `/spec` (Especificación)
> **Estado:** Validado e Implementado
> **Última Revisión:** 2026-10-03 (template-v0.2.0)

---

## 🎯 1. Contexto y Objetivos
*Basado en la filosofía de "entender el problema antes de proponer la solución".*

- **Problema:** Convertir una app web en una app de escritorio nativa multiplataforma (Tauri v2 + dbv-specs-ops) implica redescubrir cada vez el mismo andamiaje — scaffold de Tauri, vendorizado del framework, CI de release por plataforma, y una lista larga de gotchas ya resueltos una vez en `dbv-md-reader` (permisos de Tauri, caché de WebView2, trampas del instalador NSIS) que no estaban capturados en ningún sitio reutilizable.
- **Objetivo (Éxito):** Un repositorio plantilla ("Use this template" en GitHub o `git clone`) que, nada más clonarse, ya compila y arranca ("Hola Mundo" real de Tauri v2), ya trae `dbv-specs-ops` integrado y actualizable, y ya trae CI funcional para generar instaladores de Windows/Linux/macOS — de forma que crear un proyecto nuevo o usarlo como referencia para migrar uno existente tome minutos, no la tarde que costó la primera vez.

## 👥 2. Usuarios y Escenarios
*Identifica para quién construimos y en qué situaciones usarán el sistema.*

- **Perfil de Usuario:** David Bueno Vallejo (autor y primer usuario) y cualquier desarrollador que use `dbv-specs-ops` y quiera empezar una app de escritorio nativa sin partir de cero.
- **Escenarios Clave:**
  - *Escenario A (proyecto nuevo):* El usuario clona la plantilla, ejecuta `dbv-specs-ops/docs/UPGRADE_PROMPT.md` para ponerse al día, y arranca `/spec` sobre su app real — el andamiaje técnico (Tauri, framework, CI) ya está resuelto de antemano.
  - *Escenario B (migración de una app web existente):* El usuario sustituye `src/` por su build de frontend y usa `src-tauri/` y `dbv-specs-ops/docs/NATIVE_DESKTOP_APPS.md` como referencia para adaptar los comandos Rust que necesite (filesystem, watchers, etc.), sin tener que averiguar desde cero cómo se integra Tauri con dbv-specs-ops.
  - *Escenario C (publicación multiplataforma):* El usuario etiqueta una versión (`vX.Y.Z`) y los 3 workflows de CI generan los instaladores de Windows/Linux/macOS como borrador de GitHub Release, sin tener que configurar runners a mano.

## ✨ 3. Funcionalidades Principales (Requisitos)
*El "Qué" del sistema. Estas tareas se trasladarán luego a `task.md`.*

- [x] **Scaffold Tauri v2 funcional:** `src/` (Vanilla JS/HTML/CSS, sin bundler) + `src-tauri/` (Rust), compila con `cargo check` y arranca con `npm run tauri dev` tal cual, sin edición previa necesaria.
- [x] **`dbv-specs-ops` vendorizado y actualizable:** integrado en `dbv-specs-ops/` vía `git subtree` (no copia manual), con una GitHub Action semanal que hace `git subtree pull` y abre un PR si hay novedades del framework.
- [x] **Ficheros de activación multi-IA:** `CLAUDE.md`, `GEMINI.md`, `ANTIGRAVITY.md`, `.windsurfrules`, `.github/copilot-instructions.md` en la raíz, todos redirigiendo a `dbv-specs-ops/`.
- [x] **CI de Release para 3 plataformas:** `release-windows.yml`, `release-linux.yml`, `release-macos.yml` — build sin firmar en cada plataforma, adjuntado como borrador de GitHub Release en cada tag `vX.Y.Z`, siguiendo el patrón validado en `dbv-specs-ops/docs/NATIVE_APPS_RELEASE_CI.md` §9.
- [x] **README de arranque:** instrucciones de "clona → actualiza framework → `/spec`" y de cómo migrar una app existente, más explicación de cómo se mantiene la plantilla al día.
- [x] **Identidad de proyecto rellenada:** `project.config.md`, `LICENSE`, y limpieza de `README.template.md` ya consumido.
- [x] **RF-01 — Demo mínima funcional, no un "Hola Mundo" vacío:** sustituir el saludo por defecto de `create-tauri-app` por un ejemplo pequeño pero real: un comando Rust propio (`#[tauri::command]`) + un input de texto que marca "cambios sin guardar" en memoria. Criterio de aceptación: al cerrar la ventana con cambios sin guardar, aparece un modal propio de confirmación (nunca `window.confirm()`/`window.alert()` nativos — ver `dbv-specs-ops/docs/NATIVE_DESKTOP_APPS.md` §6, ítems 1-2) con permiso `core:window:allow-destroy` correctamente concedido en `capabilities/default.json`. Sin cambios sin guardar, la ventana cierra sin preguntar.
- [x] **RF-02 — Aviso visible de "esto es una demo":** el propio `index.html` debe indicar claramente, sin necesidad de leer el repo, que este contenido es de ejemplo y remitir a `README.md` para los próximos pasos.
- [x] **RF-04 — Corregir `index.html` para no usar `<script type="module">`:** el scaffold de `create-tauri-app` lo trae por defecto, pero contradice el patrón "sin bundler" que este mismo framework documenta en `dbv-specs-ops/docs/NATIVE_DESKTOP_APPS.md` §3 (fallos silenciosos en algunos WebViews embebidos bajo protocolo custom). Un starter que documenta la lección debe también seguirla.
- [x] **RF-03 — Guía de "qué hacer ahora" en `README.md`:** sección nueva explicando en pasos concretos cómo sustituir la demo por la app real (qué borrar de `src/`/`src-tauri/src/`, cuándo ampliar `capabilities/`, y el flujo `/spec` ya documentado) — el objetivo de §2 en `SPECIFICATIONS.md` ("crear proyecto nuevo") no está completo si el usuario tiene que adivinar por dónde empezar a editar.
- [x] **RF-06 — Barra superior con botones de icono:** reestructurar la cabecera actual (título + selector de idioma) en una barra de herramientas con botones tipo `.btn-icon`, mismo patrón visual que `dbv-md-reader` — punto de anclaje para RF-07/RF-08 y para lo que cada proyecto derivado añada después.
- [x] **RF-07 — Botón Always on Top:** `getCurrentWindow().isAlwaysOnTop()`/`.setAlwaysOnTop()`, sin comando Rust nuevo. Requiere el permiso `core:window:allow-set-always-on-top` (verificado contra el ACL real: no incluido en `core:default`, que solo trae la lectura `allow-is-always-on-top` — mismo gotcha que ADR-024 de `dbv-md-reader`). Estado visual (`.active`) y `data-i18n-title` dinámico.
- [x] **RF-08 — Panel "Acerca de" con hueco para actualizaciones:** modal (`#about-modal`, reutiliza `.modal-overlay`/`.modal-card`) con nombre de la app, versión leída vía `window.__TAURI__.app.getVersion()` (permiso `core:app:allow-version`, tampoco en `core:default`) y crédito a dbv-specs-ops. Incluye un botón "Buscar actualizaciones" deshabilitado con explicación de por qué (RF-05 de `NATIVE_DESKTOP_APPS.md` §4: no se incluye `tauri-plugin-updater` de fábrica, ver Fuera de Alcance) — enseña dónde iría, sin implementarlo.
- [x] **RF-09 — Tutorial `TAURI_TUTORIAL.md`:** guía práctica de 10 minutos (cómo añadir UI, cómo añadir un comando Rust, cómo se conectan `invoke()`/eventos/API de ventana, cuándo hace falta un permiso nuevo en `capabilities`) usando el propio código de la demo como ejemplo, con enlaces verificados a la documentación oficial de Tauri v2. Enlazado desde `README.md`.
- [x] **RF-05 — Selector de idioma ES/EN con i18n mínima:** `src/i18n.js` nuevo, mismo patrón sin librería que `dbv-md-reader` (ADR-017 en su `memory.md`) — dos objetos planos `es`/`en`, `t(clave, vars)`, `applyTranslations()` sobre atributos `data-i18n`/`data-i18n-title`/`data-i18n-placeholder`, detección `localStorage` → `navigator.language` → fallback español. Cubre solo las frases de la demo (RF-01/RF-02). Doble propósito: usabilidad básica y ejemplo vivo de la lección 7 de `dbv-specs-ops/docs/NATIVE_DESKTOP_APPS.md` §4 ("i18n sin librería es válido para apps pequeñas").


### 3.1. Requisitos del Subsistema de IA de Escritorio (template-v0.2.0)
*Generalización de la arquitectura canónica de 3 niveles para aplicaciones de escritorio (docs/AI_DESKTOP_ARCHITECTURE.md).*

- [x] **RNF-IA.1 — Custodia de Credenciales en el Llavero Seguro del SO:** Las claves de API nunca se guardan en texto plano, ni en ficheros de configuración, ni en `localStorage`. Se almacenan exclusivamente en el llavero nativo del sistema operativo (Windows Credential Manager, macOS Keychain, Linux Secret Service/Freedesktop) a través de Rust (`keyring = "4"`).
- [x] **RNF-IA.2 — Zero-Footprint en Reposo (Carga Perezosa):** El módulo de IA no consume memoria, hilos ni sockets mientras el usuario no lo abra. Carga dinámica de `src/ai/entry.js` e inyección de DOM solo bajo demanda.
- [x] **RNF-IA.3 — Modo Local Offline Garantizado:** Capacidad de operar 100% desconectado a través de servidores locales compatibles (Ollama / LM Studio en `localhost`) con coste cero y sin requerir cuenta ni clave.
- [x] **RNF-IA.4 — Privacidad Estricta:** Ningún dato se envía a terceros sin la selección explícita y consciente del proveedor por parte del usuario. Los agentes ACP locales operan con aislamiento de proceso.
- [x] **RF-IA-01 — Asistente Conversacional con Contexto de Documento:** Panel lateral con chat reactivo, soporte Markdown, selector dinámico de modelos y gestión de contexto adjunto.
- [x] **RF-IA-02 — Conexiones Multinivel y Wizard Guiado:** Panel de configuración con autodetección de Ollama/LM Studio, gestión segura de API keys (Anthropic, OpenAI, DeepSeek, Gemini, OpenRouter) y conectores ACP.
- [x] **RF-IA-03 — Ciclo Atómico de Propuestas y Diff Review:** Las modificaciones sugeridas por la IA se presentan como propuestas atómicas con diff unificado lado a lado antes de ser aplicadas al documento.
- [x] **RF-IA-04 — Soporte de Agentes de Suscripción vía ACP:** Conexión por `stdin`/`stdout` JSON-RPC con herramientas CLI instaladas en la máquina (Claude Code, ChatGPT CLI, Gemini CLI), permitiendo usar suscripciones existentes sin coste de tokens.

### 3.2. Requisitos del Subsistema de IA — versión real (`template-v0.3.0`)
*La 0.2.0 declaró RF-IA-01 a RF-IA-04 como hechos con un esqueleto de frontend (lectura de ficheros y listas devolvían vacío, el agente ACP no conversaba, «Aplicar» no aplicaba). Esta versión los cumple de verdad, con la implementación de `dbv-md-reader` 0.18.0.*

- [x] **RF-IA-05 — Demo funcional de punta a punta:** la demo trae un documento de ejemplo (`notas.md`, en la carpeta de datos de la app) que el usuario edita y guarda, y sobre el que la IA conversa, propone cambios y los aplica. *Aceptación:* banco `scripts/e2e/ai-assistant.e2e.mjs` (conversación con herramientas, revisión, aplicar en el editor con `Ctrl+Z`, nada escrito en disco por detrás, «Guardar» con el comando confinado).
- [x] **RF-IA-06 — Confinamiento y confianza (Rust):** lectura, búsqueda y escritura solo dentro de la carpeta de trabajo (sin `..`, rutas absolutas, `.git` ni enlaces simbólicos que escapen, solo las extensiones de `TEXT_EXTENSIONS`); el contenido de los documentos es un dato, no una orden; la salida de la IA no carga medios remotos; solo los cuatro agentes ACP reconocidos (sin orden libre).
- [x] **RF-IA-07 — Adaptable por quien usa la plantilla:** `src/ai/appInfo.js`, `TEXT_EXTENSIONS`, `SERVICE` (almacén de claves), `check.rs`, `buildAiHost` y `demo_workspace` son los puntos de adaptación, listados en `docs/IA.md` («Qué adaptar»).
- [x] **RNF-IA.5 — Solo escritorio:** la IA no se compila en móvil (`cfg(desktop)`).

### 3.3. Menú «Temas y colores» común a todas las apps DBV (especificado 2026-12-12)
*Referencia visual y funcional: el diálogo de `dbv-md-reader` 0.20 (sus RF-49 y RF-50). El menú es el mismo en todas las apps; ninguna lo reimplementa.*

- [x] **RF-10 — Catálogo común de temas:** 10 temas curados (Oscuro, Claro, Sepia, Alto contraste, Nord, Dracula, Catppuccin Mocha, Catppuccin Latte, Solarized Dark, Gruvbox Dark) y Personalizado, con los 18 colores que ya comparten `dbv-md-reader` y `dbv-typst-editor`.
  - Se aplica antes de pintar, sin parpadeo, y se guarda. Un cambio en una ventana llega a las demás de la misma app.
  - Sin tema guardado, sigue el claro u oscuro del sistema, salvo que la app fije otro por defecto.
  - Los colores guardados se validan como `#rrggbb` contra una lista cerrada de nombres. Cualquier otro valor se descarta.
  - *Aceptación:* test de contraste en cada tema curado (todo el texto ≥ 4,5:1 desde la `template-v0.7.0`, ver RF-13), test de valores manipulados y el panel de IA legible en los 11 temas.
- [x] **RF-11 — Diálogo «Temas y colores» y botones rápidos:** tarjetas con muestra, tres botones de la cabecera configurables, «Copiar paleta desde… · Copiar y activar», editor de los 18 colores y nota de contraste WCAG en vivo.
  - Se usa entero con teclado (flechas, Inicio, Fin, Escape) y cabe en 640×520 con su propio scroll. Textos en español e inglés.
  - *Aceptación:* banco e2e que activa un tema desde una tarjeta y desde un botón rápido, reasigna un botón, copia una paleta, edita un color, recarga y comprueba que todo se conserva.
- [x] **RF-12 — Una sola fuente, propagada:** los ficheros del menú son canónicos, viven en `src/theme/` de este repo y `scripts/sync-ai.mjs` los comprueba y los copia a cada app.
  - Lo propio de cada app va en `src/theme/themeConfig.js`, que el script nunca toca: claves de `localStorage`, tema y botones por defecto, y colores extra (p. ej. las alertas de `dbv-md-reader`).
  - Adoptarlo no hace perder a nadie su tema, sus botones ni su Personalizado.
  - *Aceptación:* `--check` detecta una copia modificada y `--apply` la repara sin tocar `themeConfig.js`.

### 3.4. Accesibilidad WCAG 2.2 AA (especificado 2026-12-13)
*Parte del REQ-145 de `dbv-unreal-ai`. Método y límites: `dbv-specs-ops/docs/ACCESSIBILITY.md`.*

- [x] **RF-13 — Temas, diálogos e IA accesibles:** contraste de 4,5:1 en todo el texto de los 10 temas (también avisos y distintivos sobre su fondo) y de 3:1 en bordes de campos y foco; foco gestionado en todos los diálogos; nombre en cada control; zonas desplazables al alcance del teclado; zoom del WebView activado.
  - *Aceptación:* tests de contraste por tema, de foco y de la tarjeta de revisión. Los colores que elige el usuario en el Personalizado no se cambian.
- [x] **RF-14 — Comprobación automática en el repositorio:** `scripts/e2e/a11y.e2e.mjs` pasa axe-core por cada pantalla, diálogo y tema, comprueba el foco con pulsaciones reales y que nada se salga a 320 px.
  - *Aceptación:* el banco sin fallos. **Sin comprobar:** un lector de pantalla real y el zoom en la app instalada en macOS y Linux.

### 3.5. La IA mientras trabaja (especificado 2026-12-17)
*Traído de `dbv-unreal-ai` 0.10.0 (sus REQ-67, REQ-146 y REQ-149..REQ-151), probado allí en vivo con Antigravity y Claude Code. Tests: `tests/ai/agentTurn.test.js` y `tests/ai/acp.test.js`.*

- [x] **RF-15 — Escribir a la IA mientras trabaja:** «Enviar» funciona con un turno en marcha. El asistente integrado lee el mensaje antes de su siguiente paso (también si iba a acabar). Un agente que anuncia `_session/steering` (Claude Code, Codex) lo recibe ya; los demás (Antigravity), al acabar el turno o con «Enviar ahora», que lo interrumpe sin perder la conversación. Con una pregunta del agente abierta, lo escrito es la respuesta. «Detener» no envía la cola: el texto vuelve al cuadro. El host puede parar el turno de un agente antes de empezar (`host.beforeAgentTurn`) sin perder el texto.
  - *Aceptación:* la cola se envía sola solo tras un turno bueno o interrumpido a propósito; un mensaje que el agente no pudo recibir a mitad de turno no se pierde.
- [x] **RF-16 — Qué está haciendo la IA:** un indicador fijo sobre el cuadro de texto dice si trabaja (con qué y desde cuándo no da señales), si espera una respuesta de la persona y cómo acabó, con la hora. Las llamadas a herramientas se agrupan en una línea por acción que se actualiza («✓ Consultar documentos · 3»), con los fallos a la vista y lo que no preguntó por el nivel de autonomía dicho en el detalle. El texto que el agente escribe tras un paso va en otra burbuja, después del paso. Un botón con texto no lleva `aria-label` (el nombre es su texto, y así responde al control por voz).
  - *Aceptación:* tests del registro de actividad y del indicador, también con relojes falsos (tiempo en marcha y que no quedan temporizadores al acabar).
- [x] **RF-17 — Un agente que sigue tras cerrar el turno o falla en silencio:** si un agente escribe como respuesta el error de su servicio («Request contains an invalid argument.»), se explica y se ofrece «Continuar». Si sigue trabajando con el turno cerrado, la app vuelve a estar ocupada, enseña lo que hace y se puede detener; si no hace caso a «Detener», se cierra su proceso. Las preguntas de Antigravity (que llegan como permisos) enseñan cada respuesta en su botón.
  - *Aceptación:* un error suelto se reconoce y una respuesta que hable de errores no; la cola de un turno que acaba bien no lo reabre.
- [x] **RF-18 — El modelo que usa de verdad un agente:** si el agente no acepta el modelo guardado, la conversación lo dice y enseña el que está usando; Ajustes marca como «ya no está disponible» un modelo retirado (no enseña el primero de la lista en su lugar) y no deja elegir los que el agente rechaza. Antigravity ya no tiene modelo por defecto: retira modelos a menudo.
  - *Aceptación:* sin lista de la CLI no se afirma que el modelo haya desaparecido.

### 3.6. Adjuntos y dominio de cada app (especificado 2026-12-19)
*Traído de `dbv-unreal-ai` 0.10.0 (sus REQ-22, REQ-32, REQ-34 y REQ-68) y generalizado. Tests: `tests/ai/attachments.test.js`, `tests/ai/attachTurn.test.js`, `attachments.rs` y el banco e2e.*

- [x] **RF-19 — Adjuntar imágenes y documentos:** con 📎 (diálogo del sistema), Ctrl+V o arrastrando al panel, de cualquier carpeta. Imágenes PNG, JPG y WebP de hasta 10 MB; documentos de texto hasta 256 KB (lo que pasa se recorta y se avisa). La imagen se envía solo a un modelo con visión o a un agente que lo anuncia (`promptCapabilities.image`); los demás reciben nombre y ruta, y se avisa. Un adjunto de fuera del proyecto vale para un turno; si se añade con la IA trabajando, va con el mensaje siguiente.
  - *Aceptación:* una imagen de un mensaje en cola se envía una sola vez; un binario se rechaza sin leerlo entero; pegar celdas de Excel pega el texto, no su imagen.
- [x] **RF-20 — Ganchos de la app:** `host.promptDomain`, `host.contextNotes` y `host.checkProposalPath`, todos opcionales. La regla de qué ficheros no se tocan vale para el asistente integrado y para los agentes, y se aplica antes que el nivel de autonomía.
  - *Aceptación:* en «Total», un cambio en un fichero prohibido se rechaza sin preguntar; leerlo sigue permitido. Un agente que use el terminal sin declarar el fichero no pasa por esta regla.

## 🏗️ 4. Propuesta de Solución Técnica (Resumen)
*Enlace directo con `ARCHITECTURE.md`.*

- **Enfoque:** Tauri v2 con WebView nativo del SO (WebView2/WebKitGTK/WKWebView) + frontend Vanilla JS sin bundler — mismo patrón "sin bundler" documentado en `dbv-specs-ops/docs/NATIVE_DESKTOP_APPS.md` §3, elegido explícitamente sobre React/Svelte para no forzar un stack de frontend a proyectos que migren una app web ya escrita en otra tecnología.
- **Dependencias Críticas:** `@tauri-apps/cli` v2, `create-tauri-app` (solo para el scaffold inicial, no es una dependencia en tiempo de ejecución), `tauri-apps/tauri-action` en CI.
- **Oportunidades de Skills y MCPs:** Ninguna identificada — el starter no expone lógica de negocio propia que se beneficie de un servidor MCP local.
- **Sistema de Diseño:** No aplica en esta fase — el "Hola Mundo" usa los estilos por defecto de `create-tauri-app`; cada proyecto derivado define su propio `docs/DESIGN.md` al especificar su app real.

### 4.1. Agent Readiness Checklist (Proyectos Web)
No aplica — `Agent Readiness (Web)` está marcado `Not Applicable` en `project.config.md` (app de escritorio nativa, no expone API/web pública).

## 🚫 5. Fuera de Alcance (Out of Scope)
*Vital para evitar el "scope creep" (crecimiento descontrolado del proyecto).*

- **Firma de código y notarización** (Authenticode en Windows, notarización de Apple en macOS): decisión de cada proyecto derivado según su presupuesto y volumen de usuarios, no del starter — ver `dbv-specs-ops/docs/NATIVE_APPS_RELEASE_CI.md` §8.
- **`tauri-plugin-updater` (auto-actualización):** no viene instalado de fábrica — añadirlo implica gestionar un par de claves de firma fuera del repo (`dbv-specs-ops/docs/NATIVE_DESKTOP_APPS.md` §4), una decisión que cada proyecto derivado debe tomar conscientemente, no heredar sin saberlo.
- **Publicación real en marketplaces** (Microsoft Store, Uptodown, etc.): el "Hola Mundo" en sí no es un producto publicable; el checklist de `dbv-specs-ops/docs/MARKETPLACE_PUBLISHING.md` se aplica en el proyecto derivado cuando exista una app real que publicar.
- **Framework de frontend con bundler (React/Vue/Svelte):** decisión ya tomada (ver `memory.md`) de mantener el starter en Vanilla JS; un proyecto derivado que lo necesite migra su propio `src/` como prefiera, no es responsabilidad del starter ofrecerlo como alternativa integrada.
- **Migración automática de una app web existente:** el starter da el andamiaje y la referencia (`NATIVE_DESKTOP_APPS.md`), pero no incluye ninguna herramienta que "convierta" un proyecto web en Tauri de forma automática.

## ⚠️ 6. Riesgos y Mitigación
*Anticipar problemas es de ingenieros senior.*

- **Riesgo:** El framework `dbv-specs-ops` vendorizado queda desfasado respecto al repo original con el tiempo.
  - **Mitigación:** Ya implementada — Action semanal (`sync-dbv-specs-ops.yml`) con `git subtree pull` + PR automático, y el README instruye ejecutar `UPGRADE_PROMPT.md` como primer paso de cualquier proyecto nuevo (cubre el desfase entre la última sincronización de la plantilla y el momento real de clonado, que ninguna Action puede eliminar del todo — ver discusión previa sobre por qué un `git clone`/ZIP nunca trae "lo último" en el instante exacto).
- **Riesgo:** Los 3 workflows de CI nunca se han ejecutado de verdad contra este repo concreto (sí están validados en `dbv-md-reader`, pero adaptados aquí).
  - **Mitigación:** Verificar en `/test` lanzando al menos uno manualmente (`workflow_dispatch`) antes de dar la tarea por cerrada, no asumir que "compilan en otro repo" es suficiente evidencia.
- **Riesgo de Seguridad:** Los workflows de release tienen `permissions: contents: write`.
  - **Mitigación:** Ya aplicada — el permiso se concede solo a nivel de job, no como valor por defecto de todo el repositorio (`dbv-specs-ops/docs/NATIVE_APPS_RELEASE_CI.md` §4).

## ❓ 7. Preguntas Abiertas
*Cosas que aún no sabemos o decisiones que dependen del usuario.*

- [x] ¿Vanilla JS o un framework con bundler para el frontend del starter? — **Resuelto:** Vanilla JS + sin Tailwind (decisión explícita del usuario, coherente con lo que realmente usa `dbv-md-reader` pese a lo que decía su `ARCHITECTURE.md`).
- [x] ¿Incluir `tauri-plugin-updater` de fábrica? — **Resuelto:** No, fuera de alcance (§5).
- [x] ¿Se ejecuta un `workflow_dispatch` real de cada workflow de CI antes del primer `/ship`? — **Resuelto:** No en este repo. Los 3 `release-{windows,linux,macos}.yml` se disparan con `push: tags: ["v*.*.*"]` — el mismo patrón que usaría este propio repo si algún día se etiquetara una versión de la plantilla (p. ej. `v1.0.0`). Empujar ese tag aquí generaría una Release real de GitHub con instaladores del Hola Mundo literal, sin sentido en un repo que no es un producto publicable. **Decisión:** este repo **nunca empuja tags con el patrón `vX.Y.Z`**; si se necesita versionar la evolución del propio starter, usar un esquema que no case con el trigger (p. ej. `template-v1.0.0`). Verificación de los 3 workflows en esta fase: lint estático (`actionlint` u equivalente) sobre los YAML, sin disparar una Release real. La verificación end-to-end (que de verdad compilen y publiquen instaladores) queda para el primer proyecto derivado real, donde sí tiene sentido publicar una versión — se retoma este repo entonces para confirmar que el patrón copiado funciona.

## 🧪 8. Criterios de Evaluación y Evals (No Deterministas)

- **Tests unitarios e integración en Rust (`cargo test`):** 40 pruebas automatizadas que verifican el transporte ACP con agente simulado, clasificación de streaming SSE (formatos Anthropic y OpenAI), endpoints Ollama nativo y compatibilidad OpenAI, validación de rutas y operaciones seguras con el llavero del sistema.
- **Evals de interfaz:** Verificación de carga perezosa sin fugas de memoria, renderizado reactivo de diffs y conmutación de idioma ES/EN dinámico.

---
**Instrucción para la IA:** No pases a la fase `/plan` hasta que las "Preguntas Abiertas" críticas hayan sido resueltas o tengan un camino de solución definido.
