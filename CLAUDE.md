# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**dat.A** is a browser-based database management application (inspired by Microsoft Access) for school students. The UI and code comments are written in Ukrainian. It runs entirely in the browser with no backend, no build step, and no package manager.

To run the app: open `index.html` in a browser. For local SQL.js WASM loading, use a local HTTP server (e.g. `python3 -m http.server`). The current code loads sql-wasm from CDN (see `lib.js:43-48`); there is a commented-out local path variant at `lib.js:49-56`.

## Architecture

**Single-page application** — all logic lives in two files:

- `index.html` — All HTML structure including every modal dialog defined inline. Menus trigger JS functions directly via `onclick`.
- `lib.js` — The entire application (~277KB). All state, event handlers, and business logic are in this one file.
- `styles.css` — Application styles.
- `help.html` — Standalone help page (Ukrainian).

**Third-party libs in `lib/`** (no npm, no bundler):
- `sql-wasm.js` + `sql-wasm.wasm` — SQL.js (SQLite compiled to WebAssembly)
- `jszip.min.js` — Used for `.DTA` file format (ZIP-based custom format)
- `datepicker.js` — Date picker component (loaded as ES module)

## Core State Model

All application state is held in global variables at the top of `lib.js`:

```js
let database = {
    fileName: "",
    tables: [],    // table schemas
    reports: [],
    relations: [],
    forms: []
};
let queries = { definitions: [], results: [] };
let SQL = null;  // sql.js library instance
let db = null;   // active SQLite database instance
```

## Persistence

Data is stored in `localStorage` under keys namespaced by `database.fileName`:

| Key | Content |
|-----|---------|
| `{name}.db-data` | SQLite DB exported as base64 |
| `{name}.tables-data` | Table schema metadata (JSON) |
| `{name}.queries-data` | Query definitions (JSON) |
| `{name}.query-results` | Cached query results (JSON) |
| `{name}.reports-data` | Report definitions (JSON) |
| `{name}.forms-data` | Form definitions (JSON) |
| `{name}.relations-data` | Table relations (JSON) |

`saveDatabase()` and `loadDatabase()` in `lib.js` handle all persistence. The `.DTA` file format is a ZIP containing these same JSON/binary blobs.

## Key Naming Conventions

- Names (table, field, file) are validated by `checkName()`: 2-32 chars, must start with a letter (Latin or Cyrillic), allows letters/digits/`-`/`_`/`'`, no spaces.
- SQL.js is initialized once on page load; all DB operations go through the global `db` instance.
- Modal dialogs are shown/hidden by setting `style.display`; `closeAllModals()` hides all of them.
- The quick-access panel (`#quickAccessPanel`) is refreshed via `updateQuickAccessPanel(tables, queries, reports, forms)` after any structural change.
