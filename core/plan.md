# Plan

Plan is a board column, not a phase. Any phase skill that finds a child item (Story, Bug, Enabler, Spike or Experimento) in the Plan column, or is asked to plan one, follows this file. Rules in `core/jira.md` and `core/gates.md` apply, and every write needs a draft and explicit approval. Epics are never planned here: an Epic's Elaboration (`core/elaboration.md`, "Epic elaboration") is where its child items are proposed.

The item's acceptance criteria (Part 2, written in Elaboration) stay the single source of truth for "done". Plan adds Part 3: a short technical plan and its breakdown into Sub-tasks, so the team has concrete, checkable steps to work from.

## 1. Choose the item

Read from Jira the child items in Plan without Part 3 yet. If the user names one, go straight to it; otherwise suggest an order (dependencies, risk, open `pending` items) and let the user choose. Confirm the item is in Plan: if it is in Backlog or Elaboration, tell the user to move it there first.

## 2. Gather context

Read the item's acceptance criteria (Part 2), its parent Epic and sibling items. The plan exists to satisfy the acceptance criteria already written, never to add new ones: a gap found here is a Pendência on the item, resolved as in `core/elaboration.md` before the plan continues.

## 3. Draft the technical plan

1. Write a short technical plan: the approach, and which acceptance criteria it satisfies. For a Spike, the plan is the research approach; for an Experimento, the steps to run it. Keep it proportional to the item: a heavy plan for a small item is a failure of the method.
2. Break the plan into Sub-tasks: short, concrete technical steps, each independently verifiable as done or not done. A Sub-task never carries its own acceptance criteria or Planguage: it is a step toward the item's existing criteria, not a new requirement.
3. Run the Gate 3 self-check (`core/gates.md`) and report any failure. A failed check is either fixed or recorded under Pendências with the `pending` label, never silently ignored.

## 4. Write

1. Append Part 3 to the item's Description (never rewrite Parts 1 or 2), following the template below.
2. Propose the Sub-tasks as their own rows of the write plan (`core/jira.md`), each with the item (not the Epic) as `Parent`. Fill only Summary and Description.
3. Show the diff of the Description and the list of Sub-tasks, wait for explicit approval (Hard Rule 2), then execute and re-read each written item to confirm.

## 5. Hand off

Tell the user the item is planned, or that Pendências still block it. The user moves it to Ready for Implementation when the plan is validated; that move is the human validation the plan needed. Never change its status.

## Part 3 template

Appended to the Description when the item enters Plan:

```
## Plano técnico
<abordagem, em 1 a 2 parágrafos: o que será feito e como, citando os critérios de aceite (Parte 2) que atende>

## Sub-tasks
- <passo curto e verificável>
```

The Sub-tasks listed here mirror the Sub-task issues created in Jira; keep both in sync. Output in Brazilian Portuguese.
