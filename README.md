<p align="center"><img src="src-tauri/icons/source/logo-dbv-dark.png" alt="DBV — David Bueno Tecnología" width="128" height="128"></p>

# dbv-tauri-starter

**Español** · [English](./README.en.md)

[![Release template-v0.9.0](https://img.shields.io/badge/Release-template--v0.9.0-2ea44f?style=flat&logo=github&logoColor=white)](https://github.com/davidbuenov/dbv-tauri-starter/releases)
[![License MIT](https://img.shields.io/badge/License-MIT-green.svg?style=flat)](./LICENSE)
[![Windows](https://img.shields.io/badge/Windows-10_%2F_11_(WebView2)-0078D7?style=flat&logo=windows&logoColor=white)](./dbv-specs-ops/docs/NATIVE_APPS_RELEASE_CI.md)
[![macOS](https://img.shields.io/badge/macOS-Universal_(.dmg)-000000?style=flat&logo=apple&logoColor=white)](./dbv-specs-ops/docs/NATIVE_APPS_RELEASE_CI.md)
[![Linux](https://img.shields.io/badge/Linux-AppImage_%7C_.deb-E95420?style=flat&logo=linux&logoColor=white)](./dbv-specs-ops/docs/NATIVE_APPS_RELEASE_CI.md)
[![Rust](https://img.shields.io/badge/Rust-1.80+-b7410e?style=flat&logo=rust&logoColor=white)](https://www.rust-lang.org)
[![Tauri v2](https://img.shields.io/badge/Tauri-v2-FFC131?style=flat&logo=tauri&logoColor=black)](https://v2.tauri.app)
[![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla_(sin_bundler)-F7DF1E?style=flat&logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![WCAG](https://img.shields.io/badge/WCAG_2.2_AA-revisada-0b6e4f?style=flat)](#-accesibilidad)
[![IA](https://img.shields.io/badge/IA-Local_%7C_API_%7C_Suscripción-8250df?style=flat&logo=openai&logoColor=white)](./docs/IA.md)
[![ACP](https://img.shields.io/badge/ACP-Agent_Client_Protocol-1A1A1A?style=flat&logoColor=white)](https://agentclientprotocol.com)
[![Vitest](https://img.shields.io/badge/Vitest-tests-6E9F18?style=flat&logo=vitest&logoColor=white)](https://vitest.dev)
[![framework](https://img.shields.io/badge/framework-dbv--specs--ops_3.4.0-24292e?style=flat&logo=github&logoColor=white)](https://github.com/davidbuenov/dbv-specs-ops)

> *Punto de partida para convertir cualquier idea (o app web existente) en una aplicación de escritorio nativa multiplataforma — con el framework de ingeniería [dbv-specs-ops](https://github.com/davidbuenov/dbv-specs-ops) ya integrado y una IA opcional lista para usar.*

Plantilla de proyecto: **Tauri v2 + WebView nativo del sistema (WebView2/WebKitGTK/WKWebView) + Vanilla JS**, con `dbv-specs-ops` vendorizado en `dbv-specs-ops/` vía `git subtree` y activado para Claude Code, Codex, Copilot, Gemini CLI, Antigravity y Windsurf.

<p align="center"><img src="docs/assets/temas.es.webp" alt="La app de ejemplo con el asistente de IA abierto, en nueve temas de color distintos" width="820"></p>

## 🎨 Temas y colores

Diez temas listos, uno que pintas tú y tres botones rápidos en la cabecera. La app entera, también el panel de IA, cambia al momento y recuerda lo que elegiste. Si no eliges ninguno, sigue el claro u oscuro del sistema.

<p align="center"><img src="docs/assets/menu-temas.es.webp" alt="Menú «Temas y colores»: tarjetas de los temas, botones rápidos, copiar paleta y editor de colores" width="820"></p>

El editor calcula el contraste mientras eliges los colores y avisa si el texto no se va a leer bien.

## ♿ Accesibilidad

La plantilla se revisa con las pautas **WCAG 2.2, nivel AA**:

- **Contraste:** todo el texto llega a 4,5:1 en los 10 temas, y los bordes de los campos a 3:1.
- **Teclado:** todo se alcanza sin ratón, los diálogos gestionan el foco y Escape los cierra.
- **Ampliación:** Ctrl y + o − amplían la ventana, y nada se corta a 320 px de ancho.
- **Prueba automática:** `npm run test:e2e` pasa [axe-core](https://github.com/dequelabs/axe-core) por cada pantalla, diálogo y tema.

*Revisado el 2026-12-13, sin fallos en la comprobación automática. Sin comprobar todavía: un lector de pantalla real (NVDA, Narrador o VoiceOver).* Tu app empieza con esta base, pero tus pantallas tienes que comprobarlas tú: [cómo hacerlo](./dbv-specs-ops/docs/ACCESSIBILITY.md).

## 🤖 IA integrada (opcional)

La plantilla trae la **misma conexión a IAs que todas las apps DBV**: una IA local (Ollama, LM Studio o tu propio servidor), un modelo en la nube con tu clave de API (guardada en el almacén de credenciales del sistema) o **tu suscripción** a través del agente instalado (Claude Code, Codex, Gemini CLI, Google Antigravity, GitHub Copilot CLI), sin pagar tokens aparte. Sin ninguna IA conectada no se carga ni un fichero de IA.

<p align="center"><img src="docs/assets/demoseleccionIA.gif" alt="Conectar una IA: detección de lo instalado, agentes por suscripción y elección de modelo y razonamiento" width="820"></p>

*Conectar una IA en una app DBV (aquí, DBV Unreal AI): detecta lo que tienes instalado, conecta el agente y eliges modelo y nivel de razonamiento con ⚙️.*

<p align="center"><img src="docs/assets/ia-revision.es.webp" alt="El asistente propone dos correcciones en un documento, con los botones «Aplicar lo marcado» y «Rechazar»" width="820"></p>

*La IA propone los cambios y tú decides cuáles se aplican.*

**Mientras trabaja**, siempre sabes qué hace: un indicador sobre el cuadro de texto lo dice (o si espera tu respuesta), y sus acciones salen agrupadas, una línea por tipo, con los fallos a la vista. Puedes seguir escribiéndole: lo lee en su siguiente paso, al acabar o al momento, según el agente. Si un agente falla en silencio o sigue trabajando tras dar el turno por cerrado, la app te lo dice y te deja detenerlo o continuar.

**Adjunta imágenes y documentos** con 📎, pegando una imagen (Ctrl+V) o arrastrando ficheros a la conversación. Si la IA elegida no ve imágenes, la app te avisa.

Cómo conectar cada IA, paso a paso: [**docs/IA.md**](./docs/IA.md) · [English](./docs/IA.en.md). La misma guía se abre **dentro de la app**, sin conexión, desde *Conectar una IA*.

## 🧰 Tecnologías

| Capa | Tecnología |
| --- | --- |
| Escritorio | [Tauri v2](https://v2.tauri.app) con el WebView del sistema (WebView2 en Windows, WKWebView en macOS, WebKitGTK en Linux) |
| Backend | Rust: comandos de Tauri, ficheros confinados, `keyring` (almacén de credenciales del SO), `ureq` (HTTP a los proveedores), `tokio` |
| Frontend | HTML, CSS y JavaScript sin bundler (scripts clásicos con IIFE); la IA, módulos ES cargados bajo demanda |
| IA | Ollama, LM Studio y servidores compatibles con OpenAI · Anthropic, OpenAI, Gemini, OpenRouter · agentes por [ACP](https://agentclientprotocol.com) |
| Pruebas | `cargo test`, [Vitest](https://vitest.dev) + jsdom y un banco de interfaz en Edge/Chromium por CDP |
| CI/CD | GitHub Actions: instaladores para Windows, macOS y Linux al subir un tag `vX.Y.Z` |
| Método | [dbv-specs-ops](https://github.com/davidbuenov/dbv-specs-ops) (Spec-Driven Development) |

Nace del conocimiento real extraído de [dbv-md-reader](https://github.com/davidbuenov/dbv-md-reader), llevado hasta publicación en Microsoft Store y Uptodown — ese conocimiento vive ahora generalizado en el propio framework: [`dbv-specs-ops/docs/NATIVE_DESKTOP_APPS.md`](./dbv-specs-ops/docs/NATIVE_DESKTOP_APPS.md), [`NATIVE_APPS_RELEASE_CI.md`](./dbv-specs-ops/docs/NATIVE_APPS_RELEASE_CI.md) y [`MARKETPLACE_PUBLISHING.md`](./dbv-specs-ops/docs/MARKETPLACE_PUBLISHING.md).

> 🔁 **¿Vienes con una app web que ya existe?** Los pasos 1-3 de abajo son para proyectos nuevos. Salta directamente al [**paso 4**](#4-migrando-una-app-web-que-ya-existe-no-sigas-los-pasos-de-arriba) — la plantilla **no** se clona para meter tu app dentro.

---

## 🚀 Primeros pasos

### 1. Crea tu proyecto a partir de esta plantilla *(proyectos nuevos)*

Usa el botón **"Use this template"** de GitHub, o clona y desvincula:

```bash
git clone https://github.com/davidbuenov/dbv-tauri-starter.git mi-app
cd mi-app
rm -rf .git && git init
```

### 2. Ponte al día con el framework

Antes de tocar código, dile a tu IA (Claude Code, Copilot, Gemini CLI...):

> "Lee `dbv-specs-ops/docs/UPGRADE_PROMPT.md` y actualiza el framework."

Esto trae cualquier versión de `dbv-specs-ops` publicada después de que se sincronizara esta plantilla, sin que tengas que preocuparte por el desfase.

### 3. Arranca la especificación de tu app real

Escribe `/spec` y sigue la entrevista de arranque. La IA rellenará `dbv-specs-ops/docs/SPECIFICATIONS.md` y `dbv-specs-ops/docs/ARCHITECTURE.md` con los detalles concretos de tu aplicación.

### 4. ¿Migrando una app web que **ya existe**? No sigas los pasos de arriba

> ⚠️ **No clones esta plantilla para meter dentro tu app web.** Perderías historial, issues, stars,
> releases y las URLs que la gente ya tiene. **La plantilla viaja hacia tu repo, no al revés.**

No tienes que copiar nada a mano. **Ve al repositorio de tu app web y dile a tu IA:**

> *"Lee [`MIGRATION_PROMPT.md`](https://github.com/davidbuenov/dbv-tauri-starter/blob/master/MIGRATION_PROMPT.md)
> de <https://github.com/davidbuenov/dbv-tauri-starter> y sigue sus fases para convertir este repositorio
> en una app de escritorio nativa."*

[`MIGRATION_PROMPT.md`](./MIGRATION_PROMPT.md) es un prompt ejecutable de 9 fases con puertas de parada:
clasifica tu app leyendo sus ficheros reales, te hace tomar las decisiones estratégicas **antes** de tocar
código, trae los artefactos de esta plantilla a tu repo, conecta tu frontend, y verifica que tanto la app
nativa como el modo web siguen funcionando. Cubre también los detalles que se olvidan y cuestan horas
(colisión de tags de release, identidad del bundle, permisos, cierre del proceso del sidecar).

Lo que ese prompt decide por ti, resumido:

| # | Decisión |
| --- | --- |
| 1 | **Qué arquetipo es tu app** (estática / SPA con bundler / servidor local ligero / servidor local pesado) — determina todo lo demás |
| 2 | **En qué repo se trabaja** (el tuyo, siempre) |
| 3 | **Si el escritorio sustituye a la web o convive con ella** — por defecto convive, con el patrón de capa de adaptación que lo hace barato |
| 4 | **Qué se hace con un backend que no es Rust** — reescribirlo o empaquetarlo como *sidecar*, decidido **por función** |

📖 El razonamiento completo detrás de esas decisiones —incluido el coste oculto de los sidecars sobre el
tamaño del instalador, la auditoría de licencias copyleft y en qué orden migrar si tienes varias apps— vive
en el framework:
[`dbv-specs-ops/docs/WEB_TO_DESKTOP_MIGRATION.md`](./dbv-specs-ops/docs/WEB_TO_DESKTOP_MIGRATION.md).
Y una vez tomadas, [`NATIVE_DESKTOP_APPS.md`](./dbv-specs-ops/docs/NATIVE_DESKTOP_APPS.md) explica **cómo**
se construye la app nativa.

### 5. Desarrollo local

```bash
npm install
git config core.hooksPath .githooks   # comprobaciones antes de cada commit (Python 3.8+)
npm run tauri dev
```

La demo que arranca no es un "Hola Mundo" vacío: incluye un comando Rust real
(`get_greeting_name`), confirmación de cierre de ventana con modal propio (ejemplo vivo de
[`NATIVE_DESKTOP_APPS.md` §6](./dbv-specs-ops/docs/NATIVE_DESKTOP_APPS.md), el gotcha de permisos
más caro de resolver a mano), un selector de idioma ES/EN sin librería (`src/i18n.js`, mismo
patrón que la lección 7 del mismo documento), una barra superior con Always on Top, "Acerca de" y un **asistente de IA integrado y opcional** (✨ o `Ctrl+Mayús+I`, ver [`docs/IA.md`](./docs/IA.md)) que **funciona de verdad sobre un documento de ejemplo** (`notas.md`): detección local (Ollama/LM Studio), claves de API seguras en el almacén nativo del SO (`keyring`), agentes de suscripción vía ACP (Claude Code, Gemini CLI, Codex, Copilot), propuestas que revisas trozo a trozo y IA en línea sobre la selección (`Ctrl+Alt+I`). Cero huella si no lo usas. Viene de `dbv-md-reader` 0.18.0; `docs/IA.md` tiene la lista de **qué adaptar** a tu app.

Tests: `npm test` (Rust), `npm run test:ai` (Vitest + jsdom) y `npm run test:e2e` (Edge/Chromium headless con el backend simulado).

📖 **¿Primera vez con Tauri?** Lee [`TAURI_TUTORIAL.md`](./TAURI_TUTORIAL.md) — 10 minutos, usa el
propio código de la demo como ejemplo para explicar cómo añadir algo a la interfaz, cómo añadir un
comando al backend Rust, y cómo se conectan (con enlaces a la documentación oficial).

---

## 🧹 Qué hacer ahora (sustituir la demo por tu app real)

1. **Borra la demo, no la adaptes poco a poco:** en `src/index.html`/`main.js` puedes quitar
   directamente el `<textarea>` de ejemplo, el mensaje de saludo y el banner "esto es una demo" —
   son solo para enseñar el patrón. **Conserva**, en cambio, el patrón de `onCloseRequested` +
   modal propio de `main.js` si tu app también va a tener estado sin guardar (es exactamente el
   caso más común en apps de escritorio) — cópialo tal cual, ya está resuelto.
2. **`src/i18n.js`**: si tu app necesita más de dos idiomas o crece de unas pocas decenas de
   strings, revisa la lección 7 de `NATIVE_DESKTOP_APPS.md` antes de decidir si sigue bastando sin
   librería. Si te vale, solo tienes que añadir tus propias claves a los objetos `es`/`en`.
3. **`src-tauri/capabilities/default.json`** se mantiene deliberadamente mínimo (YAGNI) — añade
   permisos nuevos solo cuando tu código realmente los necesite, nunca preventivamente. Antes de
   añadir uno, comprueba si ya es un gotcha conocido en
   [`NATIVE_DESKTOP_APPS.md` §6](./dbv-specs-ops/docs/NATIVE_DESKTOP_APPS.md) (p. ej. impresión en
   macOS, ventanas creadas dinámicamente).
4. **Icono de la app:** la plantilla trae el logo de DBV. Todos los tamaños (`.ico`, `.icns`,
   PNG y los de la Microsoft Store) salen de un solo PNG cuadrado con transparencia, guardado en
   `src-tauri/icons/source/`. Para cambiarlo, pon el tuyo (mejor de 1024×1024) y ejecuta
   `npx tauri icon src-tauri/icons/source/<tu-logo>.png`. Además de los de escritorio, el comando
   genera `android/`, `ios/` y `64x64.png`: bórralos si tu app no es móvil.
5. **Arranca `/spec`** (paso 3 de arriba) para documentar tu app real en
   `dbv-specs-ops/docs/SPECIFICATIONS.md` — no hace falta esperar a haber borrado la demo primero,
   pueden ir en paralelo.
6. **Cuando quieras publicar un instalador**, los 3 workflows de `.github/workflows/` ya están
   listos (`release-windows.yml`/`-linux.yml`/`-macos.yml`) — solo etiqueta `git tag vX.Y.Z` y
   empújalo. Sin firma de código por defecto: lee
   [`MARKETPLACE_PUBLISHING.md`](./dbv-specs-ops/docs/MARKETPLACE_PUBLISHING.md) si necesitas
   añadirla o publicar en una tienda.

---

## 📂 Qué trae esta plantilla

| Ruta | Contenido |
| --- | --- |
| `src/`, `src-tauri/` | Scaffold mínimo de Tauri v2 (`create-tauri-app`, template vanilla) — un "Hola Mundo" que compila y arranca tal cual |
| `dbv-specs-ops/` | Framework SDD completo, vendorizado vía `git subtree` desde [davidbuenov/dbv-specs-ops](https://github.com/davidbuenov/dbv-specs-ops) |
| `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, `ANTIGRAVITY.md`, `.windsurfrules`, `.github/copilot-instructions.md` | Ficheros de activación por plataforma IA, ya apuntando a `dbv-specs-ops/` |
| `src/ai/`, `src-tauri/src/ai/` | La IA opcional: conexiones, agentes por ACP, panel, revisión de cambios y la guía dentro de la app ([docs/IA.md](./docs/IA.md), sección «Para quien construye una app con esta plantilla») |
| `src/theme/` | Menú «Temas y colores»: 10 temas, uno personalizado y tres botones rápidos. Lo propio de tu app va en `themeConfig.js`; el resto es igual en todas las apps DBV |
| `scripts/sync-ai.mjs` | Mantiene igual la conexión a IAs, su guía y el menú de temas en todas las apps DBV que la usan (`--check` / `--apply`; `--check-all <carpeta>` revisa todas las apps derivadas que haya dentro) |
| `.github/workflows/sync-dbv-specs-ops.yml` | Action periódica que trae lo último de `dbv-specs-ops` y abre un PR si hay cambios |
| `.githooks/pre-commit`, `.github/workflows/dbv-checks.yml` | Comprobaciones sin IA (nivel Recomendado del framework): enlaces rotos, ficheros de instrucciones, dependencias y estilo |
| [`MIGRATION_PROMPT.md`](./MIGRATION_PROMPT.md) | Prompt ejecutable de 9 fases para que una IA añada escritorio nativo a **una app web que ya existe**, trabajando en el repo de esa app |
| [`TAURI_TUTORIAL.md`](./TAURI_TUTORIAL.md) | Tutorial de 10 minutos usando la propia demo como ejemplo |

## 🔄 Cómo se mantiene esta plantilla actualizada

`dbv-specs-ops/` se trae con `git subtree`, no con copy-paste manual. Una GitHub Action semanal ejecuta `git subtree pull` contra el repo original y abre un Pull Request si hay novedades — así este repo plantilla nunca queda más de unos días desfasado del framework.

Eso **no** sustituye al paso 2 de arriba: cada proyecto creado a partir de esta plantilla queda desconectado de este repo en el momento del clone, así que su propia frescura depende de que tú (o tu IA) ejecutéis `dbv-specs-ops/docs/UPGRADE_PROMPT.md` de vez en cuando.

---

> 🛠️ Framework SDD creado por **[David Bueno Vallejo](https://github.com/davidbuenov)** · [dbv-specs-ops](https://github.com/davidbuenov/dbv-specs-ops)
