# Shared API Contract & Architecture Rules

## Folder Ownership (Do NOT cross-edit)
- Laptop A owns: `frontend/src/field/` (Field Form, localStorage Queue, Chaos Simulator)
- Laptop B owns: `backend/` and `frontend/src/coordinator/` (FastAPI/Express, Priority Engine, Coordinator Hub, Split Demo)

## Shared Report JSON Schema
{
  "id": "uuid-v4",
  "category": "Medical | Trapped | Food/Water | Infrastructure",
  "urgency": 4,
  "people_affected": 12,
  "location": "Sector 4 Bridge",
  "coords": { "lat": 12.925, "lng": 77.546 },
  "notes": "Water rising fast",
  "client_timestamp": 1733900000000,
  "status": "UNASSIGNED",
  "assigned_to": null,
  "last_updated": 1733900000000,
  "priority_score": 88,
  "possible_duplicate_of": null
}

## Endpoints
- `POST /api/reports/sync`: Accepts array of reports. Deduplicates by `id`, ignores older `client_timestamp`, flags nearby (<100m) same-category reports.
- `GET /api/reports`: Returns all reports sorted by `priority_score` descending.
- `PATCH /api/reports/:id`: Updates `status`, `assigned_to`, and `last_updated`.
- `POST /api/seed`: Populates 8 realistic flood incidents (including stale >10m unassigned reports).
