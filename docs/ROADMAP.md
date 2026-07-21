# PAW — Roadmap

A phased path from an empty repo to the full product. Phases are ordered by
**dependency and value**: get the two logins and the guest/seating core working first
(that's where planners feel relief fastest), then layer on venue, logistics, and the
research-heavy 3D/topography work last.

Each phase is a shippable increment. The heavy 3D + topography features (Plan §3.3) are
deliberately staged late and split into 2.5D-first / full-3D-later so earlier phases
aren't blocked on them.

---

## Phase 0 — Foundations & the two logins
**Goal:** a person can log in as a planner or a customer and land in the right,
correctly-scoped place.

- Monorepo scaffold (`apps/web`, `apps/api`, `packages/shared`), Docker for
  Postgres+PostGIS and Redis.
- Auth: signup/login, `admin|planner|customer` roles, sessions/JWT.
- `Wedding`, `User`, `WeddingMembership`, `FeatureToggles` entities.
- **RBAC + per-wedding ownership guards** (the security-critical core) with integration
  tests.
- Planner can create a wedding and invite the couple; customer logs in to a scoped,
  read-mostly shell.

**Done when:** both login journeys work end-to-end and a customer provably cannot see
another wedding.

---

## Phase 1 — Guests & RSVP (§3.1)
**Goal:** the source of truth that everything downstream reads.

- Guest CRUD, households, group tags (friends/family/work/military), dietary &
  accessibility needs.
- CSV import with de-duplication; manual entry.
- RSVP state machine + live counts (response funnel) over WebSocket.
- Customer view of the list & counts; optional couple-editing gated by
  `coupleCanEditGuests`.

**Done when:** a planner runs a real guest list and confirmed headcount is derived, not
typed.

---

## Phase 2 — Tables & seating (§3.2)
**Goal:** turn confirmed guests into a seating plan that respects conflicts.

- Tables & seats; `SeatingConstraint` ("cannot sit next to", hard vs soft).
- Seating engine v1: greedy construction + local-search improvement, run as a
  background job (`packages/seating`).
- Drag-and-drop manual override with live constraint validation.
- Customer view + **approval** of the proposed plan.

**Done when:** auto-seating produces a plan a planner only needs to tweak, and hard
conflicts are never violated.

---

## Phase 3 — Setup layout & equipment (§3.4, §3.5)
**Goal:** the operational layout and the budgeted equipment list.

- 2D `SetupLayout` with drag-and-drop `PlacedItem`s; tables placed here match seating.
- `EquipmentCatalog` + the rules engine (`packages/equipment-rules`) that auto-generates
  the checklist from headcount/venue/season.
- Pricing, ownership status, and the **Budget** rollup (equipment portion).
- Customer view of layout, checklist, and budget (price visibility gated).

**Done when:** the checklist is generated automatically and the crew could build from
the layout.

---

## Phase 4 — Vendors, navigation, safety & weather (§3.6–§3.9)
**Goal:** logistics and day-of essentials — high value, moderate build cost.

- Vendor directory + per-wedding assignments, statuses, costs (into Budget); customer
  sees confirmed vendors.
- Navigation: venue pins + arrival instructions, **Google Maps / Waze deep links**,
  browser geolocation.
- First-aid points on the map + directions; nearest-hospital lookup.
- Weather: forecast by venue/date, caching + refresh job, alert thresholds that can
  feed equipment recommendations.

**Done when:** a guest can get directions, find first aid, and see the forecast; the
planner tracks every vendor and cost.

---

## Phase 5 — Venue 2.5D & optimal-location scoring (§3.3, part 1)
**Goal:** the explainable venue selection, without full 3D yet.

- `Venue` + `VenueFeature` geometry in PostGIS; 2.5D render (extruded footprints,
  trees/streams/pools as features) in Three.js.
- `CandidateLocation` + topography fetch (elevation/slope/shade) from the terrain
  provider.
- **Optimal-location scoring**: transparent weighted sum across parking, flat terrain,
  shade, price, accessibility, guest/equipment/staff space, with planner-tunable weights
  and a per-parameter breakdown in the UI.

**Done when:** a planner compares candidate spots and the tool *explains* its
recommendation.

---

## Phase 6 — Full 3D venue & customization (§3.3, part 2)
**Goal:** the rich, individual 3D visualization.

- Detailed 3D models (floors, rooms, yard), asset pipeline, customization per venue.
- Richer shade/sun simulation; walkthrough view for the couple.
- Reusable venue library at the agency level.

**Done when:** a venue looks like *itself* in 3D and the couple can explore it.

---

## Phase 7 — Hardening & polish
**Goal:** production-ready.

- PWA/offline for day-of (navigation, layout, first-aid, last forecast).
- Notifications (email/push) for RSVP milestones, approval requests, weather alerts.
- GDPR-style export/delete; audit trail; cost/observability dashboards for metered APIs.
- Accessibility pass, i18n/currency, performance tuning.

---

## Sequencing rationale

- **Value-first:** Guests → Seating is where planners save the most time, so it comes
  before the flashy 3D work.
- **Dependency-first:** RSVP feeds seating and equipment counts; the geometry model
  (Phase 3/5) is shared, so 2D layout work isn't wasted when 3D lands.
- **Risk-last & staged:** the 3D/topography research risk (Plan §5) is isolated to
  Phases 5–6 and split so the product is fully useful before either ships.

## Cross-phase, always-on
Tests (unit on the seating/equipment engines, integration on the auth/ownership guards,
E2E on both login journeys), security reviews, and keeping these docs current as the
build teaches us things.
