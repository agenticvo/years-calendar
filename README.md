# years calendar

Plan a whole year on one page: trips, projects, courses, holidays.

Open it: https://years-calendar.vercel.app

- Drag across days to plan something, drag an entry to move it, pull its ends to resize it, click it to edit. On a touch screen, tap a day.
- Two views: one line per month, or a grid with the weekends under each other.
- Light and dark, undo and redo, filter by category.
- Make your own categories with **+ category**: a name and a colour. The pen on a category changes or deletes it.

## Your data

There is no account and no server. Entries are stored in your browser (localStorage) and never leave your device.
Clearing the browser's site data deletes them, so use **export** now and then to keep a copy. **Import** loads it again, also on another device.

## Keys

| Key | Does |
|---|---|
| N | new entry |
| M / G | months / grid |
| D | show or hide titles |
| T | this year |
| ← → ↑ ↓, page up / down | previous or next year |
| Ctrl+Z / Ctrl+Y | undo / redo |

## Run it

It is one static file, `index.html`, plus two fonts. Open it in a browser or put the folder on any static host. No build step.

Fonts: see [fonts/NOTICE.md](fonts/NOTICE.md).
