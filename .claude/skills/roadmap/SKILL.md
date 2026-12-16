---
name: roadmap
description: Generates the development roadmap in Jira from the Lean Canvas and the approved PoC (or, for an established product or a skipped phase, from the context the user gives): proposes Epics by user-value outcome, then proposes child items (Story, Enabler, Spike, Experimento) one Epic at a time, all in Backlog with short descriptions, and elaborates their cards in the Elaboration column. Use when the PoC is approved, the Ideation chose "Desenvolvimento direto", the project enters at Development, or a gate was waived, and the user wants to create Epics and child items, or to detail an existing development item.
---

# Roadmap

Read `core/phase-gates.md` first (flow between phases and phase detection), `core/gates.md` (Gate 1) and `core/jira.md` before any Jira read or write. Read only the templates in use from `core/templates/`. Epics are created in Backlog with only their Description; their child items are proposed later, during the Epic's own Elaboration (`core/elaboration.md`), detailed further in Plan (`core/plan.md`). Do not invent anything the Lean Canvas, the PoC result or the user did not say. When there is no Lean Canvas or PoC (established product or skipped phase), the source is what the user provides (the problem, who benefits, what already exists), asked one question at a time: gaps become Pendências and the `pending` label.

## Before starting

1. Check the gates in `core/phase-gates.md` for the phases the project adopted: every PoC Epic the user chose to pursue Closed with the approval recorded, or "Próxima fase" `Desenvolvimento direto`, or an entry point at Development recorded, or an explicit waiver. With none of these, stop and say so, pointing to the `ideation` or `poc` skill, or ask the user to decide the entry point.
2. Read from Jira what exists: the Lean Canvas (final comment on the Ideation Epic), the research results and the PoC result comments. If there are none, collect the context from the user and propose recording the entry point under Premissas of the first Epic.
3. Read the existing Epics and child items, to avoid overlap and to resume where a previous run stopped.

## Step 1: Roadmap of Epics

1. Derive Epics by user-value outcome: each Epic delivers a result the user can perceive (for example, "o cliente consegue contratar o serviço"), tied to the canvas blocks Problema, Segmentos de clientes and Solução (or to the context the user gave), and informed by the approved PoC when there is one. For a new product the first Epic, or the first few, is the MVP: the smallest delivery that validates the value proposition, with its "Objetivo" starting with "MVP:" (no label, no other field). It is usually one Epic, sometimes a few, and the user decides the boundary. Later features are later Epics, proposed one at a time after the MVP, and every Epic must be closable (no catch-all Epic). For an established product every Epic is a feature Epic and none is MVP. Do not make one Epic per feature, and do not create Epics for the Ideation or PoC work.
2. Present the proposed list for discussion, saved as a draft (`core/drafts.md`): Summary, objective and the canvas blocks each one comes from. Suggest an order with a short justification, as text only. The user can add, remove, merge or rename Epics.
3. After the list is approved, create the Epics in Backlog following `core/templates/epic.md`. Each Epic cites its source canvas blocks (or the user's context) under "Contexto e problema". Requisitos não funcionais come from the research and PoC results (technology, constraints). What is unknown goes to Pendências.
4. Run the Gate 1 self-check for Epics before presenting the plan. Create the Epics in one plan, since they are one logical unit.

## Step 2: Child items, one Epic at a time (Epic elaboration)

Follow `core/elaboration.md`, "Epic elaboration", for each Epic the user moves to Elaboration. Take the Epics the user moved to Elaboration, in the order preferred. Do not start the next Epic until the current one's items are created or the user postpones it. When the PoC was skipped, turn the open technical questions (the Lean Canvas Pendências, or what the user flagged) into Spikes or Experimentos at the start of the first Epic, instead of ignoring them.

1. Propose the child items of the Epic, each with its type and a one-line purpose. Allowed types, and when to use them:
   - **Story**: a user-visible capability.
   - **Enabler**: technical work that other items depend on.
   - **Spike**: uncertainty that prevents detailing an item. Use it instead of guessing.
   - **Experimento**: an assumption left open that needs real data.
   - Never generate Bugs: defects appear during use, they are not planned.
2. Each item must contribute to the Epic's objective and must not overlap with another item or Epic. Search Jira before proposing.
3. Discuss the list with the user, then draft each item's Part 1, saved as `backlog-<epic>.md` (`core/drafts.md`), from its template: short, objective, no acceptance criteria, no solution design.
4. Propose the dependencies of the items, including those on items of other Epics (`Blocks` links, see "Dependencies" in `core/jira.md`), and get approval for each.
5. Run the Gate 1 self-check, then present and execute one plan (the Epic's items, each with its `Parent`, then one row per link). The set may be proposed and created across more than one round (Hard Rule 5); the user decides when it is complete and moves the Epic to Implementation. A child item discovered later can still be added directly, without moving the Epic back.

## Step 3: Cards in Elaboration and Plan

When the user moves a development card to Elaboration, or asks to detail one or resolve its Pendências, follow `core/elaboration.md`. When the user moves it to Plan, follow `core/plan.md`. If an item is too big, `references/splitting.md` has the splitting rules and patterns.

## Ordering the Backlog

- The agent only suggests an order, with a short justification in text. It never reorders the board.
- Suggestions consider value, dependencies between items, risk and open `pending` items.
- Do not fill the Priority field. Ordering is a user decision.

## After generating

Report what was created with the Jira keys. Do not elaborate or move anything. The user moves the cards to Elaboration in Jira when they are ready.
