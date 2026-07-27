# Spotfinder — Design Spec

**Date:** 2026-06-15
**Status:** Draft for review

## 1. Mission & Positioning

Spotfinder is a **free, open-source, API-first directory of institutions and places
in Sierra Leone**. The product is the *data* and the *API* — a UI may come later.

- **What it is:** a focused, API-first "OpenStreetMap-for-Sierra-Leone." The general
  map of SL across all place categories.
- **Differentiator (the "why us"):**
  1. **Local accuracy** — more right about SL than Google/OSM: informal businesses,
     unaddressed places, local/Krio names, landmark-based directions.
  2. **Free & open** — open source and freely callable. This *is* the affordability/
     access angle; we are not competing on Google's business model.
- **Primary users:** Sierra Leonean developers, NGOs, students, and civic/health/
  fintech/logistics apps that need trustworthy local place data.
- **Project status:** hobby / community open-data project. No monetization pressure.
  Goal: useful + accurate + easy to call.

## 2. Data Sourcing Model — Hybrid

The only model proven to work at "everything" scope:

```
import (bootstrap) ──▶ crowdsource (grow) ──▶ moderate (keep trustworthy)
```

- **Import** to bootstrap coverage so the API isn't empty on day one (e.g. OpenStreetMap,
  government registries, business listings).
- **Crowdsource** submissions/edits to grow reach.
- **Moderate** with a verification layer (the trust developers rely on).

## 3. Core Asset — the `places` Data Model

The single most valuable asset. "Local accuracy" becomes concrete here.

| Field | Type | Notes |
|---|---|---|
| `id` | text (nanoid) | public primary key |
| `name` | text | official name |
| `alt_names` | list | Krio/local names, old names, common misspellings (improves search) |
| `category` | text | coarse (e.g. `health`) |
| `subcategory` | text | fine (e.g. `pharmacy`) |
| `description` | text | |
| `latitude` | float | source of truth for location |
| `longitude` | float | source of truth for location |
| `plus_code` | text (derived) | auto-computed from lat/lng; read-only; free address-substitute |
| `directions` | text | landmark-based ("behind the mosque, opposite Choithram") |
| `district` | text | SL admin hierarchy, for area filtering |
| `chiefdom` | text | SL admin hierarchy, for area filtering |
| `phone` | text | contact |
| `whatsapp` | text | contact |
| `mobile_money` | text | contact (no cryptic abbreviations) |
| `website` | text | a Facebook URL is often the real "website" in SL |
| `opening_hours` | structured | real hours |
| `services` | list | queryable tags: `orange_money`, `wheelchair_accessible`, `parking` |
| `operational_status` | enum | `open` / `temporarily_closed` / `permanently_closed` / `relocated` |
| `verification_status` | enum | `verified` / `community_reported` / `stale` |
| `source` | enum | `imported_osm` / `community` / `curator` |
| `created_by` | text | contributor identity |
| `relocated_to_id` | text (self-FK) | set when this record has `operational_status = relocated` |
| `relocated_from_id` | text (self-FK) | reverse pointer on the new record |
| `created_at` | timestamp | |
| `updated_at` | timestamp | any edit |
| `last_verified_at` | timestamp | when a human last confirmed it is real (≠ `updated_at`) |

### Naming decisions (naming skill applied)

- **Never a bare `status`** — two distinct concepts named explicitly:
  `operational_status` (does it operate / where) vs `verification_status` (do we trust it).
- **Lists are plural and structured** (`alt_names`, `services`) — `services` is a
  queryable set (e.g. `?service=orange_money`), not a freeform text blob, because this
  is an API product where queryability is the point.
- `directions` over `landmark_directions` (shorter, unambiguous in context).
- `mobile_money` over `momo`/`mm` (no cryptic abbreviations).
- `relocated_to_id` / `relocated_from_id` over vague `moved_id` (direction explicit,
  pairs with the `relocated` enum value).
- Public key column is just `id` (the nanoid) — no parallel public/internal pair
  unless proven necessary (YAGNI).

### Relocation handling

A place that moves is an **event, not an in-place edit** — mutating lat/lng silently
breaks every app that cached the old ID.

- Keep the old record; set `operational_status = relocated` and `relocated_to_id` →
  new record's `id`.
- New record carries `relocated_from_id` → old `id`.
- Multiple moves form a natural chain (A → B → C). No audit-log table in v1 (YAGNI).
- Distinct from `permanently_closed` (gone) — `relocated` means "still exists, elsewhere."

### Structured side-tables

`alt_names` and `services` are lists → modeled as their own tables keyed by place `id`,
so they stay queryable. Keeps the main `places` row clean.

## 4. Tech Stack

**Kept (well-suited, already in place):** Go + chi (router) + sqlc (typed queries) +
goose (migrations) + zog (validation).

| Concern | Decision | Notes |
|---|---|---|
| Database | **SQLite** | single-file, zero-setup for non-Go contributors. **Note:** Postgres + PostGIS is the documented future path if geo/scale demands it. |
| IDs | **nanoid** (TEXT PK) | short, URL-clean, opaque; no timestamp leak; avoids autoincrement enumeration. Time-ordering done via `created_at`, not the ID. |
| Geo search | **R\*Tree + haversine** | R\*Tree (built into the `modernc.org/sqlite` build, verified) for bounding-box prefilter; haversine in SQL/Go for exact distance + sort. |
| Geo extension note | SpatiaLite **not** usable | it is a loadable C extension, incompatible with the pure-Go `modernc.org/sqlite` driver (would need a CGO driver or Postgres/PostGIS). |
| Full-text search | FTS5 available (future) | compiled into the build; candidate for `name`/`alt_names` search later. |
| Auth | **none in v1** | **Note:** lightweight API keys (contributor vs. moderator) to be added when crowdsourcing/moderation goes live. |
| Rate limiting | `chi/httprate` | basic protection for a free public API. |
| API docs | **OpenAPI 3.x** (tool TBD) | swaggo rejected — it only emits OpenAPI 2.0. Candidates: spec-first hand-maintained `openapi.yaml` served via Scalar/Redoc (simplest, decoupled), or a code-first 3.1 framework like `huma` (chi-compatible adapter). Final pick is an open question. |
| plus_code | `github.com/google/open-location-code/go` | official lib; do not hand-roll. |

## 5. Scope

### v1
- `places` data model above (incl. relocation pointers, derived `plus_code`).
- Hybrid sourcing: importer to bootstrap + endpoints to submit/edit + moderation
  (`verification_status`, `operational_status`).
- Read API: list/filter (category, subcategory, district/chiefdom, service, status),
  get-by-id, and **geo "nearby" search** (bounding-box + haversine).
- Rate limiting + OpenAPI 3.x docs (tool TBD — see stack table).
- Auto-compute `plus_code` on write.

### v2+ (explicitly deferred — YAGNI)
- **Organizations entity** — split `organizations` from `places` (see §6).
- Photos.
- Reviews/ratings (a whole subsystem; pulls toward consumer-Yelp, away from API-first).
- Auth / API keys, listing ownership/claiming.
- FTS5 full-text search.
- Generic change-history/audit log.
- Postgres + PostGIS migration.
- Consumer UI.

## 6. Future (v2): Organizations Entity

The fields that describe an *institution* (founding date, current head, type) are
properties of an **organization** (the "who"), not a physical **place** (the "where").
Multi-branch entities — a bank, a telecom, an NGO with several offices — are **one
organization, many places**. Storing org info on each place row would duplicate it
across branches and let it drift.

**Decision: split `organizations` from `places` in v2.** Chosen over a flat model
because the project's mission is literally about institutions, so the distinction is
core to the vision — and it is the one structural change that is genuinely expensive
to retrofit once data and API consumers depend on IDs.

- A `place` gains an `organization_id` (FK). A standalone shop is a trivial
  1-organization-1-place pair.
- `organizations` holds: `id` (nanoid), `name`, `org_type`, `founded_year`,
  `head_name`, `head_title`, `website`.

### Organization field naming (naming skill applied)
- `founded_year` (int, nullable) over a full date — founding precision is usually a
  year and is easier to source.
- `head_name` + `head_title` — title varies by institution (CEO / Director / Principal
  / Medical Superintendent), so do not hardcode `ceo`.
- `org_type` enum (not `is_startup`, which is too narrow): `startup`, `sme`, `ngo`,
  `government`, `religious`, `educational`, `healthcare`, `cooperative`, `informal`, …
  Captures "startup or not" *and* the broader classification a general directory needs.
- Deferred beyond v2 (YAGNI): `employee_count`/size, `registration_number`, and
  head *history* (store only the current head; relocation-style history is later).

**v1 implication:** v1 ships `places` as a single entity. The split is a known v2
target; v1 should avoid choices that make introducing `organization_id` unnecessarily
hard, but should not pre-build the organizations table.

## 7. Open Questions / Future Notes
- Exact import sources and licensing for the bootstrap dataset (OSM is ODbL — share-alike implications for our exported data need confirming). **OSM attribution goes in the README.**
- API docs tooling: pick the OpenAPI 3.x approach (spec-first + Scalar/Redoc vs. code-first `huma`).
- `opening_hours` representation (structured schema vs. OSM-style string).
- District/chiefdom: free text vs. a reference table of SL admin areas.
