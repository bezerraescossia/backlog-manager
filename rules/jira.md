# Jira rules

Read this file before any read or write on Jira. Hard rules in `AGENTS.md` still apply.

## Scope of responsibility

The agent's content work is concentrated in the first two board columns:

| Column | Purpose | Content level |
|--------|---------|---------------|
| Backlog | High-level project roadmap | Epics (complete description, no Elaboration) and child items (short, objective description). No acceptance criteria on child items yet |
| Elaboration | Items the user moved here, which the agent detailed | Full description per type (see `templates/`), with acceptance criteria in EARS and Planguage where applicable |

Full board flow: Backlog > Elaboration > Ready for Implementation > Implementation > UAT > Deployed. Status names must match these exactly.

- Acceptance criteria are created only in the Elaboration phase, never in Backlog.
- A `pending` item must not move from Elaboration to Ready for Implementation. The user makes the move, and the agent points out any `pending` item that is there anyway (see "Gate audit" in `rules/gates.md`).
- Never change the status of any item, Epic or child. All moves across the board are made by the user in the Jira interface: the user moves a card from Backlog to Elaboration when it is ready to be detailed, and the agent finds it there. Ready for Implementation and the columns after it belong to the team.
- Never edit items that are outside these two columns unless the user explicitly asks. The only standing exception is posting discovery results as comments (see Fields), which is allowed on the Discovery Epic and its Spikes in any status.

## Spikes on the board

Spikes follow the normal flow, with the user moving the card at every step:
- Backlog: only the main question (Part 1 of `templates/spike.md`).
- Elaboration: the agent adds Part 2 (context, questions to answer, expected result, verifiable completion criterion). EARS and User Story do not apply to a Spike.
- Ready for Implementation: the team's.
- Implementation: when the user asks, the agent researches and drafts the result comment (`templates/spike-result.md`), posted after approval.
- UAT: the team validates the result.
- Deployed: the Spike is closed.

## Epics on the board

The agent only creates Epics in Backlog and never moves them. The team moves Epics through the board as it sees fit. The agent never elaborates an Epic: its description is complete from the start.

## Project

- The Jira project is not fixed. The user gives the project key directly, in the session or as an argument. If it was not given, ask before doing anything.
- Every write plan states the project key at the top, so the user can check it before approving.
- Before the first write in a session, read the project metadata (issue types, fields, statuses) instead of assuming names.

## Access

- Use the Atlassian MCP only. No REST scripts, no browser.

## Hierarchy and linking

- Issue types: Epic, and as its direct children Story, Bug, Enabler, Spike and Experimento.
- Every child is linked to its Epic through the `Parent` field. No deeper levels.
- Child types follow the same flow: short description in Backlog, detail added in Elaboration. Epics have no Elaboration: their description is complete from the start.

## Fields

Besides the issue type and, for child items, the `Parent` link, fill only these fields on creation:

- `Summary`
- `Description` (acceptance criteria live inside the Description, written only during Elaboration)
- `Labels`

Do not fill Priority, estimate, assignee or any other field unless the user asks. Jira may apply its own defaults (for example Priority Medium): that is not an agent action.

The toolkit keeps everything in the Description. Project-specific custom fields (for example Resultados, Resultado da pesquisa, Restrições e riscos do teste, Métricas de proteção, Épico relacionado) are never filled. The project should hide them from the work types in use. If a work type still shows them, tell the user once and carry on without filling them.

Labels must be available on every work type used, including Epic. Metadata may omit Labels for an Epic even when Jira accepts it, so verify after creating the first Epic.

Comments are used only to record discovery results (see `rules/discovery.md`), on the Discovery Epic and its Spikes, in any status. A comment is a write like any other and needs a draft and explicit approval.

## Editing existing items

1. Read the current item from Jira.
2. Show a before/after diff of only the fields that will change.
3. Write only after explicit approval.
4. Never overwrite fields the user did not ask to change.

## Labels

- `pending`: the item has information that still needs clarification. Add it when something is unknown. Remove it (with approval) once resolved. When the user moves a `pending` item to Elaboration, its Pendências are resolved before Part 2 is added (see `rules/elaboration.md`).

## Descriptions in Backlog

Objective and short, with no solution design. Exact sections and length are defined in the template of each type, in `templates/`.

- Child items: short description, no acceptance criteria. Detail is added in Elaboration.
- Epics: the exception, because they have no Elaboration. The description follows `templates/epic.md` in full and stays complete, but each section must still be short and objective. Details belong to the child items.

## Open items (to decide)

- Whether items generated by this toolkit need their own marker label (none for now).
