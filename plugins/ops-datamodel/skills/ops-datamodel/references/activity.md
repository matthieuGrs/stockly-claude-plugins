# Activity log (`TRANSFORMATION.PUBLIC.ACTIONS`)

Every action performed in the ops system — sending an order message, registering a tracking info, transmitting a return label, etc. — lands in this dbt-built table. It's the right place for productivity, action counts, action-mix analyses, and finance/payment computations.

## The table

`TRANSFORMATION.PUBLIC.ACTIONS` — wide table, several tens of millions of rows. Most-useful columns grouped by purpose:

### Identity / context
- `ACTION_ID`, `ACTION_TYPE` — the verb (see categorization below).
- `DONE_AT` (UTC), `DONE_AT_PARIS` — when it happened.
- `DONE_BY` (NUMBER), `DONE_BY_STR` (TEXT) — *who*. **Note:** `DONE_BY` is the operational system's agent id, **not** `INGESTION.BIZOPS_PLAYGROUND.HANDLERS.ID` — only ~6% of distinct ids coincidentally overlap. Don't join on it.
- `OL_ID`, `PU_ID`, `ORDER_ID`, `ORDER_MESSAGE_ID`, `OPERATIONS_PARCEL_ID`, `SHIPMENTS_PARCEL_ID`, `MANUALLY_TRACKED_WORKFLOW_ID`, `SUPPLIER_ID`, `SUPPLIER_NAME`, `DEMANDER_ID`, `DEMANDER_NAME` — the object the action was performed on.

### Squad / team attribution (use these instead of joining handlers)
- `DONE_BY_HUMAN_TYPE` — `Stockler` / `Freelancer` / `Outsourcing` / `Other` / `NULL`.
- `DONE_BY_OUTSOURCING_TYPE` — `ABL` / `CON` / `OUT` / `NULL`. Set only for outsourcers.
- `STOCKLY_TEAM` — for internal Stocklers: `🍷 Operations`, `🍇 Engine`, `🍪 Quality`, `🥂 Partner Success`, `🔌 Integrations`, `🥤 Solvers`, `🍬 Backoffice`, `🌹 Business Intelligence`, `🐍 Bizops`, etc.
- `IS_OUTSOURCING`, `IS_FREELANCER`, `IS_MANUAL`, `IS_AUTO`, `IS_RETAILER_ENTITY`, `IS_PROGRAMMATIC_ENTITY` — booleans for filtering.

### Finance / quality
- `OPERATIONAL_LEVEL` — bucketed difficulty.
- `HAS_ERROR`, `ERROR_TYPES`, `IS_CLOSING`, `TO_CONSIDER_IN_CLOSING_RATE_COMPUTATION`, `NOT_CONSIDERED_REASON` — quality.
- `ACTION_FINANCIAL_GROUP`, `ACTION_TYPE_FINANCE`, `TO_CONSIDER_FOR_FREELANCE_INVOICES`, `UNIT_PRICE`, `ACTUAL_COST`, `FINANCIAL_COST_ET`, `BATCH_RANK`, `BATCH_SIZE`, `PAYMENT_EXCLUSION_REASON`, `FLAGGED_AS_PAYMENT_EXCLUDED`, `BATCH_BILLED_ACTION_ID` — finance.

## Squad-group CASE (ACTIONS side)

```sql
CASE
  WHEN done_by_outsourcing_type = 'ABL' THEN 'ABL'
  WHEN done_by_outsourcing_type = 'CON' THEN 'Concentrix'
  WHEN done_by_outsourcing_type = 'OUT' THEN 'Outsourcia'
  WHEN done_by_human_type       = 'Freelancer' THEN 'Freelance'
  WHEN stockly_team             = '🍷 Operations' THEN 'Ops'
END
```

This mirrors the HANDLERS-side CASE but reads from in-table columns. If a row matches none of the branches (e.g. it's a Stockler outside the Operations team, or a programmatic action), the expression returns `NULL` and the optional `[[AND CASE … = {{squad_group}}]]` filter excludes it whenever the variable is set.

**Customizing "Ops":** the dashboard convention is "🍷 Operations" only. If the user means "all Stocklers", swap to `done_by_human_type = 'Stockler'`. If they mean "ops + bizops", `stockly_team IN ('🍷 Operations','🐍 Bizops')`. Ask if unsure.

## Action-type categorization

The full exhaustive grouping below reconciles to 100% of non-auto actions over a 30-day window for the 5 dashboard squad groups (no `Other` rows). Use the full set if you want totals that match a "raw count" query.

| Group | Action types |
|---|---|
| `order_message` | `order_message_sending`, `order_message_flagged_as_answered_by_str_one_of_next_templated`, `order_message_flagged_as_answered_by_one_of_next_templated`, `order_message_flagged_as_no_answer_required` |
| `supply_message` | `supply_messages_flagged_as_fully_processed` |
| `problem` | `action_type LIKE 'problem%'` |
| `om_up_level` | `update_operational_level` |
| `matching_check` | `register_matching_check`, `investigate_matching_check` |
| `return_labels` | `return_identification_label_file_registration`, `return_identification_label_file_request`, `return_parcel_label_file_registration`, `return_parcel_label_file_request`, `return_ship_label_transmission`, `ask_for_supplier_return_identification_label_snooze`, `register_supplier_return_identification_label_snooze`, `ask_for_return_parcel_label_snooze`, `register_return_parcel_label_snooze` |
| `tracking_info` | `submission_parcel_tracking_info_snooze`, `tracking_info_registration`, `parcel_status_update` |
| `mtw` | `manually_tracked_workflow_creation`, `manually_tracked_workflow_closure`, `manually_tracked_workflow_due_date_update` |
| `cancellation` | `order_line_cancellation`, `order_line_cancellation_decision`, `purchase_cancellation`, `purchase_cancellation_decision` |
| `submission` | `purchase_submission`, `manual_purchase_submission_failure` |
| `refund` | `purchase_refund`, `consumer_invoice`, `acceptable_loss_registration` |
| `delivery_dispute` | `demander_delivery_dispute_opening`, `demander_delivery_dispute_confirmation`, `demander_delivery_dispute_closure`, `supplier_delivery_dispute_decision` |

Always include `ELSE 'other'` as a safety net — new action types appear over time, and silently dropping them produces silently wrong charts. Verify after any major release that the `other` bucket is still near zero.

**Reconciliation rule of thumb:** the sum of all categories should equal `COUNT(*) NOT is_auto` for the same squad-group filter. If it doesn't, run `SELECT action_type, COUNT(*) FROM ACTIONS WHERE … AND action_type NOT IN (<your list>) GROUP BY 1 ORDER BY 2 DESC` to find what's missing.

## Time filtering

`DONE_AT` (or `DONE_AT_PARIS`) is in `TRANSFORMATION.PUBLIC` — **Metabase Field Filters can target it directly**, no `DIM_DATES` join needed. Just:

```sql
[[ AND {{done_at}} ]]
```

with `{{done_at}}` mapped to `ACTIONS / DONE_AT`, widget Date. No "Table and field alias" required because `ACTIONS` is the FROM table (not a CTE or alias).

If you *also* want a `DIM_DATES`-keyed analysis (e.g. you need calendar attributes like business day, week-of-year), join `PUBLIC.DIM_DATES` on `DIM_DATES.date = a.done_at::DATE` — and apply the alias recipe from SKILL.md.

## Reference queries

### Total actions KPI (single number)

```sql
SELECT COUNT(*) AS total_action
FROM TRANSFORMATION.PUBLIC.ACTIONS
WHERE NOT is_auto
  [[ AND {{done_at}} ]]
  [[ AND CASE
       WHEN done_by_outsourcing_type = 'ABL' THEN 'ABL'
       WHEN done_by_outsourcing_type = 'CON' THEN 'Concentrix'
       WHEN done_by_outsourcing_type = 'OUT' THEN 'Outsourcia'
       WHEN done_by_human_type       = 'Freelancer' THEN 'Freelance'
       WHEN stockly_team             = '🍷 Operations' THEN 'Ops'
     END = {{squad_group}} ]];
```

### Actions per category and per handler over time

The "actions per distinct done_by" metric the dashboard uses for productivity:

```sql
SELECT
  date_trunc({{group_by}}, done_at) AS time,
  COUNT(CASE WHEN action_type IN ('order_message_sending', …) THEN 1 END) * 1.0
    / NULLIF(COUNT(DISTINCT CASE WHEN action_type IN ('order_message_sending', …) THEN done_by END), 0)
    AS order_message
  -- … etc per category
FROM TRANSFORMATION.PUBLIC.ACTIONS
WHERE NOT is_auto
  [[ AND {{done_at}} ]]
  [[ AND CASE … END = {{squad_group}} ]]
GROUP BY 1
ORDER BY 1;
```

(`{{group_by}}` is a Text variable: `day`/`week`/`month`. Snowflake accepts those as unit strings in `date_trunc`.)

## Gotchas

- `NOT is_auto` is standard — automated actions otherwise dominate counts.
- `done_by` ≠ handler id. To get the bucket-app squad of an action's performer, there's no clean join — use the in-table `done_by_*` / `stockly_team` columns.
- `NULL` outsourcing_type rows are not outsourcers (the column is set only when applicable). Conversely, `NULL` stockly_team can still be a human action (could be a freelancer).
- The action-type list evolves — when in doubt, run `SELECT DISTINCT action_type FROM TRANSFORMATION.PUBLIC.ACTIONS WHERE done_at >= DATEADD(day,-30,CURRENT_DATE)` to refresh the catalog. Verify against the categorization table above and re-categorize anything new before publishing a chart.
- `DONE_AT_PARIS` is in Europe/Paris timezone (TIMESTAMP_TZ already). For date-based grouping prefer it over `DONE_AT` if business days matter.
