# PoC rules

Read the sections you need, when the step of the `poc` skill points to them. Rules in `core/jira.md`, `core/gates.md` and `core/phase-gates.md` still apply (the gates between phases live only in `core/phase-gates.md`).

## Principle

The PoC phase validates the solution technically, before development. The Lean Canvas says what and for whom, and stays agnostic to "how". Candidate solutions are hypotheses: each is tested by an Experimento with success and failure criteria set up front. The result is a go/no-go decision made by the user. This follows Lean Startup (hypothesis, experiment, validated learning, then persevere or pivot), where a PoC risk is usually technical feasibility rather than customer demand.

## Structure in Jira

- One Epic named `PoC` per project, created only when the Ideation Epic is Closed. Several candidate solutions live inside it, each as its own Experimento (with its supporting Spike or Enabler), and the result comment gives a verdict per hypothesis. It follows `core/templates/epic.md` with the exceptions below.
- Each candidate solution is an Experimento (`core/templates/experiment.md`), a direct child of the PoC Epic. Use a Spike only for pure research with no test. Enablers and Stories may appear only when a test needs them, and stay minimal.

## PoC Epic content

- **Contexto e problema**: cite the Lean Canvas blocks the hypotheses serve.
- **Objetivo**: decide whether the candidate solutions are technically viable enough to start development.
- **Hipótese**: the candidate solutions in one line each.
- **Omitted sections**: Requisitos funcionais and Requisitos não funcionais. Say explicitly that they are omitted because they are born in the development Epics.
- **Critério de conclusão**: all Experimentos Closed and the result comment (`references/poc-result.md`) posted.
- **Premissas, Riscos, Partes interessadas**: from the Ideation Epic and the Lean Canvas, otherwise Pendências.

## Hypotheses

- Take candidate solutions from the research results, the client's decisions and the team. Never invent one nobody raised.
- Each hypothesis states: the candidate solution, the Lean Canvas capacity it serves, the riskiest assumption and a time box.
- Success and failure criteria, the metric and the decision after the result are defined with the user before the Experimento is created, and are never softened after the result. They may be technical (feasibility, quality, cost, time).
- Keep each experiment small and time-boxed. A heavy gate is a failure of the method.

## Decision

- The agent drafts the result comment (`references/poc-result.md`), shows it and posts it only after approval.
- "Decisão proposta" is a proposal. The user decides and the section "Decisão registrada" is filled only after that. Without a recorded approval the development phase does not start (`core/phase-gates.md`).
- Moving the PoC Epic to Closed belongs to the team.
