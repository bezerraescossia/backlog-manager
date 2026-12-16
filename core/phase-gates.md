# Phase gates

The only place that defines the flow between phases. Read it at the start of every phase skill and whenever the user asks "where are we?". State is read from Jira every time, never assumed.

The phases are an ordered menu. A new project follows all three by default. The user decides which ones it adopts (the entry point), and only adopted phases have gates.

## Phases

| Phase | Epic in Jira | Children | Result | Skill | Exit gate |
|-------|--------------|----------|--------|-------|-----------|
| Ideation (validates the business) | `Ideação` | Spikes of research | Lean Canvas, final comment, agnostic to "how" | `ideation` | Epic Closed |
| PoC (validates the solution technically) | `PoC: <nome>` | Experimentos as vertical slices, supported by Spikes and Enablers | Result comment with "Decisão registrada" | `poc` | Epic Closed and an approval recorded by the user |
| Development | Epics by user value | Story, Enabler, Spike, Experimento, Bug | Deliveries | `roadmap` | Normal board |

All phases use the same two board flows — one for the Epic, one for its child items (`core/jira.md`) — and the same Elaboration and Plan steps (`core/elaboration.md`, `core/plan.md`). Every Epic is created in Backlog with only its Description; its child items are proposed and created later, during the Epic's own Elaboration, not at the same time as the Epic (`core/elaboration.md`, "Epic elaboration"). An Epic created before this applied, with child items already in Backlog, is grandfathered (`core/jira.md`).

## Entry point

The user decides it. The agent proposes and shows what it sees (open risks, what already exists).

- New idea, business and solution uncertain: starts at `ideation`.
- Business clear, solution uncertain: starts at `poc`.
- Solution clear (new product or established product): starts at `roadmap`.
- After Ideation, the final comment (Lean Canvas) has "Próxima fase", filled by the user: `PoC` or `Desenvolvimento direto`, with one sentence of reason.
- The default full path for a new project needs no record. Record any other entry point, or a waiver, under "Premissas" of the first Epic the toolkit creates. With no record (for example, the project already has development Epics), ask and propose recording it. Never assume. While nothing is recorded the audit reports it once and asks, it does not repeat on every read.

## Gates

1. Ideation adopted: nothing but the `Ideação` Epic is created until it is Closed.
2. PoC adopted: one Epic per main hypothesis, named `PoC: <short name of what it validates>`, created only after Ideation (if adopted). A project may have several. The PoC starts with a solution design (`solucoes.html`, discussed with the technical team) and an Epic is created only from an option of the approved design. Inside each Epic, a chain of slice Experimentos (vertical, with progressive constraints) ends in the full scenario, which tests the whole hypothesis, and Spikes and Enablers support the slices that depend on them. An Experimento is always a slice. Propose the name with the draft.
3. Development Epics and their children are created only when the adopted earlier phases are done: Ideation Closed (if adopted) and, if PoC is adopted (by "Próxima fase" `PoC` or by the entry point), every PoC Epic the user chose to pursue Closed with "Decisão registrada" and an approval (a dropped PoC Epic is recorded as "não seguir" and does not block). `Desenvolvimento direto` needs no PoC.
4. The agent proposes the go/no-go and the next phase. Only the user decides, and the agent never moves an Epic.
5. An Epic `Descoberta` (older projects) counts as `Ideação`. Never rename it without being asked.

## Detecting the phase

Read the Epics from Jira and the recorded entry point:
- Entry point at Development, or Ideation Closed with `Desenvolvimento direto`: Development.
- Entry point at PoC (no Ideation): PoC until every PoC Epic is Closed with a decision, then Development.
- No entry point and no Ideation Epic: ask where to start (proposal for a new project: Ideation).
- Ideation not Closed: Ideation. Closed without "Próxima fase": stay and ask the user to decide it.
- Ideation Closed with `PoC`, and no PoC Epic or one not Closed: PoC.
- Every PoC Epic Closed with a decision and at least one approved: Development.
- A PoC Epic Closed without a decision: stay in PoC and say what is missing. Only refusals: propose new hypotheses.

For a request about one card, read its parent Epic: `Ideação` or `Descoberta` means `ideation`, a title starting with `PoC` means `poc`, any other Epic means `roadmap`. That skill points to `core/elaboration.md`.

## Waiver

Only the user can waive a gate, explicitly. A phase skipped up front is an entry point, not a waiver: a waiver is an exception in the middle of a phase. Record it as above.

## Audit

Whenever the agent reads Epics it reports, without changing anything, a development Epic that exists while gate 3 is not satisfied and no entry point or waiver is recorded, and a PoC Epic that exists while an adopted Ideation is not Closed.
