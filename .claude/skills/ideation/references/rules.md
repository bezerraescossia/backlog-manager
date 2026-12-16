# Ideation rules

Read the sections you need, when the step of the `ideation` skill points to them. Rules in `core/jira.md`, `core/gates.md` and `core/phase-gates.md` still apply (the gates between phases live only in `core/phase-gates.md`).

## Principle

Every project starts with ideation, which validates the business. Nothing is built on guesses. Ideation has two parts: understanding the project itself (problem, goal, scope, success, stakeholders) and researching users, market, technology and constraints. The result is a Lean Canvas.

Ideation stops at understanding. It does not specify detailed requirements (they are born in the development Epics), and it does not choose a solution: the Lean Canvas is agnostic to "how". Candidate solutions are tested in the PoC phase.

## Structure in Jira

- One Epic named `Ideação` per project, created before any other Epic. It follows `core/templates/epic.md` with the exceptions in "Ideation Epic content". Projects created earlier have an Epic named `Descoberta`, which counts as `Ideação`.
- Each research is a Spike, a direct child of the Ideation Epic, following `core/templates/spike.md`.

## Spike or Pendência

- A **Spike** is for what needs investigation with sources: existing market solutions, technologies, licenses.
- A **Pendência** is for what someone already knows and can answer directly: the problem, the users, how success is measured, who decides, who pays, which channels reach the users, known costs. Never create a Spike for it.
- Direct questions about the project and its users are carried as Pendências by the Ideation Epic itself. Their answers feed the Lean Canvas blocks Problema, Segmentos de clientes, Early adopters and Solução.
- The Lean Canvas is not a Spike: it is the result of the Epic, posted as its final comment.

## Ideation Epic content

It is built from the short project description given at the start. Anything the description does not say is not invented: it goes under Pendências and the Epic gets the `pending` label.

- **Contexto e problema**: from the description, as context. Questions the description leaves open are listed under Pendências.
- **Objetivo**: understand the project and validate the problem, users, market, technology and constraints.
- **Resultado esperado**: the project understood and a Lean Canvas posted.
- **Escopo**: inside, the research Spikes and the Lean Canvas (the Epic's final comment); outside, detailed requirements and building the solution.
- **Critério de conclusão**: all Spikes Closed and the Lean Canvas comment posted.
- **Omitted sections**: Hipótese, Requisitos funcionais and Requisitos não funcionais. Say explicitly that they are omitted and why.
- **Premissas, Riscos, Partes interessadas**: filled from the description, otherwise Pendências.

## Default Spikes

Propose these Spikes, adapting the wording to the project, citing the part of the description that motivates each adaptation:

1. **Mercado e concorrentes**: who already solves the problem and how.
2. **Tecnologias e arquitetura**: stack options, libraries, integrations, technical feasibility.
3. **Restrições legais e de conformidade**: regulations, licenses, privacy and domain-specific rules.

Only these default Spikes are created. Project-specific concerns are covered by adapting their wording to the project (for example, how to evaluate the quality of AI-generated results goes inside "Tecnologias e arquitetura", and licenses of third-party tools or assets go inside "Restrições legais e de conformidade"). There are no extra project-specific Spikes. Testing whether a candidate solution works is an Experimento of the PoC phase, never an Ideation Spike. A question someone can answer directly is a Pendência, never a Spike.

Rules for all Spikes:
- Propose the whole list with one line of reason for each, and get approval before creating anything. The user can remove or rename Spikes, including removing a default one that does not apply to the project.
- Each Spike still needs a question, a completion criterion and an expected result, as in the template.
- Spikes are children of the Epic like any other child: short in Backlog, detailed in Elaboration.

## Client questions

The client has the information but never talks to the agent. A team member, the interviewer, talks to the client and brings the answers back in a file.

- There is no upfront interview. What needs the client's answer is recorded as a Pendência, with the `pending` label, on the Jira item where the gap appeared. Questions about the project and its users go on the Ideation Epic.
- When open Pendências need the client, the agent consolidates them into a guide for the interviewer, using `references/interview-guide.md` as a question bank. Each question cites the Jira item it comes from.
- When the filled guide comes back, the agent extracts the answers, shows a summary for validation, and resolves the Pendências following `core/elaboration.md`.
- The guide is a working document, not backlog state. Jira stays the source of truth: answers that matter are written to the items, never kept only in the file.
- Unanswered questions stay as Pendências, never assumptions.

## Manual comments

Everything is posted from the user's account, so the author does not tell the agent's comments from the team's. Before building the canvas, read all the comments of every Spike.

- A comment that is not in the result format (`references/spike-result.md`) is a manual comment from the team.
- A manual comment posted after the result comment prevails over it: use it as the source and cite it in Fontes.
- Any divergence between a manual comment and the posted result is pointed out in the canvas draft, with the Spike key and the two statements, before the user approves.
- When there is a divergence, offer a correction comment on the Spike so Jira reflects what the canvas used. Post it only after approval.
- If the manual comment is ambiguous, ask instead of choosing.

## Research results

- The team conducts each research, with the agent's help (structuring, searching, synthesizing). The agent does not decide conclusions alone.
- The result of each research Spike is recorded as a comment on that Spike card in Jira, following `references/spike-result.md`. Draft it, show it and get approval before posting.
- The final comment on the Ideation Epic is the Lean Canvas, following `references/lean-canvas.md` and built from the results of the research Spikes and the answers to the Epic's Pendências. It is the Epic's result, not a Spike.
- A Spike in Closed without a result comment is not an approved result. Point it out and ask the user before using it.
- Closed, for the Ideation Epic, means all its Spikes are Closed and the Lean Canvas comment has been posted. Moving the Epic belongs to the team.
