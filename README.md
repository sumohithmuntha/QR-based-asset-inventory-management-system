# IT Asset & Inventory Management with QR Tagging

Full-stack app for tracking organizational assets (laptops, projectors, monitors, etc.)
with a unique QR tag per asset. Admins manage assets and see utilization analytics;
staff scan a tag with their phone to view/update that asset's status and check it in/out.

## Design

The UI follows a "depot / physical asset tag" visual concept rather than a generic
admin template:
- **Type**: Space Grotesk (headings), Inter (body), JetBrains Mono (asset codes, tags, serials).
- **Color**: ink-navy chrome (`#0b1420`) with a teal accent (`#0f8b7c`).
- **Signature element**: the QR tag renders as a physical die-cut depot tag (dashed
  border, punch hole, tilt-on-hover), and the printed label matches it.
- **Motion**: staggered card entrances, animated count-up numbers on the dashboard,
  a sweeping scanner-beam overlay with corner brackets on the live camera view,
  hover-lift on cards/table rows, and a pulsing LED dot on "Assigned" status badges.
  All animation respects `prefers-reduced-motion`.
- New asset creation is a 3-step wizard (Details → Classification → Review) rather
  than one long form; editing an existing asset stays a single-page form.

## Architecture

```
asset-management/
├── backend/     Express + MySQL API, QR code generation (qrcode)
└── frontend/    React (Vite) admin dashboard + scan page, Recharts, html5-qrcode
```

**How the QR flow works:**
1. When an asset is created, the backend generates a UUID (`asset_tag`) and renders a
   QR code PNG (via the `qrcode` package) encoding a deep link:
   `http://<frontend-url>/scan/<asset_tag>`.
2. That PNG is shown in the admin dashboard and can be printed as a physical label
   (`QRTag.jsx` → "Print Tag").
3. Staff scan the printed tag with any phone camera → opens the scan page directly,
   **or** use the in-app live scanner (`html5-qrcode`) on the Scan page, which reads
   the same URL/UUID and looks the asset up via `GET /api/assets/tag/:assetTag`.
4. From the scan page, staff can check the asset out, return it, or flag it for
   maintenance — all changes are recorded in `assignments` and `status_history`.

## Setup

### 1. Database

```bash
mysql -u root -p < backend/db/schema.sql
```

### 2. Backend

```bash
cd backend
cp .env.example .env   # edit DB credentials + FRONTEND_URL
npm install
npm run seed           # optional: creates sample departments/assets + QR codes
npm run dev             # starts API on http://localhost:4000
```

### 3. Frontend

```bash
cd frontend
npm install
npm run dev             # starts React app on http://localhost:5173
```

Open `http://localhost:5173` for the admin dashboard, or `http://localhost:5173/scan`
on a phone (same network, or deployed) to test tag scanning.

> Camera access requires HTTPS or `localhost`. When deploying, serve the frontend
> over HTTPS so `getUserMedia` works on mobile browsers.

## API Reference

| Method | Route | Description |
|---|---|---|
| GET | `/api/assets` | List assets (filters: `status`, `category`, `department_id`, `q`) |
| POST | `/api/assets` | Create asset (auto-generates QR tag + PNG) |
| GET | `/api/assets/:id` | Get one asset |
| GET | `/api/assets/tag/:assetTag` | Look up asset by scanned QR tag (UUID) |
| PUT | `/api/assets/:id` | Update descriptive fields |
| DELETE | `/api/assets/:id` | Delete asset |
| POST | `/api/assets/:id/assign` | Check out to a person `{ assigned_to, condition_out }` |
| POST | `/api/assets/:id/return` | Check in `{ condition_in, new_status }` |
| POST | `/api/assets/:id/status` | Force a status change `{ status, notes }` |
| GET | `/api/assets/:id/history` | Assignment + status history |
| GET | `/api/departments` | List departments |
| POST | `/api/departments` | Create department |
| GET | `/api/dashboard/summary` | Totals + counts by status |
| GET | `/api/dashboard/utilization` | Per-department status breakdown + utilization % |
| GET | `/api/dashboard/category-breakdown` | Asset counts by category |

## Data model

- **assets** — one row per physical asset, holds current `status`, `department_id`,
  `current_assignee`, and the path to its generated QR PNG.
- **assignments** — one row per checkout/return cycle (who, when, condition in/out).
- **status_history** — audit log of every status transition (Available → Assigned →
  In Maintenance → Retired/Lost).

## Notes / production hardening ideas

- Add authentication (admin login for the dashboard; optionally a lightweight
  staff PIN on the scan page) — this build leaves both routes open for demo purposes.
- Add rate limiting / input validation middleware (e.g. `express-validator`).
- Store QR PNGs in object storage (S3) instead of local disk if deploying to
  multiple instances or an ephemeral filesystem.
- Add pagination to `GET /api/assets` once the fleet grows large.
# QR-based-asset-inventory-management-system
# QR-based-asset-inventory-management-system
# QR-based-asset-inventory-management-system
