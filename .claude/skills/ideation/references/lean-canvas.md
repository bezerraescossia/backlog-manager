# Lean Canvas template

Posted as the final comment on the Ideation Epic, built from the results of the ideation Spikes and the answers to the Epic's Pendências. Output in Brazilian Portuguese. Every block is short (bullets or 1 to 2 sentences). Never invent a block: if the research did not answer it, write "A definir" and say which Spike or Pendência should answer it.

```
# Lean Canvas: <nome do projeto>

## 1. Problema
- <problema 1>
- <problema 2, se houver>

## 2. Alternativas existentes
- <competidor ou solução que os usuários usam hoje, e como resolvem o problema>

## 3. Segmentos de clientes
- Usuário alvo: <quem usa>
- Cliente alvo: <quem decide ou paga>

## 4. Early adopters
- <quem irá usar o serviço primeiro e quem mais se beneficia>

## 5. Proposta de valor única
<o que torna a solução única e no que ela difere das alternativas existentes>

## 6. Solução
- <necessidade do usuário e a capacidade que a atende>
- Experiência esperada: <o que o usuário vive ao usar>

## 7. Vantagem competitiva
- <o que temos que outros não podem replicar, ou "A definir">

## Fontes
- <Spike, Pendência ou decisão de origem de cada bloco, com links ou referências>

## Pendências
<blocos "A definir" e perguntas em aberto, ou "Nenhuma">

## Próxima fase
<"A decidir pelo usuário": riscos técnicos ainda em aberto, vindos dos Spikes e das Pendências. Depois da decisão: PoC ou Desenvolvimento direto, com uma frase de motivo>
```

Questions each block answers:
1. **Problema**: o que estamos resolvendo para os usuários? Quais lacunas estamos preenchendo? One bullet per problem, one or several.
2. **Alternativas existentes**: quem são os competidores mais próximos? O que os usuários usam hoje?
3. **Segmentos de clientes**: quem é o usuário alvo? Quem é o cliente alvo? One or several of each.
4. **Early adopters**: quem irá usar o serviço? Quem se beneficia? One or several.
5. **Proposta de valor única**: o que torna a solução única? Qual a diferença para as soluções existentes?
6. **Solução**: como podemos atender às necessidades do usuário? Qual experiência o usuário deveria ter?
7. **Vantagem competitiva**: o que temos que outros não podem replicar?

Rules:
- Fill the blocks in this order: 1 to 4 first (Problema, Alternativas existentes, Segmentos, Early adopters), then Proposta de valor, Solução and Vantagem competitiva. The first four drive the others.
- Each block must trace back to a Spike result, a Pendência answer or a client decision, cited in Fontes. A block with no source is "A definir".
- "Próxima fase" is a proposal until the user decides. The agent lists the open technical risks it sees (for example "nada foi testado na prática") and suggests PoC when a risk about the solution remains. It never fills `PoC` or `Desenvolvimento direto` by itself. With `Desenvolvimento direto`, the open technical questions go to the roadmap as early Spikes or Experimentos.
- The Lean Canvas guides the roadmap. The PoC and development Epics must be traceable to it when it exists.
- The Lean Canvas is agnostic to "how". "Como atender" in Solução is answered with capabilities and user experience, never the architecture, technology, tool, file format or target platform. Candidate solutions are hypotheses to be tested in the PoC Epic (see the `poc` skill), not canvas content.
- When a decision of the client, such as a team meeting, changes the canvas and no Spike backs it, cite that decision in Fontes and say it is not a Spike result.
- Costs, revenue, channels and key metrics are not canvas blocks. The research on them stays in the Spike results.
