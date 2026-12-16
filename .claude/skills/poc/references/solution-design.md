# Solution design template

Template of `projects/<project>/solucoes.html`, the document the technical team discusses before any hypothesis is created (step 1 of the `poc` skill). Output in Brazilian Portuguese. It is a working document, not backlog state: Jira remains the source of truth (`core/drafts.md`). Rules for its content are in `rules.md`, "Solution design".

Requirements:
- One self-contained file: inline CSS, inline SVG for diagrams, no external font, script, image or CDN. It must open offline and stay readable years later as a Jira attachment.
- Starts with the header block of `core/drafts.md` as an HTML comment, kept up to date (`status`: `rascunho`, `em discussão`, `aprovado`, `enviado`).
- Readable on a screen shared in a meeting and when printed: plain layout, no animation.
- Depth is proportional to the case, as chosen by the user. A short design may drop diagrams and keep the other sections in one or two lines.
- Never fill what is not known. Use `A definir` and list the gap under the option's open questions.

Skeleton (replace the placeholders, repeat the option section once per option):

````html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<title>Desenho de soluções: <nome do projeto></title>
<!--
projeto: <nome>
origem: <chave do Épico de Ideação, ou "conversa">
data: <AAAA-MM-DD>
status: rascunho
-->
<style>
  body { font-family: system-ui, sans-serif; max-width: 960px; margin: 2rem auto; padding: 0 1rem; line-height: 1.5; color: #1a1a1a; }
  h1, h2, h3 { line-height: 1.2; }
  table { border-collapse: collapse; width: 100%; margin: 1rem 0; }
  th, td { border: 1px solid #bbb; padding: .4rem .6rem; text-align: left; vertical-align: top; }
  th { background: #f0f0f0; }
  .tag { display: inline-block; padding: 0 .5rem; border: 1px solid #888; border-radius: 4px; font-size: .85em; }
  .option { border-top: 3px solid #333; margin-top: 2rem; padding-top: .5rem; }
  .blank { border: 1px dashed #888; padding: 1rem; min-height: 6rem; }
</style>
</head>
<body>

<h1>Desenho de soluções: <nome do projeto></h1>
<p>Status: <rascunho | em discussão | aprovado>. Este documento apoia a discussão com a equipe técnica. O que for decidido vai para o Jira.</p>

<h2>Contexto</h2>
<!-- Problema, usuários e capacidades do Lean Canvas que as soluções precisam atender. Cada item diz a fonte: canvas, Spike <chave>, cliente, equipe ou "informado pelo usuário". Sem "como". -->

<h2>Comparação</h2>
<!-- Uma linha por opção. Colunas: opção, origem, capacidades atendidas, principal suposição crítica, principal risco, esforço e custo (ou "A definir"). -->
<table>
  <tr><th>Opção</th><th>Origem</th><th>Capacidades</th><th>Suposição crítica</th><th>Risco</th><th>Esforço e custo</th></tr>
  <tr><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>A definir</td></tr>
</table>

<section class="option">
  <h2>Opção <N>: <nome></h2>
  <p><span class="tag">Origem: equipe | cliente | pesquisa | proposta do agente</span></p>

  <h3>Resumo</h3>
  <p><!-- 2 a 3 linhas --></p>

  <h3>Capacidades do canvas que atende</h3>
  <ul><li>...</li></ul>

  <h3>Como funciona</h3>
  <!-- Diagrama simples em SVG inline e lista dos componentes principais -->
  <svg viewBox="0 0 600 120" width="100%" role="img" aria-label="<descrição do diagrama>"></svg>
  <ul><li><componente>: <responsabilidade></li></ul>

  <h3>Suposições críticas</h3>
  <!-- As que podem fazer a opção falhar. Alimentam os Spikes, Enablers e fatias do passo 2. -->
  <ul><li>...</li></ul>

  <h3>Riscos técnicos</h3>
  <ul><li>...</li></ul>

  <h3>Eixos de progressão</h3>
  <!-- Restrições e cenários em ordem de dificuldade (volume, latência, custo, qualidade, casos de uso do canvas). Insumo das fatias; o plano de fatias é fechado no passo 2 com o usuário. -->
  <ol><li>...</li></ol>

  <h3>Esforço e custo</h3>
  <p>A definir</p>

  <h3>Perguntas para a equipe</h3>
  <ul><li>...</li></ul>
</section>

<h2>Propostas da equipe</h2>
<div class="blank">
  <!-- A equipe técnica pode propor outras soluções. O agente registra aqui, com origem "equipe", o que o usuário trouxer da discussão. -->
</div>

<h2>Decisões da discussão</h2>
<!-- Preenchido só com o que o usuário trouxer: opções acrescentadas, corrigidas ou descartadas (com o motivo) e quais seguem para o PoC. -->

</body>
</html>
````
