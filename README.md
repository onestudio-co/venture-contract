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

## Use it in a project — no cloning

Point your coding agent at [`AGENTS.md`](AGENTS.md) (it is self-contained) and ask it
to instantiate the contract in the current project. A ready-to-paste prompt:

> Read the Venture Contract standard at
> `https://raw.githubusercontent.com/onestudio-co/venture-contract/main/AGENTS.md`.
> Then instantiate it for THIS project: infer `type`/`stage` and everything you can
> from the codebase and git history, ask me only the 2–4 things you can't infer
> (north star, target numbers, non-goals, how autonomous I want you to be), create
> `VENTURE.md` + `.venture/` accordingly, and never invent KPI numbers.

The agent fetches one URL, understands the standard, and scaffolds the contract.
`AGENTS.md` contains the full templates inline — nothing to clone.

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
