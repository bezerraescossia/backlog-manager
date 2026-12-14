# Discovery rules

Read this file when starting a new project, when the Jira project has no backlog yet, or before creating any Epic that is not the Discovery Epic. Rules in `rules/jira.md`, `rules/gates.md` and `AGENTS.md` still apply.

## Principle

Every project starts with discovery. Nothing is built on guesses. Discovery has two parts: understanding the project itself (problem, goal, scope, success, stakeholders) and researching users, market, technology and constraints. The result is a Lean Canvas that guides the roadmap.

Discovery stops at understanding. It does not specify detailed functional or non-functional requirements: those are born in the Epics created after discovery.

## Structure in Jira

- One Epic named `Descoberta` per project, created before any other Epic. It follows `templates/epic.md` with the exceptions in the next section.
- Each research is a Spike, a direct child of the Discovery Epic, following `templates/spike.md`.

## Spike or Pendência

- A **Spike** is for what needs investigation with sources and a time-box: existing market solutions, technologies, licenses.
- A **Pendência** is for what someone already knows and can answer directly: the problem, the users, how success is measured, who decides, who pays, which channels reach the users, known costs. Never create a Spike for it.
- Direct questions about the project and its users are carried as Pendências by the Discovery Epic itself. Their answers feed the Lean Canvas blocks Problema, Segmentos de clientes, Solução and Métricas-chave.
- The Lean Canvas is not a Spike: it is the result of the Epic, posted as its final comment.

## Discovery Epic content

It is built from the short project description given at the start. Anything the description does not say is not invented: it goes under Pendências and the Epic gets the `pending` label.

- **Contexto e problema**: from the description, as context. Questions the description leaves open are listed under Pendências.
- **Objetivo**: understand the project and validate the problem, users, market, technology and constraints.
- **Resultado esperado**: the project understood and a Lean Canvas posted.
- **Escopo**: inside, the research Spikes and the Lean Canvas (the Epic's final comment); outside, detailed requirements and building the solution.
- **Critério de conclusão**: all Spikes Deployed and the Lean Canvas comment posted.
- **Omitted sections**: Hipótese, Requisitos funcionais and Requisitos não funcionais. Say explicitly that they are omitted and why.
- **Premissas, Riscos, Partes interessadas**: filled from the description, otherwise Pendências.

## Default Spikes

Propose these Spikes, adapting the wording to the project:

1. **Mercado e concorrentes**: who already solves the problem and how.
2. **Tecnologias e arquitetura**: stack options, libraries, integrations, technical feasibility.
3. **Restrições legais e de conformidade**: regulations, licenses, privacy and domain-specific rules.
4. **Custos e viabilidade econômica**: infrastructure and usage costs of the technologies considered, and how similar solutions are priced and monetized. It feeds the canvas blocks Estrutura de custos and Fontes de receita, and builds on the results of Spike 2.
5. **Métricas de sucesso**: which indicators measure the success of this kind of solution and which reference values or benchmarks exist. The target values and the current baseline are not researched: they come from the client as Pendências. It feeds the canvas block Métricas-chave.

## Project-specific Spikes

From the project description, the agent may propose Spikes for research that is specific to that project, for example how to evaluate the quality of AI-generated results.

Look in the description for what the team must know to build a good backlog and cannot simply ask the client. Typical signals:
- AI or other technology whose quality or feasibility is uncertain.
- A third-party platform or tool whose formats, versions or limits must be investigated.
- A regulated domain (health, finance, personal data).
- Dependence on external data, assets or models whose license or availability must be checked.
- A scale or performance need that has not been measured.

Limits:
- Only research. A question someone can answer directly is a Pendência, never a Spike.
- Each project-specific Spike must feed a Lean Canvas block or a decision of the future backlog, and must cite the part of the description that motivates it.
- At most three project-specific Spikes per discovery. Going beyond needs an explicit justification to the user.

Rules for all Spikes:
- Propose the whole list, default and project-specific, with one line of reason for each, and get approval before creating anything. The user can remove, add or rename Spikes, including removing a default one that does not apply to the project.
- Each Spike still needs a question, a time-box and an expected result, as in the template.
- Spikes are children of the Epic like any other child: short in Backlog, detailed in Elaboration.

## Client questions

The client has the information but never talks to the agent. A team member, the interviewer, talks to the client and brings the answers back in a file.

- There is no upfront interview. What needs the client's answer is recorded as a Pendência, with the `pending` label, on the Jira item where the gap appeared. Questions about the project and its users go on the Discovery Epic.
- When open Pendências need the client, the agent consolidates them into a guide for the interviewer, using `templates/interview-guide.md` as a question bank. Each question cites the Jira item it comes from.
- When the filled guide comes back, the agent extracts the answers, shows a summary for validation, and resolves the Pendências following `rules/elaboration.md`.
- The guide is a working document, not backlog state. Jira stays the source of truth: answers that matter are written to the items, never kept only in the file.
- Unanswered questions stay as Pendências, never assumptions.

## Research results

- The team conducts each research, with the agent's help (structuring, searching, synthesizing). The agent does not decide conclusions alone.
- The result of each research Spike is recorded as a comment on that Spike card in Jira, following `templates/spike-result.md`. Draft it, show it and get approval before posting, as with any write.
- The final comment on the Discovery Epic is the Lean Canvas, following `templates/lean-canvas.md` and built from the results of the research Spikes and the answers to the Epic's Pendências. It is the Epic's result, not a Spike.

## Gate: discovery before everything else

- No Epic other than `Descoberta`, and no child item of any other Epic, is created in Jira until the Discovery Epic has the status Deployed. Read the status from Jira, never assume it.
- Concluding the Epic (moving it to Deployed) belongs to the team, which moves Epics as described in `rules/jira.md`. For the Discovery Epic, Deployed means all its Spikes are Deployed and the Lean Canvas comment has been posted. The agent never moves the Epic.
- While the gate is closed, the agent may discuss ideas and possible Epics in the conversation, but writes nothing about them to Jira.
- Only the user can waive the gate, explicitly (for example: the project is already well known). The agent never waives it on its own. When waived, record that decision under Premissas in the first Epic created, since the Discovery Epic may never exist.
