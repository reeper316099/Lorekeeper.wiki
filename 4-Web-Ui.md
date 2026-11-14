# Web UI

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [apps/web/src/App.tsx](https://github.com/reeper316099/Lorekeeper/blob/main/apps/web/src/App.tsx)
- [apps/web/src/components/ImportWizard.tsx](https://github.com/reeper316099/Lorekeeper/blob/main/apps/web/src/components/ImportWizard.tsx)
- [apps/web/src/components/Palette.tsx](https://github.com/reeper316099/Lorekeeper/blob/main/apps/web/src/components/Palette.tsx)
- [apps/web/src/components/Shell.tsx](https://github.com/reeper316099/Lorekeeper/blob/main/apps/web/src/components/Shell.tsx)
- [apps/web/src/styles/app.css](https://github.com/reeper316099/Lorekeeper/blob/main/apps/web/src/styles/app.css)

</details>



The Web UI package ([apps/web](https://github.com/reeper316099/Lorekeeper/blob/main/apps/web)) provides the client-side React 19 renderer for Lorekeeper. It serves as a local-first single-page application hosted either inside a desktop wrapper or a web browser, communicating with the backend API via HTTP and real-time events. The interface implements an application shell with keyboard shortcuts, view routing, theme management, and global state synchronization.

Sources: [apps/web/src/App.tsx:1-44](https://github.com/reeper316099/Lorekeeper/blob/main/apps/web/src/App.tsx#L1-L44), `apps/web/main.tsx:1-20`

## App Shell, Routing, and State Architecture

The root `App` component ([apps/web/src/App.tsx:46-132](https://github.com/reeper316099/Lorekeeper/blob/main/apps/web/src/App.tsx#L46-L132)) establishes the structural grid layout ([apps/web/src/styles/app.css:72-79](https://github.com/reeper316099/Lorekeeper/blob/main/apps/web/src/styles/app.css#L72-L79)), mounts global providers like `QueryClientProvider` ([apps/web/src/main.tsx:14-20](https://github.com/reeper316099/Lorekeeper/blob/main/apps/web/src/main.tsx#L14-L20)), applies theme configurations [apps/web/src/App.tsx:20-44](https://github.com/reeper316099/Lorekeeper/blob/main/apps/web/src/App.tsx#L20-L44), and intercepts native desktop menu actions ([apps/web/src/App.tsx:50-65](https://github.com/reeper316099/Lorekeeper/blob/main/apps/web/src/App.tsx#L50-L65)) and keyboard navigation hooks ([apps/web/src/App.tsx:69-94](https://github.com/reeper316099/Lorekeeper/blob/main/apps/web/src/App.tsx#L69-L94)). 

Routing is managed locally within the `useUI` Zustand store ([apps/web/src/App.tsx:67](https://github.com/reeper316099/Lorekeeper/blob/main/apps/web/src/App.tsx#L67)), rendering components such as `Library`, `Dashboard`, `CategoriesPage`, `TagsPage`, `AniListPage`, `ImportPage`, or `SettingsPage` inside an `ErrorBoundary` ([apps/web/src/App.tsx:112-123](https://github.com/reeper316099/Lorekeeper/blob/main/apps/web/src/App.tsx#L112-L123)). The persistent layout includes `Sidebar`, `TopBar`, `Drawer`, `QuickAdd`, `Palette`, `HelpModal`, and `Toasts` ([apps/web/src/App.tsx:108-130](https://github.com/reeper316099/Lorekeeper/blob/main/apps/web/src/App.tsx#L108-L130)).

### Diagram: App Shell Component Hierarchy & Bridge Integration
```mermaid
graph TD
    Root["App() apps/web/src/App.tsx"] --> QueryClient["QueryClientProvider() apps/web/src/main.tsx"]
    QueryClient --> ShellApp["div.app apps/web/src/styles/app.css"]
    
    ShellApp --> Sidebar["Sidebar() apps/web/src/components/Shell.tsx"]
    ShellApp --> TopBar["TopBar() apps/web/src/components/Shell.tsx"]
    ShellApp --> Main["main.page apps/web/src/App.tsx"]
    ShellApp --> Drawer["Drawer() apps/web/src/components/Drawer.tsx"]
    ShellApp --> Modals["Palette() apps/web/src/components/Palette.tsx"]

    Main --> ErrorBoundary["ErrorBoundary() apps/web/src/App.tsx"]
    ErrorBoundary --> ActiveRoute["route state"]
    ActiveRoute --> Library["Library() apps/web/src/components/Library.tsx"]
    ActiveRoute --> Dashboard["Dashboard() apps/web/src/components/Dashboard.tsx"]
    ActiveRoute --> SettingsPage["SettingsPage() apps/web/src/components/Settings.tsx"]

    Sidebar -.-> NativeBridge["getBridge() apps/web/src/lib/bridge.ts"]
    TopBar -.-> UIStore["useUI() apps/web/src/lib/store.ts"]
```
Sources: [apps/web/src/App.tsx:46-132](https://github.com/reeper316099/Lorekeeper/blob/main/apps/web/src/App.tsx#L46-L132), [apps/web/src/components/Shell.tsx:17-146](https://github.com/reeper316099/Lorekeeper/blob/main/apps/web/src/components/Shell.tsx#L17-L146), [apps/web/src/main.tsx:10-20](https://github.com/reeper316099/Lorekeeper/blob/main/apps/web/src/main.tsx#L10-L20)

### Diagram: State Strategy and Event Flow
```mermaid
graph LR
    UserInput["User Input / Keybinding apps/web/src/App.tsx"] --> UIStore["useUI() apps/web/src/lib/store.ts"]
    UIStore --> RouteState["Route / Filters / Modals"]
    
    RouteState --> TanStackQuery["useQuery() apps/web/src/lib/queries.ts"]
    TanStackQuery --> APIClient["api() apps/web/src/lib/api.ts"]
    APIClient --> FastifyServer["API Server /api/v1"]
    
    FastifyServer --> SSE["useServerEvents() apps/web/src/lib/queries.ts"]
    SSE --> TanStackQuery
```
Sources: [apps/web/src/App.tsx:47-49](https://github.com/reeper316099/Lorekeeper/blob/main/apps/web/src/App.tsx#L47-L49), [apps/web/src/lib/queries.ts](https://github.com/reeper316099/Lorekeeper/blob/main/apps/web/src/lib/queries.ts), [apps/web/src/lib/api.ts](https://github.com/reeper316099/Lorekeeper/blob/main/apps/web/src/lib/api.ts), [apps/web/src/lib/store.ts](https://github.com/reeper316099/Lorekeeper/blob/main/apps/web/src/lib/store.ts)

---

## 4.1 Data Access & Client State
Data fetching and mutation rely on `api.ts` coupled with TanStack Query hooks for server state caching, and Zustand for UI state (filters, active route, drawers, and modal flags). It also handles bridge detection for desktop environments, file uploads, and server-sent events synchronization.

For details, see [Data Access & Client State](4.1-Data-Access-and-Client-State).

Sources: [apps/web/src/App.tsx:16-18](https://github.com/reeper316099/Lorekeeper/blob/main/apps/web/src/App.tsx#L16-L18), [apps/web/src/main.tsx:10-12](https://github.com/reeper316099/Lorekeeper/blob/main/apps/web/src/main.tsx#L10-L12)

---

## 4.2 Library Views
The library renderer features filterable table and card layouts driven by a flexible filter bar, custom cell formatters, quick-add capabilities, and a command palette (`Palette`) for rapid navigation and search operations ([apps/web/src/components/Palette.tsx:24-167](https://github.com/reeper316099/Lorekeeper/blob/main/apps/web/src/components/Palette.tsx#L24-L167)).

For details, see [Library Views](4.2-Library-Views).

Sources: [apps/web/src/App.tsx:5-10](https://github.com/reeper316099/Lorekeeper/blob/main/apps/web/src/App.tsx#L5-L10), [apps/web/src/components/Library.tsx](https://github.com/reeper316099/Lorekeeper/blob/main/apps/web/src/components/Library.tsx), [apps/web/src/components/Palette.tsx:24-167](https://github.com/reeper316099/Lorekeeper/blob/main/apps/web/src/components/Palette.tsx#L24-L167)

---

## 4.3 Entry Detail Drawer
The slide-over entry detail drawer provides comprehensive metadata management, progress commit controls, tag and link editors, an activity timeline, and an integrated AniList metadata lookup panel.

For details, see [Entry Detail Drawer](4.3-Entry-Detail-Drawer).

Sources: [apps/web/src/App.tsx:4](https://github.com/reeper316099/Lorekeeper/blob/main/apps/web/src/App.tsx#L4), [apps/web/src/components/Drawer.tsx](https://github.com/reeper316099/Lorekeeper/blob/main/apps/web/src/components/Drawer.tsx)

---

## 4.4 Dashboard, Managers & AniList Screens
Overview dashboards display statistics and aggregated charts, while dedicated manager screens handle categories and tags. The AniList screen provides review queues and management tools for remote metadata matching.

For details, see [Dashboard, Managers & AniList Screens](4.4-Dashboard-Managers-and-Anilist-Screens).

Sources: [apps/web/src/App.tsx:3-8](https://github.com/reeper316099/Lorekeeper/blob/main/apps/web/src/App.tsx#L3-L8), [apps/web/src/components/Dashboard.tsx](https://github.com/reeper316099/Lorekeeper/blob/main/apps/web/src/components/Dashboard.tsx)

---

## 4.5 Settings & Theming
The settings page manages appearance configuration, density, accent colors, custom scales, field labels ([apps/web/src/components/ImportWizard.tsx:9-25](https://github.com/reeper316099/Lorekeeper/blob/main/apps/web/src/components/ImportWizard.tsx#L9-L25)), backups ([apps/web/src/components/ImportWizard.tsx:101-151](https://github.com/reeper316099/Lorekeeper/blob/main/apps/web/src/components/ImportWizard.tsx#L101-L151)), and data directory selection, underpinned by design tokens and shared UI primitives.

For details, see [Settings & Theming](4.5-Settings-and-Theming).

Sources: [apps/web/src/App.tsx:11](https://github.com/reeper316099/Lorekeeper/blob/main/apps/web/src/App.tsx#L11), [apps/web/src/components/Settings.tsx](https://github.com/reeper316099/Lorekeeper/blob/main/apps/web/src/components/Settings.tsx), [apps/web/src/components/ImportWizard.tsx:9-151](https://github.com/reeper316099/Lorekeeper/blob/main/apps/web/src/components/ImportWizard.tsx#L9-L151)

---
