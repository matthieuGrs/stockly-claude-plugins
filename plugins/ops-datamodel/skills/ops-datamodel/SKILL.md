---
name: ops-datamodel
description: Stockly Ops/Bizops data model reference — schemas, joins, and Metabase patterns for the Task Assignment app, the Bucket pipeline (buckets/handlers/assignments/bucket lines), and the Activity log (TRANSFORMATION.PUBLIC.ACTIONS). Use this whenever the user asks to build, debug, or extend a query involving buckets, bucket lines, ops assignments, handlers, squads, outsourcing (ABL/Concentrix/Outsourcia/Outsource-*), freelancers, the Task Assignment tool, Metabase questions on these tables, dashboards over ops activity, completion rates, on-time rates, productivity per handler, or any mention of GintOps/MojitOps. Also use when the user is wrestling with DIM_DATES, field filters, the `PUBLIC.DIM_DATES.DATE` "invalid identifier" error, or template variables on ops data. Skip only when the task has clearly nothing to do with these domains.
---

# Ops Data Model

This skill is the routing layer for queries that touch the three Stockly Ops domains:

| Domain | Reference file | Use when… |
|---|---|---|
| **Task Assignment app** (the internal tool that assigns buckets to handlers) | `references/task-assignment.md` | The question is about the app itself: bucket configuration, execution/documentation links, schedule, who's assigned, the `/buckets/<id>` interface, the Postgres `bat` DB or its mirrors. |
| **Bucket pipeline** (work units in Snowflake) | `references/bucket.md` | The question is about doing analytics on buckets, bucket lines, handlers, assignments, completion, on-time rates, backlog, productivity — i.e. the analytical side of operations. |
| **Activity log** (every action taken in the ops system) | `references/activity.md` | The question is about counts of actions, action types, per-action-type productivity, who did what action, or filtering by `done_by_outsourcing_type`. |

If the user's request spans domains (e.g. "actions per handler"), read the relevant references and join the patterns. The references are written to compose — they share the same squad-group vocabulary and Metabase conventions described below.

## Universal facts (read every time before writing a query)

These bite people repeatedly. They live here, not in references, because they apply across all three domains.

### Snowflake databases

- **`INGESTION`** — Airbyte/raw mirrors of the operational DBs.
  - `INGESTION.BIZOPS_PLAYGROUND.*` — the Task Assignment app DB (BUCKETS, HANDLERS, OPS_ASSIGNMENTS, CATEGORIES).
  - `INGESTION.BUCKETS.BUCKET_LINES` — every bucket line ever created.
- **`TRANSFORMATION`** — dbt-built marts.
  - `TRANSFORMATION.PUBLIC.ACTIONS` — the activity log.
  - `TRANSFORMATION.PUBLIC.DIM_DATES` — the only date dimension Metabase has synced.

### Metabase quirks (Snowflake connection, database id 8)

The Metabase connection's default database is **`TRANSFORMATION`** with default schema **`PUBLIC`**. Two consequences that drive most of the friction:

1. **Field Filters cannot map to INGESTION tables** — they aren't synced into Metabase's metadata for that connection. To time-filter an INGESTION table (bucket lines, assignments, etc.), join `DIM_DATES` and put the field filter on `DIM_DATES.date`.
2. The connection's default DB is `TRANSFORMATION`, so unqualified `PUBLIC.DIM_DATES` resolves. Tables in other databases must be fully qualified (`INGESTION.BIZOPS_PLAYGROUND.BUCKETS` etc.).

### The DIM_DATES field-filter recipe (memorize this)

When you want a Metabase date field filter (`{{period}}`/`{{done_at}}`/etc.) over an INGESTION table:

```sql
WITH days_list AS (
  SELECT date AS day
  FROM PUBLIC.DIM_DATES        -- NO alias. Reference the 2-part name.
  WHERE {{period}}              -- Field Filter, see settings below
)
SELECT ...
FROM days_list dl
JOIN INGESTION.<schema>.<table> t ON t.<date_col>::DATE = dl.day
...
```

Variable settings (this is the *only* combination that works):
- **Variable type**: Field Filter
- **Field to map to**: `DIM DATES → DATE`
- **Table and field alias**: `DIM_DATES.date`  ← critical; without it Metabase emits `PUBLIC.DIM_DATES.DATE`, which doesn't bind cleanly
- **Filter widget type**: Date

If you ever see `SQL compilation error: invalid identifier 'PUBLIC.DIM_DATES.DATE'`, the cause is almost always:
- the `Table and field alias` box is empty, **or**
- there's a *second* variable (typically `{{granularity}}`) typed as **"Time grouping" (temporal-unit)** mapped to the same date field — that variable type injects `PUBLIC.DIM_DATES.DATE` into the SQL with no alias override. **Make granularity a Text variable**, not a temporal-unit. (See the granularity pattern below.)

### Time-bucketing pattern (granularity)

Don't use Metabase's "Time grouping" variable type — it requires a field mapping and injects raw field references. Instead use a Text variable and a CASE:

```sql
SELECT
  CASE WHEN {{granularity}} = 'week'
       THEN DATE_TRUNC('week', day)::DATE
       ELSE day
  END AS period,
  ...
GROUP BY 1
```

`{{granularity}}` = Text variable, default `day`, accepted values `day` or `week`. Extend with `month`/`quarter` if needed.

### Squad-group filter (the unified team filter across the dashboard)

Five conceptual groups: **Ops**, **ABL**, **Outsourcia**, **Concentrix**, **Freelance**.

The raw values that produce them differ by table:

| Group | `HANDLERS.squad` (bucket pipeline) | `ACTIONS` columns (activity log) |
|---|---|---|
| Ops | `🍸 GintOps`, `🍹 MojitOps`, `Team Lead` | `stockly_team = '🍷 Operations'` |
| ABL | `Outsource-ABL` | `done_by_outsourcing_type = 'ABL'` |
| Outsourcia | `Outsource-Outsourcia` | `done_by_outsourcing_type = 'OUT'` |
| Concentrix | `Outsource-Concentrix` | `done_by_outsourcing_type = 'CON'` |
| Freelance | `Freelancers` | `done_by_human_type = 'Freelancer'` |

The standard implementation: `{{squad_group}}` is a **Text** variable (typed value, blank = all), and the filter is an optional `CASE … END = {{squad_group}}` clause. See each reference file for the exact CASE expression matching its tables.

**Why Text, not Field Filter?** Field Filters can only target a real column. Since the 5 group labels are *derived* (multi-value mapping), they don't correspond to one column. A Text variable + CASE is the cleanest expression. The trade-off: no dropdown. Acceptable per the dashboard owner.

### How `done_by` does NOT join to handlers

`TRANSFORMATION.PUBLIC.ACTIONS.done_by` is a different id space than `INGESTION.BIZOPS_PLAYGROUND.HANDLERS.id` (only ~6% of distinct ids overlap, and that's coincidental). **Don't join them.** For squad attribution on actions, use the in-table columns above. The bucket pipeline is the other way around: `OPS_ASSIGNMENTS.bucket_handler_id` *does* join cleanly to `HANDLERS.id`.

## When to read which reference

Decide by what the user is actually asking about, not just keyword matching:

- "Where does this bucket point / who's assigned / the schedule" → `task-assignment.md`
- "Average buckets per handler / on-time rate / same-day handling / backlog" → `bucket.md`
- "Number of actions / actions per type / ops_lead productivity" → `activity.md`

If unsure, skim `bucket.md` first — it's the most central. Then pull in the other two as needed.

## Style notes for queries you write from this skill

- **Always fully-qualify INGESTION tables** (3-part names). They aren't on the search path.
- **Never use a Time grouping / temporal-unit variable** — Text + CASE only.
- **Always set "Table and field alias"** when a Field Filter maps to a CTE-referenced or aliased table.
- For bucket-line → handler attribution, use the QUALIFY pattern in `bucket.md` (the assignment whose window covers `COALESCE(handled_at, CURRENT_TIMESTAMP)`).
- Prefer optional filters with `[[ ]]` so blank means "all".
