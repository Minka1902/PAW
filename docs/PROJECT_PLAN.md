# PAW — Project Plan

**Product:** PAW ("Plan A Wedding") — a wedding-planning workbench for professional
planners, with a companion read-mostly experience for the couple.

**Document status:** Living plan. Last updated as part of initial project planning.

---

## 1. Vision & goals

Wedding planners juggle dozens of moving parts across many events at once: guest lists
that change daily, seating politics, venues with real physical constraints, a small army
of vendors, equipment budgets, logistics, and safety. Today most of this lives in
spreadsheets, chat threads, and the planner's head.

**PAW's goal:** give the planner one workbench that turns the messy parts —
seating conflicts, venue selection, equipment budgeting, day-of logistics — into
guided, semi-automated workflows, and give the couple a clean window into their own
wedding so they stop asking "what's the status of…?"

### Success looks like
- A planner can run a whole wedding end-to-end in PAW without falling back to a
  spreadsheet.
- Auto-seating produces a plan a human only needs to *tweak*, not build from scratch.
- The couple self-serves answers (RSVP counts, vendor list, directions, weather)
  instead of messaging the planner.

### Non-goals (for now)
- Payment processing / invoicing between couple and planner (integrate later).
- A public wedding-website / RSVP microsite for guests (Phase 4+ candidate).
- A native mobile app — we start responsive web, PWA-capable.

---

## 2. Users & roles

PAW has **two authenticated roles** at launch, plus a system role.

### 2.1 Planner
The primary user. Owns the work. A planner belongs to an **agency** (even a
one-person agency) and is assigned to one or more **weddings**.

Can:
- Create weddings and invite the couple.
- Manage everything in every feature area for their assigned weddings.
- Import guests, run auto-seating, analyze venues, build layouts, manage vendors,
  generate equipment checklists, configure navigation & safety, monitor weather.
- Control what the couple can see/do per wedding (feature toggles & permissions).

### 2.2 Customer (the couple)
The client. Read-mostly, scoped to **their own wedding only**. Two people can share
one wedding (bride/groom/partners) — modeled as multiple customer accounts linked to
the same wedding.

Can:
- View guest list & live RSVP counts; optionally add/edit their own guests if the
  planner enables it.
- View and **approve** the proposed seating plan (approval is a first-class action
  so the planner knows it's signed off).
- View the 3D venue and final setup layout.
- View the equipment checklist and budget summary (amounts visible only if planner
  enables it).
- View confirmed vendors and their contact details.
- Open turn-by-turn navigation (Google Maps / Waze), see the first-aid point, and
  check the day-of weather.

Cannot:
- See other weddings, pricing internals the planner hides, vendor contracts/margins,
  or anything for another couple.

### 2.3 Admin (system)
Manages agencies, users, billing for the SaaS itself, and feature flags. Not a
day-to-day planning role; included so RBAC is designed correctly from day one.

### 2.4 Permission model
- **RBAC** by role (`admin`, `planner`, `customer`).
- **Resource ownership**: every domain object hangs off a `wedding_id`; access is
  granted only if the user is (a) an admin, (b) a planner assigned to that wedding, or
  (c) a customer linked to that wedding.
- **Per-wedding feature toggles**: the planner decides, per wedding, which panels and
  actions the couple gets (e.g., "couple may edit guests", "couple may see prices").

See [`ARCHITECTURE.md`](ARCHITECTURE.md) §Auth for enforcement details.

---

## 3. Feature specifications

Each feature is written as: what it does, planner capabilities, customer capabilities,
and the notable technical pieces. Detailed entities live in
[`DATA_MODEL.md`](DATA_MODEL.md).

### 3.1 Guests — RSVP management
**What:** the source of truth for who's invited and who's coming. Everything
downstream (seating, equipment counts, catering headcount) derives from here.

- **Planner:** add/import guests (CSV + manual), organize into households and groups,
  capture dietary restrictions, accessibility needs, +1s and children, and contact
  info. Send invitations and track RSVP state (`invited → responded → confirmed /
  declined / maybe`). See live counts and a response funnel.
- **Customer:** view the list and live counts; if enabled, add or edit their own
  guests and reconcile duplicates.
- **Tech notes:** RSVP link tokens per guest (for later public RSVP); bulk import with
  fuzzy de-duplication; every count that seating/equipment depend on is derived from
  RSVP state so numbers never drift.

### 3.2 Tables — seating & conflicts
**What:** turn a confirmed guest list into a seating plan that respects hard
constraints and soft preferences.

- **Planner:**
  - Define **tables** (shape, seat count) and assign them to zones in the layout.
  - Set **"cannot sit next to"** / **"cannot share a table"** constraints — hard rules
    for real conflicts (e.g., feuding relatives, exes).
  - Set **grouping** preferences — keep *friends / family / work / military* cohorts
    together where possible.
  - Run **automatic seating**: the solver assigns confirmed guests to seats honoring
    hard constraints first, then optimizing soft groupings and household adjacency.
  - Manually drag-and-drop to override; the plan re-validates constraints live.
- **Customer:** view the proposed plan and **approve** it (or leave comments).
- **Tech notes:** modeled as a **constraint-satisfaction / optimization problem** —
  hard constraints (conflicts, capacity) are inviolable; soft constraints (group
  cohesion, keep households together, honor VIP tables) are weighted in an objective
  function. Runs server-side; see [`ARCHITECTURE.md`](ARCHITECTURE.md) §Seating engine.

### 3.3 Venue Area — 3D visualization, topography & optimal-spot analysis
**What:** understand the physical site and pick the best place to hold the event.

- **3D visualization:** render the venue in 3D — floors, rooms, yard, and natural
  features (trees, streams, pools) — with customization so each venue is individual.
  The planner uses it to reason about flow, sightlines, and where the setup goes.
- **Location & topography analysis:** pull elevation/terrain and map data for the
  currently open map area; surface slope, flat areas, shade, and access.
- **Optimal-location scoring:** score candidate spots on the open map by a weighted
  average across parameters: **parking, flat terrain, shade, price, accessibility,
  space for guests, space for equipment, space for staff.** Rank and recommend.
- **Planner:** build/import the 3D model, tune parameter weights, compare candidate
  spots, lock in a venue.
- **Customer:** explore the 3D venue (read-only) and see the chosen location.
- **Tech notes:** 3D via WebGL (Three.js / react-three-fiber); terrain & elevation
  from a maps/terrain provider; scoring is a transparent weighted-sum so the planner
  can see *why* a spot ranked where it did. This is the most research-heavy area —
  phased (see Roadmap): 2.5D footprint first, full 3D + topography later.

### 3.4 Setup — area map with equipment placement
**What:** the operational layout — an editable 2D map of the chosen area with every
piece of equipment placed where it goes (stage, bar, dance floor, tables, generators,
restrooms, catering line, etc.).

- **Planner:** drag equipment and tables onto the map, snap to zones, check clearances
  and capacities; this layout is what the crew builds from on the day.
- **Customer:** view the final layout.
- **Tech notes:** shares the geometry/coordinate model with Venue Area so tables placed
  here line up with seating in §3.2. Exportable as a printable setup sheet.

### 3.5 Equipment — automatic checklist + pricing
**What:** from the event's parameters (guest count, venue, vendor selections, season),
generate the equipment the wedding needs and what it costs.

- **Planner:** review the auto-generated checklist (chairs, tables, linens, lighting
  rigs, sound, power, tents, heaters/coolers, restrooms…), adjust quantities, attach
  prices (catalog defaults or custom quotes), mark items owned/rented/ordered, and see
  a running budget.
- **Customer:** view the checklist and budget summary (line-item prices only if the
  planner enables it).
- **Tech notes:** a **rules engine** maps event parameters → required items and
  quantities (e.g., seats = confirmed guests + buffer; power = sum of vendor draw).
  Backed by a maintainable equipment catalog with default pricing.

### 3.6 Vendor Management
**What:** manage everyone hired for the event — **DJ, catering, lighting, sound,
equipment suppliers, kitchen, waitstaff, production, makeup, hairstyling.**

- **Planner:** maintain a vendor directory, assign vendors to a wedding by category,
  track status (`shortlisted → contacted → booked → confirmed → paid`), store
  contracts, contacts, call times, and costs (which feed the budget).
- **Customer:** view the confirmed vendors and their contact info for their wedding.
- **Tech notes:** vendor costs roll into the same budget as equipment; call
  times/arrival windows can feed the day-of schedule and navigation.

### 3.7 Navigation
**What:** get everyone to the right place. Arrival instructions + map + GPS, with
one-tap handoff to the apps people already use.

- **Planner:** set the precise venue pin(s), write arrival instructions (gate, parking,
  drop-off), and define separate pins for guests vs vendors/crew if needed.
- **Customer / guests:** see the map and instructions, and open **turn-by-turn in
  [Google Maps](https://maps.google.com) or [Waze](https://www.waze.com)** via deep
  links using the venue coordinates.
- **Tech notes:** we don't reinvent routing — we own the pin + instructions and hand
  off to Google Maps / Waze via their URL schemes. GPS = browser geolocation for
  "navigate from my location."

### 3.8 First Aid Location
**What:** safety. Where's the nearest medical help.

- **Planner:** place the on-site first-aid point(s) and record the nearest hospital /
  urgent care.
- **Customer / guests:** see the first-aid point on the venue map and get directions to
  it (same Google Maps / Waze handoff as Navigation).
- **Tech notes:** modeled as typed map points on the venue; nearest-hospital can be
  looked up via the maps provider's places API.

### 3.9 Weather integration
**What:** the wedding is often outdoors — weather drives real decisions (tents,
heaters, plan B).

- **Planner:** see the forecast for the venue location and wedding date; set alert
  thresholds (rain %, wind, temperature) that flag equipment implications (e.g., high
  rain → recommend tent in §3.5).
- **Customer:** see the day-of forecast for their wedding.
- **Tech notes:** pull from a weather API by venue lat/long + date; cache and refresh;
  the forecast can influence equipment recommendations and day-of alerts.

---

## 4. Cross-cutting concerns

- **Budget:** equipment (§3.5) + vendor costs (§3.6) roll up into one budget view per
  wedding; the planner controls whether the couple sees amounts.
- **Notifications:** RSVP milestones, seating approval requests, weather alerts, vendor
  status changes — in-app first, email/push later.
- **Audit & approvals:** customer approvals (seating, vendor list) are recorded events
  so there's a clear "the couple signed off on this" trail.
- **Internationalization:** dates, currency, and units are configurable; the sample
  data ("military" as a guest group) suggests markets where that's a common cohort.
- **Offline / day-of:** navigation, layout, first-aid, and weather should degrade
  gracefully on a spotty venue connection (PWA caching) — a Roadmap item.

---

## 5. Key risks & how we de-risk them

| Risk | Why it's hard | Mitigation |
|---|---|---|
| **3D venue + topography** (§3.3) | Real 3D modeling and terrain analysis is a large, specialized effort | Phase it: start with 2D/2.5D layouts and a transparent scoring table; add true 3D and elevation data later. Keep the coordinate model shared so 2D work isn't thrown away. |
| **Auto-seating quality** (§3.2) | Constraint optimization can produce "technically valid" but socially odd plans | Hard vs soft constraints; always allow manual override; make the objective weights visible and tunable; validate live. |
| **Third-party API cost/limits** (maps, weather, terrain) | Metered APIs can get expensive at scale | Abstract providers behind our own interfaces; cache aggressively (weather, geocoding, terrain tiles); make providers swappable. |
| **Scope** | Nine rich feature areas | MVP prioritizes Guests → Tables → Setup/Equipment → Vendors → Navigation/Weather; the heavy 3D/topography work is explicitly later (see Roadmap). |
| **Data privacy** | Guest PII, couple data | Strict per-wedding ownership; encryption at rest; least-privilege customer role; export/delete for GDPR-style requests. |

---

## 6. What "done" means for the plan

This planning phase delivers: this document, the [architecture](ARCHITECTURE.md), the
[data model](DATA_MODEL.md), and a phased [roadmap](ROADMAP.md). Implementation starts
at Phase 0 in the roadmap (auth, the two logins, and the wedding/guest core).
