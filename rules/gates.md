# Gates

Read this file before writing or reviewing any item. Quality is checked at two gates that match the board: entering Backlog and moving to Elaboration. Ready for Implementation and beyond belong to the team.

## Self-check

Before showing any draft, check it against the gate that applies. Report which checks failed instead of hiding them. A failed check is either fixed or recorded under Pendências with the `pending` label, never silently ignored.

## Gate 1: Backlog (all items)

- The item follows its template in `templates/` and every required section is filled in the right language (PT-BR).
- The Summary names the deliverable, not the activity.
- Nothing is invented. Unknown information is under Pendências, with the `pending` label.
- Child items have a `Parent` Epic and clearly contribute to that Epic's objective.
- No overlap: the item does not duplicate another item, nor the scope of another Epic. Search Jira for similar items before creating one.
- Child items have no acceptance criteria and no solution design yet.
- Epics are complete from the start (they have no Elaboration): every section of `templates/epic.md` is filled, explicitly justified as omitted, or listed under Pendências with the `pending` label, and the success metrics are measurable.

## Gate 2: Elaboration (child items)

- The item has no `pending` label. If it does, tell the user before moving it.
- Story, Bug and Enabler: acceptance criteria follow the pattern in the template, EARS for behavior and Planguage only for measurable quality.
- Every acceptance criterion (or, for Spike and Experimento, every completion or success criterion) is verifiable: one condition per line, a tester could answer pass or fail. Reject vague terms such as "rápido", "amigável", "intuitivo", "adequado", "robusto", "etc." Replace them with a measurable value or ask.
- Non-functional requirements of the Epic are respected. A child item only restates them when it has a stricter value.
- Type-specific content is complete: Bug has reproduction steps and expected vs. actual, Spike has a verifiable completion criterion, Experimento has success and failure criteria defined up front.

## Story size and INVEST

Applies to Story only.

- **Independent**: can be delivered without another Story in the same release, or the dependency is stated.
- **Negotiable**: describes the need, not the implementation.
- **Valuable**: the `para <benefício>` clause names a real benefit.
- **Estimable**: enough is known to understand and detail the Story. If not, create a Spike.
- **Small**: fits in one sprint. If it does not, propose splitting it (see `rules/elaboration.md`). Do not split without approval.
- **Testable**: passes the verifiable criteria check above.
