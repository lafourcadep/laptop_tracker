# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the App

Start the server (choose one):
```bash
python3 server.py
# or
node server.js
```

Then open http://localhost:8000 in a browser. Stop with `Ctrl+C`.

No build step, no dependencies to install.

## Architecture

This is a single-page web app with no framework and no package manager.

**Frontend** (`index.html`, `styles.css`, `app.js`): Vanilla JS/HTML/CSS. `app.js` holds all application logic — data loading, CRUD operations, rendering, and timeline visualization. State is kept in a global `data` object `{ offices, students, assignments }`.

**Data layer**: Three separate JSON files under `data/` (`offices.json`, `students.json`, `assignments.json`). The frontend fetches these directly and writes back via the server API. `data.json` at the root is a legacy artifact and not used by the running app.

**Server** (Python or Node.js, functionally identical): Serves static files and exposes two REST endpoints:
- `POST /api/save/<entity>` — overwrites `data/<entity>.json` with the request body
- `POST /api/archive/<entity>` — appends items to `data_old/<entity>.json`
- `POST /api/upload/photo` — saves a base64-encoded image to `static/`

**Archived data** (`data_old/`): Deleted entities are appended here rather than permanently removed.

**Student photos** (`static/`): Uploaded via the photo endpoint, stored as image files, referenced by path in the student record.

## Data Model

```json
Office:     { "id": "off-N", "name", "location", "capacity" }
Student:    { "id": "stu-N", "name", "email", "studentId", "photo"? }
Assignment: { "id": "asn-N", "studentId", "officeId", "startDate", "endDate" }
```

IDs use prefixed incrementing integers (`off-1`, `stu-2`, etc.).

## Key Constraints

- Offices and students cannot be deleted while they have active assignments.
- Assignments are validated against office capacity for every day in the date range.
- The server must be running for saves to persist; all mutations go through the API.
