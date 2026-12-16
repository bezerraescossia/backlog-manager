# Elaboration

Elaboration is a board column, not a phase. Any phase skill that finds an Epic or a child item in the Elaboration column (or is asked to detail a card or resolve its Pendências) follows this file. Rules in `core/jira.md` and `core/gates.md` apply, and every write needs a draft and explicit approval. Do not invent anything the Epic, the research results or the user did not say: a gap is a Pendência.

The user moves cards to Elaboration in Jira. The agent never changes a status.

Epic elaboration and child item elaboration are different kinds of work: an Epic's Elaboration proposes and creates its child items (below); a child item's Elaboration adds its acceptance criteria (steps 0 to 6). A child item's technical plan and Sub-tasks are added later, in Plan, not here (`core/plan.md`).

## Epic elaboration

When the user moves an Epic to Elaboration, or it already sits there with child items still missing or incomplete:

1. Read the Epic and whatever already informs its child items for the phase in use: the Lean Canvas and research results (Ideation), the approved solution design and the agreed hypotheses and slices (PoC), or the Lean Canvas and PoC result (Development). Follow the phase skill's own rules for what each child item should be.
2. Propose the child items for this round, each with its type and a one-line purpose. Work one logical batch at a time (Hard Rule 5): the Epic's full set of child items may be proposed and created across several rounds while it stays in Elaboration.
3. Run the Gate 1 self-check (`core/gates.md`) on each proposed child item, then present and execute one write plan (`core/jira.md`): the child items, each with the Epic as `Parent`, then one row per dependency link.
4. Report what was created. The user decides when the proposed set is enough and moves the Epic to Implementation; that move means the plan is approved. A child item discovered later can still be proposed and created directly, without moving the Epic back to Elaboration.

The rest of this file is child item elaboration: adding acceptance criteria to a Story, Bug, Enabler, Spike or Experimento.

## 0. Audit the board

Before choosing an item, read from Jira the child items in Elaboration, Plan, Ready for Implementation and the later columns, and the Epics in Elaboration and beyond, and run the "Gate audit" from `core/gates.md`. Report every problem found (for example a `pending` item in Plan, or a child item ahead of its Epic's own planning) before moving on. Report only: never change a status or an item because of the audit.

## 1. Choose the item

- If the user names an item, go straight to it. Otherwise search Jira for child items in Elaboration without Part 2 yet, suggest an order with a one-line justification (value, dependencies, risk, open `pending` items) and let the user choose. Items with `pending` are included: their Pendências come first.
- Work on one item at a time. Finish it, or pause it, before taking another.
- Read the item from Jira and confirm it is in Elaboration. If it is in Backlog, tell the user to move it in Jira.

## 2. Gather context

Read from Jira the parent Epic (objective, requisitos não funcionais), the sibling items and, when useful, the Lean Canvas and the research results. Use them to ground the criteria. What cannot be grounded is a Pendência.

## 3. Resolve Pendências

If the item has the `pending` label or elaborating reveals gaps:

1. List the open questions (read them from Jira, never from memory).
2. Ask the user one topic at a time, with a recommended answer when there is a sensible default.
3. Update the item with the answers and show a diff before writing.
4. When no open question remains, propose removing the `pending` label. Remove it only after approval.

When the answer depends on the client:

1. Add the gap to the item's Pendências and the `pending` label.
2. Consolidate the questions into a guide for the interviewer, from the question bank in `.claude/skills/ideation/references/interview-guide.md` plus item-specific ones, each citing its Jira item. Save it as `roteiro-<item-key>.md` following `core/drafts.md` and tell the user.
3. Pause this item and offer the next one. When the filled guide returns, extract the answers, show a summary for validation, and resume.

## 4. Check the size

Before writing the criteria, check whether a Story fits in one sprint (Gate 2, INVEST). If it is too big, or the criteria cover clearly separate behaviors, stop and present a splitting plan with `.claude/skills/roadmap/references/splitting.md`. Continue only after the user decides.

## 5. Elaborate

1. Draft Part 2 of the item's template (`core/templates/<type>.md`) on top of the existing description. Never rewrite Part 1.
2. Run the Gate 2 self-check from `core/gates.md` and report any failure. Fix it or record it as a Pendência.
3. Show the before/after diff of the Description and wait for approval. Write it as in `core/jira.md`.
4. Tell the user the item is elaborated, or that Pendências still block it. The user moves it to Plan next (`core/plan.md`). Never change its status.

## 6. Close the item

Report the item key and what was written. Then offer the next candidate from step 1.

## What changes by type

- Story, Bug, Enabler: acceptance criteria in EARS, Planguage only for measurable quality (see the template).
- Spike: question, expected result and a verifiable completion criterion, defined before any research.
- Experimento: metric, success and failure criteria and duration, defined before the experiment starts. In the PoC phase the criteria may be technical.
