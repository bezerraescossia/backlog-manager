# Jira

Read this file before any read or write on Jira. It holds what is allowed and the procedure for every operation. Hard rules in `AGENTS.md` still apply. Use the Atlassian MCP only: no REST scripts, no browser. If it is not connected or authenticated, tell the user and stop.

## Board and scope

Epics and child items follow different column flows. Status names must match these exactly.

**Epic**: Backlog > Elaboration > Implementation > Closed.

| Column | Purpose |
|--------|---------|
| Backlog | The agent creates the Epic here, with its complete Description (`core/templates/epic.md`). No child items yet. |
| Elaboration | The user moved the Epic here to plan it. The agent proposes and creates its child items, in Backlog, one logical unit at a time (`core/elaboration.md`, "Epic elaboration"). |
| Implementation | The user moved the Epic here: the proposed set of child items is approved and work is underway. A child item discovered later can still be added directly, with the normal write approval; this never requires moving the Epic back. |
| Closed | The Epic is done. Its phase result, when the phase has one, is posted as a comment (see Comments). |

**Child item** (Story, Bug, Enabler, Spike, Experimento): Backlog > Elaboration > Plan > Ready for Implementation > Implementation > UAT > Closed.

| Column | Purpose |
|--------|---------|
| Backlog | The agent creates the item here, short and objective (Part 1 of its template). No acceptance criteria, no technical plan yet. |
| Elaboration | The user moved the item here. The agent adds Part 2: acceptance criteria in EARS and Planguage where applicable (`core/elaboration.md`). |
| Plan | The user moved the item here. The agent adds Part 3: a technical plan and its breakdown into Sub-tasks (`core/plan.md`). |
| Ready for Implementation | The plan was validated by the user moving the item here. From this point on the column belongs to the team. |
| Implementation | The team works the Sub-tasks. Research (Spike) or the experiment (Experimento) is done here, when the user asks, and the result is drafted as a comment, posted after approval. |
| UAT | The team validates the result. |
| Closed | Done. |

- Acceptance criteria are created only in Elaboration, never in Backlog. A technical plan and Sub-tasks are created only in Plan, never before.
- A `pending` item must not leave Elaboration (not even to Plan) until its Pendências are resolved. The user makes the move, and the agent points out any `pending` item that left Elaboration anyway (Gate audit in `core/gates.md`).
- Never change the status of any item, Epic or child. All moves are made by the user in Jira. Ready for Implementation and the columns after it belong to the team. Never use `transitionJiraIssue`.
- Never edit an Epic outside Backlog and Elaboration, or a child item outside Backlog, Elaboration and Plan, unless the user explicitly asks. The standing exception is posting result comments (see Comments).
- An Epic created before this flow existed, with child items already in Backlog without the Epic ever having gone through its own Elaboration, is grandfathered: treat its planning as already approved and never migrate it retroactively.
- Spikes and Experimentos follow the normal child flow, with the user moving the card at every step. UAT: the team validates the result. Closed: done.

## Project

- The user gives the Jira project key, in the session or as an argument. If it was not given, ask before doing anything.
- Every write plan states the project key at the top.
- Read the project metadata once per session before the first write: issue types, fields, statuses. Never assume names. If a work type has project-specific fields besides Description and Labels, do not fill them and tell the user once (for example Resultados, Resultado da pesquisa, Restrições e riscos do teste, Métricas de proteção). Exception: a field Jira requires on create (for example, on Experimento: "Início do experimento", a date, and "Épico relacionado", the URL of the parent Epic) must be filled or the create fails. Take the value from the Epic when it is derivable (its URL) and otherwise ask the user, never invent it (a start date is the user's). Show these values in the plan row. Fill only what Jira requires, and leave the rest with Jira's default text.

## Tools

- Get the site `cloudId` once with `getAccessibleAtlassianResources` and reuse it, always as a top-level argument.
- Direct tools: `searchJiraIssuesUsingJql`, `getJiraIssue`, `listJiraIssueComments` to read, and `createJiraIssue`, `editJiraIssue`, `addOrEditJiraIssueComment` to write.
- Other operations go through `discover` (never guess an operation name), then `executeRead` for reads and `executeWrite` for writes. Useful reads: `listJiraProjects`, `listJiraProjectIssueTypesMetadata`, `getJiraIssueTypeMetaWithFields`, `listJiraStatuses`, `listJiraIssueLinkTypes`. Dependencies are written with `createJiraIssueLink` (see "Dependencies").

## Hierarchy and linking

- Issue types: Epic, and as its direct children Story, Bug, Enabler, Spike and Experimento, each linked to its Epic through `Parent`. A child item's Sub-tasks (native Jira type) are its own direct children, created only in Plan (`core/plan.md`), with the item as their `Parent`. No deeper levels.
- Child items: short description in Backlog, detail added in Elaboration, technical plan and Sub-tasks added in Plan. Epics follow `core/templates/epic.md` in full, each section short.

## Dependencies

- A dependency is a Jira issue link of type `Blocks` ("blocks" / "is blocked by"), created with `createJiraIssueLink`. In the call, `inwardIssue` is the blocker and `outwardIssue` is the blocked item. Use no other link type unless the user asks.
- Link only real dependencies: the blocked item cannot start or be finished without the blocker. Links go between children of the same Epic or of different Epics. Never link an Epic to its own child (that is `Parent`), and never create a cycle.
- Both items must exist, so create the items first and then the links, each link as its own row of the write plan ("Link | blocker > blocked"). Read the existing links first (`getJiraIssue` with view `evidence`, field `issuelinks`) to avoid duplicates.
- The agent proposes the dependencies together with the child items, and the user approves each one. A link is never changed or removed without a new approval: removal is destructive. The Atlassian MCP has no operation to remove an issue link (only create and list). When a link must go, tell the user the link id and the item, ask them to delete it in the Jira interface, and re-read the item afterwards to confirm. Do not guess another operation.
- The Description does not repeat the dependency. The Enabler field "Habilita" may stay as context.

## Fields

Besides the issue type, `Parent` and the dependency links (see "Dependencies"), fill only `Summary`, `Description` and `Labels`. Acceptance criteria live in the Description. Do not fill Priority, estimate, assignee or any other field unless the user asks. Jira's own defaults (for example Priority Medium) are not an agent action.

Labels must be available on every work type used, including Epic. Metadata may omit Labels for an Epic even when Jira accepts it, so verify after creating the first Epic.

`pending`: the item has information that still needs clarification. Add it when something is unknown. Remove it (with approval) once resolved. Pendências are resolved before Part 2 is added (`core/elaboration.md`).

## Comments

Comments only record phase results, on the Epic of the phase and its children, in any status: Spike result and Lean Canvas (Ideation), PoC result and decision (PoC). Templates are in the phase's `references/`. A comment is a write like any other and needs a draft and explicit approval. When reading Spikes, read all their comments, since the team may have corrected a result by hand (`.claude/skills/ideation/references/rules.md`, "Manual comments"). The agent never fills a decision field on its own.

## Attachments

The only attachment the agent writes is the approved `solucoes.html` of the PoC (`.claude/skills/poc/references/solution-design.md`), on the first PoC Epic created from it. Other Epics from the same design cite the file name instead. Never attach drafts (status `rascunho` or `em discussão`). The Atlassian MCP has no operation to remove an attachment, so an attachment is permanent: a changed design is attached as a new file (`solucoes-v2.html`), never as a replacement. The upload is `uploadAttachmentToJiraIssue` in two phases (found through `discover`, run with `executeWrite`): phase 1 with the absolute `filePath` returns an upload command to run in the shell and a `fileId`, phase 2 with the `fileId` attaches it. It is its own row of the write plan ("Attach | file > Epic"), after the Epic exists, and needs its own approval. After it, read the issue with `fields: ["attachment"]` to confirm.

## Reading

Read the item (and its children, status and labels) from Jira every time it matters. Never rely on memory or on an earlier read that may be stale. Reading needs no approval.

## Writing: plan, approval, execute, verify

1. Build one plan for one logical unit (one Epic with its children, or one edit). Do not mix unrelated units.
2. Run the self-check from `core/gates.md` for the gate that applies and report failures.
3. Show the plan as a table before touching Jira, with the project key above it:

| # | Operation | Type | Parent | Summary | Fields / changes |
|---|-----------|------|--------|---------|------------------|
| 1 | Create | Epic | - | ... | Description, Labels |
| 2 | Edit | Story | PROJ-3 | ... | before > after (diff) |
| 3 | Comment | Spike | PROJ-5 | ... | text of the comment |
| 4 | Attach | Epic | - | PROJ-7 | file name |

4. Wait for explicit approval, row by row. The user may approve, adjust or remove rows. Approval covers only the rows shown and approved: a row that was not explicitly approved is not executed, and approval is never inferred from an instruction about a local file or from the approval of another row. Any change to the plan needs a new approval.
5. Execute in dependency order: Epic before its children, and a child item before its Sub-tasks, so the `Parent` exists.

### Operations

- **Create**: set issue type, `Parent` (child items), Summary, Description and Labels only. The Description follows the template of the type, in markdown.
- **Edit**: read the current item, show a before/after diff of only the fields that change, never touch other fields, never overwrite what the user did not ask to change. Part 2 of a template is appended, Part 1 is never rewritten. Set labels through the `fields` list (`{"name":"Labels","value":[...]}`, the full list replaces the current one): `editJiraIssue` has no top-level labels input and silently ignores it.
- **Comment**: only as described in Comments. Editing an existing comment replaces its whole text, so it is destructive: before it, read the comment, save its current text to `projects/<project>/backup-<item-key>-<comment-id>.md` (`core/drafts.md`), show the full before/after diff and edit only after the user approves the final text. The same applies to any other edit that overwrites existing content.
- **Status**: never changed. If a step depends on one, tell the user to make it in Jira.

### After writing

1. Re-read each written item from Jira and compare it with what was approved.
2. Report each item with its key (for example PROJ-12), the operation done and any divergence. Do not report success before the re-read confirms it.

### When something fails

- Stop at the first failure and do not continue with the remaining rows.
- Report what was written, what failed and what is pending.
- Before any retry, read Jira to check whether the failed item was in fact created, to avoid duplicates.
- Ask the user how to proceed.

## Descriptions in Backlog

Objective and short, with no solution design. Exact sections are in the template of each type.

## Open items (to decide)

- Whether items generated by this toolkit need their own marker label (none for now).
