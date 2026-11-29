# Track-It

Track-It is a local-first personal progress tracker. Log completed work, organize it into growth areas, and link activities to goals. Your personal workspace is saved in your browser using IndexedDB.

## Getting started

Use Node.js 22.12 or newer and npm. Install dependencies and start the dev server from the project directory.

```sh
npm ci
npm run dev
```

Open the local URL printed by Vite. Your personal workspace starts with a set of growth areas. Open **Activity → Log Activity** to record your first entry, or choose **Explore sample data** on Overview to try the app with example records.

## What you can do

- **Overview** shows activity counts and recorded time for the current Monday–Sunday week in your local time zone. It also shows a daily chart, in-progress goal count, unarchived growth areas, and the five most recent activities.
- **Activity** lets you log, edit, or delete completed work. Each entry has a title, growth area, and date, with optional notes, duration, and a linked goal. Search titles and notes or filter by area, goal, and date range.
- **Goals** lets you create and edit goals with optional target dates. Open a goal to review linked activities and their total recorded time, or to start, complete, reopen, archive, or restore it.
- **Settings** lets you customize growth area names, icons, and colors. Archiving an area preserves its history and removes it from new activity and goal forms. Personal Settings also handles JSON backups.
- **Sample mode** opens at `?sample#/overview`. Changes reset on reload. Choose **Exit sample view** on Overview to return to your personal workspace.

## Back up or restore

1. Open **Settings → Backup and restore → Export Backup**. Keep the downloaded JSON file somewhere private.
2. To restore, choose the JSON file and select **Review Backup**. Track-It checks the format and links and shows the record counts.
3. Choose **Replace Personal Data** to confirm. Restore replaces the entire personal workspace in one IndexedDB transaction. If validation or writing fails, the existing records are kept.

Your workspace belongs to the browser profile and site origin (protocol, hostname, and port). Clearing site data deletes the workspace. Use a backup to move it between browsers, devices, or origins, including between the Vite dev and preview servers. Backups are manual, and there is no account or cloud sync. If another tab saves first, refresh the older tab before saving again.

## Development and deployment

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the Vite dev server. Open `?ui#/overview` for the component showcase. |
| `npm test` | Run the Node.js test suite. |
| `npm run build` | Build the static site into `dist/`. |
| `npm run preview` | Serve the built `dist/` directory locally. Run the build first. |

Deploy `dist/` to a static HTTP(S) host. Relative asset URLs and hash routes support hosting at the site root or under a subdirectory without server-side route rewrites.

## Architecture and data

- `src/main.js` loads personal data before starting the hash router. Sample mode starts without opening IndexedDB.
- `src/data/workspace.js` owns the current records and applies validation before persisting changes. It updates its in-memory snapshot after the transaction succeeds.
- `src/storage/indexed-db.js` manages IndexedDB schema version 1, initialization, transactions, and atomic restore. A revision check protects personal writes from stale tabs.
- `src/views/` renders the selected workspace, and `src/components/` connects forms and dialogs to it.
- `tests/` contains Node tests for data, storage, controllers, rendering, and routing. `fake-indexeddb` is a development-only test dependency.

| Store | Record fields |
| --- | --- |
| `areas` | `id`, `name`, `icon`, `color`, optional `description`, `createdAt`, `updatedAt`, nullable `archivedAt` |
| `goals` | `id`, `areaId`, `title`, `description`, `status`, nullable `targetDate`, `createdAt`, `updatedAt` |
| `activities` | `id`, `areaId`, nullable `goalId`, `title`, `note`, `occurredOn`, nullable `durationMinutes`, `createdAt`, `updatedAt` |
| `settings` | `key`, `value` |

IDs stay stable through edits. Calendar dates use local `YYYY-MM-DD` strings, while creation, update, and archive timestamps use ISO strings. Goal statuses are `not_started`, `in_progress`, `completed`, and `archived`. A backup includes `formatVersion`, `exportedAt`, and all four record collections. The internal initialization marker and workspace revision are excluded.

See [activity behavior and validation](docs/activity-logging.md) and [shared UI components](docs/ui-components.md).
