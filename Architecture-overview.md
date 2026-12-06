# Architecture overview

Ezra Bible App mostly uses plain, vanilla JavaScript in combination with some additional technology like jQuery, jQuery UI, Sequelize and the Pug template engine (see [here](https://github.com/ezra-bible-app/ezra-bible-app/wiki/Ezra-Bible-App-Technology) for a complete list of technologies). For performance reasons, it does not use a web framework like React or Angular. Nevertheless, the architecture is designed in a modular way and should make it easy for new developers.

### Backend vs. Frontend

The high-level architecture of Ezra Bible App is separated into two parts - backend and frontend. The backend contains all functionality that deals with persistence:

* Interaction with node-sword-interface (SWORD)
* Database access (SQLite)
* Application settings

Backend and frontend each run in separate processes:
* On Electron the backend is contained in the Electron main process, while the frontend is running in the Electron renderer process (BrowserWindow).
* On Cordova the backend is contained in the Node.js process (via [nodejs-mobile](https://code.janeasystems.com/nodejs-mobile)), while the frontend runs in Cordova's platform WebView.

Communication between the processes happens via IPC. The code that encapsulates this communication can be found in `app/backend/ipc` and `app/frontend/ipc`.

### Cordova host application

The Cordova app is maintained in a [separate host repository](https://github.com/ezra-bible-app/ezra-bible-app-cordova), which includes the main Ezra Bible App repository as the `ezra-bible-app` Git submodule. This keeps the application logic shared with the Electron app while the Cordova project owns its native platform configuration, plugins, and packaging.

For a Cordova build, the main repository compiles its templates and bundles the frontend. A Cordova hook then copies the selected frontend assets into `www` for the WebView and the backend code, SQLite database file, and locales into `www/nodejs-project` for the Node.js runtime. The `nodejs-mobile-cordova` plugin starts that backend runtime; the Cordova platform adapter uses `cordova-bridge` to connect frontend requests to the shared backend IPC and initialization code. Platform-specific behavior is kept behind the shared platform helpers and Cordova adapter, while native capabilities and build settings remain in the host project.

For the application startup flow on Electron and Cordova, see [Startup sequence](Startup-sequence).

### Controllers

Controllers are classes that manage one or several (graphical) components and usually also interact with the Ezra Bible App backend (which gives access to the database, settings, etc.), e.g. the `TagsController` and `NotesController`.

The most notable Controller is the `AppController`, which is responsible for initializing all other controllers and components.

### Components

Components are classes that usually represent one specific "graphical component" of the UI, e.g. the options menu or the book selection menu.

### Events

To decouple different parts of the frontend it is strongly recommended to emit events that other components or controllers can react to if they are subscribed.
This [Pub/Sub pattern](https://en.wikipedia.org/wiki/Publish–subscribe_pattern) is implemented in `eventController`. All events must be documented in `app/frontend/event_types.js` to help with code completions inside the IDE.

### Sequelize Models

Sequelize (an object-oriented wrapper) is used to manage the interface to the (SQLite) database. Each database table is represented by one model. Besides the standard Sequelize API that is attached to every model, you find various custom querying functions in the models.

### node-sword-interface

To access SWORD modules, Ezra Bible App uses the [node-sword-interface](https://github.com/ezra-bible-app/node-sword-interface) library. This library is implemented in C++ and offers a simple, flat, facade style interface that wraps calls to the SWORD library.

### Cloud sync design

Shared cloud-sync settings use provider-neutral names. The default configuration retains corresponding legacy Dropbox-named keys so older app versions can still read and update them. On startup, legacy values (including deletions after the initial migration) take precedence; writes and deletes in the current version update both names. This compatibility does not synchronize simultaneous use by different app versions.

For the integration steps and contracts for a new cloud-sync provider, see [Adding a cloud-sync provider](Adding-a-cloud-sync-provider).

### Application architecture diagram

```mermaid
flowchart TB
    subgraph Frontend
        direction LR
        UI[UI components<br/>and controllers]
        Markup[HTML, CSS<br/>and templates]
        Events[Event controller<br/>publish and subscribe]
        ClientIPC[Frontend IPC clients]
    end
    subgraph Backend
        Handlers[IPC handlers<br/>database, SWORD, general,<br/>settings and localization]
        Models[Sequelize models<br/>and database helper]
        SWORD[node-sword-interface<br/>and SWORD library]
        Sync[Cloud sync providers]
    end
    subgraph Resources[" "]
        direction LR
        subgraph LocalSystem[Local System]
            SQLite[SQLite database]
            Modules[Installed SWORD modules]
            Config[Settings files]
            Locales[Locale files]
        end
        subgraph External[External Services]
            Dropbox[Dropbox storage]
            Nextcloud[Nextcloud storage]
            Repositories[SWORD module repositories]
        end
    end
    style Resources fill:none,stroke:none

    UI --> Markup
    UI <--> Events
    UI --> ClientIPC
    ClientIPC -- IPC --> Handlers
    Handlers --> Models
    Models --> SQLite
    Handlers --> SWORD
    SWORD --> Modules
    SWORD --> Repositories
    Handlers --> Config
    Handlers --> Locales
    Handlers --> Sync
    Sync --> Dropbox
    Sync --> Nextcloud
    Sync --> SQLite
    Handlers -. database and sync events .-> UI
```

The diagram groups related responsibilities rather than showing every class or
call. The frontend runs in an Electron renderer or Cordova WebView; the backend
runs in the Electron main process or the Cordova Node.js process. IPC uses
Electron IPC or the Cordova bridge respectively. The database handler uses
cloud sync for the SQLite database, while the SWORD handler also uses cloud
storage for module operations. Dropbox and Nextcloud are
alternative cloud providers. Locales are packaged resources, while settings,
the database and SWORD modules are maintained on the local system.

### The big picture

```mermaid
erDiagram
    frontend                  }|--|{    backend                   : communicate-via-IPC
    frontend                  }|--|{    Startup                   : contains
    Startup                   }|--||    HTML-Component            : loads
    Startup                   }|--|{    AppController             : initializes
    AppController             }|--||    Component-or-Controller   : initializes
    HTML-Component            }|--||    DOM                       : is-part-of
    Component-or-Controller   }|--|{    HTML-Component            : modifies
    Component-or-Controller   }|--|{    JS-Event                  : handles
    Component-or-Controller   }|--|{    Application-Event         : handles
    backend                   }|--|{    IpcNsiHandler             : contains
    backend                   }|--|{    IpcSettingsHandler        : contains
    backend                   }|--|{    IpcDbHandler              : contains
    IpcNsiHandler             ||--|{    node-sword-interface      : uses
    node-sword-interface      ||--||    SWORD-Engine              : wraps
    IpcSettingsHandler        }|--||    conf                      : uses
    conf                      ||--||    Settings-JSON-File        : manages
    IpcDbHandler              }|--|{    Sequelize-Model           : uses
    Sequelize-Model           ||--||    SQLite-DB-Table            : maps
```
