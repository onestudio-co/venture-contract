---
autonomy: guarded          # full | guarded | ask-first
default_model: claude-opus-4-8
ship_flow: "/shipgate:turbo"
updated: <YYYY-MM-DD>
---

# Playbook — how to work here

## MAY do without asking
- <e.g. fix bugs, add tests, refactor within a module, update docs>

## MUST ask first
- <e.g. schema/API changes, billing, external comms, deleting data, new dependencies>

## Definition of Done
- <e.g. tests pass, typecheck clean, verified by driving the real flow, changelog updated>

## Review gates
- <e.g. adversarial code review before merge; human approval before deploy>

## How to ship
- <e.g. run `/shipgate:turbo <task>`; land via `/land-and-deploy`>

## Conventions
- <stack, key commands, where things live — or "see CLAUDE.md">
