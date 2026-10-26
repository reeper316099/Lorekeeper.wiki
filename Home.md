# Overview

<details>
<summary>Relevant source files</summary>

- [CONTRIBUTING.md](https://github.com/reeper316099/Lorekeeper/blob/4da0dab4/CONTRIBUTING.md?plain=1)
- [README.md](https://github.com/reeper316099/Lorekeeper/blob/4da0dab4/README.md?plain=1)
- [apps/web/src/components/CountUp.tsx](https://github.com/reeper316099/Lorekeeper/blob/4da0dab4/apps/web/src/components/CountUp.tsx)
- [apps/web/src/components/ErrorBoundary.tsx](https://github.com/reeper316099/Lorekeeper/blob/4da0dab4/apps/web/src/components/ErrorBoundary.tsx)
- [docs/ARCHITECTURE.md](https://github.com/reeper316099/Lorekeeper/blob/4da0dab4/docs/ARCHITECTURE.md?plain=1)
- [docs/DATA_FORMAT.md](https://github.com/reeper316099/Lorekeeper/blob/4da0dab4/docs/DATA_FORMAT.md?plain=1)

</details>

Lorekeeper is a private, local-first media tracker designed for books, manga, manhwa, manhua, anime, donghua, and television [README.md:1-3]. It replaces manual spreadsheets with a high-performance desktop application, persisting all entries as plain JSON files on disk while operating entirely offline without telemetry or cloud dependencies [README.md:3-6].

Sources: `README.md:1-6`, `docs/ARCHITECTURE.md:1-15`

## High-Level Architecture & Monorepo Layout

The codebase is structured as a monorepo containing shared packages, a Fastify API server, a React web interface, and an Electron desktop host [docs/ARCHITECTURE.md:9-14, CONTRIBUTING.md:5-13]. At runtime, the Electron main process initializes an ephemeral local Fastify server instance protected by a bearer token [docs/ARCHITECTURE.md:4-5, apps/desktop/src/main.ts]. The server coordinates state via an in-memory `Store` entity that writes atomically to the local file system, while the React renderer interacts exclusively with the local API via HTTP requests (`/api/v1`) [docs/ARCHITECTURE.md:4-6, 11-13].

Diagram: System Runtime Architecture (`architecture.ts` / `main.ts` / `app.ts`)

```mermaid
graph TD
  node_desktop["Electron Host<br/>[main.ts]"]
  node_api["Fastify API Server<br/>[app.ts]"]
  node_store["In-Memory Store<br/>[store.ts]"]
  node_atomic["Atomic File IO<br/>[atomic.ts]"]
  node_web["React Web UI<br/>[App.tsx]"]
  node_anilist["AniList Service<br/>[service.ts]"]
  node_desktop -->|"spawns with bearer token"| node_api
  node_api -->|"maintains runtime state"| node_store
  node_store -->|"writes atomically"| node_atomic
  node_desktop -->|"hosts renderer"| node_web
  node_web -->|"queries /api/v1"| node_api
  node_api -->|"reads/writes metadata"| node_anilist
```

Sources: `docs/ARCHITECTURE.md:1-15`, `CONTRIBUTING.md:5-13`

## Sub-Systems & Child Pages Overview

The system is partitioned into several functional subsystems, detailed across the following child pages:

### Getting Started & Development Workflow

For setting up the development environment, running scripts (`npm run dev`, `npm run verify`), understanding workspace layout, style configurations (TypeScript, ESLint, Prettier), and contributing rules (such as spreadsheet isolation and privacy guards), see [Getting Started & Development Workflow](1.1-Getting-Started-and-Development-Workflow) [README.md:44-61, CONTRIBUTING.md:17-43].

Sources: `README.md:44-61`, `CONTRIBUTING.md:17-43`

### Data Directory & On-Disk Format

For the layout of `LOREKEEPER_DATA_DIR`, schema definitions in `meta.json`, configuration files, library JSON splits, append-only activity logs (`activity/YYYY-MM.jsonl`), cover caching paths, backup management, and import staging mechanisms, see [Data Directory & On-Disk Format](1.2-Data-Directory-and-On-Disk-Format) [docs/DATA_FORMAT.md:3-22].

Sources: `docs/DATA_FORMAT.md:3-22`

Diagram: Data Storage and Recovery Flow (`store.ts` / `backups.ts` / `atomic.ts`)

```mermaid
graph TD
  node_store_write["Store Operation<br/>[store.ts]"]
  node_atomic_write["Atomic Write Engine<br/>[atomic.ts]"]
  node_disk_json["JSON Files on Disk"]
  node_backup_engine["Backup Manager<br/>[backups.ts]"]
  node_zip_folder["backups/"]
  node_watcher["File Watcher"]
  node_store_write -->|"serializes state"| node_atomic_write
  node_atomic_write -->|"creates tmp & renames"| node_disk_json
  node_store_write -->|"triggers snapshot"| node_backup_engine
  node_backup_engine -->|"zips state"| node_zip_folder
  node_disk_json -->|"detects hand-edit"| node_watcher
  node_watcher -->|"reloads safely"| node_store_write
```

Sources: `docs/DATA_FORMAT.md:3-38`, `docs/ARCHITECTURE.md:11-12`

## Wiki Index

- [Getting Started & Development Workflow](1.1-Getting-Started-and-Development-Workflow)
- [Data Directory & On-Disk Format](1.2-Data-Directory-and-On-Disk-Format)
- [Server Package](2-Server-Package)
  - [HTTP API Layer](2.1-Http-Api-Layer)
  - [Storage Engine](2.2-Storage-Engine)
    - [Atomic Writes & Concurrency](2.2.1-Atomic-Writes-and-Concurrency)
    - [Backups, Migrations & Corruption Recovery](2.2.2-Backups-Migrations-and-Corruption-Recovery)
  - [Search & Statistics](2.3-Search-and-Statistics)
  - [Import / Export Pipeline](2.4-Import-Export-Pipeline)
  - [AniList Integration](2.5-Anilist-Integration)
    - [AniList GraphQL Client & Cache](2.5.1-Anilist-Graphql-Client-and-Cache)
    - [Matching, Review Queue & Jobs](2.5.2-Matching-Review-Queue-and-Jobs)
- [Shared Package](3-Shared-Package)
  - [Domain Schemas & Constants](3.1-Domain-Schemas-and-Constants)
  - [Parsing Library](3.2-Parsing-Library)
- [Web UI](4-Web-Ui)
  - [Data Access & Client State](4.1-Data-Access-and-Client-State)
  - [Library Views](4.2-Library-Views)
  - [Entry Detail Drawer](4.3-Entry-Detail-Drawer)
  - [Dashboard, Managers & AniList Screens](4.4-Dashboard-Managers-and-Anilist-Screens)
  - [Settings & Theming](4.5-Settings-and-Theming)
- [Desktop App](5-Desktop-App)
  - [Main Process & IPC Bridge](5.1-Main-Process-and-Ipc-Bridge)
  - [Build, Packaging & Distribution](5.2-Build-Packaging-and-Distribution)
- [Quality & Tooling](6-Quality-and-Tooling)
  - [Unit & Integration Tests](6.1-Unit-and-Integration-Tests)
  - [End-to-End & Accessibility Tests](6.2-End-to-End-and-Accessibility-Tests)
  - [Fixtures, Perf & Privacy Scripts](6.3-Fixtures-Perf-and-Privacy-Scripts)
- [Glossary](7-Glossary)


---
*This page was generated by [DeepWiki](https://deepwiki.com/reeper316099/Lorekeeper) from commit [`4da0dab4`](https://github.com/reeper316099/Lorekeeper/tree/4da0dab4) and may be slightly out of date or contain inaccuracies. The source code and `docs/` folder are authoritative.*
