# Design

This section describes Ezra Bible App's architecture, runtime startup, data model, source layout, and user interface structure. The app uses shared JavaScript application logic across Electron and Cordova, with platform-specific hosts and a modular frontend/backend design.

## Outline

- [Architecture overview](Architecture-overview) — frontend/backend separation, platform hosts, controllers, events, persistence, SWORD integration, and cloud-sync design.
- [Startup sequence](Startup-sequence) — how Electron and Cordova start and enter the shared frontend initialization flow.
- [Database schema](Database-schema) — SQLite tables and their relationships.
- [File structure](File-structure) — the purpose of the main source files and directories.
- [App layout](App-layout) — the frontend grid and primary UI regions.
