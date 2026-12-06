# Startup sequence

Ezra Bible App has platform-specific bootstrap steps for Electron and Cordova, followed by a shared frontend initialization sequence. In both cases the frontend is responsible for constructing the application UI, while the backend initializes SWORD, settings, and the database.

For Cordova, the host project prepares the packaged app assets before runtime startup.

```mermaid
flowchart TD
    launch([Launch])
    launch --> runtime{Runtime}

    subgraph Electron
        electronMain[main.js initializes Electron]
        electronReady[Electron ready: create window and load index.html]
        electronBootstrap[platform_init.js detects Electron]
        electronEntry[ezra_init.js calls Startup.initApplication]
        electronBackend[Main-process IPC initializes settings, SWORD, and database]
        electronMain --> electronReady --> electronBootstrap --> electronEntry --> electronBackend
    end

    subgraph Cordova
        cordovaWebView[Load index.html in platform WebView]
        cordovaBootstrap[platform_init.js detects Cordova]
        cordovaReady[Wait for deviceready and start Node.js runtime]
        cordovaBridge[Initialize bridge and non-persistent IPC]
        cordovaPersistent[Initialize persistent backend: settings and SWORD]
        cordovaDatabase[Initialize database]
        cordovaWebView --> cordovaBootstrap --> cordovaReady --> cordovaBridge --> cordovaPersistent --> cordovaDatabase
    end

    runtime -->|Electron| electronMain
    runtime -->|Cordova| cordovaWebView
    electronBackend --> common[Shared frontend startup]
    cordovaDatabase --> common
    common --> setup[Initialize IPC clients, settings and locale; load HTML]
    setup --> controllers[Initialize controllers, options, and UI]
    controllers --> content[Reveal content; load saved settings and initialize cloud sync]
    content --> complete[Run startup checks and publish completion event]
```

## Electron

1. `main.js` initializes process-wide state and Electron integrations, then waits for Electron's `ready` event.
2. The main process creates a `BrowserWindow` and loads the app's `index.html`.
3. `index.html` calls `initPlatform()` from `app/frontend/platform_init.js`. The platform bootstrap detects the Electron renderer and loads `app/frontend/ezra_init.js`.
4. On the window `load` event, `ezra_init.js` creates `Startup` and calls `initApplication()`.
5. The frontend registers IPC handlers with the main process. The backend initializes its IPC handlers, settings, SWORD interface, and database, then returns the database initialization result.
6. The shared frontend startup sequence continues, as described below.

## Cordova

1. The separate [Cordova host project](https://github.com/ezra-project/ezra-project-cordova) prepares the WebView assets and the Node.js backend files from the main app repository.
2. Cordova loads `index.html`; `initPlatform()` identifies the platform WebView and loads the bundled `dist/ezra_init.js`.
3. On the page `load` event, `ezra_init.js` creates the Cordova platform adapter. The adapter waits for Cordova's `deviceready` event before starting the Node.js runtime through `nodejs-mobile-cordova`.
4. `cordova_main.js` loads `cordova-bridge`, registers app lifecycle events, and initializes non-persistent IPC. The frontend initializes i18n while the backend is starting.
5. On Android versions below 11, startup checks for external-storage permission before continuing. Once persistence can be used, the frontend requests persistent backend initialization: settings and SWORD are initialized first, followed by the database. iOS and Android 11 or later proceed without that older-Android permission step.
6. The Cordova adapter passes the database initialization result into the same shared frontend startup sequence used by Electron.

## Shared frontend initialization

`Startup.initApplication()` waits for an initial rendered frame. Electron then initializes its backend through IPC; Cordova has already done so through its platform adapter. The shared flow then:

1. Creates the frontend IPC clients and preloads settings and cached HTML.
2. Initializes the locale, loads the HTML fragments, applies platform-specific setup, and localizes the document.
3. Creates and initializes the application controllers, initializes the UI and options menu, applies the theme, and reveals the main content.
4. Loads saved application settings and initializes cloud sync. When the first meaningful content is visible, startup checks and first-run prompts are completed, database recovery notices are shown if needed, and the `on-startup-completed` event is published.

This sequence describes a cold start. Cordova pause/resume and Electron window recreation have additional lifecycle handling in their platform-specific code.

## Relevant source files

- Electron process and window startup: `main.js`
- HTML and platform bootstrap: `index.html`, `app/frontend/platform_init.js`, `app/frontend/ezra_init.js`
- Shared frontend startup: `app/frontend/startup.js`, `app/frontend/controllers/app_controller.js`
- Cordova frontend and backend startup: `app/frontend/platform/cordova_platform.js`, `cordova_main.js`
- Backend IPC and database initialization: `app/backend/ipc/ipc.js`, `app/backend/ipc/ipc_db_handler.js`
