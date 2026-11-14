# Quality & Tooling

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.gitattributes](https://github.com/reeper316099/Lorekeeper/blob/main/.gitattributes)
- [.github/workflows/ci.yml](https://github.com/reeper316099/Lorekeeper/blob/main/.github/workflows/ci.yml)
- [e2e/smoke.spec.ts](https://github.com/reeper316099/Lorekeeper/blob/main/e2e/smoke.spec.ts)

</details>



This page provides a high-level overview of the quality assurance infrastructure, continuous integration workflows, testing strategies, fixture generators, and maintenance tooling established for Lorekeeper [.github/workflows/ci.yml:1-135](https://github.com/reeper316099/Lorekeeper/blob/main/.github/workflows/ci.yml#L1-L135).

Quality assurance is divided across automated testing pipelines, static analysis configurations, cross-platform matrix jobs, and repository guards designed to prevent regressions and maintain data integrity across platforms.

## Continuous Integration & Pipeline Architecture

The continuous integration pipeline is driven by GitHub Actions and defined in [.github/workflows/ci.yml:1-135](https://github.com/reeper316099/Lorekeeper/blob/main/.github/workflows/ci.yml#L1-L135). The pipeline enforces five primary workflow stages: a repository guard check, cross-platform web tests, Go backend tests, desktop Wails self-tests, and end-to-end Playwright tests across Linux, Windows, and macOS environments [.github/workflows/ci.yml:6-136](https://github.com/reeper316099/Lorekeeper/blob/main/.github/workflows/ci.yml#L6-L136).

```mermaid
graph TD
  subgraph Pipeline["GitHub Actions CI .github/workflows/ci.yml"]
    Guard["guard Job .github/workflows/ci.yml:7-11"]
    Web["web Matrix Job .github/workflows/ci.yml:12-30"]
    GoJob["go Matrix Job .github/workflows/ci.yml:31-62"]
    GoDesktop["go-desktop Matrix Job .github/workflows/ci.yml:63-109"]
    E2E["e2e Matrix Job .github/workflows/ci.yml:110-136"]
  end
  subgraph Tasks["Execution Steps"]
    CheckSpreadsheets["scripts/check-no-spreadsheets.mjs .github/workflows/ci.yml:11"]
    WebLint["npm run lint / typecheck .github/workflows/ci.yml:26-28"]
    GoTests["go test -count=1 ./... .github/workflows/ci.yml:58-62"]
    DesktopBuild["go/build-desktop.sh .github/workflows/ci.yml:89"]
    Playwright["npx playwright test .github/workflows/ci.yml:135"]
  end
  Guard --> CheckSpreadsheets
  Web --> WebLint
  GoJob --> GoTests
  GoDesktop --> DesktopBuild
  E2E --> Playwright
  Guard --> Web
  Guard --> GoJob
  Guard --> GoDesktop
  Guard --> E2E
```

Sources: [.github/workflows/ci.yml:1-135](https://github.com/reeper316099/Lorekeeper/blob/main/.github/workflows/ci.yml#L1-L135)

## Binary Data Integrity & Line Endings

To ensure absolute byte-for-byte fidelity when comparing test data and fixtures (such as verifying the Go storage engine writes outputs identical to the Node original), Git line-ending normalization is explicitly disabled for test data paths via [.gitattributes:1-3](https://github.com/reeper316099/Lorekeeper/blob/main/.gitattributes#L1-L3).

```mermaid
graph TD
  subgraph GitConfig["Repository Guards & Attr"]
    GitAttrs[".gitattributes:1-3"]
    NoSpreadsheets["scripts/check-no-spreadsheets.mjs .github/workflows/ci.yml:11"]
  end
  subgraph Targets["Enforced Policies"]
    BinaryMatch["go/internal/*/testdata/** -text .gitattributes:3"]
    CleanGuard["Reject Spreadsheet Files in PRs"]
  end
  GitAttrs --> BinaryMatch
  NoSpreadsheets --> CleanGuard
```

Sources: [.gitattributes:1-3](https://github.com/reeper316099/Lorekeeper/blob/main/.gitattributes#L1-L3), [.github/workflows/ci.yml:7-11](https://github.com/reeper316099/Lorekeeper/blob/main/.github/workflows/ci.yml#L7-L11)

---

## Sub-Topics & Child Pages

- **[Unit, Parity & Performance Tests](6.1-Unit-Parity-and-Performance-Tests)** — Go test suites across store/search/stats/importexport/anilist/shared, parity fixtures vs Node output, perf benchmarks, Vitest for web/shared. For details, see [Unit, Parity & Performance Tests](6.1-Unit-Parity-and-Performance-Tests).
- **[End-to-End & Accessibility Tests](6.2-End-to-End-and-Accessibility-Tests)** — Playwright config and helpers, `E2E_BACKEND=go` flow, smoke/a11y/links specs, axe-core WCAG checks. For details, see [End-to-End & Accessibility Tests](6.2-End-to-End-and-Accessibility-Tests).
- **[Fixtures, CI & Repo Guards](6.3-Fixtures-Ci-and-Repo-Guards)** — fixtures/synthetic CSVs, maintenance scripts (`generate-fixtures`, `check-no-spreadsheets`), git hooks, [.gitattributes](https://github.com/reeper316099/Lorekeeper/blob/main/.gitattributes)/[.gitignore](https://github.com/reeper316099/Lorekeeper/blob/main/.gitignore) policies, CI workflow jobs. For details, see [Fixtures, CI & Repo Guards](6.3-Fixtures-Ci-and-Repo-Guards).

Sources: [.github/workflows/ci.yml:1-135](https://github.com/reeper316099/Lorekeeper/blob/main/.github/workflows/ci.yml#L1-L135), [.gitattributes:1-3](https://github.com/reeper316099/Lorekeeper/blob/main/.gitattributes#L1-L3), [e2e/smoke.spec.ts:1-82](https://github.com/reeper316099/Lorekeeper/blob/main/e2e/smoke.spec.ts#L1-L82)

---
