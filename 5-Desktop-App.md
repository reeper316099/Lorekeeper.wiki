# Desktop App

<details>
<summary>Relevant source files</summary>

- [apps/desktop/src/main.ts](https://github.com/reeper316099/Lorekeeper/blob/4da0dab4/apps/desktop/src/main.ts)
- [apps/desktop/src/preload.ts](https://github.com/reeper316099/Lorekeeper/blob/4da0dab4/apps/desktop/src/preload.ts)
- [apps/desktop/src/window-state.ts](https://github.com/reeper316099/Lorekeeper/blob/4da0dab4/apps/desktop/src/window-state.ts)
- [apps/web/src/lib/anilist.ts](https://github.com/reeper316099/Lorekeeper/blob/4da0dab4/apps/web/src/lib/anilist.ts)
- [apps/web/src/lib/api.ts](https://github.com/reeper316099/Lorekeeper/blob/4da0dab4/apps/web/src/lib/api.ts)
- [docs/ANILIST.md](https://github.com/reeper316099/Lorekeeper/blob/4da0dab4/docs/ANILIST.md?plain=1)

</details>

## Purpose and Scope

The `apps/desktop` package serves as the Electron host container for Lorekeeper [apps/desktop/src/main.ts1-35](https://github.com/reeper316099/Lorekeeper/blob/4da0dab4/apps/desktop/src/main.ts#L1-L35) It encapsulates the backend Fastify server (`@lorekeeper/server`) and the React frontend renderer (`@lorekeeper/web`), providing a native desktop experience with secure process isolation, local data directory management, window state persistence, and IPC bridging [apps/desktop/src/main.ts103-124](https://github.com/reeper316099/Lorekeeper/blob/4da0dab4/apps/desktop/src/main.ts#L103-L124)

This is a parent page providing a high-level overview of the Desktop App architecture. For granular implementation details, refer to the child pages:

- [Main Process & IPC Bridge](5.1-Main-Process-and-Ipc-Bridge)
- [Build, Packaging & Distribution](5.2-Build-Packaging-and-Distribution)

```mermaid
graph LR
  subgraph sg0["@lorekeeper/web"]
    ApiClient["api.ts"]
  end
  subgraph sg1["@lorekeeper/server"]
    ServerStore["Store"]
    FastifyApp["buildApp"]
  end
  subgraph sg2["apps/desktop"]
    Main["main.ts"]
    Preload["preload.ts"]
    WindowState["window-state.ts"]
  end
  Main -->|"initializes"| ServerStore
  Main -->|"boots on ephemeral port"| FastifyApp
  Main -->|"creates window"| Preload
  Preload -->|"exposes window.lorekeeper"| ApiClient
  Main -->|"tracks geometry"| WindowState
```

*Sources: [apps/desktop/src/main.ts1-124](https://github.com/reeper316099/Lorekeeper/blob/4da0dab4/apps/desktop/src/main.ts#L1-L124) [apps/desktop/src/preload.ts1-22](https://github.com/reeper316099/Lorekeeper/blob/4da0dab4/apps/desktop/src/preload.ts#L1-L22) [apps/desktop/src/window-state.ts24-61](https://github.com/reeper316099/Lorekeeper/blob/4da0dab4/apps/desktop/src/window-state.ts#L24-L61) [apps/web/src/lib/api.ts1-44](https://github.com/reeper316099/Lorekeeper/blob/4da0dab4/apps/web/src/lib/api.ts#L1-L44)*

---

## 5.1. Main Process & IPC Bridge

The Electron main process (`main.ts`) manages application lifecycle events, instantiates the single-instance and data-directory locks, provisions an ephemeral port for the Fastify backend server, generates secure per-session bearer tokens, and applies Content Security Policies (CSP) [apps/desktop/src/main.ts36-123](https://github.com/reeper316099/Lorekeeper/blob/4da0dab4/apps/desktop/src/main.ts#L36-L123)

Communication between the isolated React renderer and Node.js backend capabilities is strictly regulated via a secure preload bridge (`preload.ts`) and `ipcMain`/`ipcRenderer` channels [apps/desktop/src/preload.ts1-22](https://github.com/reeper316099/Lorekeeper/blob/4da0dab4/apps/desktop/src/preload.ts#L1-L22) Window geometry and maximized states are continuously persisted via `window-state.ts` [apps/desktop/src/window-state.ts41-61](https://github.com/reeper316099/Lorekeeper/blob/4da0dab4/apps/desktop/src/window-state.ts#L41-L61)

For deep technical details on server bootstrap, security hardening, IPC handler maps, logger configuration, and data directory resolution, see [Main Process & IPC Bridge](5.1-Main-Process-and-Ipc-Bridge).

```mermaid
graph LR
  Renderer["api.ts"]
  Server["Fastify API Server"]
  Preload["preload.ts"]
  Main["main.ts"]
  OS["Operating System"]
  Renderer -->|"fetch HTTP / Bearer Token"| Server
  Renderer -->|"window.lorekeeper"| Preload
  Preload -->|"ipcRenderer.invoke/send"| Main
  Main -->|"shell / dialog / nativeTheme"| OS
```

*Sources: [apps/desktop/src/main.ts148-188](https://github.com/reeper316099/Lorekeeper/blob/4da0dab4/apps/desktop/src/main.ts#L148-L188) [apps/desktop/src/preload.ts1-22](https://github.com/reeper316099/Lorekeeper/blob/4da0dab4/apps/desktop/src/preload.ts#L1-L22) [apps/web/src/lib/api.ts29-44](https://github.com/reeper316099/Lorekeeper/blob/4da0dab4/apps/web/src/lib/api.ts#L29-L44)*

---

## 5.2. Build, Packaging & Distribution

The build pipeline compiles TypeScript main and preload scripts using `esbuild`, bundles the Vite-powered React frontend renderer, and packages the entire suite into native desktop installers and binaries using `electron-builder`. This workflow handles asset generation, cross-platform code signing prerequisites, and output target configurations for macOS, Windows, and Linux distributions.

For comprehensive configuration schemas, build script commands, icon generation procedures, and CI release workflows, see [Build, Packaging & Distribution](5.2-Build-Packaging-and-Distribution).

*Sources: [apps/desktop/src/main.ts1-35](https://github.com/reeper316099/Lorekeeper/blob/4da0dab4/apps/desktop/src/main.ts#L1-L35) (build targets and integration context)*

---
*This page was generated by [DeepWiki](https://deepwiki.com/reeper316099/Lorekeeper) from commit [`4da0dab4`](https://github.com/reeper316099/Lorekeeper/tree/4da0dab4) and may be slightly out of date or contain inaccuracies. The source code and `docs/` folder are authoritative.*
