# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

This is a **distributed/compiled Firefox browser extension** (Video DownloadHelper v10.2.26.2), not a development source repository. All JavaScript is minified and bundled. There are no build scripts, package.json, or test framework — this is a signed, production-ready extension.

- Manifest Version: 3 (MV3)
- Firefox Extension ID: `{b9db16a4-6edc-47ec-a1f4-b86292ed211d}`
- Mozilla Recommended status (signed until 2031-04-10)

## Architecture

The extension follows a message-passing architecture with four distinct contexts:

### 1. Service Worker (`service/main.js`)
Background script that acts as the central coordinator. Handles browser events, download orchestration, and spawns the download worker. Uses an Emscripten WASM module (`service/emscripten-module.wasm`) for processing.

### 2. Content UI (`content/`)
User-facing panels rendered in browser UI contexts:
- `popup.html` + `panel.js` — toolbar popup
- `sidebar.html` — persistent sidebar panel
- `details.html/js`, `history.html/js` — download details and history
- `smartnaming.html/js` — smart filename configuration
- `global_persistent.js` — shared state across UI components

### 3. Injected Content Scripts (`injected/`)
Site-specific scripts injected into web pages to detect and extract downloadable media. Each major platform has its own script:
- `youtube.js`, `vimeo.js`, `facebook.js`, `bilibili.js`, `vk.js`, `ok.js`, `kick.js`, `canva.js`, `iq.js`, etc.
- Some platforms have both a trusted (`ISOLATED` world) and untrusted (`MAIN` world) variant (e.g., `youtube.js` + `youtube_untrusted.js`) — the MAIN world scripts can access page-level JS variables.
- Cross-context communication uses the **BroadcastChannel API**.

### 4. Download Worker (`download_worker/`)
Web Worker for off-main-thread video processing. Uses **LibAV 6.5.7.1** WASM (4.7 MB) supporting H.264, AAC, and MP3 codecs. This handles any transcoding/muxing required before saving.

## Key Manifest Permissions

```json
permissions: ["tabs", "downloads", "webRequest", "webNavigation", "scripting",
              "declarativeNetRequest", "storage", "notifications", "contextMenus"]
host_permissions: ["<all_urls>"]
optional_permissions: ["browsingData", "downloads.open"]
```

## Internationalization

34 language locales under `_locales/[lang]/messages.json`. UI strings use the `__MSG_key__` pattern from the Firefox i18n API.

## Working with This Codebase

Since all JS is minified, use search tools to locate relevant sections. The `manifest.json` is the authoritative source for understanding which scripts run where and under what conditions. The `META-INF/` directory contains Mozilla's signing artifacts — do not modify these files.
