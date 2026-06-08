---
description: Run the Bucket Volume Spike First Analysis agent. Without arguments, lists current top spike candidates. With a bucket name, runs the agent and shows the analysis.
allowed-tools: Bash
argument-hint: "[bucket name — optional, use full name including emojis]"
---

# Bucket Volume Spike — First Analysis

User asked to investigate a volume spike on the Task Assignment app. Their argument was: **$ARGUMENTS**

## Decide the mode

- If **$ARGUMENTS is empty or only whitespace** → **list mode**: show the user the current top spike candidates and ask which one to investigate.
- Otherwise → **analysis mode**: treat `$ARGUMENTS` as a bucket name and run the agent.

## List mode

Run this shell command verbatim (no edits):

```bash
curl -sS https://task-assignment.stockly.tech/api/alert-rules/diagnostics \
  | python3 -c "
import json, sys
d = json.load(sys.stdin)
cands = d.get('top_candidates_ignoring_threshold', [])[:15]
if not cands:
    print('No candidates currently. The agent has nothing to analyze.')
else:
    print(f'{\"ratio\":>6}  {\"today\":>5}  {\"avg\":>6}  bucket')
    for c in cands:
        print(f\"{c['ratio']:>5.2f}×  {c['today_count']:>5}  {c['avg_count']:>6.1f}  {c['bucket']}\")
"
```

Then tell the user:
> Pick one of the buckets above and re-invoke `/rca <bucket name>` (full name including emojis, no quotes needed).

## Analysis mode

Run this shell command, substituting the user's argument as the bucket name. Use a Python-encoded URL parameter so emojis and spaces are handled correctly:

```bash
BUCKET="$ARGUMENTS"
ENCODED=$(BUCKET="$BUCKET" python3 -c "import urllib.parse, os; print(urllib.parse.quote(os.environ['BUCKET']))")
curl -sS --max-time 120 -X POST \
  "https://task-assignment.stockly.tech/api/alert-rules/test-first-analysis-text?bucket=$ENCODED" \
  | python3 -c "
import json, sys
d = json.load(sys.stdin)
out = (d.get('agent_output') or '').strip()
if out:
    p = d.get('payload', {})
    print(f\"Bucket: {p.get('bucket')}\")
    print(f\"Ratio: {p.get('ratio')}× ({p.get('today_count')} vs avg {p.get('avg_count')})\")
    print()
    print(out)
else:
    print('Agent returned no analysis. Raw response:')
    print(json.dumps(d, indent=2, ensure_ascii=False))
"
```

This call can take **20–60 seconds** (the agent runs up to 8 SQL queries against the Ops Postgres). Don't time out under 90 seconds.

Once you have the output, **show it to the user verbatim**. Do NOT rewrite, summarize, or add your own analysis on top. The point of the command is for the user to see exactly what the production agent produced, so they can judge prompt quality.

If the agent returned an empty analysis, surface the full JSON so the user can see why (timeout, error, no candidates, etc.).
