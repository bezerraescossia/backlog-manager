# Drafts buffer

Read this file when a step asks you to save a draft to `projects/`. The folder `projects/` is git-ignored and only a buffer: drafts survive `/clear` and can be reviewed before anything goes to Jira. Jira stays the single source of truth. Nothing in `projects/` is ever read as backlog state, and anything that matters is written to Jira.

## Layout

One subfolder per project, in lowercase (for example `projects/cenarium/`), with one file per draft:

| File | Draft |
|------|-------|
| `roteiro.md`, `roteiro-<item-key>.md` | Question guide for the client interviewer (filled in by the interviewer and returned) |
| `spike-<item-key>.md` | Result comment of a Spike |
| `lean-canvas.md` | Lean Canvas |
| `solucoes.html` | PoC solution design, discussed with the technical team (`.claude/skills/poc/references/solution-design.md`) |
| `poc-result.md` | PoC result comment |
| `backlog-<epic-key or slug>.md` | Proposal of one Epic, its child items and their dependencies (one file per Epic, to keep one Epic at a time) |

## Header

Every file starts with this block, kept up to date by the agent:

```
---
projeto: <nome>
origem: <chave do item no Jira, ou "conversa">
data: <AAAA-MM-DD da última alteração>
status: rascunho | em discussão | aprovado | enviado
---
```

## Flow

1. Save the draft with status `rascunho`, show it and tell the user the path. The user may edit the file.
2. `em discussão` is for a draft the user took to the team for review (for example `solucoes.html`): the agent waits and applies the feedback the user relays. Only the user's explicit "sim" to that specific file sets `aprovado`. Approval covers the content as it was when approved and never carries over to another file. Only files with status `aprovado` are sent.
3. Before sending to Jira, read the file again. If it changed after the approval (the date is newer than the approval, or the content differs from what was shown), show what changed and ask for a new approval. Read the current Jira item too and show any divergence, as in `core/jira.md`.
4. If the send overwrites an existing Jira comment, first save its current text to `backup-<item-key>-<comment-id>.md` (see `core/jira.md`).
5. The write plan lists the deletion of the draft file as its own row ("delete file X after sending"), so the user's approval covers it. After the write is confirmed by the re-read, delete the file if that row was approved. Otherwise set `enviado` and keep it. Never delete a file that was not in an approved row.

## Rules

- `solucoes.html` is not sent as text: once `aprovado`, it is attached to the first PoC Epic created from it (`core/jira.md`, "Attachments"). An attached version is never replaced, a new version is `solucoes-v2.html`.
- A draft is never sent without the approval of hard rule 2 in `AGENTS.md`. The approval of the file does not replace the plan shown by `core/jira.md`.
- Instructions about a draft ("update", "redo", "rewrite" the file) change only the local file. Sending to Jira needs an explicit "post", "send" or "publish" that names the item. When a message mixes several actions and one is ambiguous, do only the explicit ones and ask about the rest.
- If the file and Jira disagree, Jira wins. Say so and update the file.
- Unanswered questions in a returned guide stay as Pendências, never assumptions.
