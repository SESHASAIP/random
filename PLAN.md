# Experiment plan: HAR → DB schema (no source DB access)

## Goal
Show that the actual database schema (tables, column types, primary keys and foreign keys) can be inferred from nothing but a captured HAR file, and look at the output.

## Test data
- Record a real HAR with Playwright (headless Chromium, response bodies included) while calling a public demo REST API with related entities, such as JSONPlaceholder (`/users`, `/posts`, `/comments`, `/albums`, `/photos`, `/todos`) or DummyJSON (nested carts → products).
- The relationships are already known (for example `posts.userId → users.id`), so they act as the answer key to score the inferred schema against.

## Pipeline (Path B: recommended)
| Step | Tool | Input | Output |
|---|---|---|---|
| 1. Capture | Playwright `record_har_path` | browser session | `capture.har` |
| 2. Extract | harlite (repo cloned), with a plain-Python HAR parser as fallback | `capture.har` | JSON response bodies grouped by endpoint |
| 3. Normalize | dlt | JSON bodies | tables in DuckDB, nested lists as child tables |
| 4. Draft schema | DuckDB + dlt schema export | DuckDB file | `schema_draft.sql`, Mermaid ER diagram |
| 5. PK candidates | Desbordante (unique column combinations) | tables | ranked PK candidates |
| 6. FK candidates | Desbordante (inclusion dependencies) | tables | FK candidates ranked by name match, value coverage and whether the target is unique |
| 7. Final schema | Python merge script | draft + candidates | `schema_final.sql` with PRIMARY KEY and FOREIGN KEY constraints, plus `report.md` |

## Path A (quick comparison)
`capture.har` → har-to-openapi (repo cloned) → `openapi.yaml` → Powerduck datamodel → its DDL and ER output. Compare this with Path B.

## Success criteria
- Every endpoint resource becomes a table with sensible types.
- Each table's `id` is picked as the primary key.
- Known relationships (`userId`, `postId`, `albumId` and so on) are found as foreign key candidates, with false positives listed.
- Score the result against the answer key: precision and recall for foreign keys.

## Deliverables
`PLAN.md`, `capture.har`, `schema_draft.sql`, `schema_final.sql`, `er.mmd`, `report.md` (what worked, what didn't, the scores), and the scripts.

## Known limits
An API is a view of the database, so the keys found are candidates based on a sample. Desbordante is AGPL-3.0. harlite and Powerduck datamodel are early-stage tools.
