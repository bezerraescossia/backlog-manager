# Gates

Read this file before writing or reviewing any item. Quality is checked at three gates that match the board: entering Backlog, finishing Elaboration and finishing Plan. The user moves the cards between columns, and Ready for Implementation and beyond belong to the team. The gates between phases are in `core/phase-gates.md`.

## Self-check

Before showing any draft, check it against the gate that applies. Report which checks failed instead of hiding them. A failed check is either fixed or recorded under Pendências with the `pending` label, never silently ignored.

## Gate audit

The user moves the cards, but the agent never assumes a card in a column passed its gate. Whenever it reads cards from Jira (at the start of any skill run, or when asked), it checks them against the gate of their column and reports problems, without changing anything:
- Item in Elaboration that fails Gate 1: say what is missing.
- Item in Plan or beyond that fails Gate 2: list the failed checks.
- Item in Ready for Implementation or beyond that fails Gate 3: list the failed checks, including no Part 3 or no Sub-tasks.
- Item with the `pending` label in Plan or beyond: always a problem. A `pending` item must not leave Elaboration until its Pendências are resolved and the label is removed.
- Child item in Ready for Implementation or beyond while its parent Epic has not yet reached Implementation: report it, without blocking (the Epic's planning may still be open).
- Epic in Implementation or beyond with no child items at all: report it (the planning looks incomplete).
- Epic out of order (for example a development Epic while an adopted PoC is not approved): see "Audit" in `core/phase-gates.md`.
- Item in Implementation or beyond with a blocker (`is blocked by`) that is not Closed: report it as a problem.
- PoC Epic that fails Gate 1 (see below): say what is missing.
Report each finding with the item key, the failed check and what would fix it. The decision to move the card back or leave it stays with the user.

## Gate 1: Backlog (all items)

- The item follows its template in `core/templates/` (or the phase's `references/`) and every required section is filled in the right language (PT-BR).
- The Summary names the deliverable, not the activity.
- Nothing is invented. Unknown information is under Pendências, with the `pending` label.
- Child items have a `Parent` Epic and clearly contribute to that Epic's objective.
- Known dependencies are declared as `Blocks` links (`core/jira.md`, "Dependencies"), without cycles. An item that depends on another is not left without the link.
- No overlap: the item does not duplicate another item, nor the scope of another Epic. Search Jira for similar items before creating one.
- Child items have no acceptance criteria and no solution design yet.
- Epics are complete from the start: every section of `core/templates/epic.md` is filled, explicitly justified as omitted, or listed under Pendências with the `pending` label, and the success metrics are measurable. Its child items are not part of this gate: they are proposed later, during the Epic's own Elaboration (`core/elaboration.md`, "Epic elaboration").
- PoC Epic: each hypothesis is a candidate solution tied to a Lean Canvas capacity, has a time box, and has success and failure criteria set up front. The Lean Canvas itself names no tool, architecture or format. The Epic comes from an option of an approved `solucoes.html` and cites it. Its Experimentos are slices chained with `Blocks` (2 to 4, or the deviation is justified), each with its own criteria set up front and what it adds over the previous one, each marked `(fatia N)`. Every other child is a Spike or an Enabler, and none is marked as main, premise or complementary.

## Gate 2: Elaboration (child items)

Checked when the agent finishes elaborating a child item that the user moved to Elaboration, before telling the user it is ready to move to Plan. An Epic's own elaboration (proposing its child items) is checked against Gate 1 for each child item proposed, not against this gate.

- The item has no `pending` label. If it still has, say so: the item is not ready to leave Elaboration.
- Story, Bug and Enabler: acceptance criteria follow the pattern in the template, EARS for behavior and Planguage only for measurable quality.
- Every acceptance criterion (or, for Spike and Experimento, every completion or success criterion) is verifiable: one condition per line, a tester could answer pass or fail. Reject vague terms such as "rápido", "amigável", "intuitivo", "adequado", "robusto", "etc." Replace them with a measurable value or ask.
- Non-functional requirements of the Epic are respected. A child item only restates them when it has a stricter value.
- Type-specific content is complete: Bug has reproduction steps and expected vs. actual, Spike has a verifiable completion criterion, Experimento has success and failure criteria defined up front.

## Gate 3: Plan (child items)

Checked when the agent finishes an item's technical plan and Sub-tasks (`core/plan.md`), before telling the user it is ready for Ready for Implementation.

- The item still has no `pending` label (re-check: planning may have revealed a new gap).
- The technical plan (Part 3) states the approach and cites the acceptance criteria it satisfies.
- Every Sub-task is a short, concrete technical step, independently verifiable as done or not done, with no acceptance criteria or Planguage of its own: the item's own Part 2 criteria stay the single source of truth.
- The Sub-tasks together cover the item's acceptance criteria; nothing is invented beyond them.

## Story size and INVEST

Applies to Story only.

- **Independent**: can be delivered without another Story in the same release, or the dependency is stated.
- **Negotiable**: describes the need, not the implementation.
- **Valuable**: the `para <benefício>` clause names a real benefit.
- **Estimable**: enough is known to understand and detail the Story. If not, create a Spike.
- **Small**: fits in one sprint. If it does not, propose splitting it (see `.claude/skills/roadmap/references/splitting.md`). Do not split without approval.
- **Testable**: passes the verifiable criteria check above.
