---
description: Instantiate a Venture Contract (VENTURE.md + .venture/) in this project — the OneStudio standard for async, autonomous venture work. Infers what it can, asks only what it can't.
argument-hint: "[type?]  e.g. startup | client-contract | internal-tool | open-source | research | tool"
allowed-tools: Read, Write, Glob, Grep, Bash(git *), Bash(ls *), Bash(find *), Bash(cat *), WebFetch, AskUserQuestion
---

# Instantiate the Venture Contract

Read the bundled Venture Contract standard (it is self-contained — full templates inline):

**`${CLAUDE_PLUGIN_ROOT}/reference/AGENTS.md`**

If that file cannot be read for any reason, fetch the same standard from:
`https://raw.githubusercontent.com/onestudio-co/venture-contract/main/AGENTS.md`

Then instantiate the contract for **THIS project** (the repo in the current working directory):

1. Read the standard fully. Infer `type` and `stage`, and everything else you can, from
   this project's `README.md`, `CLAUDE.md`, package/config files, and git history.
   If `$ARGUMENTS` names a type, use it.
2. Ask me **only** the 2–4 things you genuinely cannot infer: the **north star + its
   metric**, any **target KPI numbers**, the **non-goals**, and **how autonomous** you
   should be (the Playbook MAY / MUST-ask lines). Batch these into one question.
3. Create `VENTURE.md` at the repo root and the `.venture/` folder (`now.md`, `pulse.md`,
   `playbook.md`, `log.md`, `backlog.md`) from the templates in the standard, applying the
   matching **type overlay**.
4. **Never invent KPI numbers** — write `?` and add an "instrument &lt;kpi&gt;" blocker where a
   value is unknown. Direction may be aspirational; Pulse must be real.
5. Leave `.venture/backlog.md` for the backlog extractor unless clear next actions already exist.
6. Keep the **stable** files (`VENTURE.md`, `playbook.md`) and the **live** files (`now`,
   `pulse`, `backlog`) separate.
7. End with a short summary of what you created and the open questions still to answer.

Do not clone anything. Follow the standard exactly.
