---
name: backlog
description: Generates the project roadmap in Jira from the Lean Canvas: proposes Epics by user-value outcome, then proposes child items (Story, Enabler, Spike, Experimento) one Epic at a time, all in Backlog with short descriptions. Use when discovery is done (or its gate was waived) and the user wants to create Epics and child items for a project.
---

# Backlog

Follow `rules/gates.md` (Gate 1) and use the `jira-sync` skill for every Jira read or write. Read only the templates in use from `templates/`. Everything created here is in Backlog: elaboration belongs to `rules/elaboration.md`. Do not invent anything the Lean Canvas, the Spike results or the user did not say: gaps become Pendências and the `pending` label.

## Before starting

1. Check the gate in `rules/discovery.md`: the `Descoberta` Epic must be Deployed in Jira, or the user must have waived the gate explicitly. Otherwise stop and say so.
2. Read from Jira the Lean Canvas (final comment on the Discovery Epic) and the result comments of the Spikes. If the gate was waived and they do not exist, ask the user for the context instead.
3. Read the existing Epics and child items, to avoid overlap and to resume where a previous run stopped.

## Stage 1: Roadmap of Epics

1. Derive Epics by user-value outcome: each Epic delivers a result the user can perceive (for example, "o cliente consegue contratar o serviço"), tied to the canvas blocks Problema, Segmentos de clientes and Solução. Do not make one Epic per feature, and do not create Epics for the Discovery work.
2. Present the proposed list for discussion: Summary, objective and the canvas blocks each one comes from. Suggest an order with a short justification, as text only. The user can add, remove, merge or rename Epics.
3. After the list is approved, create the Epics in Backlog through `jira-sync`, following `templates/epic.md`. Each Epic cites its source canvas blocks under "Contexto e problema". Requisitos não funcionais come from the Spike results (technology, constraints). What is unknown goes to Pendências.
4. Run the Gate 1 self-check for Epics before presenting the plan. Create the Epics in one plan, since they are one logical unit.

## Stage 2: Child items, one Epic at a time

Take the Epics in the order the user prefers. Do not start the next Epic until the current one's items are created or the user postpones it.

1. Propose the child items of the Epic, each with its type and a one-line purpose. Allowed types, and when to use them:
   - **Story**: a user-visible capability.
   - **Enabler**: technical work that other items depend on.
   - **Spike**: uncertainty that prevents detailing an item. Use it instead of guessing.
   - **Experimento**: an assumption left open by the canvas that needs real data.
   - Never generate Bugs: defects appear during use, they are not planned.
2. Each item must contribute to the Epic's objective and must not overlap with another item or Epic. Search Jira before proposing.
3. Discuss the list with the user, then draft each item's Part 1 from its template: short, objective, no acceptance criteria, no solution design.
4. Run the Gate 1 self-check, then present and execute one plan (the Epic's items) through `jira-sync`, each with its `Parent`.

## Ordering the Backlog

- The agent only suggests an order, with a short justification in text. It never reorders the board.
- Suggestions consider value, dependencies between items, risk and open `pending` items.
- Do not fill the Priority field. Ordering is a user decision.

## After generating

Report what was created with the Jira keys. Do not elaborate or move anything. The user moves the cards to Elaboration in Jira when they are ready, and the `elaboration` skill picks them up there.
