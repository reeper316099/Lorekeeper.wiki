# Desktop App (Go + Wails)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [go/cmd/lorekeeper/fullscreen_darwin.go](https://github.com/reeper316099/Lorekeeper/blob/main/go/cmd/lorekeeper/fullscreen_darwin.go)
- [go/cmd/lorekeeper/fullscreen_other.go](https://github.com/reeper316099/Lorekeeper/blob/main/go/cmd/lorekeeper/fullscreen_other.go)
- [go/cmd/lorekeeper/main.go](https://github.com/reeper316099/Lorekeeper/blob/main/go/cmd/lorekeeper/main.go)
- [go/cmd/lorekeeper/wails.json](https://github.com/reeper316099/Lorekeeper/blob/main/go/cmd/lorekeeper/wails.json)

</details>



## Purpose and Scope
The Lorekeeper desktop application is built using **Go and Wails v2**, wrapping the same React frontend renderer and local HTTP API server as the headless server version [go/cmd/lorekeeper/main.go:3-5](https://github.com/reeper316099/Lorekeeper/blob/main/go/cmd/lorekeeper/main.go#L3-L5). Everything outside of drawing native windows is encapsulated in the `internal/desktop` package, ensuring cross-platform testability and modularity [go/cmd/lorekeeper/main.go:3-5](https://github.com/reeper316099/Lorekeeper/blob/main/go/cmd/lorekeeper/main.go#L3-L5). 

This is a parent page providing a high-level overview of the Wails desktop host architecture. For granular implementation details, refer to the child pages:
- [Desktop Core & Bridge](5.1-Desktop-Core-and-Bridge)
- [Window Lifecycle & Platform Specifics](5.2-Window-Lifecycle-and-Platform-Specifics)
- [Build, Packaging & Distribution](5.3-Build-Packaging-and-Distribution)

```mermaid
graph TD
    subgraph WailsApp["go/cmd/lorekeeper"]
        MainGo["main.go App"]
        Fullscreen["fullscreen_darwin.go / fullscreen_other.go"]
        WailsConfig["wails.json"]
    end
    subgraph DesktopCore["go/internal/desktop"]
        Core["Core (Ephemeral Port + Token)"]
        WindowState["Window State & Data Dir"]
    end
    subgraph WebRenderer["apps/web"]
        ApiClient["api.ts"]
    end
    MainGo -->|initializes| Core
    MainGo -->|loads state| WindowState
    Core -->|serves HTTP API| ApiClient
    WailsConfig -->|configures build| MainGo
```
*Sources: [go/cmd/lorekeeper/main.go:3-78](https://github.com/reeper316099/Lorekeeper/blob/main/go/cmd/lorekeeper/main.go#L3-L78), [go/cmd/lorekeeper/wails.json:1-15](https://github.com/reeper316099/Lorekeeper/blob/main/go/cmd/lorekeeper/wails.json#L1-L15), [go/cmd/lorekeeper/fullscreen_darwin.go:1-34](https://github.com/reeper316099/Lorekeeper/blob/main/go/cmd/lorekeeper/fullscreen_darwin.go#L1-L34)*

---

## 5.1. Desktop Core & Bridge

The desktop core (`internal/desktop`) handles application startup on an ephemeral HTTP port, injects secure bearer tokens for the local bridge, manages data directories and single-instance locks across Unix and Windows systems, and configures native logging, menus, and window state persistence [go/cmd/lorekeeper/main.go:53-114](https://github.com/reeper316099/Lorekeeper/blob/main/go/cmd/lorekeeper/main.go#L53-L114). 

The `App` struct bound to the Wails frontend exposes Go methods directly to the JavaScript environment via `window.lorekeeper` bindings, permitting operations like opening data directories, switching data folders, changing themes, and checking fullscreen capabilities [go/cmd/lorekeeper/main.go:43-194](https://github.com/reeper316099/Lorekeeper/blob/main/go/cmd/lorekeeper/main.go#L43-L194).

For deep technical details on server bootstrap, security hardening, IPC handler maps, logger configuration, and single-instance locking, see [Desktop Core & Bridge](5.1-Desktop-Core-and-Bridge).

```mermaid
graph LR
    Renderer["api.ts"] -->|HTTP / Bearer Token| Core["desktop.Core"]
    Renderer -->|window.lorekeeper methods| AppStruct["main.go App"]
    AppStruct -->|wr.OpenDirectoryDialog / wr.Quit| WailsRuntime["Wails Runtime"]
    WailsStruct["desktop.LoadWindowState"] -->|persists geometry| UserData["User Data Directory"]
```
*Sources: [go/cmd/lorekeeper/main.go:43-194](https://github.com/reeper316099/Lorekeeper/blob/main/go/cmd/lorekeeper/main.go#L43-L194)*

*Sources: [go/cmd/lorekeeper/main.go:1-408](https://github.com/reeper316099/Lorekeeper/blob/main/go/cmd/lorekeeper/main.go#L1-L408)*

---

## 5.2. Window Lifecycle & Platform Specifics

Wails application lifecycle hooks manage window startup, pre-close window geometry saving, and graceful shutdown sequencing [go/cmd/lorekeeper/main.go:62-114](https://github.com/reeper316099/Lorekeeper/blob/main/go/cmd/lorekeeper/main.go#L62-L114). Platform-specific behaviours, such as macOS Cocoa fullscreen collection behaviors versus standard window management on Windows and Linux, are cleanly separated using build tags (`fullscreen_darwin.go` and `fullscreen_other.go`) [go/cmd/lorekeeper/fullscreen_darwin.go:1-34](https://github.com/reeper316099/Lorekeeper/blob/main/go/cmd/lorekeeper/fullscreen_darwin.go#L1-L34), [go/cmd/lorekeeper/fullscreen_other.go:1-7](https://github.com/reeper316099/Lorekeeper/blob/main/go/cmd/lorekeeper/fullscreen_other.go#L1-L7).

Metadata configuration is defined centrally in `wails.json`, covering application identifiers, product versions, and copyright banners [go/cmd/lorekeeper/wails.json:1-15](https://github.com/reeper316099/Lorekeeper/blob/main/go/cmd/lorekeeper/wails.json#L1-L15).

For comprehensive details on lifecycle hooks, theme settings, macOS Cocoa custom implementations, self-test harnesses, and build tags, see [Window Lifecycle & Platform Specifics](5.2-Window-Lifecycle-and-Platform-Specifics).

```mermaid
graph TD
    Startup["startup(ctx)"] -->|desktop.Start| CoreInit["Initialize Core & Port"]
    CoreInit -->|LoadWindowState| Geometry["Restore Window Position"]
    BeforeClose["beforeClose(ctx)"] -->|SaveWindowState| SaveGeom["Persist Window State"]
    BeforeClose --> Shutdown["shutdown(ctx)"]
    Shutdown -->|core.Shutdown| StopServer["Halt HTTP Server"]
```
*Sources: [go/cmd/lorekeeper/main.go:62-114](https://github.com/reeper316099/Lorekeeper/blob/main/go/cmd/lorekeeper/main.go#L62-L114)*

*Sources: [go/cmd/lorekeeper/main.go:62-114](https://github.com/reeper316099/Lorekeeper/blob/main/go/cmd/lorekeeper/main.go#L62-L114), [go/cmd/lorekeeper/fullscreen_darwin.go:1-34](https://github.com/reeper316099/Lorekeeper/blob/main/go/cmd/lorekeeper/fullscreen_darwin.go#L1-L34), [go/cmd/lorekeeper/fullscreen_other.go:1-7](https://github.com/reeper316099/Lorekeeper/blob/main/go/cmd/lorekeeper/fullscreen_other.go#L1-L7), [go/cmd/lorekeeper/wails.json:1-15](https://github.com/reeper316099/Lorekeeper/blob/main/go/cmd/lorekeeper/wails.json#L1-L15)*

---

## 5.3. Build, Packaging & Distribution

The build pipeline relies on shell scripts (`prepare-frontend.sh`, `build-desktop.sh`, `package-desktop.sh`) to prepare the frontend assets, compile Go binaries with Wails build flags, and package the application into target distribution formats such as NSIS installers on Windows, `nfpm` packages on Linux, and `.dmg` disk images on macOS. 

This process integrates with icon assets, plist configurations, and the automated `go-release` CI workflow as outlined in `DISTRIBUTION.md`.

For comprehensive configuration schemas, build script commands, packaging targets, and release workflows, see [Build, Packaging & Distribution](5.3-Build-Packaging-and-Distribution).

*Sources: [go/cmd/lorekeeper/wails.json:1-15](https://github.com/reeper316099/Lorekeeper/blob/main/go/cmd/lorekeeper/wails.json#L1-L15)*

---
