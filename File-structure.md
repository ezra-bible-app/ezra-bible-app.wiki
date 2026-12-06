On the top-level these are the most relevant files and directories.

### main.js

Standard node.js / Electron start script. This is not changed very often.

### index.html

Basic html template loaded initially on startup. Additional content is dynamically added to the DOM by `ezra_init.js`.

### app/frontend/ezra_init.js

This is the entry script for initializing the user interface. This file is referenced in the `index.html` file. The code in `ezra_init.js` is only used for startup.

### app

This directory contains the JavaScript source code of Ezra Bible App. It contains the following parts:

* `frontend/components`: Graphical components of the UI, e.g. `BookSelectionMenu`, `NavigationPane`, `OptionsMenu`, etc.
* `frontend/controllers`: Controllers are classes that "bring live" into the UI and respond to user actions. All Controllers are named `<Name>Controller` and the file name is `<name>_controller.js`.
* `frontend/helpers`: Helper classes that make various tasks more easy, but usually don't interact with the UI directly.
* `frontend/ipc`: IPC interface classes that allow interaction with the backend IPC Handlers.
* `frontend/platform`: Platform-specific classes. (Currently only used for Cordova)
* `frontend/ui_models`: Model classes for objects in the user interface. May be instantiated multiple times if there are multiple instances of a certain object in the UI.
* `frontend/event_types.js`: Contains a list of application related events that are fired via `frontend/event_controller.js`.
* `backend/database`: Database related source code (models, migrations).
* `backend/ipc`: IPC handlers that give the frontend access to backend functionality.
* `templates`: [pug](https://pugjs.org/) templates

### css

Here you find CSS stylesheets.

### html

This directory contains static HTML files (e.g. for the book selection menu, the display options menu, etc.). These files are loaded dynamically into the DOM by `ezra_init.js`.

### locales

Here you find [i18next](https://www.i18next.com/) locale files (JSON format).

Note that for adding a new locale you must also add an entry in the whitelist in `app/helpers/i18n_helper.js` (line 42).
