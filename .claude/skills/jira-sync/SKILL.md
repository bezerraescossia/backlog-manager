---
name: jira-sync
description: Reads from and writes to Jira through the Atlassian MCP for the backlog toolkit: read projects and items, create Epics and child items, edit with a diff, transition status and post comments, always behind an approved plan. Use when any step needs to read the current backlog state from Jira or create, edit, move or comment on a Jira item.
---

# Jira sync

The procedure for every Jira operation in this toolkit. What is allowed is defined by `rules/jira.md` and the hard rules in `AGENTS.md`. Read `rules/jira.md` first, then follow this procedure. For templates read only the one in use, from `templates/`.

## Before anything

1. Confirm the project key was given by the user. If not, ask.
2. Use only the Atlassian MCP. If it is not connected or not authenticated, tell the user and stop. Never fall back to scripts or a browser.
3. Read the project metadata once per session: issue types, fields, statuses. Never assume names. If a work type has project-specific fields besides Description and Labels, do not fill them and tell the user once (see `rules/jira.md`).

## Tools (Atlassian MCP)

- Get the site `cloudId` once with `getAccessibleAtlassianResources` and reuse it, always passed as a top-level argument.
- Direct tools: `searchJiraIssuesUsingJql`, `getJiraIssue`, `listJiraIssueComments` for reading, and `createJiraIssue`, `editJiraIssue`, `transitionJiraIssue`, `addOrEditJiraIssueComment` for writing.
- Other operations go through `discover` (never guess an operation name), then `executeRead` for reads. Useful read operations: `listJiraProjects`, `listJiraProjectIssueTypesMetadata`, `getJiraIssueTypeMetaWithFields`, `listJiraStatuses`, `listJiraIssueTransitions`.
- For a transition, list the issue's transitions first and match the target status, not the transition name.

## Reading

- Read the item (and its children, status and labels) from Jira every time it matters. Never rely on memory or on an earlier read that may be stale.
- Reading needs no approval.

## Writing: the plan

Every write follows the same loop: plan, approval, execute, verify.

1. Build one plan for one logical unit (one Epic with its children, or one edit). Do not mix unrelated units.
2. Run the self-check from `rules/gates.md` for the gate that applies and report failures.
3. Show the plan as a table, before touching Jira, with the project key stated above it:

| # | Operation | Type | Parent | Summary | Fields / changes |
|---|-----------|------|--------|---------|------------------|
| 1 | Create | Epic | - | ... | Description, Labels |
| 2 | Edit | Story | PROJ-3 | ... | before > after (diff) |
| 3 | Transition | Story | PROJ-3 | ... | Backlog > Elaboration |
| 4 | Comment | Spike | PROJ-5 | ... | text of the comment |

4. Wait for explicit approval. The user may approve, adjust or remove rows. Approval covers only what was shown: any change to the plan needs a new approval.
5. Execute in dependency order: Epic before its children, so the `Parent` exists.

## Operations

- **Create**: set issue type, `Parent` (child items), Summary, Description and Labels only. Description follows the template of the type, written in markdown, which Jira converts correctly.
- **Edit**: set labels through the `fields` list (`{"name":"Labels","value":[...]}`, the full list replaces the current one). `editJiraIssue` has no top-level labels input and silently ignores it. Read the current item, show a before/after diff of only the fields that change, never touch other fields. Part 2 of a template is appended, Part 1 is never rewritten.
- **Transition**: a separate row with its own approval. Only Backlog to Elaboration for child items. Never move Epics or move items beyond Elaboration. Check for the `pending` label first and tell the user.
- **Comment**: only discovery results (Spike result, Lean Canvas) on the Discovery Epic and its Spikes, following `templates/spike-result.md` and `templates/lean-canvas.md`.

## After writing

1. Re-read each written item from Jira and compare it with what was approved.
2. Report each item with its key (for example PROJ-12), the operation done and any divergence found.
3. Do not report success before the re-read confirms it.

## When something fails

- Stop at the first failure. Do not continue with the remaining rows.
- Report what was written, what failed and what is pending.
- Before any retry, read Jira to check whether the failed item was in fact created, to avoid duplicates.
- Ask the user how to proceed.
