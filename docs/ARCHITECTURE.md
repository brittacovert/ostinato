# Architecture

## Overview

Ostinato is a dependency-free static progressive web app. `index.html` defines
the interface, `styles.css` supplies responsive presentation, and `app.js`
contains state management, domain logic, persistence, and rendering.

## Runtime flow

1. `seed-data.js` defines an empty public seed.
2. `app.js` loads settings and task data from `localStorage`.
3. If no saved task array exists, the public seed is normalized and used.
4. User actions update the in-memory `state` object.
5. Mutations are written to `localStorage`, then `render()` updates the DOM.
6. `service-worker.js` caches the static application shell for offline use.

## Storage keys

The names are legacy identifiers retained to preserve existing installations:

| Key | Contents |
| --- | --- |
| `dayflow.tasks.v3` | Tasks, recurrence, relations, and handling history |
| `dayflow.settings.v1` | User-created workflows and conditions |
| `donext.orders.v1` | Saved manual routine orders |
| `donext.view.v1` | Last mode and per-mode filters/sorts |
| `batl.highlights.v1` | Highlight note, task IDs, and refresh cycle |
| `batl.paths.v1` | Paths and managed dependency edges |

Renaming a key requires an explicit migration that reads the old value before
writing the new one.

## Core task shape

Tasks include `id`, `task`, `status`, `deadline`, `conditions`, `workflow`,
`blockedBy`, `blocking`, recurrence fields, and per-routine handling records.
Relations use task IDs. A path may manage dependency edges, but deleting a path
does not delete its tasks.

## Scaling path

For a multi-device commercial version, separate domain logic from rendering,
add a versioned persistence adapter, move task data to an authenticated API,
support conflict-aware synchronization, and add automated tests around
recurrence, reset cycles, sorting, and dependency graphs before changing UI
frameworks.
