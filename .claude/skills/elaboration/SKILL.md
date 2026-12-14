---
name: elaboration
description: Elaborates one Backlog item at a time in Jira: adds Part 2 of its template with acceptance criteria in EARS and Planguage, resolves Pendências, proposes splitting items that are too big, and moves the item to the Elaboration status. Use when the user wants to detail, elaborate or split an existing Story, Bug, Enabler, Spike or Experimento, or to resolve its Pendências.
---

# Elaboration

Read `rules/elaboration.md` (the flows and splitting patterns) and `rules/gates.md` (Gate 2) first. Use the `jira-sync` skill for every Jira read or write, and read only the template of the type in use from `templates/`. Epics have no Elaboration: never elaborate them. Do not invent anything the Epic, the Spike results or the user did not say.

## 1. Choose the item

- If the user names an item or an Epic, go straight to it. Otherwise list the Backlog items without the `pending` label, with a suggested order (following "Ordering the Backlog" in the `backlog` skill) and a one-line justification, and let the user choose. Leave the Spikes of the Discovery Epic to the `discovery` skill, which elaborates them.
- Work on one item at a time. Finish it, or pause it, before taking another.
- Read the item from Jira and confirm it is a child item in Backlog.

## 2. Gather context

Read from Jira the parent Epic (objective, requisitos não funcionais), the sibling items, and when useful the Lean Canvas and the Spike results. Use them to ground the criteria. Anything that cannot be grounded is a Pendência, never a guess.

## 3. Pendências

If the item has the `pending` label or elaborating reveals gaps, follow "Resolving pendências" in `rules/elaboration.md`. When the answer depends on the client:

1. Add the gap to the item's Pendências and the `pending` label, through `jira-sync`.
2. Consolidate the questions into a guide for the interviewer, taking suitable questions from `templates/interview-guide.md` and adding item-specific ones, each citing its Jira item. Write it to `interviews/<project>/roteiro-<item-key>.md` and tell the user.
3. Pause this item and offer the next candidate. When the filled guide returns, extract the answers, show a summary for validation, and resume.

## 4. Check the size

Before writing the criteria, check whether the item fits in one sprint (Gate 2, INVEST). If it is too big, or the criteria cover clearly separate behaviors, stop, present a splitting plan using the patterns in `rules/elaboration.md`, and continue only after the user decides. Never split without approval.

## 5. Elaborate

1. Draft Part 2 of the item's template on top of the existing description. Never rewrite Part 1.
2. Run the Gate 2 self-check and report any failure. Fix it or record it as a Pendência.
3. Show the before/after diff of the Description and wait for approval. Write it through `jira-sync`.
4. If no Pendência blocks it, propose the transition to Elaboration as a separate plan row with its own approval. Never move the item further.

## 6. Close the item

Report the item key, what was written and its status. Then offer the next candidate from step 1.
