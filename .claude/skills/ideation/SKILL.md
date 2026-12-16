---
name: ideation
description: Runs the ideation phase (validates the business) of a new project: creates the Ideation Epic and its research Spikes from a short project description, consolidates open questions into a guide for the client interviewer, assists each research one Spike at a time and drafts the Lean Canvas. Use when starting a project, when the Jira project has no Ideation (or legacy Descoberta) Epic yet, or when continuing an ideation in progress.
---

# Ideation

Invoke it with the project name and a short project description. Read `core/phase-gates.md` first (it defines the flow between phases and how to detect the phase). Read the sections of `references/rules.md` that each step points to, and `core/jira.md` before any Jira read or write. The client never talks to the agent: a team member, the interviewer, talks to the client and brings answers back in a file. Do not invent anything the description or the client did not say.

## Where are we?

Ideation has no local state. On every run read Jira, run the "Gate audit" from `core/gates.md` on the Ideation Epic and its Spikes and report any problem, then pick the step:

- No `Ideação` (or legacy `Descoberta`) Epic: step 1.
- Epic in Backlog: step 1 is done; nothing else happens until the user moves it to Elaboration.
- Epic in Elaboration with no Spikes yet: step 2.
- Epic in Elaboration or beyond with Spikes created: step 4 for the next research Spike without an approved result comment. Step 3 can happen at any point while Pendências need the client.
- All research Spikes have a result comment: step 5.
- Epic Closed: ideation is done. Read "Próxima fase" in the Lean Canvas and point the user to the `poc` skill (PoC) or the `roadmap` skill (Desenvolvimento direto), then stop. Without the decision, ask for it.

## Step 1: Epic

1. Take the project name and description from the arguments. If either is missing, ask, one question at a time.
2. Build the Ideation Epic as defined in `references/rules.md`, from the description only. What it does not say becomes Pendências and the `pending` label.
3. Run the self-check from `core/gates.md`, then present and execute the write plan for the Epic alone, as in `core/jira.md`.
4. Tell the user to move the Epic to Elaboration when ready to plan its Spikes.

## Step 2: Spikes (Epic elaboration)

Follow `core/elaboration.md`, "Epic elaboration", once the user moves the Epic to Elaboration.

1. Propose the Spike list: the default research Spikes, with their wording adapted to the project (see "Default Spikes" in `references/rules.md`). Give one line of reason for each and cite the part of the description behind each adaptation. Do not add project-specific Spikes. Wait for approval or adjustments before creating anything. Never create a Spike for a question someone can answer directly.
2. Add the approved Spikes in Backlog, each with a short description from `core/templates/spike.md` Part 1.
3. Run the self-check from `core/gates.md`, then present and execute one plan (the Spikes, each with the Epic as `Parent`) as in `core/jira.md`.
4. Tell the user the Spikes are ready; moving the Epic to Implementation belongs to them.

## Step 3: Client questions (on demand)

1. Read the open Pendências of the Ideation Epic and its Spikes from Jira and select those that need the client.
2. Build the guide from `references/interview-guide.md`, keeping only questions that match those Pendências, each citing its Jira item. Save it as `roteiro.md` following `core/drafts.md` and tell the user to give it to the interviewer.
3. When the filled guide is returned, extract the answers and show a summary for validation.
4. Resolve the Pendências following `core/elaboration.md`: diff, approval, and the `pending` label removed only after approval.

## Step 4: Research Spikes, one at a time

Order: Mercado e concorrentes, Tecnologias e arquitetura, Restrições legais e de conformidade. Finish each Spike (approved result comment) before the next. A Spike waiting on an answer may be paused, and the next one started meanwhile, but remind the user of it.

1. Spikes the user moved to Elaboration are elaborated as in `core/elaboration.md`. The question, expected result and the "bom o suficiente" criterion are defined there before any research.
2. Spikes the user moved to Plan are planned as in `core/plan.md`: the research approach, broken into Sub-tasks.
3. Research only when the Spike is in Implementation and the user asks. Research on the web and in the material provided, citing every source. Do not present unsourced claims as facts and do not decide conclusions alone.
4. Draft the result as a comment following `references/spike-result.md`, saved as `spike-<item-key>.md` (`core/drafts.md`). The team reviews, corrects and decides. Post it only after approval.

## Step 5: Lean Canvas

1. Start when all research Spikes have an approved result comment. Pendências of the Epic still open are written as "A definir" only if the user accepts it.
2. Read all the comments of every Spike, not only the one in the result format. Apply "Manual comments" in `references/rules.md`.
3. Build the canvas from the result comments of the research Spikes, the manual comments and the answers to the Epic's Pendências, following `references/lean-canvas.md`. A block with no source is "A definir". The canvas is agnostic to "how": no tool, architecture or format.
4. Save the draft as `lean-canvas.md` (`core/drafts.md`), flagging any divergence found, and post it as the final comment on the Ideation Epic, after approval. The section "Próxima fase" is left as "A decidir pelo usuário", with the open technical risks listed. Moving the Epic to Closed belongs to the team.
