# Bucket pipeline (analytics)

This is the analytical side of operations: bucket lines flowing in, getting assigned, getting handled, completion rates, backlog, on-time rates, productivity. The data lives in Snowflake.

## Tables

### `INGESTION.BUCKETS.BUCKET_LINES`

One row per *line of work* (a single order, parcel, supplier-message, whatever). The unit of measurement for throughput.

Key columns:
- `id`
- `latest_bucket_id` — numeric id pointing back to the operational bucket. **Join to `BUCKETS.bucket_ids` (an array) via `ARRAY_CONTAINS(bl.latest_bucket_id::VARIANT, b.bucket_ids)`.**
- `created_at` — when the line appeared.
- `handled_at` — when the line was resolved. `NULL` = still in backlog.
- `will_be_late_at` — SLA deadline. Compare to `handled_at` for on-time analysis.

### `INGESTION.BIZOPS_PLAYGROUND.BUCKETS`, `HANDLERS`, `OPS_ASSIGNMENTS`

See `task-assignment.md` for full column lists. The join keys used for analytics:

- `OPS_ASSIGNMENTS.bucket_id = BUCKETS.id`
- `OPS_ASSIGNMENTS.bucket_handler_id = HANDLERS.id`
- Bucket-line → bucket: `ARRAY_CONTAINS(bl.latest_bucket_id::VARIANT, b.bucket_ids)`

### `TRANSFORMATION.PUBLIC.DIM_DATES`

The date dimension. Use it whenever you need a Metabase Field Filter on a date — see SKILL.md "DIM_DATES field-filter recipe".

## Definitions used across the bucket dashboard

| Concept | Definition |
|---|---|
| Completion | `done_at IS NOT NULL AND non_completion_reason IS NULL` on an `OPS_ASSIGNMENTS` row. |
| Completion rate | `COUNT_IF(completed) / COUNT(*)` over assignments in a period. ~44% over a typical 30-day window — many assignments are still open. |
| Quality of completion | `COUNT_IF(completed) / COUNT_IF(completed OR non_completion_reason IS NOT NULL)`. Close to 100% — non-completion is rare. |
| Same-day handling | `bl.handled_at::DATE = bl.created_at::DATE`. |
| Backlog created on day D | `bl.created_at::DATE = D AND (bl.handled_at IS NULL OR bl.handled_at::DATE > D)`. |
| Backlog handled on day D | `bl.handled_at::DATE = D AND bl.created_at::DATE < D`. |
| Accumulated backlog at day D | `bl.created_at::DATE < D AND (bl.handled_at IS NULL OR bl.handled_at::DATE >= D)`. |
| On-time | `bl.handled_at < bl.will_be_late_at`. |
| Active handler in period | A distinct `bucket_handler_id` appearing in `OPS_ASSIGNMENTS.assigned_at` ∈ period. |

## The bucket-line → handler attribution pattern

A bucket line doesn't have its own `handler_id`. To attribute one, find the assignment whose window covers the moment of work, and pick the most recent if multiple match. For unhandled lines, anchor on "now" so they still get attributed to the *current* owner.

```sql
JOIN INGESTION.BIZOPS_PLAYGROUND.OPS_ASSIGNMENTS oa
  ON oa.bucket_id = b.id
 AND oa.assigned_at <= COALESCE(bl.handled_at, CURRENT_TIMESTAMP)
 AND (oa.done_at IS NULL OR COALESCE(bl.handled_at, CURRENT_TIMESTAMP) <= oa.done_at)
JOIN INGESTION.BIZOPS_PLAYGROUND.HANDLERS h
  ON h.id = oa.bucket_handler_id
QUALIFY ROW_NUMBER() OVER (
  PARTITION BY bl.id
  ORDER BY oa.done_at DESC NULLS LAST, oa.assigned_at DESC
) = 1
```

**Caveat:** this is an INNER join, so lines with no assignment at all (very rare buckets, edge cases) are dropped. If you need to preserve them, switch to `LEFT JOIN` — but then `squad`/`bucket_handler_id` become NULL when no match, and your squad filter will naturally exclude them.

## Squad-group CASE (HANDLERS side)

```sql
CASE
  WHEN h.squad IN ('🍸 GintOps','🍹 MojitOps','Team Lead') THEN 'Ops'
  WHEN h.squad = 'Outsource-ABL'        THEN 'ABL'
  WHEN h.squad = 'Outsource-Outsourcia' THEN 'Outsourcia'
  WHEN h.squad = 'Outsource-Concentrix' THEN 'Concentrix'
  WHEN h.squad = 'Freelancers'          THEN 'Freelance'
END
```

And the whitelist to drop Test/NULL/Other:

```sql
AND h.squad IN ('🍸 GintOps','🍹 MojitOps','Team Lead',
                'Outsource-ABL','Outsource-Outsourcia',
                'Outsource-Concentrix','Freelancers')
```

## Reference queries

### 1. Average buckets assigned per handler per day

```sql
WITH daily AS (
  SELECT
    oa.bucket_handler_id,
    oa.assigned_at::DATE AS day,
    COUNT(*) AS buckets_assigned
  FROM INGESTION.BIZOPS_PLAYGROUND.OPS_ASSIGNMENTS oa
  JOIN INGESTION.BIZOPS_PLAYGROUND.HANDLERS h
    ON h.id = oa.bucket_handler_id
  JOIN PUBLIC.DIM_DATES
    ON DIM_DATES.date = oa.assigned_at::DATE
  WHERE h.is_active
    AND h.squad IN ('🍸 GintOps','🍹 MojitOps','Team Lead',
                    'Outsource-ABL','Outsource-Outsourcia',
                    'Outsource-Concentrix','Freelancers')
    [[AND {{assigned_date}}]]   -- Field Filter, alias DIM_DATES.date
    [[AND CASE
         WHEN h.squad IN ('🍸 GintOps','🍹 MojitOps','Team Lead') THEN 'Ops'
         WHEN h.squad = 'Outsource-ABL'        THEN 'ABL'
         WHEN h.squad = 'Outsource-Outsourcia' THEN 'Outsourcia'
         WHEN h.squad = 'Outsource-Concentrix' THEN 'Concentrix'
         WHEN h.squad = 'Freelancers'          THEN 'Freelance'
       END = {{squad_group}} ]]
  GROUP BY 1, 2
)
SELECT ROUND(AVG(buckets_assigned), 1) AS avg_buckets_per_handler_per_day FROM daily;
```

### 2. On-time rate for handled bucket lines

```sql
WITH handled_lines AS (
  SELECT bl.id, bl.latest_bucket_id, bl.handled_at, bl.will_be_late_at
  FROM INGESTION.BUCKETS.BUCKET_LINES bl
  JOIN PUBLIC.DIM_DATES
    ON DIM_DATES.date = bl.created_at::DATE
  WHERE bl.handled_at IS NOT NULL
    AND bl.will_be_late_at IS NOT NULL
    [[AND {{created_date}}]]
),
line_handler AS (
  SELECT hl.id AS bl_id, hl.handled_at, hl.will_be_late_at, h.squad
  FROM handled_lines hl
  JOIN INGESTION.BIZOPS_PLAYGROUND.BUCKETS b
    ON ARRAY_CONTAINS(hl.latest_bucket_id::VARIANT, b.bucket_ids)
  JOIN INGESTION.BIZOPS_PLAYGROUND.OPS_ASSIGNMENTS oa
    ON oa.bucket_id = b.id
   AND oa.assigned_at <= hl.handled_at
   AND (oa.done_at IS NULL OR hl.handled_at <= oa.done_at)
  JOIN INGESTION.BIZOPS_PLAYGROUND.HANDLERS h ON h.id = oa.bucket_handler_id
  QUALIFY ROW_NUMBER() OVER (
    PARTITION BY hl.id
    ORDER BY oa.done_at DESC NULLS LAST, oa.assigned_at DESC
  ) = 1
)
SELECT
  ROUND(COUNT_IF(handled_at < will_be_late_at) * 1.0 / NULLIF(COUNT(*), 0), 2) AS on_time_rate,
  COUNT(*) AS total_handled
FROM line_handler
WHERE squad IN ('🍸 GintOps','🍹 MojitOps','Team Lead',
                'Outsource-ABL','Outsource-Outsourcia',
                'Outsource-Concentrix','Freelancers')
  [[AND CASE … END = {{squad_group}}]];   -- expand the 5-line CASE
```

### 3. Daily flows + same-day handling rate

A single query producing created / handled_same_day / backlog_handled / backlog_created / accumulated_backlog per period, with optional weekly aggregation via `{{granularity}}` as Text:

```sql
WITH bl_filtered AS (
  SELECT bl.id, bl.created_at::DATE AS cd, bl.handled_at::DATE AS hd, h.squad
  FROM INGESTION.BUCKETS.BUCKET_LINES bl
  JOIN INGESTION.BIZOPS_PLAYGROUND.BUCKETS b
    ON ARRAY_CONTAINS(bl.latest_bucket_id::VARIANT, b.bucket_ids)
  JOIN INGESTION.BIZOPS_PLAYGROUND.OPS_ASSIGNMENTS oa
    ON oa.bucket_id = b.id
   AND oa.assigned_at <= COALESCE(bl.handled_at, CURRENT_TIMESTAMP)
   AND (oa.done_at IS NULL OR COALESCE(bl.handled_at, CURRENT_TIMESTAMP) <= oa.done_at)
  JOIN INGESTION.BIZOPS_PLAYGROUND.HANDLERS h ON h.id = oa.bucket_handler_id
  WHERE b.flagged_inactive_at IS NULL
    AND h.squad IN ('🍸 GintOps','🍹 MojitOps','Team Lead',
                    'Outsource-ABL','Outsource-Outsourcia',
                    'Outsource-Concentrix','Freelancers')
    [[AND CASE … END = {{squad_group}}]]
  QUALIFY ROW_NUMBER() OVER (
    PARTITION BY bl.id
    ORDER BY oa.done_at DESC NULLS LAST, oa.assigned_at DESC
  ) = 1
),
days_list AS (
  SELECT date AS day FROM PUBLIC.DIM_DATES WHERE {{period}}
),
daily_flows AS (
  SELECT dl.day,
    COUNT_IF(bl.cd = dl.day)                                       AS created,
    COUNT_IF(bl.cd = dl.day AND bl.hd = dl.day)                    AS handled_same_day,
    COUNT_IF(bl.hd = dl.day AND bl.cd < dl.day)                    AS backlog_handled,
    COUNT_IF(bl.cd = dl.day AND (bl.hd IS NULL OR bl.hd > dl.day)) AS backlog_created
  FROM days_list dl
  LEFT JOIN bl_filtered bl ON bl.cd = dl.day OR bl.hd = dl.day
  GROUP BY dl.day
),
accumulated AS (
  SELECT dl.day,
    COUNT_IF(bl.cd < dl.day AND (bl.hd IS NULL OR bl.hd >= dl.day)) AS accumulated_backlog
  FROM days_list dl
  LEFT JOIN bl_filtered bl ON bl.cd < dl.day
  GROUP BY dl.day
),
daily AS (
  SELECT dl.day,
    COALESCE(df.created,0) created, COALESCE(df.handled_same_day,0) handled_same_day,
    COALESCE(df.backlog_handled,0) backlog_handled, COALESCE(df.backlog_created,0) backlog_created,
    COALESCE(a.accumulated_backlog,0) accumulated_backlog
  FROM days_list dl
  LEFT JOIN daily_flows df ON df.day = dl.day
  LEFT JOIN accumulated  a ON a.day  = dl.day
)
SELECT
  CASE WHEN {{granularity}} = 'week' THEN DATE_TRUNC('week', day)::DATE ELSE day END AS period,
  CASE WHEN {{granularity}} = 'week' THEN ROUND(AVG(created),2)             ELSE SUM(created)             END AS created,
  CASE WHEN {{granularity}} = 'week' THEN ROUND(AVG(handled_same_day),2)    ELSE SUM(handled_same_day)    END AS handled_same_day,
  CASE WHEN {{granularity}} = 'week' THEN ROUND(AVG(backlog_handled),2)     ELSE SUM(backlog_handled)     END AS backlog_handled,
  CASE WHEN {{granularity}} = 'week' THEN ROUND(AVG(backlog_created),2)     ELSE SUM(backlog_created)     END AS backlog_created,
  CASE WHEN {{granularity}} = 'week' THEN ROUND(AVG(accumulated_backlog),2) ELSE MAX(accumulated_backlog) END AS accumulated_backlog,
  ROUND(SUM(handled_same_day)*1.0/NULLIF(SUM(created),0), 2) AS same_day_handling_rate
FROM daily
GROUP BY 1
ORDER BY 1
```

### 4. Time evolution: buckets per handler + completion rate

```sql
WITH base AS (
  SELECT
    oa.bucket_id, oa.bucket_handler_id,
    oa.assigned_at::DATE AS day,
    oa.done_at, oa.non_completion_reason,
    h.squad
  FROM INGESTION.BIZOPS_PLAYGROUND.OPS_ASSIGNMENTS oa
  JOIN INGESTION.BIZOPS_PLAYGROUND.HANDLERS h ON h.id = oa.bucket_handler_id
  JOIN PUBLIC.DIM_DATES ON DIM_DATES.date = oa.assigned_at::DATE
  WHERE h.squad IN ('🍸 GintOps','🍹 MojitOps','Team Lead',
                    'Outsource-ABL','Outsource-Outsourcia',
                    'Outsource-Concentrix','Freelancers')
    [[AND {{period}}]]
    [[AND CASE … END = {{squad_group}} ]]
)
SELECT
  CASE WHEN {{granularity}} = 'week' THEN DATE_TRUNC('week', day)::DATE ELSE day END AS period,
  ROUND(COUNT(DISTINCT bucket_id) * 1.0 / NULLIF(COUNT(DISTINCT bucket_handler_id),0), 2) AS buckets_per_handler,
  ROUND(COUNT_IF(done_at IS NOT NULL AND non_completion_reason IS NULL) * 1.0 / NULLIF(COUNT(*),0), 2) AS completion_rate
FROM base
GROUP BY 1
ORDER BY 1;
```

## Gotchas

- `BUCKET_LINES.latest_bucket_id` is numeric; `BUCKETS.bucket_ids` is an array of *strings*. Use `::VARIANT` on the line-side: `ARRAY_CONTAINS(bl.latest_bucket_id::VARIANT, b.bucket_ids)`.
- The handler attribution `QUALIFY` is necessary because a bucket line can match more than one assignment window (consecutive assignments overlap by edge timestamps). Picking the latest-completed-first is the convention.
- `COALESCE(handled_at, CURRENT_TIMESTAMP)` lets unhandled (backlog) lines be attributed to the *current* assignee. Without it, all backlog lines would be dropped by the inner join, and your squad filter would zero out backlog metrics.
- `is_active = TRUE` on `HANDLERS` filters out former employees. Most analyses want this. Historical productivity over a 12-month window does not.
- Completion rate ≈ 44% over 30 days is normal — it counts assignments that *should still be worked* but haven't been yet. The quality-of-completion ratio is ~99.8%.
