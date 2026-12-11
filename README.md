# Crisis Sync

**Low-connectivity emergency reporting & response coordination hub** built with TypeScript, Vite, and TanStack Start.

Crisis Sync keeps field reporters operational when cellular networks drop, fail, or stall—persisting reports locally in `localStorage`, caching the app shell via a Service Worker, prioritizing life-safety incidents on reconnect, and syncing idempotently to a live Coordinator Hub.

---

## Key Features

### Field Reporter Workflow (`/`)
- **Bengaluru Pincode & Locality Search:** Typeahead combobox backed by all **108 Bengaluru pincode entries (`560001`–`562125`)** from `bengaluru_areas_and_pin_codes.txt` (`src/lib/bengaluru-locations.ts`), searchable by 6-digit pincode or locality name.
- **Structured Categorization:** Required **Disaster Type** (`Flood`, `Storm`, `Earthquake`, `Fire`, `Landslide`, `Heatwave`, `Other`) and **Type of Help Needed** (`Medical`, `Rescue`, `Water/Food`, `Shelter`), plus urgency (`1–5`), people affected, and optional notes.
- **Offline-First Outbox (`localStorage`):** Every report is written immediately to `localStorage` with a `crypto.randomUUID()` ID, a unique `idempotencyKey`, `client_timestamp: Date.now()`, and initial `PENDING` status—surviving page refreshes and browser restarts.
- **Service Worker Shell Caching (`public/sw.js`):** Network-first with cache fallback for HTML navigation and `/api/` GET requests, and cache-first for static JS/CSS bundles so offline reloads open cleanly.
- **Priority-First Auto-Sync & Exponential Backoff:** Queued reports flush in triage order (`Medical` and `Rescue` prioritized alongside urgency and people affected) when connectivity returns (`window` `online` or Chaos Simulator recovery), with jittered exponential backoff on transient failures.
- **Outbox Queue Controls & SMS Fallback:** Displays `Pending`, `Syncing`, `Sent`, and `Failed` badges, retry counters, **Retry Now** / **Retry Failed** actions, and **Copy Compact SMS Payload** (`CRISIS-SYNC | <pincode> | <disasterType> | <helpType> | <notes>`) for cellular-data blackouts.

### Floating Network Chaos Simulator
- **Interactive Link Controls:** Offline toggle, **Latency** slider (`0–5000ms`), **Packet Loss** slider (`0–80%`), and 1-click presets (`Healthy · 0% Loss`, `Weak · 30% Loss`, `Storm - 60% Loss`, `Offline`).
- **Live Telemetry Ticker:** Wraps outgoing `/api/reports/sync` requests and logs `DROP`, `RETRY`, `SENT`, and `FAIL` events in real time without interfering with Coordinator Hub traffic.

### Coordinator Hub (`/?view=coordinator`) & Split Demo (`/demo`)
- **Live Priority Queue:** Polls `GET /api/reports` every 3 seconds and sorts incidents dynamically by:
  ```text
  priority_score = (urgency * 15) + (people_affected * 2) + age_in_minutes
  ```
- **Triage & Deduplication:** Highlights `UNASSIGNED` requests and cases untouched for `>10 minutes`, flags nearby (`<100m`) same-category incidents with `possible_duplicate_of`, and surfaces out-of-order arrivals.
- **Filtering, Sorting & Assignment:** Filter by Bengaluru pincode/area, Disaster Type, or Type of Help Needed; sort by Priority Score, Pincode, or Area; assign response teams and update statuses (`Unassigned → Assigned → In Progress → Resolved`).
- **Side-by-Side `/demo` Route & Seed Data:** Renders the Field Reporter + Chaos Simulator alongside the live Coordinator Hub, with a 1-click **Seed Demo Data** button in the header (`POST /api/seed`).

---

## API Endpoints

All endpoints run inside the TanStack Start server (`src/routes/api/`):

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/api/reports/sync` | Accepts a single report or array; deduplicates by `id` and `idempotencyKey`, ignores older `client_timestamp` updates, and flags nearby (`<100m`) same-category reports. |
| `GET` | `/api/reports` | Returns all reports sorted descending by dynamic `priority_score`. |
| `PATCH` | `/api/reports/:id` | Updates `status` and `assigned_to`, and refreshes `last_updated`. |
| `POST` | `/api/seed` | Populates 8 Bengaluru disaster reports (including stale `>15m` unassigned alerts and a `<100m` duplicate pair). |

---

## Tech Stack

- **Frontend:** React 19, TypeScript, TanStack Start / Router / Query, Tailwind CSS v4, Zod
- **Server & Build:** Vite, TanStack Start server routes, Nitro
- **Testing & Linting:** Vitest, Testing Library, Oxlint

---

## Local Development

Requires Node.js (`22+` recommended) and `npm`:

```sh
npm install
npm run dev
```

The dev server starts on **`http://localhost:8080`** (visit `/` for Field Reporter View, `/?view=coordinator` for Coordinator Dashboard, or `/demo` for the side-by-side split view).

### Scripts

```sh
npm test          # Run Vitest unit & integration suite
npm run lint      # Run Oxlint checks
npx tsc --noEmit  # Run TypeScript typechecking
npm run build     # Build client, SSR, and Nitro server bundles
```

---

## Deploying to Vercel

This repository is structured at the root for zero-config Vercel deployments:

1. Import the GitHub repository in Vercel with the default root directory (`.`).
2. Use the standard Vite build command (`npm run build`). Nitro automatically detects `VERCEL=1` and outputs `.vercel/output`.

> **Note:** The default backend store (`src/lib/reports-store.ts`) uses an in-memory `Map` on `globalThis`, which persists across requests on a single warm server instance and resets across cold starts on serverless deployments.
