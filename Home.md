# Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CONTRIBUTING.md](https://github.com/reeper316099/Lorekeeper/blob/main/CONTRIBUTING.md)
- [README.md](https://github.com/reeper316099/Lorekeeper/blob/main/README.md)
- [apps/web/package.json](https://github.com/reeper316099/Lorekeeper/blob/main/apps/web/package.json)
- [docs/ARCHITECTURE.md](https://github.com/reeper316099/Lorekeeper/blob/main/docs/ARCHITECTURE.md)
- [docs/DATA_FORMAT.md](https://github.com/reeper316099/Lorekeeper/blob/main/docs/DATA_FORMAT.md)
- [docs/go-port/BASELINE.md](https://github.com/reeper316099/Lorekeeper/blob/main/docs/go-port/BASELINE.md)
- [docs/go-port/README.md](https://github.com/reeper316099/Lorekeeper/blob/main/docs/go-port/README.md)
- [docs/go-port/phase-7.md](https://github.com/reeper316099/Lorekeeper/blob/main/docs/go-port/phase-7.md)
- [e2e/a11y.spec.ts](https://github.com/reeper316099/Lorekeeper/blob/main/e2e/a11y.spec.ts)
- [package-lock.json](https://github.com/reeper316099/Lorekeeper/blob/main/package-lock.json)
- [package.json](https://github.com/reeper316099/Lorekeeper/blob/main/package.json)

</details>



Lorekeeper is a private, local-first media tracker designed for books, manga, manhwa, manhua, anime, donghua, and television [README.md:1-3](https://github.com/reeper316099/Lorekeeper/blob/main/README.md#L1-L3). It replaces manual spreadsheets with a high-performance desktop application, persisting all entries as plain JSON files on disk while operating entirely offline without telemetry or cloud dependencies [README.md:3-6](https://github.com/reeper316099/Lorekeeper/blob/main/README.md#L3-L6). 

The backend and desktop shell are built using Go and Wails, successfully replacing the legacy Node.js and Electron stack while maintaining full on-disk format parity [docs/go-port/README.md:1-5](https://github.com/reeper316099/Lorekeeper/blob/main/docs/go-port/README.md#L1-L5).

Sources: [README.md:1-6](https://github.com/reeper316099/Lorekeeper/blob/main/README.md#L1-L6), [docs/go-port/README.md:1-5](https://github.com/reeper316099/Lorekeeper/blob/main/docs/go-port/README.md#L1-L5)

## High-Level Architecture & Monorepo Layout

The codebase is structured as a monorepo containing Go backend packages, a React web interface, shared domain schemas, end-to-end tests, and documentation [docs/ARCHITECTURE.md:9-17](https://github.com/reeper316099/Lorekeeper/blob/main/docs/ARCHITECTURE.md#L9-L17), [CONTRIBUTING.md:3-15](https://github.com/reeper316099/Lorekeeper/blob/main/CONTRIBUTING.md#L3-L15). At runtime, the Wails desktop host initializes an ephemeral local HTTP API server protected by a per-launch bearer token [docs/ARCHITECTURE.md:4-5](https://github.com/reeper316099/Lorekeeper/blob/main/docs/ARCHITECTURE.md#L4-L5). The server coordinates state via an in-memory `Store` entity ([go/internal/store](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/store)) that writes atomically to the local file system, while the React renderer ([apps/web](https://github.com/reeper316099/Lorekeeper/blob/main/apps/web)) interacts exclusively with the local API via HTTP requests (`/api/v1`) [docs/ARCHITECTURE.md:4-6](https://github.com/reeper316099/Lorekeeper/blob/main/docs/ARCHITECTURE.md#L4-L6), [docs/ARCHITECTURE.md:11-13](https://github.com/reeper316099/Lorekeeper/blob/main/docs/ARCHITECTURE.md#L11-L13).

Diagram: System Runtime Architecture (`main.go` / `router.go` / `store.go` / `App.tsx`)

```mermaid
flowchart TD
  node_desktop["Wails Desktop Host<br/>[main.go]"] -->|"starts with bearer token"| node_api["Go API Server<br/>[router.go]"]
  node_api -->|"maintains runtime state"| node_store["In-Memory Store<br/>[store.go]"]
  node_store -->|"writes atomically"| node_atomic["Atomic File IO<br/>[atomic.go]"]
  node_desktop -->|"hosts system webview"| node_web["React Web UI<br/>[App.tsx]"]
  node_web -->|"queries /api/v1"| node_api
  node_api -->|"reads/writes metadata"| node_anilist["AniList Service<br/>[service.go]"]
```
Sources: [docs/ARCHITECTURE.md:4-16](https://github.com/reeper316099/Lorekeeper/blob/main/docs/ARCHITECTURE.md#L4-L16), [CONTRIBUTING.md:3-15](https://github.com/reeper316099/Lorekeeper/blob/main/CONTRIBUTING.md#L3-L15)

## Sub-Systems & Child Pages Overview

The system is partitioned into several functional subsystems, detailed across the following child pages:

### Getting Started & Development Workflow
For setting up the development environment, running scripts (`npm run dev`, `npm run verify`), understanding workspace layout, Go toolchain requirements, style configurations, and contributing rules (such as spreadsheet isolation and privacy guards), see [Getting Started & Development Workflow](1.1-Getting-Started-and-Development-Workflow) [package.json:13-32](https://github.com/reeper316099/Lorekeeper/blob/main/package.json#L13-L32), [CONTRIBUTING.md:20-45](https://github.com/reeper316099/Lorekeeper/blob/main/CONTRIBUTING.md#L20-L45).

Sources: [package.json:13-32](https://github.com/reeper316099/Lorekeeper/blob/main/package.json#L13-L32), [CONTRIBUTING.md:20-45](https://github.com/reeper316099/Lorekeeper/blob/main/CONTRIBUTING.md#L20-L45)

### Data Directory & On-Disk Format
For the layout of `LOREKEEPER_DATA_DIR`, schema definitions in `meta.json`, configuration files, library JSON splits, append-only activity logs (`activity/YYYY-MM.jsonl`), cover caching paths, backup management, and import staging mechanisms, see [Data Directory & On-Disk Format](1.2-Data-Directory-and-On-Disk-Format) [docs/DATA_FORMAT.md:1-22](https://github.com/reeper316099/Lorekeeper/blob/main/docs/DATA_FORMAT.md#L1-L22).

Sources: [docs/DATA_FORMAT.md:1-22](https://github.com/reeper316099/Lorekeeper/blob/main/docs/DATA_FORMAT.md#L1-L22)

Diagram: Data Storage and Recovery Flow (`store.go` / `backups.go` / `atomic.go`)

```mermaid
flowchart TD
  node_store_write["Store Operation<br/>[store.go]"] -->|"serializes state"| node_atomic_write["Atomic Write Engine<br/>[atomic.go]"]
  node_atomic_write -->|"creates tmp & renames"| node_disk_json[(JSON Files on Disk)]
  node_store_write -->|"triggers snapshot"| node_backup_engine["Backup Manager<br/>[backups.go]"]
  node_backup_engine -->|"zips state"| node_zip_folder[(backups/)]
  node_disk_json -.->|"detects hand-edit"| node_watcher["File Watcher"]
  node_watcher -->|"reloads safely"| node_store_write
```
Sources: [docs/DATA_FORMAT.md:3-38](https://github.com/reeper316099/Lorekeeper/blob/main/docs/DATA_FORMAT.md#L3-L38), [docs/go-port/README.md:23](https://github.com/reeper316099/Lorekeeper/blob/main/docs/go-port/README.md#L23)

### Go Port History & Parity
For details on why and how the legacy Node/Electron backend was ported to Go and Wails, phase documentation, cutover plans, baseline performance and binary size comparisons, and compatibility test strategies, see [Go Port History & Parity](1.3-Go-Port-History-and-Parity) [docs/go-port/README.md:1-16](https://github.com/reeper316099/Lorekeeper/blob/main/docs/go-port/README.md#L1-L16).

Sources: [docs/go-port/README.md:1-16](https://github.com/reeper316099/Lorekeeper/blob/main/docs/go-port/README.md#L1-L16)

---
