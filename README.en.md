<p align="center"><img src="src-tauri/icons/source/logo-dbv-dark.png" alt="DBV — David Bueno Tecnología" width="128" height="128"></p>

# dbv-tauri-starter

[Español](./README.md) · **English**

[![Release template-v0.9.0](https://img.shields.io/badge/Release-template--v0.9.0-2ea44f?style=flat&logo=github&logoColor=white)](https://github.com/davidbuenov/dbv-tauri-starter/releases)
[![License MIT](https://img.shields.io/badge/License-MIT-green.svg?style=flat)](./LICENSE)
[![Windows](https://img.shields.io/badge/Windows-10_%2F_11_(WebView2)-0078D7?style=flat&logo=windows&logoColor=white)](./dbv-specs-ops/docs/NATIVE_APPS_RELEASE_CI.md)
[![macOS](https://img.shields.io/badge/macOS-Universal_(.dmg)-000000?style=flat&logo=apple&logoColor=white)](./dbv-specs-ops/docs/NATIVE_APPS_RELEASE_CI.md)
[![Linux](https://img.shields.io/badge/Linux-AppImage_%7C_.deb-E95420?style=flat&logo=linux&logoColor=white)](./dbv-specs-ops/docs/NATIVE_APPS_RELEASE_CI.md)
[![Rust](https://img.shields.io/badge/Rust-1.80+-b7410e?style=flat&logo=rust&logoColor=white)](https://www.rust-lang.org)
[![Tauri v2](https://img.shields.io/badge/Tauri-v2-FFC131?style=flat&logo=tauri&logoColor=black)](https://v2.tauri.app)
[![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla_(no_bundler)-F7DF1E?style=flat&logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![WCAG](https://img.shields.io/badge/WCAG_2.2_AA-reviewed-0b6e4f?style=flat)](#-accessibility)
[![AI](https://img.shields.io/badge/AI-Local_%7C_API_%7C_Subscription-8250df?style=flat&logo=openai&logoColor=white)](./docs/IA.en.md)
[![ACP](https://img.shields.io/badge/ACP-Agent_Client_Protocol-1A1A1A?style=flat&logoColor=white)](https://agentclientprotocol.com)
[![Vitest](https://img.shields.io/badge/Vitest-tests-6E9F18?style=flat&logo=vitest&logoColor=white)](https://vitest.dev)
[![framework](https://img.shields.io/badge/framework-dbv--specs--ops_3.4.0-24292e?style=flat&logo=github&logoColor=white)](https://github.com/davidbuenov/dbv-specs-ops)

> *A starting point for turning any idea (or an existing web app) into a cross-platform native desktop application, with the [dbv-specs-ops](https://github.com/davidbuenov/dbv-specs-ops) engineering framework already integrated and an optional AI ready to use.*

Project template: **Tauri v2 + the system's native WebView (WebView2/WebKitGTK/WKWebView) + Vanilla JS**, with `dbv-specs-ops` vendored in `dbv-specs-ops/` through `git subtree` and enabled for Claude Code, Codex, Copilot, Gemini CLI, Antigravity and Windsurf.

The framework documents and the code comments are in Spanish.

<p align="center"><img src="docs/assets/temas.en.webp" alt="The sample app with the AI assistant open, in nine different color themes" width="820"></p>

## 🎨 Themes and colors

Ten ready-made themes, one you paint yourself and three quick buttons in the header. The whole app, AI panel included, changes instantly and remembers your choice. If you don't choose one, it follows the system's light or dark mode.

<p align="center"><img src="docs/assets/menu-temas.en.webp" alt="“Themes and colors” menu: theme cards, quick buttons, copy palette and color editor" width="820"></p>

The editor works out the contrast as you pick colors and warns you if the text will be hard to read.

## ♿ Accessibility

The template is reviewed against **WCAG 2.2, level AA**:

- **Contrast:** all text reaches 4.5:1 in the 10 themes, and field borders reach 3:1.
- **Keyboard:** everything is reachable without a mouse, dialogs manage focus and Escape closes them.
- **Zoom:** Ctrl and + or − enlarge the window, and nothing is cut off at 320 px wide.
- **Automated check:** `npm run test:e2e` runs [axe-core](https://github.com/dequelabs/axe-core) on every screen, dialog and theme.

*Reviewed on 2026-12-13, with no failures in the automated check. Not checked yet: a real screen reader (NVDA, Narrator or VoiceOver).* Your app starts from this base, but you have to check your own screens: [how to do it](./dbv-specs-ops/docs/ACCESSIBILITY.md) (in Spanish).

## 🤖 Built-in AI (optional)

The template ships the **same AI connection as every DBV app**: a local AI (Ollama, LM Studio or your own server), a cloud model with your API key (kept in the system's credential store) or **your subscription** through the agent you have installed (Claude Code, Codex, Gemini CLI, Google Antigravity, GitHub Copilot CLI), with no separate token bill. If no AI is connected, not a single AI file is loaded.

<p align="center"><img src="docs/assets/demoseleccionIA.gif" alt="Connecting an AI: detection of what is installed, subscription agents, and model and reasoning selection" width="820"></p>

*Connecting an AI in a DBV app (here, DBV Unreal AI): it detects what you have installed, connects the agent, and you choose the model and reasoning level with ⚙️.*

<p align="center"><img src="docs/assets/ia-revision.en.webp" alt="The assistant proposes two corrections to a document, with buttons to apply the selected ones or reject them" width="820"></p>

*The AI proposes the changes and you decide which ones are applied.*

**While it works**, you always know what it is doing: an indicator above the text box says so (or whether it is waiting for your answer), and its actions are grouped, one line per kind, with failures in plain sight. You can keep writing to it: it reads your message at its next step, when it finishes or right away, depending on the agent. If an agent fails silently or keeps working after ending its turn, the app tells you and lets you stop it or continue.

**Attach images and documents** with 📎, by pasting an image (Ctrl+V) or by dragging files onto the conversation. If the chosen AI cannot see images, the app tells you.

How to connect each AI, step by step: [**docs/IA.en.md**](./docs/IA.en.md) · [Español](./docs/IA.md). The same guide opens **inside the app**, offline, from *Connect an AI*.

## 🧰 Technologies

| Layer | Technology |
| --- | --- |
| Desktop | [Tauri v2](https://v2.tauri.app) with the system WebView (WebView2 on Windows, WKWebView on macOS, WebKitGTK on Linux) |
| Backend | Rust: Tauri commands, confined file access, `keyring` (OS credential store), `ureq` (HTTP to the providers), `tokio` |
| Frontend | HTML, CSS and JavaScript with no bundler (classic scripts wrapped in IIFEs); the AI uses ES modules loaded on demand |
| AI | Ollama, LM Studio and OpenAI-compatible servers · Anthropic, OpenAI, Gemini, OpenRouter · agents over [ACP](https://agentclientprotocol.com) |
| Testing | `cargo test`, [Vitest](https://vitest.dev) + jsdom, and a UI test bench on Edge/Chromium over CDP |
| CI/CD | GitHub Actions: installers for Windows, macOS and Linux when you push a `vX.Y.Z` tag |
| Method | [dbv-specs-ops](https://github.com/davidbuenov/dbv-specs-ops) (Spec-Driven Development) |

It grew out of hands-on experience with [dbv-md-reader](https://github.com/davidbuenov/dbv-md-reader), taken all the way to publication on Microsoft Store and Uptodown. That knowledge now lives, generalized, in the framework itself: [`NATIVE_DESKTOP_APPS.md`](./dbv-specs-ops/docs/NATIVE_DESKTOP_APPS.md), [`NATIVE_APPS_RELEASE_CI.md`](./dbv-specs-ops/docs/NATIVE_APPS_RELEASE_CI.md) and [`MARKETPLACE_PUBLISHING.md`](./dbv-specs-ops/docs/MARKETPLACE_PUBLISHING.md).

> 🔁 **Already have a web app?** Steps 1-3 below are for new projects. Go straight to **step 4**: you do **not** clone the template to put your app inside it.

---

## 🚀 Getting started

### 1. Create your project from this template *(new projects)*

Use GitHub's **"Use this template"** button, or clone and detach:

```bash
git clone https://github.com/davidbuenov/dbv-tauri-starter.git my-app
cd my-app
rm -rf .git && git init
```

### 2. Bring the framework up to date

Before touching any code, tell your AI (Claude Code, Copilot, Gemini CLI...):

> "Read `dbv-specs-ops/docs/UPGRADE_PROMPT.md` and update the framework."

This brings in any `dbv-specs-ops` version published after this template was last synchronized.

### 3. Start the specification of your real app

Type `/spec` and follow the opening interview. The AI will fill in `dbv-specs-ops/docs/SPECIFICATIONS.md` and `dbv-specs-ops/docs/ARCHITECTURE.md` with the details of your application.

### 4. Migrating a web app that **already exists**? Skip the steps above

> ⚠️ **Do not clone this template to put your web app inside it.** You would lose your history, issues, stars,
> releases and the URLs people already have. **The template travels to your repo, not the other way round.**

There is nothing to copy by hand. **Go to your web app's repository and tell your AI:**

> *"Read [`MIGRATION_PROMPT.md`](https://github.com/davidbuenov/dbv-tauri-starter/blob/master/MIGRATION_PROMPT.md)
> from <https://github.com/davidbuenov/dbv-tauri-starter> and follow its phases to turn this repository
> into a native desktop app."*

[`MIGRATION_PROMPT.md`](./MIGRATION_PROMPT.md) is an executable prompt with 9 phases and stop gates. It
classifies your app by reading its actual files, has you make the strategic decisions **before** touching
code, brings this template's artifacts into your repo, connects your frontend, and checks that both the
native app and the web mode still work. It also covers the details that are easy to forget and cost hours
(release tag collisions, bundle identity, permissions, shutting down the sidecar process).

The decisions it walks through, in short:

| # | Decision |
| --- | --- |
| 1 | **Which archetype your app is** (static / SPA with a bundler / light local server / heavy local server); everything else depends on it |
| 2 | **Which repo you work in** (always yours) |
| 3 | **Whether desktop replaces the web version or lives alongside it**; alongside by default, using the adaptation-layer pattern that keeps it cheap |
| 4 | **What to do with a backend that is not Rust**: rewrite it or package it as a *sidecar*, decided **function by function** |

📖 The full reasoning, including the hidden cost of sidecars on installer size, the copyleft license audit
and the order in which to migrate several apps, is in
[`WEB_TO_DESKTOP_MIGRATION.md`](./dbv-specs-ops/docs/WEB_TO_DESKTOP_MIGRATION.md).
Once those decisions are made, [`NATIVE_DESKTOP_APPS.md`](./dbv-specs-ops/docs/NATIVE_DESKTOP_APPS.md)
explains **how** to build the native app.

### 5. Local development

```bash
npm install
git config core.hooksPath .githooks   # checks before every commit (Python 3.8+)
npm run tauri dev
```

The demo is more than an empty "Hello World". It includes:

- A real Rust command (`get_greeting_name`).
- Window-close confirmation with its own modal, a live example of the costliest permissions gotcha in [`NATIVE_DESKTOP_APPS.md` §6](./dbv-specs-ops/docs/NATIVE_DESKTOP_APPS.md).
- A Spanish/English language selector with no library (`src/i18n.js`).
- A top bar with Always on Top and "About".
- An **optional built-in AI assistant** (✨ or `Ctrl+Shift+I`) that **really works on a sample document** (`notas.md`): local detection, API keys in the OS credential store, subscription agents over ACP, proposals you review chunk by chunk, and inline AI on the selection (`Ctrl+Alt+I`). It has zero footprint if you don't use it. [`docs/IA.md`](./docs/IA.md) (in Spanish) lists **what to adapt** to your app.

Tests: `npm test` (Rust), `npm run test:ai` (Vitest + jsdom) and `npm run test:e2e` (headless Edge/Chromium with a simulated backend).

📖 **New to Tauri?** Read [`TAURI_TUTORIAL.md`](./TAURI_TUTORIAL.md) (10 minutes, in Spanish). It uses the demo's own code to explain how to add something to the interface, how to add a command to the Rust backend, and how the two connect.

---

## 🧹 What to do next (replacing the demo with your real app)

1. **Delete the demo instead of adapting it bit by bit.** In `src/index.html`/`main.js` you can remove
   the sample `<textarea>`, the greeting and the "this is a demo" banner. **Keep** the
   `onCloseRequested` + custom modal pattern from `main.js` if your app will also have unsaved state.
2. **`src/i18n.js`**: add your own keys to the `es`/`en` objects. If you need more than two languages or
   more than a few dozen strings, check lesson 7 of `NATIVE_DESKTOP_APPS.md` before deciding whether a
   library is worth it.
3. **`src-tauri/capabilities/default.json`** is deliberately minimal. Add permissions only when your code
   really needs them, and first check whether they are a known gotcha in
   [`NATIVE_DESKTOP_APPS.md` §6](./dbv-specs-ops/docs/NATIVE_DESKTOP_APPS.md).
4. **App icon:** the template ships the DBV logo. Every size comes from a single square PNG with
   transparency, kept in `src-tauri/icons/source/`. To change it, add your own (1024×1024 is best) and run
   `npx tauri icon src-tauri/icons/source/<your-logo>.png`. The command also generates `android/`, `ios/`
   and `64x64.png`: delete them if your app is not for mobile.
5. **Start `/spec`** (step 3 above) to document your real app. You don't have to delete the demo first.
6. **When you want to publish an installer**, the 3 release workflows in `.github/workflows/` are ready:
   run `git tag vX.Y.Z` and push the tag. There is no code signing by default; read
   [`MARKETPLACE_PUBLISHING.md`](./dbv-specs-ops/docs/MARKETPLACE_PUBLISHING.md) if you need it or want to
   publish in a store.

---

## 📂 What's in this template

| Path | Contents |
| --- | --- |
| `src/`, `src-tauri/` | The Tauri v2 demo app, which builds and runs as is |
| `dbv-specs-ops/` | The full SDD framework, vendored through `git subtree` from [davidbuenov/dbv-specs-ops](https://github.com/davidbuenov/dbv-specs-ops) |
| `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, `ANTIGRAVITY.md`, `.windsurfrules`, `.github/copilot-instructions.md` | Activation files for each AI platform, already pointing to `dbv-specs-ops/` |
| `src/ai/`, `src-tauri/src/ai/` | The optional AI: connections, ACP agents, panel, change review and the in-app guide |
| `src/theme/` | “Themes and colors” menu: 10 themes, a custom one and three quick buttons. Your app's own settings go in `themeConfig.js`; the rest is the same in every DBV app |
| `scripts/sync-ai.mjs` | Keeps the AI connection, its guide and the themes menu identical in every DBV app that uses them (`--check` / `--apply`; `--check-all <folder>` checks every derived app inside it) |
| `.githooks/pre-commit`, `.github/workflows/dbv-checks.yml` | AI-free checks (the framework's Recommended level): broken links, instruction files, dependencies and style |
| `.github/workflows/sync-dbv-specs-ops.yml` | Scheduled Action that brings in the latest `dbv-specs-ops` and opens a PR if there are changes |
| [`MIGRATION_PROMPT.md`](./MIGRATION_PROMPT.md) | Executable 9-phase prompt for an AI to add native desktop support to **an existing web app**, working in that app's repo |
| [`TAURI_TUTORIAL.md`](./TAURI_TUTORIAL.md) | 10-minute tutorial based on the demo itself |

## 🔄 How this template stays up to date

`dbv-specs-ops/` comes in through `git subtree`, not by manual copy-paste. A weekly GitHub Action runs `git subtree pull` against the original repo and opens a Pull Request if there is anything new.

That does **not** replace step 2 above: a project created from this template is disconnected from this repo the moment you clone it, so run `dbv-specs-ops/docs/UPGRADE_PROMPT.md` from time to time to keep it fresh.

---

> 🛠️ SDD framework created by **[David Bueno Vallejo](https://github.com/davidbuenov)** · [dbv-specs-ops](https://github.com/davidbuenov/dbv-specs-ops)
