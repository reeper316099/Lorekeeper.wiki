# Web UI

<details>
<summary>Relevant source files</summary>

- [apps/web/src/App.tsx](https://github.com/reeper316099/Lorekeeper/blob/4da0dab4/apps/web/src/App.tsx)
- [apps/web/src/components/Shell.tsx](https://github.com/reeper316099/Lorekeeper/blob/4da0dab4/apps/web/src/components/Shell.tsx)
- [apps/web/src/main.tsx](https://github.com/reeper316099/Lorekeeper/blob/4da0dab4/apps/web/src/main.tsx)
- [apps/web/src/styles/app.css](https://github.com/reeper316099/Lorekeeper/blob/4da0dab4/apps/web/src/styles/app.css)

</details>

The Web UI package (`apps/web`) provides the client-side React 19 renderer for Lorekeeper. It serves as a local-first single-page application hosted either inside an Electron wrapper or a web browser, communicating with the Fastify API backend via HTTP and real-time events. The interface implements an application shell with keyboard shortcuts, view routing, theme management, and global state synchronization.

Sources: `apps/web/src/App.tsx:1-44`, `apps/web/src/main.tsx:1-20`

## App Shell, Routing, and State Architecture

The root `App` component (`apps/web/src/App.tsx:46-132`) establishes the structural grid layout (`apps/web/src/styles/app.css:72-79`), mounts global providers like `QueryClientProvider` (`apps/web/src/main.tsx:14-20`), applies theme configurations [apps/web/src/App.tsx20-44](https://github.com/reeper316099/Lorekeeper/blob/4da0dab4/apps/web/src/App.tsx#L20-L44) and intercepts native desktop menu actions (`apps/web/src/App.tsx:50-65`) and keyboard navigation hooks (`apps/web/src/App.tsx:69-94`).

Routing is managed locally within the `useUI` Zustand store (`apps/web/src/App.tsx:67`), rendering components such as `Library`, `Dashboard`, `CategoriesPage`, `TagsPage`, `AniListPage`, `ImportPage`, or `SettingsPage` inside an `ErrorBoundary` (`apps/web/src/App.tsx:112-123`). The persistent layout includes `Sidebar`, `TopBar`, `Drawer`, `QuickAdd`, `Palette`, `HelpModal`, and `Toasts` (`apps/web/src/App.tsx:108-130`).

### Diagram: App Shell Component Hierarchy & Bridge Integration

```mermaid
graph LR
  Root["App (apps/web/src/App.tsx)"]
  QueryClient["QueryClientProvider (apps/web/src/main.tsx)"]
  ShellApp["Div.app (apps/web/src/styles/app.css)"]
  Sidebar["Sidebar (apps/web/src/components/Shell.tsx)"]
  TopBar["TopBar (apps/web/src/components/Shell.tsx)"]
  Main["Main Content Area (apps/web/src/App.tsx)"]
  Drawer["Drawer (apps/web/src/components/Drawer.tsx)"]
  Modals["QuickAdd, Palette, HelpModal, Toasts"]
  ErrorBoundary["ErrorBoundary (apps/web/src/App.tsx)"]
  ActiveRoute["Route state"]
  Library["Library"]
  Dashboard["Dashboard"]
  SettingsPage["SettingsPage"]
  Bridge["getBridge() (apps/web/src/lib/bridge.ts)"]
  UIStore["useUI Store (apps/web/src/lib/store.ts)"]
  Root --> QueryClient
  QueryClient --> ShellApp
  ShellApp --> Sidebar
  ShellApp --> TopBar
  ShellApp --> Main
  ShellApp --> Drawer
  ShellApp --> Modals
  Main --> ErrorBoundary
  ErrorBoundary --> ActiveRoute
  ActiveRoute -->|"library"| Library
  ActiveRoute -->|"dashboard"| Dashboard
  ActiveRoute -->|"settings"| SettingsPage
  Sidebar -->|"Native Bridge"| Bridge
  TopBar -->|"Search state"| UIStore
```

Sources: `apps/web/src/App.tsx:46-132`, `apps/web/src/components/Shell.tsx:17-146`, `apps/web/src/main.tsx:10-20`

### Diagram: State Strategy and Event Flow

```mermaid
graph LR
  UserInput["User Input / Keybinding"]
  UIStore["useUI() (apps/web/src/lib/store.ts)"]
  RouteState["Route / Filters / Modals"]
  TanStackQuery["TanStack Query Hooks (apps/web/src/lib/queries.ts)"]
  APIClient["api.ts HTTP Client"]
  FastifyServer["Fastify Server (/api/v1)"]
  SSE["useServerEvents() Stream"]
  UserInput --> UIStore
  UIStore --> RouteState
  RouteState --> TanStackQuery
  TanStackQuery --> APIClient
  APIClient --> FastifyServer
  FastifyServer --> SSE
  SSE --> TanStackQuery
```

Sources: `apps/web/src/App.tsx:47-49`, `apps/web/src/lib/queries.ts`

---

## 4.1 Data Access & Client State

Data fetching and mutation rely on `api.ts` coupled with TanStack Query hooks for server state caching, and Zustand for UI state (filters, active route, drawers, and modal flags). It also handles bridge detection for Electron environments, file uploads, and server-sent events synchronization.

For details, see [Data Access & Client State](4.1-Data-Access-and-Client-State).

Sources: `apps/web/src/App.tsx:16-18`, `apps/web/src/main.tsx:10-12`

---

## 4.2 Library Views

The library renderer features filterable table and card layouts driven by a flexible filter bar, custom cell formatters, quick-add capabilities, and a command palette (`Palette`) for rapid navigation and search operations.

For details, see [Library Views](4.2-Library-Views).

Sources: `apps/web/src/App.tsx:5-10`, `apps/web/src/components/Library.tsx`

---

## 4.3 Entry Detail Drawer

The slide-over entry detail drawer provides comprehensive metadata management, progress commit controls, tag and link editors, an activity timeline, and an integrated AniList metadata lookup panel.

For details, see [Entry Detail Drawer](4.3-Entry-Detail-Drawer).

Sources: `apps/web/src/App.tsx:4`, `apps/web/src/components/Drawer.tsx`

---

## 4.4 Dashboard, Managers & AniList Screens

Overview dashboards display statistics and aggregated charts, while dedicated manager screens handle categories and tags. The AniList screen provides review queues and management tools for remote metadata matching.

For details, see [Dashboard, Managers & AniList Screens](4.4-Dashboard-Managers-and-Anilist-Screens).

Sources: `apps/web/src/App.tsx:3-8`, `apps/web/src/components/Dashboard.tsx`

---

## 4.5 Settings & Theming

The settings page manages appearance configuration, density, accent colors, custom scales, field labels, backups, and data directory selection, underpinned by design tokens (`tokens.css`) and shared UI primitives.

For details, see [Settings & Theming](4.5-Settings-and-Theming).

Sources: `apps/web/src/App.tsx:11`, `apps/web/src/components/Settings.tsx`, `apps/web/src/styles/tokens.css`

---
*This page was generated by [DeepWiki](https://deepwiki.com/reeper316099/Lorekeeper) from commit [`4da0dab4`](https://github.com/reeper316099/Lorekeeper/tree/4da0dab4) and may be slightly out of date or contain inaccuracies. The source code and `docs/` folder are authoritative.*
