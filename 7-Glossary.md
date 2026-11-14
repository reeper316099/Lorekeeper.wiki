# Glossary

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CONTRIBUTING.md](https://github.com/reeper316099/Lorekeeper/blob/main/CONTRIBUTING.md)
- [README.md](https://github.com/reeper316099/Lorekeeper/blob/main/README.md)
- [docs/ARCHITECTURE.md](https://github.com/reeper316099/Lorekeeper/blob/main/docs/ARCHITECTURE.md)
- [docs/DATA_FORMAT.md](https://github.com/reeper316099/Lorekeeper/blob/main/docs/DATA_FORMAT.md)
- [docs/go-port/BASELINE.md](https://github.com/reeper316099/Lorekeeper/blob/main/docs/go-port/BASELINE.md)
- [docs/go-port/README.md](https://github.com/reeper316099/Lorekeeper/blob/main/docs/go-port/README.md)
- [docs/go-port/phase-7.md](https://github.com/reeper316099/Lorekeeper/blob/main/docs/go-port/phase-7.md)
- [e2e/a11y.spec.ts](https://github.com/reeper316099/Lorekeeper/blob/main/e2e/a11y.spec.ts)

</details>



## Purpose and Scope

This page provides precise technical definitions for Lorekeeper-specific terms, domain concepts, architectural components, and data structures used across the Go backend (`go/internal/*`), shared domain models ([go/internal/shared](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/shared) and [packages/shared](https://github.com/reeper316099/Lorekeeper/blob/main/packages/shared)), and the React renderer ([apps/web](https://github.com/reeper316099/Lorekeeper/blob/main/apps/web)). Each term includes its functional role, data flow context, and code pointers to where it is defined or implemented.

Sources: [docs/ARCHITECTURE.md:1-17](https://github.com/reeper316099/Lorekeeper/blob/main/docs/ARCHITECTURE.md#L1-L17), [docs/go-port/README.md:19-31](https://github.com/reeper316099/Lorekeeper/blob/main/docs/go-port/README.md#L19-L31)

---

## Term Definitions

### Entry
An individual media item tracked by the user (such as a manga, anime, or novel). It encapsulates metadata, status, progress, scores, links, tags, and external IDs.
- **Definition & Schema:** Defined by the `Entry` struct in [go/internal/shared/schemas.go](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/shared/schemas.go) and mirrored by `EntrySchema` in [packages/shared/src/schemas.ts](https://github.com/reeper316099/Lorekeeper/blob/main/packages/shared/src/schemas.ts).
- **Storage:** Persisted as a collection of `Entry` objects inside category-specific JSON files located under `data/<library>/<slug>.json` [docs/DATA_FORMAT.md:12](https://github.com/reeper316099/Lorekeeper/blob/main/docs/DATA_FORMAT.md#L12).

Sources: [go/internal/shared/schemas.go:1-50](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/shared/schemas.go#L1-L50), [packages/shared/src/schemas.ts:58-88](https://github.com/reeper316099/Lorekeeper/blob/main/packages/shared/src/schemas.ts#L58-L88), [docs/DATA_FORMAT.md:12](https://github.com/reeper316099/Lorekeeper/blob/main/docs/DATA_FORMAT.md#L12)

### Store
The primary in-memory source of truth and storage orchestration layer for the Go server. It manages atomic disk reads and writes, watches configuration files via `fsnotify`, indexes library data into search indices, and enforces concurrency controls.
- **Definition & Role:** The `Store` struct coordinates file system I/O, state mutations, and backup snapshots.
- **Data Flow:** All API write operations must route through `Store` rather than directly writing JSON files [CONTRIBUTING.md:26-31](https://github.com/reeper316099/Lorekeeper/blob/main/CONTRIBUTING.md#L26-L31).

Sources: [docs/ARCHITECTURE.md:4-12](https://github.com/reeper316099/Lorekeeper/blob/main/docs/ARCHITECTURE.md#L4-L12), [go/internal/store/store.go:1-50](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/store/store.go#L1-L50), [CONTRIBUTING.md:26-31](https://github.com/reeper316099/Lorekeeper/blob/main/CONTRIBUTING.md#L26-L31)

### Library
A top-level classification boundary separating tracked media domains. Lorekeeper natively defines discrete libraries such as `reading` and `watching`.
- **Definition & Schema:** Defined via library constants and validation rules in [go/internal/shared/schemas.go](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/shared/schemas.go) and [packages/shared/src/schemas.ts](https://github.com/reeper316099/Lorekeeper/blob/main/packages/shared/src/schemas.ts).
- **Filesystem Mapping:** Each library acts as a root folder within `data/<library>/` containing category JSON files [docs/DATA_FORMAT.md:12](https://github.com/reeper316099/Lorekeeper/blob/main/docs/DATA_FORMAT.md#L12).

Sources: [go/internal/shared/schemas.go:1-40](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/shared/schemas.go#L1-L40), [packages/shared/src/schemas.ts:1-20](https://github.com/reeper316099/Lorekeeper/blob/main/packages/shared/src/schemas.ts#L1-L20), [docs/DATA_FORMAT.md:12](https://github.com/reeper316099/Lorekeeper/blob/main/docs/DATA_FORMAT.md#L12)

### Slug
A deterministic, URL-safe string identifier derived from a category name, used to name category storage files on disk.
- **Usage:** Category records specify a `slug` property which maps directly to `data/<library>/<slug>.json`.

Sources: [docs/DATA_FORMAT.md:9-12](https://github.com/reeper316099/Lorekeeper/blob/main/docs/DATA_FORMAT.md#L9-L12), [go/internal/shared/schemas.go:1-60](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/shared/schemas.go#L1-L60)

### Dedupe Key
A deterministic composite key used during import and AniList synchronization to identify existing entries and prevent duplicate creation.
- **Composition:** Formed by combining the target `library` and a normalized representation of the title (NFKC normalization, stripped punctuation, and lowercased articles).
- **Behavior:** If a matching dedupe key exists during an import pass, the import strategy dictates how fields are reconciled [docs/DATA_FORMAT.md:39-43](https://github.com/reeper316099/Lorekeeper/blob/main/docs/DATA_FORMAT.md#L39-L43).

Sources: [docs/DATA_FORMAT.md:39-43](https://github.com/reeper316099/Lorekeeper/blob/main/docs/DATA_FORMAT.md#L39-L43), [go/internal/importexport/importer.go:1-60](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/importexport/importer.go#L1-L60)

### Import Strategy
The reconciliation rule applied when an imported spreadsheet row matches an existing entry via its dedupe key.
- **Strategies:** Supported strategies include `skip` (ignore incoming row), `fill` (default behavior; only populate empty fields), `overwrite` (replace local fields with imported data), and `keep_both` (create a duplicate entry).
- **Implementation:** Executed during the staging and commit phase of spreadsheet imports within [go/internal/importexport/importer.go](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/importexport/importer.go).

Sources: [docs/DATA_FORMAT.md:39-43](https://github.com/reeper316099/Lorekeeper/blob/main/docs/DATA_FORMAT.md#L39-L43), [go/internal/importexport/importer.go:40-120](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/importexport/importer.go#L40-L120)

### Review Queue
An interactive holding queue for remote metadata synchronization results (primarily from AniList) where automated match confidence scores fall below threshold limits or require manual verification.
- **Storage:** Persisted to disk at `anilist/match-queue.json` [docs/DATA_FORMAT.md:18](https://github.com/reeper316099/Lorekeeper/blob/main/docs/DATA_FORMAT.md#L18).
- **States:** Entries in the queue transition through states managed by [go/internal/anilist/service.go](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/anilist/service.go).

Sources: [docs/DATA_FORMAT.md:18](https://github.com/reeper316099/Lorekeeper/blob/main/docs/DATA_FORMAT.md#L18), [go/internal/anilist/service.go:1-60](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/anilist/service.go#L1-L60)

### Candidate
A potential remote metadata match identified during automated heuristic matching against AniList.
- **Role:** Candidates are evaluated in [go/internal/anilist/matcher.go](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/anilist/matcher.go) based on title similarity, release year, and format before being promoted to confirmed matches or pushed to the review queue.

Sources: [docs/ARCHITECTURE.md:14](https://github.com/reeper316099/Lorekeeper/blob/main/docs/ARCHITECTURE.md#L14), [go/internal/anilist/matcher.go:1-50](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/anilist/matcher.go#L1-L50)

### Behind (The Recap)
Analytical metrics calculated to measure consumption velocity against external recaps or release milestones.
- **Definition:** "Behind" measures the gap between the user's current consumption progress (`consumedUpTo`) and the latest available recap video or release point linked in the entry's metadata.
- **Implementation:** Aggregated in [go/internal/stats/stats.go](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/stats/stats.go) to power dashboard shelves and gap indicators [docs/ARCHITECTURE.md:11](https://github.com/reeper316099/Lorekeeper/blob/main/docs/ARCHITECTURE.md#L11).

Sources: [README.md:25-26](https://github.com/reeper316099/Lorekeeper/blob/main/README.md#L25-L26), [docs/ARCHITECTURE.md:11](https://github.com/reeper316099/Lorekeeper/blob/main/docs/ARCHITECTURE.md#L11), [go/internal/stats/stats.go:1-40](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/stats/stats.go#L1-L40)

### Scales
Configurable rating and status labels customized per library (e.g., custom terminology for completion states or 1–10 score labels).
- **Definition & Schema:** Validated using `Scales` structs in [go/internal/shared/schemas.go](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/shared/schemas.go).
- **Configuration File:** Stored at `config/scales.json`, which also drives dropdown options in exported `.xlsx` workbooks [docs/DATA_FORMAT.md:11](https://github.com/reeper316099/Lorekeeper/blob/main/docs/DATA_FORMAT.md#L11).

Sources: [go/internal/shared/schemas.go:80-120](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/shared/schemas.go#L80-L120), [docs/DATA_FORMAT.md:11](https://github.com/reeper316099/Lorekeeper/blob/main/docs/DATA_FORMAT.md#L11)

### Bridge
The mechanism by which the desktop shell injects runtime configuration (ephemeral port, bearer token, and base URL) into the system webview running the React UI.
- **Implementation:** Managed in [go/internal/desktop/bridge.go](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/desktop/bridge.go) and initialized during app startup.

Sources: [docs/ARCHITECTURE.md:4-5](https://github.com/reeper316099/Lorekeeper/blob/main/docs/ARCHITECTURE.md#L4-L5), [go/internal/desktop/bridge.go:1-40](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/desktop/bridge.go#L1-L40)

### Wails
The desktop application framework used to host the Go backend and system webview.
- **Role:** [go/cmd/lorekeeper/main.go](https://github.com/reeper316099/Lorekeeper/blob/main/go/cmd/lorekeeper/main.go) acts as the Wails entrypoint, binding Go functionality and rendering the frontend via native OS webviews [docs/go-port/README.md:29-30](https://github.com/reeper316099/Lorekeeper/blob/main/docs/go-port/README.md#L29-L30).

Sources: [README.md:43-44](https://github.com/reeper316099/Lorekeeper/blob/main/README.md#L43-L44), [go/cmd/lorekeeper/main.go:1-30](https://github.com/reeper316099/Lorekeeper/blob/main/go/cmd/lorekeeper/main.go#L1-L30), [docs/go-port/README.md:29-30](https://github.com/reeper316099/Lorekeeper/blob/main/docs/go-port/README.md#L29-L30)

### SSE (Server-Sent Events)
An HTTP-based real-time event streaming protocol used by the backend to push instant state notifications to the web UI.
- **Implementation:** Handled via the `/events` endpoint defined in [go/internal/api/router.go](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/api/router.go).

Sources: [docs/ARCHITECTURE.md:4-5](https://github.com/reeper316099/Lorekeeper/blob/main/docs/ARCHITECTURE.md#L4-L5), [go/internal/api/router.go:1-50](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/api/router.go#L1-L50)

### Quarantine
A safety mechanism that isolates corrupted or invalid JSON configuration and data files at startup.
- **Behavior:** Corrupted files are moved to `backups/corrupt/` and restored from the latest valid snapshot [docs/DATA_FORMAT.md:37](https://github.com/reeper316099/Lorekeeper/blob/main/docs/DATA_FORMAT.md#L37).
- **Implementation:** Handled in [go/internal/store/backups.go](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/store/backups.go).

Sources: [docs/DATA_FORMAT.md:37](https://github.com/reeper316099/Lorekeeper/blob/main/docs/DATA_FORMAT.md#L37), [go/internal/store/backups.go:1-60](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/store/backups.go#L1-L60)

### Coalesced Write
A concurrency optimization that batches rapid, successive write requests (such as rapid progress updates) to disk to prevent file I/O thrashing.
- **Implementation:** Implemented via atomic operations and keyed mutexes in [go/internal/store/atomic.go](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/store/atomic.go) and [go/internal/store/store.go](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/store/store.go).

Sources: [docs/ARCHITECTURE.md:11-12](https://github.com/reeper316099/Lorekeeper/blob/main/docs/ARCHITECTURE.md#L11-L12), [go/internal/store/atomic.go:1-50](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/store/atomic.go#L1-L50)

---

## Natural Language Space to Code Entity Space Mappings

The following diagrams bridge high-level domain concepts and user-facing terminology to their exact Go code entities, schemas, and file handlers within the Lorekeeper codebase.

### Diagram 1: Domain Concepts to Go Code Structures

```mermaid
flowchart TD
  subgraph NaturalLanguage["Natural Language Space"]
    NL_Entry["Tracked Media Item"]
    NL_Library["Media Library (Reading/Watching)"]
    NL_Store["In-Memory State & Truth"]
    NL_Scales["Custom Status & Score Labels"]
  end

  subgraph CodeSpace["Code Entity Space"]
    CE_EntrySchema["Go Struct: Entry<br/>[go/internal/shared/schemas.go]"]
    CE_LibrarySchema["Go Constants/Types<br/>[go/internal/shared/schemas.go]"]
    CE_StoreClass["Struct: Store<br/>[go/internal/store/store.go]"]
    CE_ScalesSchema["Go Struct: Scales<br/>[go/internal/shared/schemas.go]"]
  end

  NL_Entry -->|"validated by"| CE_EntrySchema
  NL_Library -->|"validated by"| CE_LibrarySchema
  NL_Store -->|"orchestrated by"| CE_StoreClass
  NL_Scales -->|"validated by"| CE_ScalesSchema

  click CE_EntrySchema "https://github.com/reeper316099/lorekeeper/blob/main/go/internal/shared/schemas.go"
  click CE_LibrarySchema "https://github.com/reeper316099/lorekeeper/blob/main/go/internal/shared/schemas.go"
  click CE_StoreClass "https://github.com/reeper316099/lorekeeper/blob/main/go/internal/store/store.go"
  click CE_ScalesSchema "https://github.com/reeper316099/lorekeeper/blob/main/go/internal/shared/schemas.go"
```

Sources: [go/internal/shared/schemas.go:1-120](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/shared/schemas.go#L1-L120), [go/internal/store/store.go:1-50](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/store/store.go#L1-L50)

### Diagram 2: Import, Sync & Desktop Workflows to Code Entities

```mermaid
flowchart TD
  subgraph NaturalLanguage["Natural Language Space"]
    NL_Dedupe["Dedupe Key & Import Strategy"]
    NL_ReviewQueue["AniList Review Queue & Candidate Matching"]
    NL_Bridge["Desktop Token Bridge"]
    NL_Coalesced["Coalesced Write & Quarantine"]
  end

  subgraph CodeSpace["Code Entity Space"]
    CE_Importer["Module: importer.go<br/>[go/internal/importexport/importer.go]"]
    CE_AniService["Service & Matcher: service.go / matcher.go<br/>[go/internal/anilist/service.go]"]
    CE_Bridge["Module: bridge.go<br/>[go/internal/desktop/bridge.go]"]
    CE_Atomic["Module: atomic.go & backups.go<br/>[go/internal/store/atomic.go]"]
  end

  NL_Dedupe -->|"implemented in"| CE_Importer
  NL_ReviewQueue -->|"managed by"| CE_AniService
  NL_Bridge -->|"injected by"| CE_Bridge
  NL_Coalesced -->|"executed by"| CE_Atomic

  click CE_Importer "https://github.com/reeper316099/lorekeeper/blob/main/go/internal/importexport/importer.go"
  click CE_AniService "https://github.com/reeper316099/lorekeeper/blob/main/go/internal/anilist/service.go"
  click CE_Bridge "https://github.com/reeper316099/lorekeeper/blob/main/go/internal/desktop/bridge.go"
  click CE_Atomic "https://github.com/reeper316099/lorekeeper/blob/main/go/internal/store/atomic.go"
```

Sources: [go/internal/importexport/importer.go:1-120](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/importexport/importer.go#L1-L120), [go/internal/anilist/service.go:1-60](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/anilist/service.go#L1-L60), [go/internal/desktop/bridge.go:1-40](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/desktop/bridge.go#L1-L40), [go/internal/store/atomic.go:1-50](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/store/atomic.go#L1-L50)
