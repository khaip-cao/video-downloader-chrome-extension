# Video DownloadHelper v10.2.26.2 — Codebase Deep-Dive Report

> **Purpose**: Comprehensive technical reference for understanding this extension's architecture and replicating a similar one from scratch.
> All JavaScript is minified/bundled — structural insights come from `manifest.json`, file analysis, and pattern extraction.

---

## Table of Contents

1. [Overview & Extension Identity](#1-overview--extension-identity)
2. [Directory Structure](#2-directory-structure)
3. [Architecture Diagram](#3-architecture-diagram)
4. [Context 1 — Service Worker](#4-context-1--service-worker-servicemainjs)
5. [Context 2 — Content UI](#5-context-2--content-ui-content)
6. [Context 3 — Injected Content Scripts](#6-context-3--injected-content-scripts-injected)
7. [Context 4 — Download Worker](#7-context-4--download-worker-download_worker)
8. [End-to-End Download Workflow](#8-end-to-end-download-workflow)
9. [Libraries & APIs Reference](#9-libraries--apis-reference)
10. [Manifest Permissions Explained](#10-manifest-permissions-explained)
11. [Signing & Security](#11-signing--security)
12. [Internationalization System](#12-internationalization-system)
13. ["Build Your Own" Quick-Start Guide](#13-build-your-own-quick-start-guide)

---

## 1. Overview & Extension Identity

| Field | Value |
|-------|-------|
| **Name** | Video DownloadHelper |
| **Version** | 10.2.26.2 |
| **Extension ID** | `{b9db16a4-6edc-47ec-a1f4-b86292ed211d}` |
| **Manifest Version** | 3 (MV3) |
| **Min Firefox Version** | 115.0 |
| **Status** | Mozilla Recommended |
| **Signed valid until** | 2031-04-10 |
| **Homepage** | https://downloadhelper.net |

### MV3 vs MV2

MV3 (Manifest Version 3) is Firefox/Chrome's modern extension platform. Key differences from MV2:
- **Background page → Service Worker**: The background context is now an ephemeral service worker (`type: "module"`), not a persistent background page. It can be killed and restarted by the browser at any time.
- **`webRequest` is read-only**: Cannot block/modify requests by default (blocking requires `declarativeNetRequest` rules).
- **`scripting` API replaces `executeScript`**: Dynamic script injection uses `browser.scripting` instead of the older `tabs.executeScript`.
- **CSP is stricter**: Inline scripts and `eval` are blocked. WASM requires the `wasm-unsafe-eval` CSP exception.

### Total Size Breakdown

| Directory | Size | Contents |
|-----------|------|----------|
| `download_worker/` | 5.0 MB | LibAV WASM binary (4.57 MB) + JS wrapper + worker entry |
| `content/` | 4.3 MB | All UI panels (heavily bundled React/custom elements) |
| `injected/` | 1.8 MB | 19 site-specific detection scripts |
| `service/` | 1.0 MB | Service worker (531 KB) + Emscripten WASM (507 KB) |
| `_locales/` | 268 KB | 33 language message files |
| `META-INF/` | 48 KB | Mozilla signing artifacts |
| `bitmaps/` | 148 KB | Logo/icon assets |
| `factory/` | 16 KB | License gate + download worker spawner |
| **Total** | **~12.6 MB** | |

---

## 2. Directory Structure

```
video_downloadhelper-10.2.26.2/
│
├── manifest.json              ← Ground truth: all wiring, permissions, CSP
├── mozilla-recommendation.json← Mozilla Recommended badge metadata
│
├── service/                   ← Context 1: Background Service Worker
│   ├── main.js                  519 KB  Central coordinator, bundled with webext-polyfill
│   └── emscripten-module.wasm   507 KB  WASM module for service-side processing
│
├── content/                   ← Context 2: Extension UI Pages
│   ├── popup.html               328 KB  Toolbar popup (dockmode="popup")
│   ├── sidebar.html             328 KB  Persistent sidebar (dockmode="sidebar")
│   ├── panel.js                 326 KB  Shared UI logic for popup + sidebar
│   ├── register_components.js   323 KB  Web Component definitions
│   ├── global_persistent.js     262 KB  Shared state singleton
│   ├── details.html + .js       295 KB  Download metadata viewer
│   ├── history.html + .js       656 KB  Download history manager
│   ├── smartnaming.html + .js  ~1.4 MB  Filename template editor
│   ├── translate.html + .js     534 KB  Translation/i18n UI
│
├── injected/                  ← Context 3: Site-Specific Content Scripts
│   ├── youtube.js               949 KB  ISOLATED world, document_end
│   ├── youtube_untrusted.js     1.1 KB  MAIN world, reads window.ytcfg
│   ├── vimeo.js                  53 KB  ISOLATED world, document_start
│   ├── vimeo_untrusted.js       1.3 KB  MAIN world, reads Vimeo page vars
│   ├── facebook.js              112 KB  ISOLATED, FB + Instagram
│   ├── ok.js                    140 KB  ISOLATED, OK.ru
│   ├── vk.js                     55 KB  ISOLATED, VK/VKVideo
│   ├── canva.js                  53 KB  ISOLATED, Canva
│   ├── iq.js                     51 KB  ISOLATED, iQIYI
│   ├── iq_untrusted.js          1.1 KB  MAIN world, iQIYI page vars
│   ├── bilibili.js               32 KB  ISOLATED, Bilibili
│   ├── bilibili_untrusted.js    1.6 KB  MAIN world, Bilibili page vars
│   ├── twitcasting.js            12 KB  ISOLATED, TwitCasting
│   ├── osmosis.js                51 KB  ISOLATED, Osmosis
│   ├── kick.js                   55 KB  ISOLATED, Kick.com
│   ├── taiav.js                 367 B   MAIN world only, TaiAV (tiny)
│   ├── activate.js               11 KB  ISOLATED, license activation page
│   └── changelog.js             260 KB  ISOLATED, changelog page
│
├── download_worker/           ← Context 4: Video Processing Web Worker
│   ├── main.js                   97 KB  Worker entry point + download orchestration
│   ├── libav-6.5.7.1-h264-aac-mp3.wasm.mjs  303 KB  LibAV JS wrapper/API
│   └── libav-6.5.7.1-h264-aac-mp3.wasm.wasm 4.57 MB FFmpeg compiled to WASM
│
├── factory/                   ← License gate + Worker spawner
│   ├── factory.html              60 B   Minimal HTML shell
│   └── factory.js                11 KB  Hash-based license check, spawns download worker
│
├── _locales/                  ← Internationalization
│   └── [lang]/messages.json      33 languages (ar, de, en, es, fr, ja, ko, zh_CN, ...)
│
├── META-INF/                  ← Mozilla signing artifacts (do not modify)
│   ├── manifest.mf               Hash manifest of all files
│   ├── mozilla.sf                Signature file
│   ├── mozilla.rsa               RSA signature (PKCS#7)
│   ├── cose.manifest             COSE hash manifest
│   └── cose.sig                  COSE signature
│
└── bitmaps/                   ← Extension icons
    ├── logo-128-color.png        Color icon (toolbar, store listing)
    ├── logo-128-grey.png         Greyed icon (when inactive)
    └── ...
```

---

## 3. Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          BROWSER PROCESS                                │
│                                                                         │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │               Context 1: Service Worker                          │   │
│  │               service/main.js  (~519 KB)                         │   │
│  │                                                                  │   │
│  │  • Event Hub: downloads, tabs, webNavigation, contextMenus       │   │
│  │  • Download orchestration                                        │   │
│  │  • License validation (via factory.js)                           │   │
│  │  • Emscripten WASM: emscripten-module.wasm (507 KB)              │   │
│  │  • webextension-polyfill bundled                                 │   │
│  └──────────┬──────────────────────────────┬────────────────────────┘   │
│             │                              │                            │
│   runtime.sendMessage              BroadcastChannel                     │
│   (bidirectional RPC)              "worker_service"                     │
│             │                              │                            │
│  ┌──────────▼─────────────┐   ┌───────────▼────────────────────────┐   │
│  │  Context 2: Content UI │   │  Context 3: Injected Scripts       │   │
│  │  content/              │   │  injected/                         │   │
│  │                        │   │                                    │   │
│  │  popup.html / panel.js │   │  Per-site ISOLATED world scripts   │   │
│  │  sidebar.html          │   │  (youtube.js, vimeo.js, etc.)      │   │
│  │  details.html          │   │                                    │   │
│  │  history.html          │   │  ┌──────────────────────────────┐  │   │
│  │  smartnaming.html      │   │  │  BroadcastChannel            │  │   │
│  │  translate.html        │   │  │  "injected-{hashOfUrl}"      │  │   │
│  │                        │   │  │  (ISOLATED ↔ MAIN bridge)    │  │   │
│  │  Web Components + CSS  │   │  │                              │  │   │
│  │  light-dark() theming  │   │  │  MAIN world scripts          │  │   │
│  │                        │   │  │  (youtube_untrusted.js etc.) │  │   │
│  └────────────────────────┘   │  └──────────────────────────────┘  │   │
│                               └────────────────────────────────────┘   │
│                                                                         │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │  Context 4: Download Worker (Web Worker)                         │   │
│  │  download_worker/main.js                                         │   │
│  │                                                                  │   │
│  │  Spawned by factory.js → new Worker(url, {type:"module"})        │   │
│  │                                                                  │   │
│  │  LibAV.js 6.5.7.1 (FFmpeg → WASM)                               │   │
│  │  ┌─────────────────────────────────────────────────────────┐    │   │
│  │  │  Demux → Decode → [Transcode] → Mux → browser.downloads │    │   │
│  │  │  Codecs: H.264 (libopenh264), AAC, MP3                  │    │   │
│  │  │  Input: HTTP, HLS, DASH (via jsfetch adapter)           │    │   │
│  │  └─────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  │  Communicates back via BroadcastChannel "worker_service"         │   │
│  └──────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────┘

BroadcastChannel Message Type Enum (from youtube_untrusted.js):
  0 FromInjectedToService         Injected ISOLATED → Service Worker
  1 FromContentToService          Content UI → Service Worker
  2 FromServiceToWorker           Service Worker → Download Worker
  3 FromWorkerToService           Download Worker → Service Worker
  4 FromUntrustedInjectedToTrusted  MAIN world → ISOLATED world (per-tab channel)
  5 FromTrustedInjectedToUntrusted  ISOLATED world → MAIN world (per-tab channel)
  6 FromServiceToContent          Service Worker → Content UI
  7 FromServiceToInjected         Service Worker → Injected scripts
  8 FromServiceToService          Internal service worker messaging
```

---

## 4. Context 1 — Service Worker (`service/main.js`)

### Role

The Service Worker is the **central coordinator** of the extension. It is the only context that has full access to all browser extension APIs (`browser.downloads`, `browser.tabs`, `browser.webNavigation`, etc.). All other contexts communicate through it.

**Key responsibilities:**
- Listening to browser events (navigation, downloads, tab changes)
- Maintaining the list of detected media per tab
- Updating the toolbar badge (download count)
- Routing download requests to the Download Worker
- Persisting settings via `browser.storage`
- Managing context menus
- Showing download completion notifications

### Event Listeners Registered

| Event | API | Purpose |
|-------|-----|---------|
| Navigation committed | `browser.webNavigation.onCommitted` | Detect page loads, clear old media |
| Tab closed | `browser.tabs.onRemoved` | Clean up per-tab state |
| Tab activated | `browser.tabs.onActivated` | Update badge for active tab |
| Message received | `browser.runtime.onMessage` | RPC from Content UI |
| Download changed | `browser.downloads.onChanged` | Track download progress |
| Context menu click | `browser.contextMenus.onClicked` | "Download video" right-click |
| Browser action click | `browser.action.onClicked` | Open popup |
| Extension install | `browser.runtime.onInstalled` | First-run setup |

### BroadcastChannel Usage

The service worker listens on channel `"worker_service"` for messages from injected scripts (type 0) and the download worker (type 3). It broadcasts to content UI (type 6) and injected scripts (type 7).

```javascript
// Conceptual pattern (not literal code):
const channel = new BroadcastChannel("worker_service");
channel.addEventListener("message", (event) => {
  const { msg, channel: type } = event.data;
  if (type === ChannelType.FromInjectedToService) {
    handleNewMedia(msg);
  } else if (type === ChannelType.FromWorkerToService) {
    handleDownloadComplete(msg);
  }
});
```

### WASM Module

`service/emscripten-module.wasm` (507 KB) is an Emscripten-compiled WASM binary used for service-side processing (likely media URL parsing, stream manifest analysis, or crypto operations). It is loaded directly into the service worker context.

### Factory / Download Worker Spawning

The service worker delegates download execution to `factory/factory.js`. The factory performs a license hash check before spawning the download worker. See Section 7 for details.

### webextension-polyfill

The service worker bundles `webextension-polyfill` (the Mozilla-maintained bridge library). This normalizes `chrome.*` vs `browser.*` APIs and wraps callback-based Chrome APIs into Promises, enabling cross-browser compatibility with the same codebase.

---

## 5. Context 2 — Content UI (`content/`)

### Overview

All extension UI is built using **Web Components** (custom HTML elements) with CSS custom properties for theming. There is no React, Vue, or Angular — it's a pure Web Components architecture mimicking XUL-like layout elements.

### File-by-File Breakdown

#### `popup.html` + `panel.js` (328 KB + 326 KB)

The toolbar popup opened when the user clicks the extension icon. Key details:
- `<html dockmode="popup">` — the `dockmode` attribute distinguishes this from sidebar
- Video thumbnails: `--video-height: 80px` — 80px preview thumbnails
- Communicates with service worker via 28+ `browser.runtime.sendMessage` calls
- Handles: media list display, format selection, download button, settings nav, notification badge

#### `sidebar.html` (328 KB)

Nearly identical to `popup.html` (same component, same JS bundle). The only difference:
- `<html dockmode="sidebar">` — triggers sidebar-specific layout adjustments
- Persistent panel (stays open while browsing)

#### `details.html` + `details.js` (834 B + 294 KB)

Download metadata viewer. Shows a table of media properties (URL, format, codec, size, etc.) for a selected download item. Launched as a popup/tab from the main panel.

#### `history.html` + `history.js` (329 KB + 327 KB)

Download history manager. Displays past downloads with status, filename, and source URL. Allows re-downloading or clearing history.

#### `smartnaming.html` + `smartnaming.js` (27 KB + 1.3 MB)

The largest UI component (~1.4 MB combined). A sophisticated filename template editor that allows users to configure download naming rules using a custom `<code-input>` Web Component (syntax-highlighted template input). The large size suggests a bundled code editor library.

#### `translate.html` + `translate.js` (19 KB + 514 KB)

Translation/i18n management UI. Allows browsing and editing localization strings. Likely used during development or by contributors. Includes a significant bundled dependency.

#### `global_persistent.js` (262 KB)

A shared singleton that holds extension state accessible across all UI panels. Likely manages: current tab's media list, download queue, settings, and panel communication state.

#### `register_components.js` (323 KB)

Registers all Web Components used by the UI panels. Defines the custom element registry for elements like `<box>`, `<hbox>`, `<vbox>`, and media-specific components.

### UI Framework: Web Components

The extension uses browser-native Web Components instead of a framework:

```html
<!-- XUL-like layout elements (custom elements) -->
<hbox>           <!-- horizontal flex box -->
<vbox>           <!-- vertical flex box -->
<box>            <!-- generic box -->
<code-input>     <!-- syntax-highlighted template input in smartnaming -->
```

These are registered via `register_components.js` and work across all panels through a shared component registry.

### Theming: `light-dark()` CSS Function

All theme colors use the CSS `light-dark()` function with `--theme-*` custom properties:

```css
:root[theme="system"] { color-scheme: light dark; }
:root[theme="dark"]   { color-scheme: dark; }
:root[theme="light"]  { color-scheme: light; }

body {
  color: light-dark(var(--neutral-800), var(--neutral-300));
  background-color: light-dark(hsl(240 4.8% 95.9%), hsl(240 5.7% 18.2%));
  --theme-box-bg: light-dark(var(--neutral-50), hsl(240, 5.9%, 11%));
  --theme-progressbar-bg: light-dark(var(--sky-300), var(--sky-600));
  /* ... ~20 more --theme-* tokens */
}
```

The `theme` attribute on `<html>` is set by JavaScript based on the user's preference setting (system/light/dark).

### Communication with Service Worker

Content UI uses `browser.runtime.sendMessage()` for all service worker RPC. The service worker replies synchronously (return value from handler) or pushes updates via BroadcastChannel type 6.

---

## 6. Context 3 — Injected Content Scripts (`injected/`)

### The Dual-World Pattern

Firefox MV3 supports two JavaScript execution worlds for content scripts:

| World | Access | Use Case |
|-------|--------|----------|
| **ISOLATED** | Extension APIs (`browser.*`), DOM | Safe, sandboxed. Cannot read page JS variables. |
| **MAIN** | Page's own `window.*` variables | Reads obfuscated page globals. No extension APIs. |

Many video platforms store authentication tokens and configuration in JavaScript variables like `window.ytcfg` (YouTube) or `window.__playinfo__` (Bilibili). These are only accessible from the MAIN world. But MAIN world scripts cannot use `browser.*` APIs.

**The dual-world bridge**: The ISOLATED script sends a request to the MAIN script via a per-tab BroadcastChannel. The MAIN script reads the page variable and replies. The ISOLATED script then forwards the data to the service worker.

### BroadcastChannel Communication Detail

```javascript
// Channel names:
const globalChannel = new BroadcastChannel("worker_service");  // global
const tabChannel = new BroadcastChannel(`injected-${hash(window.location.href)}`); // per-tab

// Hash function: MurmurHash2-inspired 64-bit hash
// Same implementation in youtube_untrusted.js and factory.js
function hash(str, seed = 0) {
  let h1 = 0xdeadbeef ^ seed, h2 = 0x41c6ce57 ^ seed;
  for (let i = 0; i < str.length; i++) {
    const ch = str.charCodeAt(i);
    h1 = Math.imul(h1 ^ ch, 2654435761);
    h2 = Math.imul(h2 ^ ch, 1597334677);
  }
  // ... finalize and combine
  return 4294967296 * (2097151 & h2) + (h1 >>> 0);
}
```

**YouTube concrete example** (from `youtube_untrusted.js`, the clearest readable file at 1.1 KB):

```javascript
// MAIN world script (youtube_untrusted.js):

// 1. Set up per-tab channel
const tabChannel = new BroadcastChannel(`injected-${hash(window.location.href)}`);

// 2. Listen for requests from ISOLATED world (type 5 = FromTrustedToUntrusted)
tabChannel.addEventListener("message", (e) => {
  if (e.data.channel === ChannelType.FromTrustedInjectedToUntrusted) {
    if (e.data.msg.name === "youtube_request_visitor_data") {
      // 3. Read page global — only possible in MAIN world
      const visitorData = window.ytcfg?.data_?.VISITOR_DATA;
      // 4. Reply to ISOLATED world (type 4 = FromUntrustedToTrusted)
      tabChannel.postMessage({
        msg: { name: "youtube_on_visitor_data", data: { visitor_data: visitorData } },
        channel: ChannelType.FromUntrustedInjectedToTrusted
      });
    }
  }
});

// 5. Also send immediately on load (proactive)
tabChannel.postMessage({
  msg: { name: "youtube_on_visitor_data", data: { visitor_data: window.ytcfg?.data_?.VISITOR_DATA } },
  channel: ChannelType.FromUntrustedInjectedToTrusted
});
```

### Platform Coverage Table

| Platform | ISOLATED Script | MAIN Script | Size (ISO) | `run_at` | `all_frames` |
|----------|----------------|-------------|-----------|----------|--------------|
| YouTube | `youtube.js` | `youtube_untrusted.js` | 949 KB | `document_end` | ✓ |
| Vimeo | `vimeo.js` | `vimeo_untrusted.js` | 53 KB | **`document_start`** | ✓ |
| Facebook/Instagram | `facebook.js` | — | 112 KB | `document_end` | ✓ |
| OK.ru | `ok.js` | — | 140 KB | (default) | — |
| VK / VKVideo | `vk.js` | — | 55 KB | `document_end` | ✓ |
| Canva | `canva.js` | — | 53 KB | `document_end` | ✓ |
| iQIYI | `iq.js` | `iq_untrusted.js` | 51 KB | `document_end` | ✓ |
| Bilibili | `bilibili.js` | `bilibili_untrusted.js` | 32 KB | `document_end` | ✓ |
| TwitCasting | `twitcasting.js` | — | 12 KB | `document_end` | ✓ |
| Osmosis | `osmosis.js` | — | 51 KB | `document_end` | ✓ |
| Kick.com | `kick.js` | — | 55 KB | `document_end` | ✓ |
| TaiAV | — | `taiav.js` | 367 B | `document_end` | ✓ |
| Activation page | `activate.js` | — | 11 KB | `document_start` | — |
| Changelog page | `changelog.js` | — | 260 KB | `document_end` | — |

**Why `document_start` for Vimeo?** Vimeo's player configuration is set up very early in page load. `document_start` ensures the script can intercept initialization before the player runs.

**Why `all_frames: true`?** Many platforms embed video players in `<iframe>` elements. Without `all_frames`, a YouTube embed inside another page would not be detected. Setting `all_frames: true` injects the script into every iframe matching the URL pattern.

**Why YouTube ISOLATED is 949 KB?** YouTube's extraction logic is extremely complex — it must handle adaptive streaming (DASH), live streams, age-gating, multiple audio tracks, chapter markers, and obfuscated signature deciphering. This logic dwarfs all other platform scripts combined.

---

## 7. Context 4 — Download Worker (`download_worker/`)

### Web Worker Architecture

The Download Worker runs in a **Web Worker** — an off-main-thread JavaScript environment. This is essential because:
1. Video processing (demux/decode/encode/mux) is CPU-intensive and would freeze the UI
2. WASM modules run better with dedicated memory and thread affinity
3. Failures in the worker don't crash the service worker

### Factory License Gate

Before spawning the worker, `factory/factory.js` runs a hash check:

```javascript
// The same MurmurHash function hashes the extension's runtime ID
function hash(str) { /* same algorithm as injected scripts */ }

function isLicensed() {
  const h = hash(browser.runtime.id);
  return unlocked           // dev bypass flag
    || h === 8817291756503653   // known extension ID hash
    || h === 5044528540900328   // alternate hash (test/beta?)
    || h === 5254041105675766   // alternate hash
    || h === 0xe4646f42568d6;   // alternate hash
}

// Only spawn worker if licensed:
if (isLicensed()) {
  const url = browser.runtime.getURL("/download_worker/main.js");
  new Worker(url, { type: "module" });
}
```

The factory also holds a Base64-encoded **ECDSA public key** for verifying license entitlements from the `https://v10.downloadhelper.net:443` API.

### LibAV.js 6.5.7.1 Deep Dive

**What it is**: LibAV.js is FFmpeg compiled to WebAssembly via Emscripten, wrapped in a JavaScript API. This gives the extension a complete audio/video processing pipeline inside the browser with no native code.

**Codec configuration**: The specific build is `h264-aac-mp3`:
- **H.264** video codec (via Cisco's libopenh264 — BSD licensed, royalty-free)
- **AAC** audio codec (for MP4 output)
- **MP3** audio codec (for audio-only extraction)

**Three execution modes** (auto-detected at runtime):

| Mode | ID | Condition | Performance |
|------|----|-----------|-------------|
| WASM single-thread | `"wasm"` | WebAssembly supported | Good |
| WASM multi-thread | `"thr"` | WebAssembly + SharedArrayBuffer (requires COOP/COEP) | Best |
| ASM.js fallback | `"asm"` | No WebAssembly | Slow |

```javascript
// Detection logic from libav.wasm.mjs:
D.isWebAssemblySupported = () => {
  try {
    const m = new WebAssembly.Module(new Uint8Array([0,97,115,109,1,0,0,0]));
    return new WebAssembly.Instance(m) instanceof WebAssembly.Instance;
  } catch { return false; }
};

D.isThreadingSupported = () => {
  try {
    const mem = new WebAssembly.Memory({ initial: 1, maximum: 1, shared: true });
    return mem.buffer instanceof SharedArrayBuffer;
  } catch { return false; }
};

// Target selection:
D.target = (opts) => {
  const wasm = D.isWebAssemblySupported();
  const threads = opts?.yesthreads && wasm && D.isThreadingSupported();
  return wasm ? (threads ? "thr" : "wasm") : "asm";
};
```

**Key FFmpeg pipeline functions exposed by LibAV.js:**

| Phase | Functions |
|-------|-----------|
| Input setup | `ff_init_demuxer_file()`, `avformat_open_input()` |
| Demuxing | `av_read_frame()`, `ff_read_frame_multi()` |
| Decoding | `ff_init_decoder()`, `avcodec_send_packet()`, `avcodec_receive_frame()` |
| Filtering | `ff_init_filter_graph()`, `ff_filter_multi()` |
| Encoding | `ff_init_encoder()`, `avcodec_send_frame()`, `avcodec_receive_packet()` |
| Muxing | `ff_init_muxer()`, `av_interleaved_write_frame()`, `av_write_trailer()` |
| HTTP fetching | `jsfetch_set_read_timeout()`, `jsfetch_set_fetch_timeout()`, `jsfetch_set_bypass_cache()` |

**jsfetch adapter**: LibAV.js includes a `jsfetch` module that bridges FFmpeg's I/O layer to the browser's `fetch()` API. This enables FFmpeg to directly read HTTP/HTTPS streams, including HLS (`.m3u8`) playlists and DASH manifests.

**Licenses**:
- FFmpeg core: **GNU LGPL v2.1** (allows use in proprietary software if dynamically linked/WASM-loaded)
- libopenh264: **BSD License** (Cisco, royalty-free H.264 implementation)

---

## 8. End-to-End Download Workflow

This traces a YouTube video download from page load to saved file.

```
Step 1: Page Navigation
  User navigates to https://www.youtube.com/watch?v=dQw4w9WgXcQ
  └─ browser.webNavigation.onCommitted fires in Service Worker
     └─ Service Worker clears old media state for this tab

Step 2: Content Script Activation
  YouTube URL matches manifest content_scripts rule
  └─ Browser injects injected/youtube.js (ISOLATED world) at document_end
  └─ Browser injects injected/youtube_untrusted.js (MAIN world) at document_end

Step 3: MAIN → ISOLATED Bridge
  youtube_untrusted.js (MAIN world) runs:
  └─ Reads window.ytcfg.data_.VISITOR_DATA (only accessible in MAIN world)
  └─ Posts to BroadcastChannel("injected-{hash(url)}")
     with channel type 4 (FromUntrustedInjectedToTrusted)

Step 4: Media Discovery
  youtube.js (ISOLATED world) receives VISITOR_DATA from MAIN world
  └─ Parses YouTube's video manifest (ytInitialPlayerResponse)
  └─ Extracts available formats: resolution, codec, bitrate, URLs
  └─ Assembles media object {title, thumbnail, formats: [{url, quality, codec}]}

Step 5: Report to Service Worker
  youtube.js posts to BroadcastChannel("worker_service")
  with channel type 0 (FromInjectedToService)
  └─ Service Worker receives media list
  └─ Stores media by tab ID
  └─ Updates toolbar badge: browser.action.setBadgeText({text: "3", tabId})
  └─ Broadcasts to any open UI via channel type 6 (FromServiceToContent)

Step 6: User Opens Popup
  User clicks toolbar icon → popup.html opens
  └─ panel.js sends browser.runtime.sendMessage({type: "get_media"})
  └─ Service Worker replies with current tab's media list
  └─ Panel renders video list with 80px thumbnails, quality selector

Step 7: User Initiates Download
  User selects "1080p MP4" and clicks Download
  └─ panel.js sends browser.runtime.sendMessage({type: "start_download", format: {...}})
  └─ Service Worker receives request
  └─ Checks license via factory.js hash check
  └─ Hash matches → allowed to proceed

Step 8: Download Worker Spawned
  factory.js: new Worker("/download_worker/main.js", {type: "module"})
  └─ Worker initializes LibAV.js
  └─ Detects WASM support → loads libav-6.5.7.1-h264-aac-mp3.wasm.wasm (4.57 MB)
  └─ Worker ready, posts readiness message to Service Worker

Step 9: LibAV Video Processing
  Service Worker sends download task to worker via channel type 2
  └─ Worker calls ff_init_demuxer_file(url) — uses jsfetch to fetch stream
  └─ If DASH: fetches manifest, selects video + audio streams
  └─ avformat_find_stream_info() — detect codecs
  └─ ff_init_decoder() for video stream (H.264) and audio stream (AAC)
  └─ If re-encoding needed:
     └─ ff_init_encoder() for output codec
  └─ ff_init_muxer("mp4") — set up MP4 container output
  └─ Loop: av_read_frame() → avcodec_send_packet() → avcodec_receive_frame()
            → avcodec_send_frame() → avcodec_receive_packet()
            → av_interleaved_write_frame()
  └─ av_write_trailer() — finalize MP4 atoms

Step 10: File Saved
  Worker sends result to Service Worker via channel type 3 (FromWorkerToService)
  └─ Service Worker receives file blob/URL
  └─ Calls browser.downloads.download({url, filename, saveAs: false})
  └─ File saved to user's Downloads folder

Step 11: Notification
  browser.downloads.onChanged fires when download completes
  └─ Service Worker calls browser.notifications.create({
       type: "basic",
       title: "Download complete",
       message: "rickroll.mp4"
     })
```

---

## 9. Libraries & APIs Reference

| Library / API | Where Used | What It Does |
|---------------|------------|--------------|
| **webextension-polyfill** | `service/main.js` (bundled), `factory/factory.js` | Normalizes `chrome.*` vs `browser.*` APIs. Wraps callbacks into Promises. Enables one codebase for Firefox and Chrome. |
| **LibAV.js 6.5.7.1** | `download_worker/` | FFmpeg compiled to WebAssembly. Handles complete video demux → decode → encode → mux pipeline. Config: h264-aac-mp3. |
| **libopenh264** | Compiled into WASM binary | Cisco's H.264 encoder/decoder. BSD licensed, royalty-free. Used inside LibAV's WASM for H.264 codec support. |
| **Emscripten runtime** | `service/emscripten-module.wasm` | C-to-WASM compilation runtime for the service-side WASM module (stream parsing, crypto, URL analysis). |
| **BroadcastChannel API** | `injected/`, `service/`, `download_worker/` | Cross-context message bus. Two channels: `"worker_service"` (global) and `"injected-{hash}"` (per-tab). 9 channel type enum. |
| **Web Components API** | `content/` | Custom HTML elements (`<box>`, `<hbox>`, `<vbox>`, `<code-input>`). Registered via `register_components.js`. No framework. |
| **CSS `light-dark()` function** | `content/popup.html` | Native CSS function for automatic light/dark theme switching. Used with `color-scheme` property. |
| **browser.downloads** | `service/main.js` | Save processed video files to disk. Also: `downloads.onChanged` for progress tracking. |
| **browser.tabs** | `service/main.js` | Query active tab, get tab ID for per-tab media state. |
| **browser.webNavigation** | `service/main.js` | `onCommitted` event to detect page loads and clear stale media. |
| **browser.scripting** | `service/main.js` | Dynamic content script injection (MV3 replacement for `tabs.executeScript`). |
| **browser.declarativeNetRequest** | `manifest.json` | Permission declared but no rule files shipped. Reserved for future use or runtime rule registration. |
| **browser.storage** | `content/`, `service/` | `storage.local` for persisting user settings (theme, naming templates, download history). |
| **browser.notifications** | `service/main.js` | System-level OS notifications for download completion. |
| **browser.contextMenus** | `service/main.js` | Right-click "Download video" menu on page elements. Requires `contextMenus` permission. |
| **browser.runtime.sendMessage** | `content/` ↔ `service/` | Synchronous RPC between Content UI and Service Worker. 28+ call sites in panel.js. |
| **browser.action** | `service/main.js` | Set toolbar badge text/color (download count indicator). |
| **SharedArrayBuffer** | `download_worker/` | Required for multi-threaded WASM (`"thr"` mode). Only available when server sets COOP/COEP headers. Falls back to single-threaded WASM. |
| **WebAssembly API** | `download_worker/` | `WebAssembly.Module`, `WebAssembly.Instance`, `WebAssembly.Memory`. Core WASM runtime for LibAV. |
| **Firefox i18n API** | `_locales/`, `manifest.json`, HTML | `__MSG_key__` substitution in manifest and HTML. 33 language files. `browser.i18n.getMessage()` in JS. |
| **MurmurHash2 (custom)** | `injected/youtube_untrusted.js`, `factory/factory.js` | A 64-bit hash function used for: (1) tab-unique BroadcastChannel names, (2) license ID verification. |
| **ECDSA (P-256)** | `factory/factory.js` | Public key verification for license entitlement validation from `v10.downloadhelper.net`. |
| **jsfetch adapter** | LibAV WASM | Bridges FFmpeg's I/O callbacks to browser `fetch()`. Enables WASM to read HTTP streams, HLS, DASH. |

---

## 10. Manifest Permissions Explained

| Permission | Scope | Why Needed |
|------------|-------|-----------|
| `tabs` | Mandatory | Query tab URLs and IDs to associate media with the correct tab. Read tab state. |
| `downloads` | Mandatory | Save processed video files to the user's filesystem via `browser.downloads.download()`. |
| `webRequest` | Mandatory | Observe HTTP request/response headers. Used to intercept video stream URLs before the page sees them. |
| `webNavigation` | Mandatory | `onCommitted` event fires on page loads. Used to clear per-tab media state when user navigates away. |
| `scripting` | Mandatory | MV3 API for dynamically injecting content scripts into pages at runtime (beyond static manifest declarations). |
| `declarativeNetRequest` | Mandatory | Declared for future use or runtime rule registration. Allows modifying HTTP headers without blocking. |
| `storage` | Mandatory | Persist user preferences (theme, naming templates, activation status) across sessions. |
| `notifications` | Mandatory | Show OS-level notifications when downloads complete. |
| `contextMenus` | Mandatory | Add "Download video" to the browser right-click menu. |
| `unlimitedStorage` | Mandatory | Override the default 5 MB storage quota. Required for storing large download history. |
| `<all_urls>` (host) | Mandatory | Inject content scripts into any website. Required to detect media on arbitrary domains. |
| `browsingData` | Optional | Clear cookies/cache for a specific site (used by "Force detection" button that clears cookies and reloads). |
| `downloads.open` | Optional | Open the downloaded file in its native application directly from the extension UI. |

---

## 11. Signing & Security

### MV3 Security Model

MV3 provides stronger security guarantees than MV2:
- **No remote code execution**: Extensions cannot load and run external scripts
- **No `eval()`**: Blocked by default CSP
- **No inline scripts**: All JS must be in files bundled with the extension
- **Service Worker is ephemeral**: Harder to persist malicious state
- **WASM requires explicit CSP exception**: `wasm-unsafe-eval`

### Content Security Policy

```json
"content_security_policy": {
  "extension_pages": "script-src 'self' 'wasm-unsafe-eval'"
}
```

- `'self'`: Only scripts from the extension package itself
- `'wasm-unsafe-eval'`: Required to compile and instantiate WebAssembly modules at runtime. Without this, `WebAssembly.instantiate()` would be blocked. The name "unsafe" is historical — WASM itself cannot execute arbitrary JavaScript.

### Signing Artifacts (META-INF/)

Firefox extensions use a dual-signature scheme:

| File | Format | Purpose |
|------|--------|---------|
| `manifest.mf` | Text | Hash manifest listing SHA-256 of every file in the extension |
| `mozilla.sf` | Text | Signature file: hashes of manifest.mf sections |
| `mozilla.rsa` | Binary | PKCS#7 RSA signature over mozilla.sf, signed by Mozilla's CA |
| `cose.manifest` | Binary (CBOR) | COSE hash manifest (newer scheme) |
| `cose.sig` | Binary (CBOR) | COSE_Sign signature structure |

**COSE (CBOR Object Signing and Encryption)**: Mozilla's newer signing format, defined in RFC 8152. Uses CBOR binary encoding (more compact than JSON/XML) with ECDSA signatures. Firefox validates both the legacy RSA signature and the COSE signature.

**Do not modify META-INF/**: Firefox verifies signatures on install and periodically at runtime. Modifying any file — including META-INF — invalidates the signatures and the extension will be rejected.

### Mozilla Recommended Status

`mozilla-recommendation.json` contains:
```json
{
  "addon_id": "{b9db16a4-6edc-47ec-a1f4-b86292ed211d}",
  "states": ["recommended"],
  "validity": {
    "not_before": "2026-04-10T08:17:51Z",
    "not_after":  "2031-04-10T14:17:51Z"
  }
}
```

"Recommended" status is granted by Mozilla after manual review. It grants:
- A badge on addons.mozilla.org
- Faster automatic updates without re-review
- Higher search ranking

---

## 12. Internationalization System

### 33 Supported Locales

```
ar  bg  ca  co  cs  da  de  dsb  el  en  es  fa  fr  hsb
hu  id  is  it  ja  ko  nb  nl   pl  pt_BR  ro  ru  sk  sl
sv  tr  uk  zh_CN  zh_TW
```

Notable: includes Upper Sorbian (`hsb`) and Lower Sorbian (`dsb`) — minority Slavic languages — reflecting the Mozilla community's localization culture.

### How `__MSG_key__` Works

**In manifest.json:**
```json
"description": "__MSG_appDesc__"
```
Firefox substitutes the `message` field from `_locales/{lang}/messages.json` for the current locale.

**In HTML files:**
```html
<button title="__MSG_setting_button_tooltip__">Settings</button>
```
Firefox's extension runtime parses HTML for this pattern and substitutes values.

**In JavaScript:**
```javascript
browser.i18n.getMessage("waiting_for_media")
// Returns: "Waiting for media…" (in English)
// Returns: "Warte auf Medien…" (in German)
```

### messages.json Structure

```json
{
  "keyName": {
    "message": "The displayed string",
    "description": "Optional: context for translators"
  },
  "appDesc": {
    "message": "Download Videos from the Web."
  },
  "waiting_for_media": {
    "message": "Waiting for media…"
  }
}
```

Keys used across the extension include: `appDesc`, `waiting_for_media`, `nomedia_title`, `setting_button_tooltip`, `get_premium_button`, `restore_purchase_button`, `back`, and many more download-status strings.

---

## 13. "Build Your Own" Quick-Start Guide

A blueprint for creating a similar MV3 video downloader extension from scratch.

### 1. MV3 Manifest Skeleton

```json
{
  "manifest_version": 3,
  "name": "My Video Downloader",
  "version": "1.0.0",
  "permissions": ["tabs", "downloads", "webNavigation", "storage", "notifications", "contextMenus"],
  "host_permissions": ["<all_urls>"],
  "content_security_policy": {
    "extension_pages": "script-src 'self' 'wasm-unsafe-eval'"
  },
  "background": {
    "type": "module",
    "scripts": ["service/main.js"]
  },
  "action": { "default_title": "My Video Downloader" },
  "content_scripts": [
    {
      "world": "ISOLATED",
      "matches": ["*://*.youtube.com/*"],
      "js": ["injected/youtube.js"],
      "run_at": "document_end",
      "all_frames": true
    },
    {
      "world": "MAIN",
      "matches": ["*://*.youtube.com/*"],
      "js": ["injected/youtube_untrusted.js"],
      "run_at": "document_end",
      "all_frames": true
    }
  ],
  "browser_specific_settings": {
    "gecko": { "strict_min_version": "115.0", "id": "{your-uuid-here}" }
  }
}
```

### 2. Service Worker Message Routing Pattern

```javascript
// service/main.js
const mediaByTab = new Map();

// Listen for media from injected scripts
const globalChannel = new BroadcastChannel("worker_service");
globalChannel.addEventListener("message", (e) => {
  const { msg, channel } = e.data;
  if (channel === 0 /* FromInjectedToService */) {
    mediaByTab.set(msg.tabId, msg.media);
    updateBadge(msg.tabId, msg.media.length);
    // Notify open UI panels
    globalChannel.postMessage({ msg: { media: msg.media }, channel: 6 });
  }
});

// Handle UI requests
browser.runtime.onMessage.addListener((msg, sender) => {
  if (msg.type === "get_media") {
    return Promise.resolve(mediaByTab.get(msg.tabId) || []);
  }
  if (msg.type === "start_download") {
    startDownload(msg.format);
  }
});
```

### 3. Dual-World Injected Script Pattern

```javascript
// injected/site_untrusted.js (MAIN world — tiny, readable, no extension APIs)
const tabChannel = new BroadcastChannel(`injected-${hashUrl(window.location.href)}`);

// Bridge page variables to ISOLATED world
tabChannel.addEventListener("message", (e) => {
  if (e.data.channel === 5 /* FromTrustedToUntrusted */) {
    if (e.data.msg.name === "request_data") {
      tabChannel.postMessage({
        msg: { name: "data_response", data: window.__siteConfig__ },
        channel: 4 // FromUntrustedToTrusted
      });
    }
  }
});

// Send proactively on load
tabChannel.postMessage({
  msg: { name: "data_response", data: window.__siteConfig__ },
  channel: 4
});
```

```javascript
// injected/site.js (ISOLATED world — full extension API access)
const globalChannel = new BroadcastChannel("worker_service");
const tabChannel = new BroadcastChannel(`injected-${hashUrl(window.location.href)}`);

// Request data from MAIN world
tabChannel.postMessage({ msg: { name: "request_data" }, channel: 5 });

// Receive data from MAIN world, combine with DOM analysis
tabChannel.addEventListener("message", (e) => {
  if (e.data.channel === 4 /* FromUntrustedToTrusted */) {
    const siteData = e.data.msg.data;
    const media = extractMedia(document, siteData);
    // Report to service worker
    globalChannel.postMessage({
      msg: { tabId: getCurrentTabId(), media },
      channel: 0 // FromInjectedToService
    });
  }
});
```

### 4. LibAV.js Integration for Video Processing

```javascript
// download_worker/main.js
import LibAV from "./libav-6.5.7.1-h264-aac-mp3.wasm.mjs";

async function processVideo(inputUrl, outputFormat) {
  const libav = await LibAV.LibAV({ yesthreads: true }); // enables SharedArrayBuffer threads if available

  // Demux input
  const [fmt_ctx, streams] = await libav.ff_init_demuxer_file(inputUrl);
  const videoStream = streams.find(s => s.codec_type === libav.AVMEDIA_TYPE_VIDEO);
  const audioStream = streams.find(s => s.codec_type === libav.AVMEDIA_TYPE_AUDIO);

  // Decode
  const [vCodecCtx, vPkt, vFrame] = await libav.ff_init_decoder(videoStream.codec_id);
  const [aCodecCtx, aPkt, aFrame] = await libav.ff_init_decoder(audioStream.codec_id);

  // Encode and mux to MP4
  const [muxerCtx, outputPkt] = await libav.ff_init_muxer({ filename: "output.mp4", format_name: "mp4" }, ...);

  // Read → decode → encode → mux loop
  while (true) {
    const [res, packets] = await libav.ff_read_multi(fmt_ctx, vPkt, {});
    if (res === libav.AVERROR_EOF) break;
    // ... process packets
  }

  await libav.av_write_trailer(muxerCtx);
  // Return output file data
}
```

### 5. BroadcastChannel IPC Pattern Summary

```javascript
// Channel registry (define once, import everywhere):
const CHANNELS = {
  FromInjectedToService: 0,
  FromContentToService: 1,
  FromServiceToWorker: 2,
  FromWorkerToService: 3,
  FromUntrustedInjectedToTrusted: 4,
  FromTrustedInjectedToUntrusted: 5,
  FromServiceToContent: 6,
  FromServiceToInjected: 7,
  FromServiceToService: 8,
};

const GLOBAL_CHANNEL = "worker_service";
function tabChannel(url) { return `injected-${hashUrl(url)}`; }

// Send helper:
function send(channel, type, msg) {
  channel.postMessage({ msg, channel: type });
}

// Listen helper:
function listen(channel, type, handler) {
  channel.addEventListener("message", (e) => {
    if (e.data.channel === type) handler(e.data.msg);
  });
}
```

### 6. Web Components for UI

```javascript
// content/register_components.js
class VideoItem extends HTMLElement {
  connectedCallback() {
    this.innerHTML = `
      <hbox>
        <img src="${this.getAttribute("thumbnail")}" height="80">
        <vbox>
          <span>${this.getAttribute("title")}</span>
          <select>${this.formatOptions}</select>
          <button>Download</button>
        </vbox>
      </hbox>
    `;
  }
}
customElements.define("video-item", VideoItem);

// Custom layout elements:
customElements.define("hbox", class extends HTMLElement {});
customElements.define("vbox", class extends HTMLElement {});
customElements.define("box", class extends HTMLElement {});
```

### 7. Recommended Project Structure

```
my-video-downloader/
├── manifest.json
├── service/
│   └── main.js              Background service worker
├── content/
│   ├── popup.html           Toolbar popup
│   ├── panel.js             Shared panel logic
│   └── register_components.js  Web Component definitions
├── injected/
│   ├── youtube.js           ISOLATED: per-site extraction
│   └── youtube_untrusted.js MAIN: page variable bridge
├── download_worker/
│   ├── main.js              Worker entry point
│   ├── libav-*.wasm.mjs     LibAV JS wrapper (from libav.js npm)
│   └── libav-*.wasm.wasm    LibAV WASM binary
├── _locales/
│   └── en/messages.json     English strings
├── shared/
│   ├── channels.js          BroadcastChannel type enum
│   └── hash.js              URL hash function
└── bitmaps/
    └── icon-128.png
```

### 8. Key Dependencies to Install

| Package | Source | Purpose |
|---------|--------|---------|
| `webextension-polyfill` | npm | Cross-browser `browser.*` API |
| `libav.js` | npm / github.com/Yahweasel/libav.js | FFmpeg WASM for video processing |
| Build tool (esbuild/rollup) | npm | Bundle each context separately |
| `web-ext` | npm | Firefox extension development tooling |

### 9. Architecture Decision Points

**When to use BroadcastChannel vs `runtime.sendMessage`:**
- `BroadcastChannel`: For injected scripts → service worker, and service worker → content UI push updates. Works across all contexts.
- `runtime.sendMessage`: For content UI → service worker request/response (synchronous RPC pattern). Does not work from injected scripts.

**When to use dual-world scripts:**
- Only when you need page-level JavaScript variables (like `window.someConfig`).
- If you only need the DOM, ISOLATED world is sufficient and safer.

**When to use a Download Worker:**
- Always use a Web Worker for any heavy processing (WASM, video muxing, crypto).
- The service worker must remain responsive — blocking it breaks the entire extension.

**Storage strategy:**
- Use `browser.storage.local` for all persistent data (settings, history, license).
- Use `browser.storage.session` (MV3) for ephemeral per-session state.
- Per-tab media state lives in memory in the service worker (`Map<tabId, media[]>`).

---

*Report generated from static analysis of Video DownloadHelper v10.2.26.2 (distributed artifact). All JS is minified — patterns extracted from `manifest.json`, `factory/factory.js`, `injected/youtube_untrusted.js`, `download_worker/libav-6.5.7.1-h264-aac-mp3.wasm.mjs`, and `content/popup.html`.*
