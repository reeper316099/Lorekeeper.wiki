# Shared Domain Model

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.prettierignore](https://github.com/reeper316099/Lorekeeper/blob/main/.prettierignore)
- [go/internal/shared/jsutil.go](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/shared/jsutil.go)
- [go/internal/shared/scales.go](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/shared/scales.go)
- [go/internal/shared/schemas.go](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/shared/schemas.go)
- [go/internal/shared/schemas_test.go](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/shared/schemas_test.go)
- [packages/shared/package.json](https://github.com/reeper316099/Lorekeeper/blob/main/packages/shared/package.json)

</details>



The shared domain model layer bridges the Go backend ([go/internal/shared](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/shared)) and the TypeScript application ([packages/shared](https://github.com/reeper316099/Lorekeeper/blob/main/packages/shared)), maintaining strict parity across both execution environments. It centralizes core data schemas, validation logic, scoring scales, application constants, and pure parsing utilities to ensure uniform data integrity, type safety, and text normalization throughout Lorekeeper [go/internal/shared/schemas.go:1-18](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/shared/schemas.go#L1-L18), [packages/shared/package.json:1-11](https://github.com/reeper316099/Lorekeeper/blob/main/packages/shared/package.json#L1-L11).

```mermaid
graph TD
    subgraph "Natural Language Space"
        A["Domain Validation & Schemas"]
        B["Scoring & Status Scales"]
        C["Application Constants & Versioning"]
    end

    subgraph "Code Entity Space"
        D["go/internal/shared/schemas.go"]
        E["packages/shared/src/schemas.ts"]
        F["go/internal/shared/scales.go"]
        G["packages/shared/package.json"]
    end

    A --> D
    A --> E
    B --> F
    C --> G
```
Sources: [go/internal/shared/schemas.go:1-18](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/shared/schemas.go#L1-L18), [packages/shared/package.json:1-11](https://github.com/reeper316099/Lorekeeper/blob/main/packages/shared/package.json#L1-L11)

---

## 3.1 Domain Schemas & Constants

The domain schemas establish the authoritative validation contracts for media entries, categories, tags, progress records, settings, and metadata. In TypeScript, validation is executed via Zod schemas ([packages/shared/src/schemas.ts](https://github.com/reeper316099/Lorekeeper/blob/main/packages/shared/src/schemas.ts)), while the Go backend implements equivalent struct-based unmarshalling, normalization, and validation rules ([go/internal/shared/schemas.go](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/shared/schemas.go)) [go/internal/shared/schemas.go:1-18](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/shared/schemas.go#L1-L18). These models handle field-level error reporting via `ValidationError` and ensure files written by either runtime can be successfully loaded by the other [go/internal/shared/schemas.go:19-30](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/shared/schemas.go#L19-L30).

For a comprehensive breakdown of domain schemas, struct declarations, default values, and constants such as `APP_NAME` and `SCHEMA_VERSION`, see [Domain Schemas & Constants](3.1-Domain-Schemas-and-Constants).

Sources: [go/internal/shared/schemas.go:1-30](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/shared/schemas.go#L1-L30), [packages/shared/package.json:1-11](https://github.com/reeper316099/Lorekeeper/blob/main/packages/shared/package.json#L1-L11)

---

## 3.2 Parsing Library

To ingest unstructured or messy real-world data (such as spreadsheet imports, progress strings, and external links), Lorekeeper provides a deterministic, side-effect-free parsing library implemented symmetrically in both Go and TypeScript. These modules handle text normalization, whitespace cleanup using JavaScript-compatible rules ([go/internal/shared/jsutil.go](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/shared/jsutil.go)), and specialized parsers for progress tracking, links, and status values.

```mermaid
graph TD
    subgraph "Natural Language Space"
        H["Text Normalization & JS Utils"]
        I["Parity Verification Tests"]
    end

    subgraph "Code Entity Space"
        J["go/internal/shared/jsutil.go"]
        K["go/internal/shared/schemas_test.go"]
        L["TestSchemasMatchZod"]
    end

    H --> J
    I --> K
    K --> L
```
Sources: [go/internal/shared/jsutil.go:1-30](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/shared/jsutil.go#L1-L30), [go/internal/shared/schemas_test.go:48-76](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/shared/schemas_test.go#L48-L76)

Parity test suites like `TestSchemasMatchZod` ensure that Go and TypeScript validate inputs identically against shared test fixtures ([go/internal/shared/schemas_test.go](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/shared/schemas_test.go)) [go/internal/shared/schemas_test.go:48-76](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/shared/schemas_test.go#L48-L76). For detailed documentation on individual parsers and their parity testing strategies, see [Parsing Library](3.2-Parsing-Library).

Sources: [go/internal/shared/jsutil.go:1-30](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/shared/jsutil.go#L1-L30), [go/internal/shared/schemas_test.go:48-76](https://github.com/reeper316099/Lorekeeper/blob/main/go/internal/shared/schemas_test.go#L48-L76)

---
