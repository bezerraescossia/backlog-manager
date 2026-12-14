---
name: elaboration
description: Elaborates one item at a time in the Elaboration column of Jira: adds Part 2 of its template with acceptance criteria in EARS and Planguage (verifiable completion criteria for a Spike or Experimento), resolves Pendências and proposes splitting items that are too big. It never changes a status. Use when the user wants to detail, elaborate or split an existing Story, Bug, Enabler, Spike or Experimento, or to resolve its Pendências.
---

# Elaboration

Read `rules/elaboration.md` (the flows and splitting patterns) and `rules/gates.md` (Gate 2) first. Use the `jira-sync` skill for every Jira read or write, and read only the template of the type in use from `templates/`. Epics have no Elaboration: never elaborate them. Do not invent anything the Epic, the Spike results or the user did not say.

## 0. Audit the board

Before choosing an item, read from Jira the child items in Elaboration, Ready for Implementation and the later columns, and run the "Gate audit" from `rules/gates.md`. Report every problem found (for example a `pending` item in Ready for Implementation) before moving on. Report only: never change a status or an item because of the audit.

## 1. Choose the item

- If the user names an item, go straight to it. Otherwise search Jira for child items in the Elaboration status that do not have Part 2 yet, with a suggested order (following "Ordering the Backlog" in the `backlog` skill) and a one-line justification, and let the user choose. Items with `pending` are included: their Pendências come first. The Spikes of the Discovery Epic are elaborated here too.
- Work on one item at a time. Finish it, or pause it, before taking another.
- Read the item from Jira and confirm it is a child item in Elaboration. If it is in Backlog, tell the user to move it in Jira. Never move it yourself.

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
4. Never change the status. Tell the user the item is elaborated, or that Pendências still block it.

## 6. Close the item

Report the item key, what was written and its status. Then offer the next candidate from step 1.
