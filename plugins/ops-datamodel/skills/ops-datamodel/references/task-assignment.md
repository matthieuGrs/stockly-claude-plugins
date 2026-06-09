# Task Assignment domain

The **Task Assignment app** is the internal Stockly tool that decides which handler works which bucket on which half-day. It owns the bucket configuration: name, category, schedule, execution link, documentation link, expected workload, etc.

## Where the data lives

| Source | What's in it | When to use |
|---|---|---|
| **App Postgres DB** (`postgresql://...`, schema `bucket`, default DB `bat`) — see `database.py` / `models.py` in the `Task Assignement` repo | Live truth: every CRUD on buckets/handlers writes here. `Bucket`, `Handler`, `Category`, `OpsAssignment`, `Override`, etc. | When you need *current* state and you have Python/SQL access to the app DB (e.g. you're writing a script in the repo). |
| **Snowflake mirror** `INGESTION.BIZOPS_PLAYGROUND.*` (Airbyte sync) | Same tables as the app, refreshed periodically. | Whenever you're writing a Metabase question or analytical query — this is the side most queries hit. |

Both have the same shape; pick the one matching the consumer.

## Core entities (Snowflake column names — same in Postgres modulo case)

### `BUCKETS`  (`INGESTION.BIZOPS_PLAYGROUND.BUCKETS`)

One row per bucket as configured in the app.

| Column | Notes |
|---|---|
| `id` | App's own id. Used by `OPS_ASSIGNMENTS.bucket_id`. |
| `bucket_ids` | **ARRAY** of external bucket ids this app-bucket aggregates. Joined to `BUCKET_LINES.latest_bucket_id` via `ARRAY_CONTAINS`. |
| `bucket_name` | Human label. |
| `category_id` | FK → `CATEGORIES.id`. |
| `squad` | The squad this bucket is intended for (free text, not always set). |
| `execution_link` | URL the handler clicks to do the work (Grafana panel, Notion, Zendesk, marketplace, etc.). |
| `documentation_link` | URL to the SOP (usually a Notion page). **This is the single best source of context** when you need to understand what a bucket actually does, when it fires, which suppliers/demanders it concerns, and what the operator is supposed to do. When investigating a bucket programmatically (e.g. from the RCA agent), fetch this page first — it tells you which statistical dimensions matter for that bucket before you start slicing. See "Reading a bucket's documentation" below. |
| `flagged_inactive_at` | Soft-delete timestamp. **Almost always filter `flagged_inactive_at IS NULL`** in analytics queries. |
| `estimated_workload` | Half-day units expected to clear it once. |
| `fills_until` | When the backlog is expected to fill the bucket again. |
| `schedule_<dow>_<am|pm>` | Boolean-ish — when the bucket is expected to be worked. |

### `HANDLERS` (`INGESTION.BIZOPS_PLAYGROUND.HANDLERS`)

| Column | Notes |
|---|---|
| `id` | Handler id. Joins to `OPS_ASSIGNMENTS.bucket_handler_id`. |
| `email`, `designation` | Identity. |
| `role` | `outsourcing`, `outsourcing_lead`, `ops`, `ops_lead`, `freelancer`. |
| `squad` | See squad values below. |
| `is_active` | Filter `is_active` for "currently working" analyses. |
| `entity_id` | Some other id space (not commonly useful — does *not* reliably match `ACTIONS.done_by`). |
| `start_date` / `end_date` | Employment window. |
| `available_on_<dow>_<am|pm>` | Floats 0–1, availability fraction. |

### `OPS_ASSIGNMENTS` (`INGESTION.BIZOPS_PLAYGROUND.OPS_ASSIGNMENTS`)

One row per (handler, bucket, half-day-assignment). The audit trail of who got what.

| Column | Notes |
|---|---|
| `id`, `bucket_id`, `bucket_handler_id`, `created_at` | Identification. |
| `assigned_at` | When the engine assigned it. Most queries anchor here. |
| `started_at` | When the handler hit "start" in the UI. |
| `done_at` | When the handler hit "done". `NULL` = still pending or never actioned. |
| `non_completion_reason` | Set when the handler closed the assignment without completing. **Completion** = `done_at IS NOT NULL AND non_completion_reason IS NULL`. |

### `CATEGORIES` (`INGESTION.BIZOPS_PLAYGROUND.CATEGORIES`)

| Column | Notes |
|---|---|
| `id`, `name`, `parent_category` | Filtering buckets by domain (e.g. parent_category = 'Delivery'). |

## Squad values (raw, before grouping)

Distinct active values in `HANDLERS.squad`:
`Outsource-ABL`, `Outsource-Concentrix`, `Outsource-Outsourcia`, `🍸 GintOps`, `🍹 MojitOps`, `Team Lead`, `Freelancers`, `Test`, `NULL`.

Group mapping into the 5 dashboard groups: see the table in `SKILL.md` ("Squad-group filter").

## Interface URL

The Task Assignment app exposes a per-bucket detail page at:

```
https://task-assignment.stockly.tech/buckets/<id>
```

`<id>` is `BUCKETS.id` (same in Postgres and Snowflake). Useful when you want to point a Slack message / Notion doc / Metabase result back at the configuration page.

The app's public URL is held in `APP_URL` (env var). Routes of note (`frontend/src/App.jsx`):
- `/buckets` — list
- `/buckets/:id` — detail
- `/my-buckets` — handler's view
- `/buckets/schedule` — schedule grid

## Common questions and how to answer them

### "Which buckets point to dashboard X / link Y?"

The execution and documentation links are free text. Group by domain to triage:

```sql
SELECT
  CASE
    WHEN execution_link ILIKE '%vision--prod%' THEN 'grafana'
    WHEN execution_link ILIKE '%notion%' THEN 'notion'
    WHEN execution_link ILIKE '%zendesk%' THEN 'zendesk'
    ELSE 'other'
  END AS link_type,
  COUNT(*) AS n
FROM INGESTION.BIZOPS_PLAYGROUND.BUCKETS
WHERE flagged_inactive_at IS NULL
  AND execution_link IS NOT NULL
GROUP BY 1
ORDER BY 2 DESC;
```

For Grafana specifically, the dashboard UID is the segment after `/d/`, and the panel id (when present) is in `viewPanel=` (sometimes prefixed `panel-`). Regex it out with `REGEXP_SUBSTR(execution_link, '/d/([^/?]+)', 1, 1, 'e', 1)`.

### "Which active handlers are in squad X?"

```sql
SELECT id, email, designation, role
FROM INGESTION.BIZOPS_PLAYGROUND.HANDLERS
WHERE is_active AND squad = 'Outsource-ABL'
ORDER BY designation;
```

### "Who is assigned to bucket X tomorrow?"

For *current* assignment look at the live Postgres app (the schedule logic in `assignment_engine.py` blends `Bucket.schedule_*` with `Handler.available_on_*` and the override table). Snowflake has the **history** of past assignments, not future plans — for upcoming schedules query the app DB or the `/buckets/:id` API.

### Reading a bucket's documentation

Most analytical questions about a bucket should start by reading its SOP, not by writing SQL. `BUCKETS.documentation_link` typically points to a Notion page that explains:

- **When the bucket fires** — what condition adds a line to it (e.g. "an outbound supply message older than 48h with no reply", or "a parcel marked stuck for >5 days"). This tells you whether a "volume spike" is upstream (more conditions met) or downstream (operator stopped clearing).
- **What the operator is supposed to do** — the action that resolves a line. Whether the bucket represents *chasing* the supplier, *opening a claim*, *cancelling a purchase*, etc.
- **Which suppliers / demanders / categories are in scope** — many buckets are scoped to a single supplier or a single retailer. If you're investigating without knowing the scope, you'll attribute the spike to the wrong dimension.
- **What "normal" looks like** — the SOP usually mentions expected daily volumes and what's considered abnormal.

In Python:

```python
from services.notion_fetcher import fetch_page_as_text

doc_url = bucket.documentation_link   # Notion URL stored on the bucket row
context = fetch_page_as_text(doc_url, max_chars=8000)
# context is markdown-ish plain text suitable for an LLM prompt
```

In the RCA agent the tool is called `fetch_bucket_documentation(bucket_name)` — it does the lookup + the fetch in one step. It should be the **first** tool call for any bucket-scoped investigation; statistical slices are easier to interpret when you already know the bucket's purpose.

If the page is empty or `documentation_link` is `NULL`, fall back to SQL exploration (it just means the bucket is undocumented — flag it back to ops eventually).

### "Bucket configuration → analytical join"

If you need bucket *metadata* (name, category, squad) alongside analytical numbers from `BUCKET_LINES` or `OPS_ASSIGNMENTS`, this is the table to join. The bridge to bucket lines uses the array:

```sql
JOIN INGESTION.BIZOPS_PLAYGROUND.BUCKETS b
  ON ARRAY_CONTAINS(bl.latest_bucket_id::VARIANT, b.bucket_ids)
```

See `bucket.md` for the analytical patterns.

## Gotchas

- `bucket_ids` is an **array of strings**, while `latest_bucket_id` is numeric in `BUCKET_LINES`. The cast `::VARIANT` on the bucket-line side is required for `ARRAY_CONTAINS`. **For performance**, prefer flattening the array once into a `(app_bucket_id, raw_bucket_id)` map and hash-joining — see the "Bucket-line attribution at scale" template in `SKILL.md`. `ARRAY_CONTAINS` forces a nested-loop join and is orders of magnitude slower on long periods.
- `HANDLERS.designation` is the canonical name in this domain, but it diverges from `ACTIONS.done_by_str` (different format, accents, prefix). For any per-handler card that mixes assignment + action metrics, see the cross-system matcher in `SKILL.md`.
- `BUCKETS.squad` is the *target* squad (where it's been routed). For "who actually worked it", join `OPS_ASSIGNMENTS` → `HANDLERS` and use `HANDLERS.squad`.
- The app DB hostname is in `.env` (`DATABASE_URL`). Hostname resolution requires the corporate VPN.
- `flagged_inactive_at IS NOT NULL` means the bucket is retired — exclude from operational analytics unless doing a historical study.
