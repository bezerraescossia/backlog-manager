# Splitting large items

Read this file only when an item is too big for one sprint or its criteria cover clearly separate behaviors. Never split without approval. Every write follows `core/jira.md`.

Rules:
- Split into vertical slices, each delivering visible value end to end. Never split by technical layer (front-end, back-end, database).
- Each resulting item must pass Gate 1 (`core/gates.md`) and be small enough to fit in a sprint.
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
