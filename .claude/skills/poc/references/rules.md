# PoC rules

Read the sections you need, when the step of the `poc` skill points to them. Rules in `core/jira.md`, `core/gates.md` and `core/phase-gates.md` still apply (the gates between phases live only in `core/phase-gates.md`).

## Principle

The PoC phase validates the solution technically, before development. The Lean Canvas says what and for whom, and stays agnostic to "how". The PoC therefore starts by designing the possible solutions (a document for the technical team to discuss), and only then turns the chosen ones into hypotheses. Each hypothesis is tested by Experimentos organized as vertical slices, with success and failure criteria set up front. The result is a go/no-go decision made by the user. This follows Lean Startup (hypothesis, experiment, validated learning, then persevere or pivot), where a PoC risk is usually technical feasibility rather than customer demand.

## Solution design

- The output is `projects/<project>/solucoes.html` (`core/drafts.md`), built from `references/solution-design.md`. One file per project, in Brazilian Portuguese, self-contained (inline CSS, inline SVG, no external resource), so it opens offline and stays readable as a Jira attachment.
- Every option states its origin: `equipe`, `cliente`, `pesquisa` or `proposta do agente`. Never invent an option and attribute it to someone. The agent adds at most one or two alternatives of its own, labeled as such, so there is something concrete to discuss. The team may add its own proposals, and the document keeps an empty "Propostas da equipe" block for them.
- Each option has: summary (2 to 3 lines), origin, Lean Canvas capacities served, how it works (simple diagram and main components), critical assumptions (the ones that can make it fail), technical risks, progression axes, effort and cost, and open questions for the team.
- **Progression axes** are the constraints and scenarios that will grow across slices (for example volume, latency, cost, quality, use cases from the canvas), in order of difficulty. They are input for the slices. The slice plan itself is closed in step 2 with the user.
- Effort and cost appear only with a basis. Without one they are `A definir`, never a guess.
- The document has a "Contexto" section saying where each piece of information came from (canvas, Spike, client, team, or "informado pelo usuário" when there is no Ideation).
- Depth is proportional to the case. The user chooses it at the start.
- Lifecycle: `rascunho`, then `em discussão` while the team reviews (the agent stops and waits for feedback relayed by the user), then `aprovado` when the user says the set of options is closed and picks which ones go to the PoC. The team never talks to the agent directly. Options not chosen are recorded as discarded, with the reason.
- The HTML is a discussion document, not backlog state. What was decided lives in Jira: the chosen options become Epics and the discarded ones go in the Epics' text with the reason.

## Structure in Jira

- One Epic per main hypothesis, named `PoC: <short name of what it validates>` (for example "PoC: Pipeline de dois agentes para gerar cenário a partir de texto"), created only when the Ideation Epic is Closed, an option was chosen and `solucoes.html` is `aprovado`. A project may have several. Propose the name with the draft and never reuse a bare `PoC`.
- Each chosen option from the design is the main hypothesis of one Epic. The Epic holds a chain of slice Experimentos, optional premise Experimentos for isolated unknowns, and optional complementary ones.
- Mark the role at the start of each Experimento's Summary: `(fatia N)` for each slice before the last, `(principal)` for the last slice (the full scenario, which tests the whole hypothesis), `(premissa)` for an isolated unknown that blocks the first slice, and `(complementar)` for a check that does not block the chain (for example one that runs after the main Experimento, or an independent verification). Spikes and Enablers are not marked. The marker is part of the title, no label or field is added. The Epic follows `core/templates/epic.md` with the exceptions below.
- Each slice and premise is an Experimento (`core/templates/experiment.md`), a direct child of the PoC Epic. Use a Spike only for pure research with no test. Enablers and Stories may appear only when a test needs them, and stay minimal.

## Slices

- A slice is a vertical, end-to-end test of the option, never a layer or a component in isolation.
- Slice 1 is the thinnest path that works end to end. Each next slice adds one constraint or scenario from the progression axes. The last slice is the full scenario and is the `(principal)` Experimento.
- Slices are chained with `Blocks` (slice N blocks slice N+1). Premise Experimentos (and their supporting Spikes or Enablers) block slice 1.
- Default is 2 to 4 slices per option, each with its own time box. Justify any number outside that range.
- Each slice has its own metric, success and failure criteria, duration and decision after the result, set before the card exists and never softened. Its card says what it adds over the previous slice.
- When two or more options go to the PoC, their slices use the same axes and scenarios whenever possible so the results are comparable. What is not comparable is said explicitly in the result.
- Stop rule: when a slice fails its criteria, the next ones do not run. The result records how far the solution holds. The agent proposes to adjust the option (a new slice), stop, or follow with the constraint as a known limitation, and never softens a criterion. The user decides.

## PoC Epic content

- **Contexto e problema**: cite the Lean Canvas blocks the hypothesis serves and the design document it came from (file name).
- **Objetivo**: decide whether the candidate solution is technically viable enough to start development.
- **Hipótese**: the main hypothesis, in the Epic template wording, with its success and failure criteria. Slices and premises are listed under Escopo.
- **Omitted sections**: Requisitos funcionais and Requisitos não funcionais. Say explicitly that they are omitted because they are born in the development Epics.
- **Critério de conclusão**: all Experimentos Closed (or the progression stopped at a failed slice) and the result comment (`references/poc-result.md`) posted.
- **Premissas, Riscos, Partes interessadas**: from the Ideation Epic and the Lean Canvas, otherwise Pendências. Discarded options from the design go here, each with the reason.

## Hypotheses

- Take candidate solutions from the design document (`aprovado`). Their origin is recorded there, never invent one nobody raised, and an option of the agent is always labeled.
- Each hypothesis states: the candidate solution, the Lean Canvas capacity it serves, the riskiest assumption and a time box.
- Success and failure criteria, the metric and the decision after the result are defined with the user before the Experimento is created, and are never softened after the result. They may be technical (feasibility, quality, cost, time).
- Keep each experiment small and time-boxed. A heavy gate is a failure of the method.

## Decision

- The agent drafts the result comment (`references/poc-result.md`), shows it and posts it only after approval.
- "Decisão proposta" is a proposal. The user decides and the section "Decisão registrada" is filled only after that. Without a recorded approval the development phase does not start (`core/phase-gates.md`).
- Moving the PoC Epic to Closed belongs to the team.
