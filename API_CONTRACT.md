# Shared API Contract & Architecture Rules

## Folder Ownership (Do NOT cross-edit)
- Laptop A owns: `frontend/src/field/` (Field Form, localStorage Queue, Chaos Simulator)
- Laptop B owns: `backend/` and `frontend/src/coordinator/` (FastAPI/Express, Priority Engine, Coordinator Hub, Split Demo)

## Shared Report JSON Schema
```json
{
  "id": "uuid-v4",
  "disasterType": "Flood | Storm | Earthquake | Fire | Landslide | Heatwave | Other",
  "category": "Medical | Trapped | Food/Water | Infrastructure",
  "incident_type": "Medical | Rescue | Water/Food | Shelter",
  "urgency": 4,
  "people_affected": 12,
  "location": "560034 - Koramangala (1st, 3rd, 4th, 5th, 6th, 7th, 8th Blocks), Jakkasandra",
  "coords": { "lat": 12.9352, "lng": 77.6245 },
  "notes": "Water rising fast",
  "client_timestamp": 1733900000000,
  "status": "UNASSIGNED",
  "assigned_to": null,
  "last_updated": 1733900000000,
  "priority_score": 88,
  "possible_duplicate_of": null
}
```

## Endpoints
- `POST /api/reports/sync`: Accepts a single report or array of reports. Validates `disasterType` and assistance category (`category` / `incident_type`). Deduplicates by `id`, ignores older `client_timestamp`, flags nearby (<100m) same-category reports.
- `GET /api/reports`: Returns all reports sorted by `priority_score` descending.
- `PATCH /api/reports/:id`: Updates `status`, `assigned_to`, and `last_updated`.
- `POST /api/seed`: Populates 8 realistic Bengaluru flood/storm incidents (including stale >15m unassigned reports).
