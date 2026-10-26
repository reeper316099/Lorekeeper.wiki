# Glossary

<details>
<summary>Relevant source files</summary>

- [CONTRIBUTING.md](https://github.com/reeper316099/Lorekeeper/blob/4da0dab4/CONTRIBUTING.md?plain=1)
- [README.md](https://github.com/reeper316099/Lorekeeper/blob/4da0dab4/README.md?plain=1)
- [docs/ARCHITECTURE.md](https://github.com/reeper316099/Lorekeeper/blob/4da0dab4/docs/ARCHITECTURE.md?plain=1)
- [docs/DATA_FORMAT.md](https://github.com/reeper316099/Lorekeeper/blob/4da0dab4/docs/DATA_FORMAT.md?plain=1)
- [packages/shared/src/schemas.ts](https://github.com/reeper316099/Lorekeeper/blob/4da0dab4/packages/shared/src/schemas.ts)

</details>

## Purpose and Scope

This page provides precise technical definitions for Lorekeeper-specific terms, domain concepts, architectural components, and data structures used across `packages/shared`, `packages/server`, and `apps/web`. Each term includes its functional role, data flow context, and code pointers to where it is defined or implemented.

Sources: [docs/ARCHITECTURE.md1-15](https://github.com/reeper316099/Lorekeeper/blob/4da0dab4/docs/ARCHITECTURE.md?plain=1#L1-L15) [CONTRIBUTING.md1-13](https://github.com/reeper316099/Lorekeeper/blob/4da0dab4/CONTRIBUTING.md?plain=1#L1-L13)

---

## Term Definitions

### Entry

An individual media item tracked by the user (such as a manga, anime, or novel). It encapsulates metadata, status, progress, scores, links, tags, and external IDs.

- **Definition & Schema:** Defined by `EntrySchema` in `packages/shared/src/schemas.ts`.
- **Storage:** Persisted as a collection of `Entry` objects inside category-specific JSON files located under `data/<library>/<slug>.json` [docs/DATA_FORMAT.md12](https://github.com/reeper316099/Lorekeeper/blob/4da0dab4/docs/DATA_FORMAT.md?plain=1#L12-L12)

### Store

The primary in-memory source of truth and storage orchestration layer for the server. It manages atomic disk reads and writes, watches configuration files, indexes library data into MiniSearch, and enforces concurrency controls via `KeyedMutex`.

- **Definition & Role:** The `Store` class coordinates file system I/O, state mutations, and backup snapshots.
- **Data Flow:** All API write operations must route through `Store` rather than directly writing JSON files [CONTRIBUTING.md26-27](https://github.com/reeper316099/Lorekeeper/blob/4da0dab4/CONTRIBUTING.md?plain=1#L26-L27)

### Library

A top-level classification boundary separating tracked media domains. Lorekeeper natively defines discrete libraries such as `reading` and `watching`.

- **Definition & Schema:** Defined via `LibrarySchema` in `packages/shared/src/schemas.ts` and enumerated in `packages/shared/src/constants.ts`.
- **Filesystem Mapping:** Each library acts as a root folder within `data/<library>/` containing category JSON files [docs/DATA_FORMAT.md12](https://github.com/reeper316099/Lorekeeper/blob/4da0dab4/docs/DATA_FORMAT.md?plain=1#L12-L12)

### Dedupe Key

A deterministic composite key used during import and AniList synchronization to identify existing entries and prevent duplicate creation.

- **Composition:** Formed by combining the target `library` and a normalized representation of the title (NFKC normalization, stripped punctuation, and lowercased articles).
- **Behavior:** If a matching dedupe key exists during an import pass, the import strategy dictates how fields are reconciled [docs/DATA_FORMAT.md41-42](https://github.com/reeper316099/Lorekeeper/blob/4da0dab4/docs/DATA_FORMAT.md?plain=1#L41-L42)

### Import Strategy

The reconciliation rule applied when an imported spreadsheet row matches an existing entry via its dedupe key.

- **Strategies:** Supported strategies include `skip` (ignore incoming row), `fill` (default behavior; only populate empty fields), `overwrite` (replace local fields with imported data), and `keep_both` (create a duplicate entry).
- **Implementation:** Executed during the staging and commit phase of spreadsheet imports.

### Review Queue

An interactive holding queue for remote metadata synchronization results (primarily from AniList) where automated match confidence scores fall below threshold limits or require manual verification.

- **Storage:** Persisted to disk at `anilist/match-queue.json` [docs/DATA_FORMAT.md18](https://github.com/reeper316099/Lorekeeper/blob/4da0dab4/docs/DATA_FORMAT.md?plain=1#L18-L18)
- **States:** Entries in the queue transition through states such as `pending`, `rejected`, `never`, or `unlinkable` [docs/DATA_FORMAT.md18](https://github.com/reeper316099/Lorekeeper/blob/4da0dab4/docs/DATA_FORMAT.md?plain=1#L18-L18)

### Behind (The Recap)

Analytical metrics calculated to measure consumption velocity against external recaps or release milestones.

- **Definition:** "Behind" measures the gap between the user's current consumption progress (`consumedUpTo`) and the latest available recap video or release point linked in the entry's metadata.
- **Implementation:** Aggregated in statistics modules to power dashboard shelves and gap indicators [docs/ARCHITECTURE.md11](https://github.com/reeper316099/Lorekeeper/blob/4da0dab4/docs/ARCHITECTURE.md?plain=1#L11-L11)

### Scales

Configurable rating and status labels customized per library (e.g., custom terminology for completion states or 1–10 score labels).

- **Definition & Schema:** Validated using `ScalesSchema` in `packages/shared/src/schemas.ts`.
- **Configuration File:** Stored at `config/scales.json`, which also drives dropdown options in exported `.xlsx` workbooks [docs/DATA_FORMAT.md11](https://github.com/reeper316099/Lorekeeper/blob/4da0dab4/docs/DATA_FORMAT.md?plain=1#L11-L11)

---
*This page was generated by [DeepWiki](https://deepwiki.com/reeper316099/Lorekeeper) from commit [`4da0dab4`](https://github.com/reeper316099/Lorekeeper/tree/4da0dab4) and may be slightly out of date or contain inaccuracies. The source code and `docs/` folder are authoritative.*
