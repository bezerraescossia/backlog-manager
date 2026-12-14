# Elaboration rules

Read this file when elaborating, splitting or clarifying existing items. Jira rules in `rules/jira.md` and quality gates in `rules/gates.md` still apply. Every write needs a draft and explicit approval, as in `AGENTS.md`.

## Resolving pendências

1. List the open questions of the item (read them from Jira, do not rely on memory).
2. Ask the user one topic at a time, with a recommended answer when there is a sensible default.
3. Update the item with the answers and show a diff before writing.
4. When no open question remains, propose removing the `pending` label. Remove it only after approval.

## Elaborating: items in the Elaboration column

Applies to child items only, including the Spikes of the Discovery Epic. Epics have no Elaboration. The user moves cards to Elaboration in Jira, and the agent never changes a status.

1. Read the current item from Jira and confirm it is in Elaboration. If it is in Backlog, tell the user to move it first.
2. If it has the `pending` label, resolve it first (see above) or tell the user before continuing. A Spike or item waiting on the client may be paused.
3. Add Part 2 of the item's template on top of the existing description. Never rewrite Part 1.
4. Run the Gate 2 self-check from `rules/gates.md` and report any failure.
5. Show the diff and ask for approval before writing the Description.
6. Tell the user the item is elaborated. The team moves it to Ready for Implementation when it sees fit. Never change its status.

## Splitting large items

Split when a Story does not fit in one sprint, or when the Elaboration reveals criteria that cover clearly separate behaviors. Never split without approval.

Rules:
- Split into vertical slices, each delivering visible value end to end. Never split by technical layer (front-end, back-end, database).
- Each resulting item must pass Gate 1 and be small enough to fit in a sprint.
- If the split reveals missing knowledge, create a Spike instead of guessing.
- If the item is an Epic that is too large, propose new Epics. Do not create levels above or below the hierarchy.

Splitting patterns (based on Richard Lawrence's story splitting patterns). Try them in this order and stop at the first that yields balanced slices:
1. **Workflow steps**: split a flow into steps, delivering a thin end-to-end path first.
2. **Operations**: split by create, read, update, delete.
3. **Business rule variations**: one slice per rule or rule variant.
4. **Data variations**: one slice per type or category of data.
5. **Data entry methods**: simple entry first, richer entry later.
6. **Major effort**: deliver the first case that carries the heavy work, then add the others.
7. **Simple and complex**: deliver the simplest version first, then add complexity.
8. **Defer quality**: deliver the behavior first, then a separate item for a measurable quality target (Planguage).
9. **Spike**: when nothing above applies because of uncertainty, create a Spike.

When splitting an item that already exists in Jira:
- The existing item is kept as one of the parts. Edit it with a diff and approval.
- The other parts are created new, with the same `Parent`.
- Never delete the original. Present the whole plan (what is kept, what is created) and wait for approval before writing anything.
