# Stockly Ops Claude plugins

A shared [Claude Code plugin marketplace](https://docs.claude.com/en/docs/claude-code/plugins) for the Stockly Ops/Bizops team.

## Plugins

| Plugin | What it does |
|---|---|
| `ops-datamodel` | Stockly Ops/Bizops data model reference — schemas, joins, and Metabase patterns for the Task Assignment app, the Bucket pipeline (buckets/handlers/assignments/bucket lines), and the Activity log. |
| `volume-spike-rca` | Slash command `/rca` to investigate Bucket Volume Spike alerts. Without arguments lists the current spike candidates; with a bucket name runs the production First Analysis agent and shows its markdown. |

## Install (for teammates)

Add the marketplace once, then install the plugin(s):

```
/plugin marketplace add Stockly/stockly-claude-plugins
/plugin install ops-datamodel@stockly-ops
/plugin install volume-spike-rca@stockly-ops
```

(Replace `Stockly/stockly-claude-plugins` with the actual repo path once it's pushed.)

To get updates later:

```
/plugin marketplace update stockly-ops
```

## Develop locally

Point Claude Code at this folder directly without GitHub:

```
/plugin marketplace add ~/Desktop/Pro/Projects/stockly-claude-plugins
/plugin install ops-datamodel@stockly-ops
/plugin install volume-spike-rca@stockly-ops
```

## Layout

```
stockly-claude-plugins/
├── .claude-plugin/
│   └── marketplace.json          # marketplace listing
└── plugins/
    ├── ops-datamodel/
    │   ├── .claude-plugin/plugin.json
    │   └── skills/
    │       └── ops-datamodel/
    │           ├── SKILL.md
    │           └── references/
    └── volume-spike-rca/
        ├── .claude-plugin/plugin.json
        └── commands/
            └── rca.md
```
