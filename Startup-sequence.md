# Startup sequence

Ezra Bible App has platform-specific bootstrap steps for Electron and Cordova, followed by a shared frontend initialization sequence. In both cases the frontend is responsible for constructing the application UI, while the backend initializes SWORD, settings, and the database.

For Cordova, the host project prepares the packaged app assets before runtime startup.

```mermaid
flowchart TD
    launch([Launch]) --> platform{Platform}
    platform -->|Electron| electron[Start Electron window and backend]
    platform -->|Cordova| cordova[Start WebView and Node.js backend]
    electron --> shared[Initialize shared frontend and UI]
    cordova --> shared
    shared --> ready([App ready])
```

## Electron

1. [`main.js`](https://github.com/ezra-bible-app/ezra-bible-app/blob/master/main.js) initializes process-wide state and Electron integrations, then waits for Electron's `ready` event.
2. The main process creates a `BrowserWindow` and loads [`index.html`](https://github.com/ezra-bible-app/ezra-bible-app/blob/master/index.html).
3. `index.html` calls `initPlatform()` from [`app/frontend/platform_init.js`](https://github.com/ezra-bible-app/ezra-bible-app/blob/master/app/frontend/platform_init.js). The platform bootstrap detects the Electron renderer and loads [`app/frontend/ezra_init.js`](https://github.com/ezra-bible-app/ezra-bible-app/blob/master/app/frontend/ezra_init.js).
4. On the window `load` event, `ezra_init.js` creates `Startup` and calls `initApplication()`.
5. The frontend registers IPC handlers with the main process. The backend initializes its IPC handlers, settings, SWORD interface, and database, then returns the database initialization result.
6. The shared frontend startup sequence continues, as described below.

## Cordova

1. The separate [Cordova host project](https://github.com/ezra-bible-app/ezra-bible-app-cordova) prepares the WebView assets and the Node.js backend files from the main app repository.
2. Cordova loads [`index.html`](https://github.com/ezra-bible-app/ezra-bible-app/blob/master/index.html); `initPlatform()` identifies the platform WebView and loads the bundled `dist/ezra_init.js`.
3. On the page `load` event, [`ezra_init.js`](https://github.com/ezra-bible-app/ezra-bible-app/blob/master/app/frontend/ezra_init.js) creates the Cordova platform adapter. The adapter waits for Cordova's `deviceready` event before starting the Node.js runtime through `nodejs-mobile-cordova`.
4. The Node.js runtime executes a startup script that requires [`cordova_main.js`](https://github.com/ezra-bible-app/ezra-bible-app/blob/master/cordova_main.js), creates its `Main` instance, and calls `Main.init()`. This is the backend entry point on Cordova: it loads `cordova-bridge`, makes the bridge available to the backend IPC code, registers pause/resume lifecycle handlers, and initializes non-persistent IPC handlers that are safe to start before storage is ready.
5. After the Node.js runtime reports that it started, the frontend initializes i18n and checks Android storage permission when needed. Android versions below 11 require external-storage permission before persistent storage can be used; iOS and Android 11 or later continue without that permission step.
6. Once storage is available, the frontend calls `Main.initPersistentIpc()` through the bridge. This initializes persistent settings and SWORD in the Node.js backend. A subsequent call to `Main.initDatabase()` initializes the database and returns its result to the frontend.
7. The Cordova adapter passes the database initialization result into the same shared frontend startup sequence used by Electron.

## Shared frontend initialization

[`Startup.initApplication()`](https://github.com/ezra-bible-app/ezra-bible-app/blob/master/app/frontend/startup.js) waits for an initial rendered frame. Electron initializes its backend through IPC from this method; Cordova's adapter has already started the backend, initialized SWORD and settings, and initialized the database through [`cordova_main.js`](https://github.com/ezra-bible-app/ezra-bible-app/blob/master/cordova_main.js). The shared flow then:

1. Creates the frontend IPC clients and preloads settings and cached HTML.
2. Initializes the locale, loads the HTML fragments, applies platform-specific setup, and localizes the document.
3. Creates and initializes the application controllers, initializes the UI and options menu, applies the theme, and reveals the main content.
4. Loads saved application settings and initializes cloud sync. When the first meaningful content is visible, startup checks and first-run prompts are completed, database recovery notices are shown if needed, and the `on-startup-completed` event is published.

This sequence describes a cold start. Cordova pause/resume and Electron window recreation have additional lifecycle handling in their platform-specific code.

## Relevant source files

- Electron process and window startup: [`main.js`](https://github.com/ezra-bible-app/ezra-bible-app/blob/master/main.js)
- HTML and platform bootstrap: [`index.html`](https://github.com/ezra-bible-app/ezra-bible-app/blob/master/index.html), [`app/frontend/platform_init.js`](https://github.com/ezra-bible-app/ezra-bible-app/blob/master/app/frontend/platform_init.js), [`app/frontend/ezra_init.js`](https://github.com/ezra-bible-app/ezra-bible-app/blob/master/app/frontend/ezra_init.js)
- Shared frontend startup: [`app/frontend/startup.js`](https://github.com/ezra-bible-app/ezra-bible-app/blob/master/app/frontend/startup.js), [`app/frontend/controllers/app_controller.js`](https://github.com/ezra-bible-app/ezra-bible-app/blob/master/app/frontend/controllers/app_controller.js)
- Cordova frontend and backend startup: [`app/frontend/platform/cordova_platform.js`](https://github.com/ezra-bible-app/ezra-bible-app/blob/master/app/frontend/platform/cordova_platform.js), [`cordova_main.js`](https://github.com/ezra-bible-app/ezra-bible-app/blob/master/cordova_main.js) (`Main.init()`, persistent IPC and database entry points)
- Backend IPC and database initialization: [`app/backend/ipc/ipc.js`](https://github.com/ezra-bible-app/ezra-bible-app/blob/master/app/backend/ipc/ipc.js), [`app/backend/ipc/ipc_db_handler.js`](https://github.com/ezra-bible-app/ezra-bible-app/blob/master/app/backend/ipc/ipc_db_handler.js)
