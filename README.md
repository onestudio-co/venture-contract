# Venture Contract

A small, named set of files that let any human **or agent** pick up a venture cold
and work on it **async, autonomously, and focused** — without re-explaining context.

Developers standardized on `README` / `CONTRIBUTING` / `LICENSE`. Agents standardized
on `AGENTS.md` / `CLAUDE.md`. The **Venture Contract** is the layer above the code:
*why this exists, where it's going, what matters now, and how an agent may act.*

## The files (layered by how often they change)

| Layer | File | Cadence |
|---|---|---|
| North Star + Strategy + **Non-Goals** | `VENTURE.md` | rarely |
| This cycle's objective + key results | `.venture/now.md` | per cycle |
| Live KPI numbers + blockers | `.venture/pulse.md` | live / auto |
| How an agent may act autonomously (**definition of done**) | `.venture/playbook.md` | rarely |
| Decisions + learnings (append-only) | `.venture/log.md` | append |
| Prioritized next actions (generated) | `.venture/backlog.md` | derived |

The two things ordinary docs miss — **Non-Goals** and **Playbook** — are exactly what
make autonomous work safe. Keep the *stable* files (`VENTURE.md`, `playbook.md`) and
the *live* files (`now`, `pulse`, `backlog`) separate so both stay trustworthy.

It **adapts by `type:`** (`startup | tool | open-source | client-contract | research |
internal-tool`) via small overlays in [`overlays/`](overlays). One core, many shapes.

## Use it — install the plugin (recommended for teams)

This repo is also a **Claude Code plugin marketplace**. Every teammate runs two
commands **once**, then gets a `/venture:init` slash command in every project — no
prompt to copy, no repo to clone.

```
/plugin marketplace add onestudio-co/venture-contract
/plugin install venture@onestudio
```

Then, inside any project:

```
/venture:init
```

It reads the standard (bundled with the plugin), infers `type`/`stage` from the
codebase and git history, asks you only the 2–4 things it can't infer (north star,
target numbers, non-goals, autonomy level), and creates `VENTURE.md` + `.venture/`.
You can hint the type: `/venture:init startup`.

To update later: `/plugin marketplace update onestudio`.

### Or, no install — one URL, no cloning

Point any agent at [`AGENTS.md`](AGENTS.md) (self-contained, templates inline):

> Read `https://raw.githubusercontent.com/onestudio-co/venture-contract/main/AGENTS.md`
> and instantiate the Venture Contract for THIS project: infer what you can, ask me
> only the 2–4 things you can't, create `VENTURE.md` + `.venture/`, never invent KPI numbers.

## Contents

- [`AGENTS.md`](AGENTS.md) — self-contained agent instructions + all templates (the URL to point agents at)
- [`GUIDE.md`](GUIDE.md) — how to fill each file well (for humans)
- [`templates/`](templates) — the blank template files
- [`overlays/`](overlays) — per-`type` extras

## The flywheel

```
VENTURE contract → aligned BACKLOG → autonomous run → results update PULSE → next cycle
       ▲                                                          │
       └──────────────────── learnings feed LOG ◄─────────────────┘
```

A tool that reads the contract can produce **on-strategy** backlogs and show venture
health — instead of guessing from raw activity.
