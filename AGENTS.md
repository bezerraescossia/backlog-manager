# Backlog Manager

Toolkit to discover, create, elaborate and sync high-level backlogs (Epics and their child items) with Jira. This repo holds rules, templates and skills only. It never stores backlog state. The only other thing that may appear is `interviews/`, a git-ignored working folder for client question guides: it is temporary and never a source of truth.

## Hard rules

1. Jira is the single source of truth. Read current state from Jira. Never rely on memory or local copies.
2. Never create, edit or delete anything in Jira without first showing a draft and receiving explicit approval for that specific change.
3. Hierarchy is Epic > child item. Child types are Story, Bug, Enabler, Spike and Experimento, all directly under the Epic. Do not create other levels (Initiative, Task, Sub-task) unless the user asks.
4. Do not invent facts, requirements or stakeholders. If information is missing, ask.
5. Work in small steps. Propose, get confirmation, then proceed. Do not generate a whole backlog in one pass.
6. Access Jira through the Atlassian MCP only.
7. Discovery comes first. No Epic other than `Descoberta`, and no child item of another Epic, is created in Jira until the Discovery Epic is Deployed, unless the user explicitly waives it. Details in `rules/discovery.md`.
8. Never change the status of any item (Epic or child item). Moving cards across the board is done only by the user, in the Jira interface. The agent reads the status to know what to do.
9. An item with the `pending` label must not go from Elaboration to Ready for Implementation. The user decides the move, but the agent checks the gates on every item it sees and points out any problem (see "Gate audit" in `rules/gates.md`).

## Language

- Instructions, rules and skills: English.
- Backlog content (titles, descriptions, acceptance criteria): Brazilian Portuguese.

## Workflow

Discovery -> Backlog -> Elaboration, with Jira sync supporting every stage. The first two follow the board columns. Each stage is covered by the files below: Discovery by `rules/discovery.md` and the `discovery` skill, Backlog by the `backlog` skill, `templates/` and `rules/gates.md`, Elaboration by `rules/elaboration.md` and the `elaboration` skill, Jira sync by `rules/jira.md` and the `jira-sync` skill.

## References (load only when relevant)

| When you are... | Read |
|-----------------|------|
| Writing or reviewing any item (gate checks: quality criteria before an item enters Backlog or Elaboration) | `rules/gates.md` |
| Reading from or writing to Jira (fields, issue types, labels, MCP usage) | `rules/jira.md`, and the `jira-sync` skill for the procedure |
| Drafting a new item | `templates/<type>.md` (`epic`, `story`, `bug`, `enabler`, `spike`, `experiment`), only the type in use. Also `templates/spike-result.md` (Spike result comment) and `templates/lean-canvas.md` (final Epic comment) |
| Starting a project, or creating any Epic other than the Discovery Epic | `rules/discovery.md`, and the `discovery` skill for the procedure. Also `templates/interview-guide.md` (question bank for the client interviewer) |
| Creating Epics and child items from the Lean Canvas, or suggesting the Backlog order | the `backlog` skill |
| Elaborating, splitting or resolving Pendências of existing items | `rules/elaboration.md`, and the `elaboration` skill for the procedure |
