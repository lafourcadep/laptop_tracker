# Project Memory

## What this app is
CEA laptop tracker — manages laptops (ordinateurs), personnel (étudiants), and assignments with a timeline view. Served via `python3 server.py` or `node server.js` on port 8000. No build step.

## Data model

**Laptop (offices.json):**
```json
{
  "id": "dell_SN12345",
  "name": "Dell SN12345",
  "brand": "Dell",
  "year": 2023,
  "serialNumber": "SN12345",
  "autorisationSortie": "oui"|"non",
  "autorisationDate": "2024-01-15",
  "autorisationNumero": "ACC-001",
  "capacity": 1
}
```

**Personnel (students.json):** `{ id, name, encadrant, badgeId, departement, service, laboratoire, photo? }`

**Assignment (assignments.json):** `{ id, studentId, officeId, startDate, endDate }`

## Key architecture notes
- `offices` = laptops throughout the code (internal naming kept for backward compat)
- `capacity` is always 1 for laptops (one user per laptop at a time)
- `data/` folder holds live JSON; `data_old/` holds archived (deleted) items
- Photos stored in `static/`, uploaded via `POST /api/upload/photo`

## CSS conventions
- `.form` uses `display:flex; flex-wrap:nowrap` — use `display:contents` on toggle wrappers inside it
- `.btn-icon`: `padding: 4px 8px`, `font-size: 1.3em` — match this for badge sizing
- `.autorisation-badge.oui` = green `#28a745`, `.autorisation-badge.non` = red `#dc3545`
- Timeline: `.timeline-cell.available` = green, `.timeline-cell.full` = `#f8d7da` (light red)
- Avatar border and name color are black (user preference, changed from white)

## Timeline behaviour
- Empty cell → green + "Disponible" text
- Assigned cell → light red + avatar + person name below avatar (`.timeline-avatar-name`, black, 10px)
- No occupancy count shown (was removed)

## UI language
- Tab labels: Ordinateurs / Personnel / Affectations / Planning
- Page title: "Gestion des Ordinateurs Portables"
- All user-facing strings are in French
