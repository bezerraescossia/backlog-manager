# Backlog Manager

Toolkit to discover, validate, create, elaborate and sync high-level backlogs (Epics and their child items) with Jira. This repo holds rules, templates and skills only. It never stores backlog state. The only other thing that may appear is `projects/`, a git-ignored buffer of drafts per project (question guides, results, canvas, backlog proposals): it is temporary and never a source of truth (see `core/drafts.md`).

## Hard rules

1. Jira is the single source of truth. Read current state from Jira. Never rely on memory or local copies.
2. Never create, edit or delete anything in Jira without first showing a draft and receiving explicit approval for that specific change. Approval is per write and never inferred: an instruction about a local draft is not approval to write to Jira.
3. Hierarchy is Epic > child item > Sub-task. Child types are Story, Bug, Enabler, Spike and Experimento, all directly under the Epic. A child item's Sub-tasks are native Jira Sub-tasks, created only in its Plan column (`core/plan.md`). Do not create other levels (Initiative, Task) unless the user asks.
4. Do not invent facts, requirements or stakeholders. If information is missing, ask.
5. Work in small steps. Propose, get confirmation, then proceed. Do not generate a whole backlog in one pass.
6. Access Jira through the Atlassian MCP only.
7. Phases come in order: Ideation, PoC, Development. The user decides which ones the project adopts (the entry point); a new project follows all three by default. A later phase's Epics are not created until the adopted earlier phases are Closed (and, for the PoC, its approval is recorded), unless the user explicitly waives it. Details only in `core/phase-gates.md`.
8. Never change the status of any item (Epic or child item). Moving cards across the board is done only by the user, in the Jira interface. The agent reads the status to know what to do.
9. An item with the `pending` label must not leave Elaboration (not even to Plan). The user decides the move, but the agent checks the gates on every item it sees and points out any problem (see "Gate audit" in `core/gates.md`).
10. The Lean Canvas is agnostic to "how". Candidate solutions are tested in the PoC phase. The go/no-go is the user's decision, never the agent's.

## Language

- Instructions, rules and skills: English.
- Backlog content (titles, descriptions, acceptance criteria): Brazilian Portuguese.

## Workflow

Ideation -> PoC -> Development, in order, each optional by the user's decision (an established product may enter directly at Development). Every phase uses the same two board flows, one for Epics and one for every child item (`core/jira.md`), and every item becomes a Jira ticket. One skill per phase; the rest is shared in `core/`.

| Phase | Skill | What it does |
|-------|-------|--------------|
| Ideation (validates the business) | `ideation` | `Ideação` Epic, research Spikes, client questions, Lean Canvas |
| PoC (validates the solution technically) | `poc` | HTML solution design discussed with the technical team, then `PoC: <nome>` Epics (one per main hypothesis) tested by vertical slices (Experimentos) supported by Spikes and Enablers, result and go/no-go proposal |
| Development | `roadmap` | Epics by user value, child items, splitting |

Which phase is the project in? Read `core/phase-gates.md`. For a request about one card (elaborate it, resolve its Pendências), read its parent Epic and use the skill of that phase, which points to `core/elaboration.md`.

## References (load only when relevant)

| When you are... | Read |
|-----------------|------|
| Deciding the phase or checking a gate between phases | `core/phase-gates.md` |
| Reading from or writing to Jira (fields, issue types, labels, MCP tools, plan and approval) | `core/jira.md` |
| Writing or reviewing any item (quality gates) | `core/gates.md` |
| Detailing a card in the Elaboration column (an Epic's child items, or a child item's acceptance criteria) or resolving Pendências | `core/elaboration.md` |
| Planning a child item in the Plan column (technical plan and Sub-tasks) | `core/plan.md` |
| Saving a draft to `projects/` before sending it to Jira | `core/drafts.md` |
| Drafting an item | `core/templates/<type>.md` (`epic`, `story`, `bug`, `enabler`, `spike`, `experiment`), only the type in use |
| Working on a phase | the skill of the phase and, in its `references/`, only the file a step points to |
