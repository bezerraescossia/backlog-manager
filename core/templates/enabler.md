# Enabler template

Technical work that enables other items (architecture, infrastructure, tooling, tech debt). Two phases. Part 2 is added on top of Part 1; never rewrite Part 1. Output in Brazilian Portuguese.

## Part 1: Backlog (short)

Summary (Jira field): short phrase naming the technical capability.

Description:

```
**Objetivo**: <1 to 2 sentences: what is being enabled>

**Habilita**: <which Stories/Epics depend on this, if known>

**Pendências**: <open questions, or "Nenhuma">
```

If there are open questions, add the `pending` label.

## Part 2: Elaboration (detailed)

```
## Justificativa técnica
<por que é necessário agora>

## O que habilita
<itens ou capacidades que dependem deste>

## Critérios de aceite

### Funcionais (EARS)
- <same EARS patterns as story.md>

### Qualidade (Planguage)
Only for measurable requirements. Same fields as story.md.

## Pendências
<open questions, or "Nenhuma">
```
