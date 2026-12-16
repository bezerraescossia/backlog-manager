---
name: poc
description: Runs the PoC phase (validates the solution technically) after ideation: designs candidate solutions in an HTML document for the technical team to discuss, turns the chosen ones into hypotheses tested by vertical slices, creates the PoC Epic with its Experimentos, helps run them, drafts the result comment and the go/no-go proposal. The user decides. Use when the Ideation Epic is Closed and the team wants to test solutions before development, or to continue a PoC in progress.
---

# PoC

Read `core/phase-gates.md` first (flow between phases and phase detection), the sections of `references/rules.md` that each step points to, and `core/jira.md` before any Jira read or write. Do not invent anything the Lean Canvas, the research results, the client's decisions, the technical team or the user did not say: gaps become Pendências and the `pending` label. The only exception is a solution option proposed by the agent, always labeled as such (see "Solution design" in `references/rules.md`).

## Where are we?

Read the Epics from Jira and run the "Audit" from `core/phase-gates.md` and the "Gate audit" from `core/gates.md` on the PoC Epic's children. Then pick the step:

- Ideation adopted and its Epic not Closed (and gate not waived): stop and point to the `ideation` skill. Ideation closed with "Próxima fase" `Desenvolvimento direto`: point to the `roadmap` skill unless the user asks for a PoC anyway. Project entering at PoC (no Ideation): step 1 with the problem and capacities the user gives, and record the entry point under Premissas of the PoC Epic.
- No PoC Epic (title starting with `PoC`), or the user wants to test another main hypothesis: look for `projects/<project>/solucoes.html` (`core/drafts.md`). Missing, or with status `rascunho`: step 1. Status `em discussão`: the pause of step 1 is still open, ask the user for the team's feedback. Status `aprovado`: step 2. The file only says where the design stands, it is never backlog state.
- A PoC Epic exists in Backlog: its own Description is done; nothing else happens until the user moves it to Elaboration.
- A PoC Epic in Elaboration: step 4, to propose or finish its slices, Spikes and Enablers.
- A PoC Epic in Implementation or beyond with Experimentos not yet concluded: step 5. A new unknown of an open PoC Epic is a Spike or an Enabler added to it (step 4 again, even past Elaboration: adding a child item never requires moving the Epic back), or a new slice, if it is an end-to-end test. An uncertainty that appears after the Epic is Closed goes to a Spike or Experimento in a development Epic.
- All Experimentos concluded (or the progression stopped at a failed slice) and no result comment: step 6.
- Every PoC Epic Closed with the decision recorded: the PoCs are done, point the user to the `roadmap` skill and stop.

## Step 1: Solution design

The Lean Canvas says what and for whom, never how. This step draws the possible solutions so the technical team can discuss them before any hypothesis exists.

1. Read from Jira the Lean Canvas (final comment on the Ideation Epic) and the Spike results. With no Ideation, ask the user, one question at a time, for the problem and the capacities, and cite them as "informado pelo usuário".
2. Ask the user the depth of the design (from a short paragraph per option to a full document). Depth is proportional to the case: a heavy gate is a failure of the method.
3. Collect the options already raised by the team, the client or the research. Add at most one or two alternatives of your own, labeled "proposta do agente". Never present an agent option as if someone else raised it.
4. Build `projects/<project>/solucoes.html` from `references/solution-design.md` following "Solution design" in `references/rules.md`, with status `rascunho`. Show it and give the path.
5. **Pause.** Tell the user the file is ready for the technical team and set the status to `em discussão`. Do nothing else until the user brings the team's feedback. The team may add its own proposals, correct or discard options. Update the file with each round of feedback and keep it `em discussão`.
6. When the user says the set of options is closed, ask which ones go to the PoC. Only the user's explicit "sim" sets `aprovado`. Options not chosen stay recorded as discarded, with the reason.

## Step 2: Hypotheses and slices

1. Each chosen option is a main hypothesis, which gets its own `PoC: <nome>` Epic. Define with the user, for each: the metric, the success and failure criteria, the time box and the decision after the result. Unknowns go to Pendências.
2. Turn the option's progression axes into a plan of 2 to 4 vertical slices, as in "Slices" in `references/rules.md`: the first is the thinnest end-to-end path, each next one adds a constraint or scenario, the last one is the full scenario. With two or more options, use the same axes and scenarios in all of them and say what is not comparable.
3. The option's critical assumptions that do not fit a slice become Spikes (research or learning) or Enablers (something to build that the slices depend on). An Experimento is always a slice.
4. Discuss with the user: add, remove, merge or split. Criteria are closed with the user before the cards exist.

## Step 3: Epic

1. Build the `PoC: <nome>` Epic (propose the name) as in "PoC Epic content" in `references/rules.md`: only the Epic's own Description, following `core/templates/epic.md`. The discarded options and their reasons go in the Epic text. Slices, Spikes and Enablers are not created yet.
2. Run the self-check from `core/gates.md` (Gate 1), then present and execute the write plan for the Epic alone, as in `core/jira.md`. If this is the first Epic created from this design, attach the approved `solucoes.html` to it ("Attachments" in `core/jira.md`) as its own plan row. The other Epics cite the file name instead of duplicating it.
3. Tell the user to move the Epic to Elaboration when ready to plan its slices.

## Step 4: Slices, Spikes and Enablers (Epic elaboration)

Follow `core/elaboration.md`, "Epic elaboration", once the user moves the Epic to Elaboration.

1. Propose the slices (Experimentos) and the Spikes and Enablers that support them, from the plan agreed in step 2, each with Part 1 of its template in Backlog. Start each Experimento title with `(fatia N)` (see `references/rules.md`).
2. Propose the dependencies between the children (the chain of slices, and each Spike or Enabler blocking the first slice that needs it) (`Blocks` links, see "Dependencies" in `core/jira.md`) and get approval for each.
3. Run the self-check from `core/gates.md` (Gate 1), then present and execute one plan as in `core/jira.md`: the children, each with the Epic as `Parent`, then one row per link. The set may be proposed and created across more than one round (Hard Rule 5); the user decides when it is complete and moves the Epic to Implementation.

## Step 5: Experimentos

1. Cards the user moved to Elaboration are elaborated as in `core/elaboration.md`: the criteria are set before the experiment and never softened afterwards.
2. Cards the user moved to Plan are planned as in `core/plan.md`: the steps to run the experiment (or the research approach, for a Spike), broken into Sub-tasks.
3. Run an experiment only when its card is in Implementation and the user asks. Record evidence in the card, citing sources and measurements. Do not decide conclusions alone.
4. Slices run in order. When a slice fails its criteria, the next ones do not run: say what broke and propose adjusting the option (a new slice), stopping, or following with the constraint as a known limitation. The criterion is never softened. The user decides.

## Step 6: Result and decision

1. Draft the result comment from `references/poc-result.md` when all Experimentos are concluded (or the progression stopped), saved as `poc-result.md` (`core/drafts.md`). Show it and post it after approval.
2. Propose the decision (approve, refute, adjust, postpone) with one line per hypothesis. Never fill "Decisão registrada": the user decides and, once they do, offer to record it as a comment.
3. Moving the PoC Epic to Closed belongs to the team. Development starts only when it is Closed with an approval recorded.
