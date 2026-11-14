# Go Backend

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CONTRIBUTING.md](https://github.com/reeper316099/Lorekeeper/blob/main/CONTRIBUTING.md)
- [README.md](https://github.com/reeper316099/Lorekeeper/blob/main/README.md)
- [docs/ARCHITECTURE.md](https://github.com/reeper316099/Lorekeeper/blob/main/docs/ARCHITECTURE.md)
- [docs/DATA_FORMAT.md](https://github.com/reeper316099/Lorekeeper/blob/main/docs/DATA_FORMAT.md)
- [go/cmd/server/main.go](https://github.com/reeper316099/Lorekeeper/blob/main/go/cmd/server/main.go)
- [go/internal/api/server.go](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/api/server.go)
- [go/internal/importexport/importer.go](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/importexport/importer.go)
- [go/internal/search/collate.go](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/search/collate.go)

</details>



The Go backend module (`go/internal/*`) provides the server runtime for Lorekeeper, replacing the legacy Node/Electron stack. It manages persistent local storage, incremental search indexing, statistical aggregation, spreadsheet import/export pipelines, and AniList synchronization. It exposes a JSON REST API consumed by the Web UI and Desktop application [docs/ARCHITECTURE.md:1-17](https://github.com/reeper316099/Lorekeeper/blob/main/docs/ARCHITECTURE.md#L1-L17).

```mermaid
flowchart TD
  node_app["Web UI / Desktop App"] -->|"apiPrefix /api/v1"| node_api_app["API application<br/>[router.go]"]
  node_api_app --> node_store[("JSON library store<br/>[store.go]")]
  node_api_app --> node_search["Library search<br/>[index.go]"]
  node_api_app --> node_stats["Statistics<br/>[stats.go]"]
  node_api_app --> node_importer["Import processing<br/>[importer.go]"]
  node_api_app --> node_ani_service["AniList matching and import<br/>[service.go]"]
  node_importer --> node_store
  node_ani_service --> node_store
```
*Figure 1: Go Server Subsystem Architecture and Code Entity Mapping*

Sources: [docs/ARCHITECTURE.md:4-17](https://github.com/reeper316099/Lorekeeper/blob/main/docs/ARCHITECTURE.md#L4-L17), [go/internal/api/server.go:48-62](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/api/server.go#L48-L62)

---

## HTTP API Layer

The HTTP API layer handles application wiring, request routing under `/api/v1`, bearer token authentication, request validation, and centralized error handling [go/internal/api/server.go:22-111](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/api/server.go#L22-L111). It leverages standard library HTTP primitives alongside custom routing logic, supporting Server-Sent Events (SSE) via `/events` and headless execution via `cmd/server` [go/cmd/server/main.go:1-75](https://github.com/reeper316099/Lorekeeper/blob/main/go/cmd/server/main.go#L1-L75).

For details, see [HTTP API Layer](2.1-Http-Api-Layer).

Sources: [go/internal/api/server.go:22-111](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/api/server.go#L22-L111), [go/cmd/server/main.go:1-76](https://github.com/reeper316099/Lorekeeper/blob/main/go/cmd/server/main.go#L1-L76)

---

## Storage Engine

The storage engine ([go/internal/store](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/store)) coordinates reading, writing, and mutating local JSON data files. It provides persistence guarantees using atomic writes (`atomic.go`), key-based mutex locking, write coalescing, automatic ZIP backups, schema versioning, ordered migrations, and quarantine recovery for corrupted data [docs/ARCHITECTURE.md:12-13](https://github.com/reeper316099/Lorekeeper/blob/main/docs/ARCHITECTURE.md#L12-L13), [docs/DATA_FORMAT.md:1-22](https://github.com/reeper316099/Lorekeeper/blob/main/docs/DATA_FORMAT.md#L1-L22).

For details, see [Storage Engine](2.2-Storage-Engine).

```mermaid
flowchart TD
  node_api_app["API application<br/>[router.go]"] --> node_store[("JSON library store<br/>[store.go]")]
  node_store --> node_backups["Snapshots and restore<br/>[backups.go]"]
  node_store --> node_atomic["Atomic file writes<br/>[atomic.go]"]
  node_backups --> node_atomic
```
*Figure 2: Storage Subsystem Code Entity Relationships*

Sources: [docs/ARCHITECTURE.md:57-61](https://github.com/reeper316099/Lorekeeper/blob/main/docs/ARCHITECTURE.md#L57-L61), [go/internal/api/server.go:48-62](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/api/server.go#L48-L62)

---

## Search & Statistics

This subsystem powers fast query filtering and dashboard metrics. It maintains an incremental search index (port of MiniSearch in [go/internal/search](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/search)) for instant multi-field queries with fuzzy and prefix matching, while the stats module aggregates library metrics, tag distributions, and reading progress indicators ([go/internal/stats](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/stats)) [docs/ARCHITECTURE.md:12-13](https://github.com/reeper316099/Lorekeeper/blob/main/docs/ARCHITECTURE.md#L12-L13), [go/internal/search/collate.go:1-56](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/search/collate.go#L1-L56).

For details, see [Search & Statistics](2.3-Search-and-Statistics).

Sources: [docs/ARCHITECTURE.md:12-13](https://github.com/reeper316099/Lorekeeper/blob/main/docs/ARCHITECTURE.md#L12-L13), [go/internal/search/collate.go:1-56](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/search/collate.go#L1-L56)

---

## Import / Export Pipeline

The import/export subsystem ([go/internal/importexport](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/importexport)) processes spreadsheet data (`.xlsx`, `.xlsm`, `.csv`, `.tsv`) through column mapping heuristics, staged imports, deduplication strategies (`skip`, `fill`, `overwrite`, `keep_both`), and batch validation [CONTRIBUTING.md:10-11](https://github.com/reeper316099/Lorekeeper/blob/main/CONTRIBUTING.md#L10-L11), [go/internal/importexport/importer.go:21-46](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/importexport/importer.go#L21-L46). It also handles generating and serializing library exports.

For details, see [Import / Export Pipeline](2.4-Import-Export-Pipeline).

Sources: [CONTRIBUTING.md:10-11](https://github.com/reeper316099/Lorekeeper/blob/main/CONTRIBUTING.md#L10-L11), [go/internal/importexport/importer.go:21-46](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/importexport/importer.go#L21-L46)

---

## AniList Integration

The AniList integration subsystem ([go/internal/anilist](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/anilist)) handles remote metadata synchronization. It features a rate-limited GraphQL client with TTL disk caching, image/cover caching, title matching heuristics, a match-review queue, background synchronization jobs, and a merge service [docs/ARCHITECTURE.md:14](https://github.com/reeper316099/Lorekeeper/blob/main/docs/ARCHITECTURE.md#L14).

For details, see [AniList Integration](2.5-Anilist-Integration).

Sources: [docs/ARCHITECTURE.md:14](https://github.com/reeper316099/Lorekeeper/blob/main/docs/ARCHITECTURE.md#L14)

---
