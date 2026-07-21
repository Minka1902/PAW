# PAW — Plan A Wedding

> A workbench for wedding planners: manage guests, seating, venues, vendors, equipment,
> navigation, safety, and weather — all in one place — while giving the couple a clean,
> read‑mostly window into their own event.

PAW is a role-based web application. **Planners** run the day-to-day work across many
weddings; **customers** (the couple) log in to a focused view of *their* wedding to
confirm details, approve decisions, and find their way on the day.

---

## Two logins, two experiences

| | **Planner** | **Customer** (the couple) |
|---|---|---|
| Scope | All weddings they manage | Only their own wedding |
| Guests / RSVP | Full CRUD, import, send & track RSVPs | View list, watch RSVP counts, add their own guests (if enabled) |
| Tables & seating | Build tables, set conflicts, run auto-seating | View/approve the proposed seating |
| Venue & setup | Analyze locations, build 3D layout, place equipment | View the 3D venue and final layout |
| Equipment | Generate checklist, set pricing, mark ordered | View checklist & budget summary |
| Vendors | Add, assign, track contracts & payments | View confirmed vendors & contacts |
| Navigation | Configure arrival instructions & pins | Open turn-by-turn in Google Maps / Waze |
| First aid | Place & manage safety points | See nearest first-aid location |
| Weather | Monitor forecast, set alerts | See the day-of forecast |

Access is enforced by **role-based access control (RBAC)** plus **per-wedding
ownership** — a customer can never see another couple's data, and a planner only sees
weddings assigned to them or their agency.

---

## Feature areas

1. **Guests** — RSVP management (invite, track, dietary needs, +1s, groups).
2. **Tables** — "cannot sit next to" conflicts, automatic seating from RSVPs, table
   grouping (friends, family, work, military).
3. **Venue Area** — 3D visualization of the site (floors, rooms, yard, trees, streams,
   pools), location & topography analysis, optimal-spot scoring across parameters.
4. **Setup** — Area map with all equipment placement.
5. **Equipment** — Automatic equipment checklist + pricing.
6. **Vendor Management** — DJ, catering, lighting, sound, kitchen, waitstaff,
   production, makeup, hairstyling.
7. **Navigation** — Arrival instructions + map + GPS + Google Maps / Waze deep links.
8. **First Aid Location** — nearest safety point, on the map and as directions.
9. **Weather** — forecast integration with day-of alerts.

---

## Documentation

| Doc | What's in it |
|---|---|
| [`docs/PROJECT_PLAN.md`](docs/PROJECT_PLAN.md) | The master plan: vision, roles, every feature spec'd, risks |
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | Tech stack, services, auth, how the hard parts (3D, seating, geo) work |
| [`docs/DATA_MODEL.md`](docs/DATA_MODEL.md) | Entities, relationships, and the core schema |
| [`docs/ROADMAP.md`](docs/ROADMAP.md) | Phased delivery from MVP to full product |

Start with the [Project Plan](docs/PROJECT_PLAN.md).

---

## Status

📋 **Planning.** This repository currently contains the project plan and architecture.
Implementation is tracked in [`docs/ROADMAP.md`](docs/ROADMAP.md).
