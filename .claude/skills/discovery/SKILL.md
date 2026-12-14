---
name: discovery
description: Runs the discovery phase of a new project: creates the Discovery Epic and its research Spikes from a short project description, consolidates open questions into a guide for the client interviewer, assists each research one Spike at a time and drafts the Lean Canvas. Use when starting a project, when the Jira project has no Discovery Epic yet, or when continuing a discovery in progress.
---

# Discovery

Invoke it with the project name and a short project description. Follow `rules/discovery.md` (read it first) and use the `jira-sync` skill for every Jira read or write. The client never talks to the agent: a team member, the interviewer, talks to the client and brings answers back in a file. Do not invent anything the description or the client did not say.

## Where are we?

Discovery has no local state. On every run read Jira (via `jira-sync`), run the "Gate audit" from `rules/gates.md` on the Discovery Epic's Spikes and report any problem, then pick the phase:

- No `Descoberta` Epic: phase 1.
- Epic exists: phase 3 for the next research Spike without an approved result comment. Phase 2 can happen at any point while Pendências need the client.
- All research Spikes have a result comment: phase 4.
- Epic Deployed: discovery is done, stop.

## Phase 1: Epic and Spikes

1. Take the project name and description from the arguments. If either is missing, ask, one question at a time.
2. Propose the Spike list: the default research Spikes plus project-specific ones derived from the description (criteria and limit in `rules/discovery.md`). Give one line of reason for each and cite the part of the description behind each specific one. Wait for the user's approval or adjustments before creating anything.
3. Build the Discovery Epic as defined in `rules/discovery.md`, from the description only. What it does not say becomes Pendências and the `pending` label. The direct questions about the project and its users stay as Pendências of the Epic. Never create a Spike for a question someone can answer directly.
4. Add the approved Spikes in Backlog, each with a short description from `templates/spike.md` Part 1.
5. Run the self-check from `rules/gates.md`, then present and execute one plan (Epic plus Spikes) through `jira-sync`.

## Phase 2: Client questions (on demand)

1. Read the open Pendências of the Discovery Epic and its Spikes from Jira and select those that need the client.
2. Build the guide from `templates/interview-guide.md`, keeping only questions that match those Pendências, each citing its Jira item. Write it to `interviews/<project>/roteiro.md` and tell the user to give it to the interviewer.
3. When the filled guide is returned, extract the answers and show a summary for validation.
4. Resolve the Pendências following `rules/elaboration.md`: diff, approval, and the `pending` label removed only after approval.

## Phase 3: Research Spikes, one at a time

Order: Mercado e concorrentes, Tecnologias e arquitetura, Restrições legais e de conformidade, Custos e viabilidade econômica, Métricas de sucesso, then the project-specific ones. Finish each Spike (approved result comment) before the next. A Spike waiting on an answer may be paused, and the next one started meanwhile, but never leave it forgotten: remind the user of it.

1. Elaboration of a Spike belongs to the `elaboration` skill, once the user moves the card to Elaboration. The question, expected result and the "bom o suficiente" criterion must be defined there before any research.
2. Research only when the Spike is in Implementation and the user asks. Research actively on the web and in the material provided, citing every source. Do not present unsourced claims as facts and do not decide conclusions alone.
3. Draft the result as a comment following `templates/spike-result.md`. The team reviews, corrects and decides. Post it via `jira-sync` only after approval.

## Phase 4: Lean Canvas

1. Start when all research Spikes have an approved result comment. Pendências of the Epic still open are written as "A definir" only if the user accepts it.
2. Build the canvas from the result comments of the research Spikes and the answers to the Epic's Pendências, following `templates/lean-canvas.md`. A block with no source is "A definir".
3. Post it via `jira-sync` as the final comment on the Discovery Epic, after approval. Moving the Epic to Deployed belongs to the team.
