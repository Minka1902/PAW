# PAW — Data Model

The core entities, how they relate, and the fields that matter. This is the shared
vocabulary behind [`PROJECT_PLAN.md`](PROJECT_PLAN.md) and
[`ARCHITECTURE.md`](ARCHITECTURE.md). It's technology-neutral — expressed here as
entities; the implementation maps it to Postgres/PostGIS via Prisma.

Everything that belongs to an event hangs off **`Wedding`**, and access is scoped by it
(see Architecture §4). `*` = geospatial (PostGIS).

---

## 1. Entity relationship overview

```
Agency ──< User
                 \
User ──< WeddingMembership >── Wedding ──1─ FeatureToggles
 (role)                          │
                                 ├──< Guest ──< (household, group, rsvp)
                                 │       └──< DietaryNeed
                                 ├──< Table ──< Seat ──1 Guest (assignment)
                                 ├──< SeatingConstraint (guest ↔ guest)
                                 ├──< SeatingPlan ──< SeatAssignment ──1 Approval
                                 ├──1 Venue* ──< VenueFeature*  (tree/stream/pool…)
                                 │        └──< CandidateLocation* ──< LocationScore
                                 ├──1 SetupLayout ──< PlacedItem*  (equipment on map)
                                 ├──< EquipmentItem  (checklist + price)   ──┐
                                 ├──< VendorAssignment >── Vendor           ─┤─> Budget
                                 ├──< NavigationPoint* (venue pin, arrival) │
                                 ├──< SafetyPoint* (first aid, hospital)    │
                                 └──1 WeatherSnapshot (forecast cache)      │
                                                                       Budget (rollup)
```

---

## 2. Identity & access

### Agency
The planning business (may be a single planner).
`id · name · settings`

### User
Any human who logs in.
`id · agencyId? · email · passwordHash · displayName · role(admin|planner|customer) ·
createdAt`
- Planners have an `agencyId`; customers don't.

### WeddingMembership
Join table linking a user to a wedding — this is what powers the ownership check.
`id · userId · weddingId · relation(planner|customer_partner|customer_guest_admin)`
- A wedding can have several planners and up to two (or more) customer partners.

### FeatureToggles
Per-wedding switches the planner controls for the couple.
`weddingId · coupleCanEditGuests · coupleCanSeePrices · coupleCanSeeVendorCosts ·
coupleCanApproveSeating · …`

---

## 3. Wedding (aggregate root)

### Wedding
`id · agencyId · title · date · status(planning|confirmed|completed|archived) ·
guestCountEstimate · currency · locale · createdAt`
- Every entity below carries `weddingId`; all queries are scoped by it.

---

## 4. Guests & RSVP (§3.1)

### Guest
`id · weddingId · householdId? · fullName · email? · phone? · side(partner_a|partner_b|both) ·
isPlusOne · isChild · groupTags[] · rsvpStatus(invited|responded|confirmed|declined|maybe) ·
rsvpToken · respondedAt? · notes`
- `groupTags` are the cohorts used by seating: **friends, family, work, military**, etc.
- `rsvpToken` reserved for a future public RSVP microsite.

### Household
Guests who arrive/seat together (a family, a couple).
`id · weddingId · label`

### DietaryNeed
`id · guestId · type(vegetarian|vegan|gluten_free|allergy|kosher|halal|other) · detail`

### AccessibilityNeed
`id · guestId · type(wheelchair|hearing|visual|other) · detail`
- Feeds seating (place near ramps/exits) and setup.

**Derived counts** (not stored — computed from `rsvpStatus`): confirmed headcount,
response funnel, child count. Seating and equipment read these so numbers never drift.

---

## 5. Tables & seating (§3.2)

### Table
`id · weddingId · label · shape(round|rectangular|…) · capacity · zoneId? · position*`
- `position` links the table to a spot in the Setup/Venue layout.

### Seat
`id · tableId · index`

### SeatingConstraint
The "cannot sit next to" rules — the heart of conflict management.
`id · weddingId · guestAId · guestBId · type(cannot_share_table|cannot_be_adjacent|
must_share_table|must_be_adjacent) · strictness(hard|soft) · reason?`
- `hard` = inviolable (major conflicts). `soft` = preference the solver optimizes.

### SeatingPlan
A generated (or hand-built) arrangement; a wedding can hold several drafts.
`id · weddingId · status(draft|proposed|approved) · objectiveScore · generatedAt · generatedBy`

### SeatAssignment
`id · seatingPlanId · seatId · guestId`

### Approval
Customer sign-off — a first-class recorded event.
`id · weddingId · subjectType(seating_plan|vendor_list|layout) · subjectId ·
approvedByUserId · approvedAt · comment?`

---

## 6. Venue, topography & location (§3.3)

### Venue *
`id · weddingId · name · geometry*(footprints, floors, rooms as PostGIS) ·
model3dRef?(asset for detailed 3D) · centroid*`

### VenueFeature *
Natural & built features that make each venue individual.
`id · venueId · type(tree|stream|pool|building|room|yard|path|…) · geometry* · height? ·
meta(json)`

### CandidateLocation *
A spot being evaluated on the open map.
`id · weddingId · label · geometry* · terrain(json: slope, flatness, elevation) ·
shadeIndex · createdAt`

### LocationScore
The transparent, explainable scoring behind optimal-spot selection.
`id · candidateLocationId · parameter(parking|flat_terrain|shade|price|accessibility|
guest_space|equipment_space|staff_space) · rawValue · normalized · weight · weighted`
- The recommendation = the candidate with the highest **average of `weighted`**; storing
  each parameter row is what lets the UI show *why* a spot won.

---

## 7. Setup layout & equipment (§3.4, §3.5)

### SetupLayout
The operational map for the chosen area.
`id · weddingId · venueId · name · scale · updatedAt`

### PlacedItem *
An instance of equipment (or a table) placed on the layout.
`id · setupLayoutId · equipmentItemId? · tableId? · position* · rotation · label`

### EquipmentCatalog
Reusable catalog with default pricing (agency-wide).
`id · agencyId · name · category(seating|tables|lighting|sound|power|tenting|climate|
sanitation|decor|…) · defaultUnitPrice · powerDraw? · spec(json)`

### EquipmentItem
A checklist line for a specific wedding (auto-generated, then adjusted).
`id · weddingId · catalogId? · name · category · quantity · unitPrice ·
ownership(owned|rented|to_order|ordered) · autoGenerated · note`
- The **rules engine** (Architecture §3/§5) creates these from event parameters
  (headcount, venue, vendors, season, weather) then the planner edits.

---

## 8. Vendors (§3.6)

### Vendor
Directory entry (reusable across weddings).
`id · agencyId · name · category(dj|catering|lighting|sound|equipment|kitchen|waitstaff|
production|makeup|hairstyling) · contactName · phone · email · notes`

### VendorAssignment
A vendor hired for a specific wedding.
`id · weddingId · vendorId · category · status(shortlisted|contacted|booked|confirmed|paid) ·
cost · callTime? · arrivalWindow? · contractRef? · notes`
- `cost` feeds the Budget; `callTime`/`arrivalWindow` can feed the day-of schedule and
  navigation.

---

## 9. Navigation & safety (§3.7, §3.8)

### NavigationPoint *
`id · weddingId · type(venue_entrance|guest_parking|vendor_entrance|dropoff) ·
position* · label · instructions`
- Deep-links to Google Maps / Waze are generated from `position`.

### SafetyPoint *
`id · weddingId · type(first_aid|nearest_hospital|fire_extinguisher|emergency_exit) ·
position* · label · phone? · notes`
- `nearest_hospital` can be populated from the maps provider's places API.

---

## 10. Weather & budget (§3.9, cross-cutting)

### WeatherSnapshot
Cached forecast for the venue + date.
`id · weddingId · locationLat · locationLng · forecastDate · fetchedAt ·
data(json: temp, precip%, wind, condition) · source`

### WeatherAlertRule
`id · weddingId · metric(precip|wind|temp_low|temp_high) · threshold · comparator ·
action(notify|recommend_equipment)`

### Budget (view / rollup)
Not a table you edit directly — a computed rollup.
`weddingId → sum(EquipmentItem.quantity * unitPrice) + sum(VendorAssignment.cost)`,
broken down by category, with `coupleCanSeePrices` / `coupleCanSeeVendorCosts` gating
what the customer sees.

---

## 11. Notes on the design

- **One root, one scope:** `weddingId` on every entity makes the ownership check
  (Architecture §4) uniform and makes per-wedding export/delete straightforward for
  privacy requests.
- **Catalog vs instance:** `EquipmentCatalog`/`Vendor` are agency-level and reusable;
  `EquipmentItem`/`VendorAssignment` are the per-wedding instances. Same for a future
  venue library.
- **Derived, not duplicated:** headcounts and budget are computed from source rows
  (RSVP status, item quantities, vendor costs) so they can't fall out of sync.
- **Geometry is shared:** Venue, Setup, Navigation, and Safety all use PostGIS
  geometry in one coordinate model, so a table placed on the setup map is the same
  table the seating plan fills.
