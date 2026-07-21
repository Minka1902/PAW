# PAW — Architecture

How PAW is built, and how the hard parts (auth for two roles, the seating engine, 3D +
geo, external integrations) actually work. Pair this with
[`DATA_MODEL.md`](DATA_MODEL.md) and [`PROJECT_PLAN.md`](PROJECT_PLAN.md).

---

## 1. High-level shape

PAW is a web application with a clear split:

```
┌──────────────────────────────────────────────────────────────┐
│                        Client (browser)                       │
│  React + TypeScript SPA/PWA                                    │
│   • Planner workspace        • Customer (couple) view         │
│   • 3D venue (WebGL)          • Map + layout editor            │
└───────────────┬──────────────────────────────────────────────┘
                │ HTTPS / JSON (REST) + WebSocket (live updates)
┌───────────────┴──────────────────────────────────────────────┐
│                      API / Application layer                   │
│  Node.js (NestJS)  — RBAC + per-wedding ownership guards       │
│  Modules: Auth · Guests · Seating · Venue · Setup · Equipment  │
│           · Vendors · Navigation · Safety · Weather · Budget   │
│  Seating engine (constraint solver)                            │
│  Integration adapters (Maps · Terrain · Weather)  ── cached    │
└───────────────┬───────────────────────────┬──────────────────┘
                │                            │
        ┌───────┴────────┐          ┌────────┴─────────┐
        │  PostgreSQL     │          │ External APIs    │
        │  + PostGIS      │          │ Maps / Waze      │
        │  (geospatial)   │          │ Terrain/elevation│
        │  Redis (cache)  │          │ Weather          │
        └────────────────┘          └──────────────────┘
```

**Why this shape:** a single well-structured backend (modular monolith) is the right
call for a product at this stage — fast to build, easy to reason about, and the module
boundaries above map cleanly to future services if any one area (e.g., the seating
engine or 3D processing) needs to scale independently.

---

## 2. Recommended tech stack

| Layer | Choice | Why |
|---|---|---|
| Frontend | **React + TypeScript**, Vite, **Next.js** optional for SSR | Mature ecosystem, strong typing across a large UI surface |
| Styling / UI | Tailwind CSS + a component library (e.g. shadcn/ui) | Fast, consistent, accessible |
| 3D | **Three.js** via **react-three-fiber** + drei | The standard for WebGL in React; declarative scene graph |
| Maps | **Mapbox GL JS** (or MapLibre + tiles) | Vector maps, terrain/elevation, custom layers; Google/Waze used for *routing handoff* only |
| State/data | TanStack Query + a light store (Zustand) | Server-state caching + local UI state |
| Backend | **Node.js + NestJS** (TypeScript) | Shared language with frontend, modules/guards fit RBAC well |
| ORM | **Prisma** | Type-safe schema + migrations |
| Database | **PostgreSQL + PostGIS** | Relational core + first-class geospatial for venue/topography |
| Cache/queue | **Redis** | Cache weather/terrain/geocoding; background jobs |
| Auth | JWT (access + refresh) or session cookies; RBAC guards | See §4 |
| Realtime | WebSocket (Socket.IO / NestJS gateway) | Live RSVP counts, seating updates, alerts |
| Jobs | BullMQ (Redis) | Async seating runs, weather refresh, imports |

> The stack is a recommendation, not a hard requirement — the module boundaries and
> data model matter more than the specific frameworks. Keep the same language on both
> ends (TypeScript) to share types and validation.

---

## 3. Backend modules

Each maps to a feature area in the plan and owns its slice of the schema:

- **Auth** — accounts, roles, sessions, per-wedding membership.
- **Weddings** — the aggregate root; every other entity references a `wedding`.
- **Guests** — guests, households, groups, RSVP state, import.
- **Seating** — tables, seats, constraints, and the solver (see §5).
- **Venue** — venue geometry, features (trees/streams/pools), candidate locations,
  topography analysis, optimal-spot scoring (see §6).
- **Setup** — the equipment-placement layout over the chosen area.
- **Equipment** — catalog, the rules engine that generates checklists, pricing.
- **Vendors** — directory, per-wedding assignments, status, contracts.
- **Navigation** — venue pins, arrival instructions, Maps/Waze deep links.
- **Safety** — first-aid points, nearest hospital lookup.
- **Weather** — forecast fetch/cache, alert thresholds.
- **Budget** — rolls up equipment + vendor costs; enforces visibility to customer.

---

## 4. Auth & authorization (the two logins)

The "login as planner / login as customer" requirement is an **authorization** design,
not two separate apps. One auth system, one login screen, role-driven experience.

### Roles
`admin` · `planner` · `customer` (see [`PROJECT_PLAN.md`](PROJECT_PLAN.md) §2).

### Enforcement — three layers, checked in order
1. **Authentication:** valid session/JWT → we know *who* you are.
2. **Role check (RBAC):** does your role permit this *kind* of action? (e.g., only
   `planner`/`admin` may run auto-seating.)
3. **Ownership check:** are you allowed to touch *this specific wedding*? Resolved via
   a `wedding_membership` join:
   - `admin` → all weddings.
   - `planner` → weddings where they're assigned.
   - `customer` → the one (or few) weddings they're linked to.

Implemented as NestJS **guards** (`@Roles()` + a `WeddingOwnershipGuard`) so every
endpoint declares its requirements and nothing leaks by default. Every domain query is
scoped by `wedding_id` at the repository layer — defense in depth so a missing guard
can't expose another couple's data.

### Per-wedding feature toggles
The planner controls what the couple sees/does per wedding (e.g., "couple may edit
guests", "couple may see prices"). Stored on the wedding; checked alongside the role in
the guard and reflected in the customer UI (panels hidden, actions disabled).

### The customer experience
The customer logs in through the same door and lands in a **scoped, read-mostly**
workspace for their wedding only — approvals (seating sign-off) are the main write
actions, plus optional guest editing when enabled.

---

## 5. Seating engine (§3.2)

Auto-seating is a **constraint-satisfaction / optimization** problem.

- **Inputs:** confirmed guests (from RSVP), tables & capacities, hard constraints
  ("cannot sit next to" / "cannot share table"), soft preferences (keep groups —
  friends/family/work/military — together, keep households adjacent, VIP tables).
- **Model:** assign each confirmed guest to a seat such that:
  - **Hard constraints are inviolable** — capacity, and conflict pairs never share a
    table (or never sit adjacent, per the constraint's strictness).
  - **Soft constraints are optimized** — a weighted objective rewards group cohesion,
    household adjacency, and honored preferences; the solver maximizes total score.
- **Approach:** start with a greedy constructive heuristic (seat households and groups
  into tables honoring conflicts), then improve with local search (swap/relocate guests
  to raise the objective). This scales to real weddings (hundreds of guests) and returns
  fast. A full CP/ILP solver can replace the heuristic later if needed — the interface
  stays the same.
- **Execution:** runs as a **background job** (BullMQ); the client shows progress and
  gets the result over WebSocket. Always **manually overridable** — drag-and-drop
  re-validates hard constraints live and recomputes the score.

---

## 6. Venue, 3D & topography (§3.3) — phased

This is the most research-heavy area, so the architecture keeps it **decoupled and
phased** (see [`ROADMAP.md`](ROADMAP.md)):

- **Geometry model:** a venue is a set of typed shapes/points in a local coordinate
  space (buildings, rooms, zones, and features: trees, streams, pools). Stored with
  **PostGIS** so the *same* geometry powers 2D layout (§3.4) and 3D rendering.
- **2.5D first:** render footprints and heights in Three.js (extruded shapes) — cheap,
  useful, and shares data with the setup map. Full detailed 3D models come later.
- **Topography analysis:** fetch elevation/terrain tiles for the open map area (Mapbox
  Terrain-RGB or an elevation API), derive slope/flatness and shade (from sun angle +
  obstructions), and store the analysis per candidate location.
- **Optimal-location scoring:** a **transparent weighted sum** over normalized
  parameters — parking, flat terrain, shade, price, accessibility, guest space,
  equipment space, staff space. Weights are planner-tunable; the UI shows each
  parameter's contribution so a recommendation is explainable, never a black box.

---

## 7. External integrations (adapter pattern)

Every third-party dependency sits behind our own interface so it's swappable and
cacheable:

| Integration | Used for | Notes |
|---|---|---|
| **Maps provider** (Mapbox/MapLibre) | Base map, pins, terrain/elevation, places (nearest hospital) | Cache tiles & geocoding in Redis |
| **Google Maps / Waze** | Turn-by-turn **handoff** (Navigation §3.7, First Aid §3.8) | URL/deep-link schemes with venue lat/long — no routing built in-house |
| **Weather API** | Forecast by lat/long + date (§3.9) | Cache per location/day; scheduled refresh job |
| **Browser Geolocation** | "Navigate from my location" | Client-side, permission-gated |

Deep-link examples (conceptual): Google Maps
`https://www.google.com/maps/dir/?api=1&destination=<lat>,<lng>` and Waze
`https://www.waze.com/ul?ll=<lat>,<lng>&navigate=yes`.

---

## 8. Non-functional concerns

- **Security:** HTTPS everywhere; secrets in a vault/env, never in the repo; PII
  encrypted at rest; least-privilege customer role; rate-limiting on auth and public
  RSVP endpoints.
- **Privacy:** per-wedding data isolation; export & delete flows for guest/couple data.
- **Performance:** cache metered APIs; paginate guest lists; run seating & imports async.
- **Reliability / day-of:** PWA caching so navigation, layout, first-aid, and the last
  forecast survive a spotty venue connection.
- **Testing:** unit tests on the rules/seating engines (deterministic given inputs),
  integration tests on the RBAC/ownership guards (the security-critical path), E2E on the
  two login journeys.
- **Observability:** structured logs, error tracking, and metrics on API cost
  (maps/weather calls) so spend stays visible.

---

## 9. Repository layout (proposed)

```
paw/
├── README.md
├── docs/                  # this plan
├── apps/
│   ├── web/               # React + TS frontend (planner + customer)
│   └── api/               # NestJS backend (modules from §3)
├── packages/
│   ├── shared/            # shared TS types, validation, deep-link helpers
│   ├── seating/           # the constraint solver (framework-agnostic)
│   └── equipment-rules/   # the checklist rules engine
└── infra/                 # docker-compose (Postgres+PostGIS, Redis), migrations
```

A monorepo keeps the shared types (guest, wedding, geometry) in one place used by both
the planner and customer frontends and the API.
