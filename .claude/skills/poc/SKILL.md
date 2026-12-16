---
name: poc
description: Runs the PoC phase (validates the solution technically) after ideation: proposes candidate solutions as hypotheses from the Lean Canvas, creates the PoC Epic with one Experimento per hypothesis, helps run them, drafts the result comment and the go/no-go proposal. The user decides. Use when the Ideation Epic is Closed and the team wants to test solutions before development, or to continue a PoC in progress.
---

# PoC

Read `core/phase-gates.md` first (flow between phases and phase detection), the sections of `references/rules.md` that each step points to, and `core/jira.md` before any Jira read or write. Do not invent anything the Lean Canvas, the research results, the client's decisions or the user did not say: gaps become Pendências and the `pending` label.

## Where are we?

Read the Epics from Jira and run the "Audit" from `core/phase-gates.md` and the "Gate audit" from `core/gates.md` on the PoC Epic's children. Then pick the step:

- Ideation adopted and its Epic not Closed (and gate not waived): stop and point to the `ideation` skill. Ideation closed with "Próxima fase" `Desenvolvimento direto`: point to the `roadmap` skill unless the user asks for a PoC anyway. Project entering at PoC (no Ideation): ask the user for the problem and candidate solutions and record the entry point under Premissas of the PoC Epic.
- No PoC Epic (title starting with `PoC`), or the user wants to test another main hypothesis: step 1, which creates a new PoC Epic. A new premise of an open PoC Epic is a premise Experimento added to it. An uncertainty that appears after the Epic is Closed goes to a Spike or Experimento in a development Epic.
- A PoC Epic exists with Experimentos not yet concluded: step 3.
- All Experimentos concluded and no result comment: step 4.
- Every PoC Epic Closed with the decision recorded: the PoCs are done, point the user to the `roadmap` skill and stop.

## Step 1: Hypotheses

1. Read from Jira the Lean Canvas (final comment on the Ideation Epic) and the Spike results. With no Ideation, use the problem and candidate solutions the user gave (asked one question at a time) in place of the canvas, and cite them as "informado pelo usuário".
2. Propose in the conversation the candidate solutions to test, following "Hypotheses" in `references/rules.md`: one line of reason, the canvas capacity served, the riskiest assumption. Give a recommendation, not a catalog.
3. Discuss with the user: add, remove or merge. Define with them, for each hypothesis, the metric, the success and failure criteria, the time box and the decision after the result. Unknowns go to Pendências.

## Step 2: Epic and Experimentos

1. Build the `PoC: <nome>` Epic (propose the name) as in "PoC Epic content" in `references/rules.md`, with the main Experimento and the premise Experimentos (a Spike for pure research), each with Part 1 of its template in Backlog. Start each Experimento title with its marker (`(principal)`, `(premissa)` or `(complementar)`, see `references/rules.md`).
2. Propose the dependencies between the children (`Blocks` links, see "Dependencies" in `core/jira.md`) and get approval for each.
3. Run the self-check from `core/gates.md` (Gate 1), then present and execute one plan as in `core/jira.md`: the Epic and the children first, then one row per link.

## Step 3: Experimentos

1. Cards the user moved to Elaboration are elaborated as in `core/elaboration.md`: the criteria are set before the experiment and never softened afterwards.
2. Run an experiment only when its card is in Implementation and the user asks. Record evidence in the card, citing sources and measurements. Do not decide conclusions alone.

## Step 4: Result and decision

1. Draft the result comment from `references/poc-result.md` when all Experimentos are concluded, saved as `poc-result.md` (`core/drafts.md`). Show it and post it after approval.
2. Propose the decision (approve, refute, adjust, postpone) with one line per hypothesis. Never fill "Decisão registrada": the user decides and, once they do, offer to record it as a comment.
3. Moving the PoC Epic to Closed belongs to the team. Development starts only when it is Closed with an approval recorded.
