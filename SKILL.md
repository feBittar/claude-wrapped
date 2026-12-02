---
name: claude-wrapped
description: Monta a retrospectiva do ano da pessoa com o Claude Code (e o Codex, se ela usa), no formato de stories da retrospectiva do Spotify, a partir do histórico que já está no computador dela (~/.claude e ~/.codex). Mostra o primeiro pedido do ano, os dias e a maior sequência, o jogo dos tokens (quantos ela acha que gastou e a resposta, na mesma conta do /stats), as horas de trabalho, o modelo do ano, as skills mais usadas, o recibo do ano, o maior dia, o horário de pico, a personalidade (1 de 12) e uma nota escrita pelo Claude sobre o ano, e termina num cartão de resumo para print. Tudo roda na máquina, nada é enviado. Use quando a pessoa digitar /claude-wrapped, pedir "meu wrapped do claude", "minha retrospectiva com o claude", "quantos tokens eu gastei esse ano", "quanto eu usei o claude esse ano" ou "faz meu claude wrapped".
---

# claude-wrapped

Você monta o Claude Wrapped da pessoa: um HTML com cartões de story (toque para avançar) feito com os números do
histórico local do Claude Code e do Codex. O script faz a conta e o desenho; o seu trabalho é rodar, escrever a nota do
Claude e entregar.

Projeto não oficial, sem vínculo com a Anthropic, a OpenAI ou o Spotify. Diga isso se a pessoa perguntar.

## Privacidade

- Tudo fica no computador. O script só lê `~/.claude` (as conversas em `projects/`, o `history.jsonl` e o
  `stats-cache.json`) e `~/.codex` (as conversas e o `state_*.sqlite`, só leitura) e grava numa pasta da pessoa
  (padrão: `~/claude-wrapped/`). O HTML não carrega nada da internet (as fontes vão dentro dele).
- Não abra nem leia as conversas por conta própria. Para a nota, use só o `dados.json`.
- Não envie, publique nem suba o resultado para lugar nenhum.

## Passos

1. **Ache a pasta da skill** (a deste `SKILL.md`) e o Python: `python3` no macOS e no Linux; no Windows, `python` ou
   `py`. Precisa do Python 3.9 ou mais novo, sem nenhum pacote extra.

2. **Colete os números** (num histórico grande leva um ou dois minutos):

   ```bash
   python3 "<pasta da skill>/scripts/wrapped.py" coletar
   ```

   Opções: `--ano 2026` (padrão: o ano atual), `--tz America/Sao_Paulo` (padrão: o fuso do sistema), `--saida <pasta>`,
   `--sem-codex`, `--excluir <trecho>` para pular pastas de projeto e `--automacao <trecho>` para pastas em que quem
   pede é um robô (um agendador, um agente que roda sozinho): elas contam nos tokens, não nos pedidos da pessoa. As
   duas podem repetir. O script imprime um resumo e grava `<saida>/dados.json`.

3. **Escreva a nota do Claude** em `<saida>/nota.txt`. É o cartão "Uma nota do Claude", lido logo depois da
   personalidade. Regras:
   - Na língua da pessoa, em primeira pessoa, como o Claude falando com ela. De 3 a 5 frases, até 400 caracteres.
   - Só fatos do `dados.json`: o primeiro pedido, o número de dias, a maior sequência, os tokens, quantos modelos, a
     skill mais usada, o maior dia, o horário, a personalidade. Escolha dois ou três que formem uma história; não
     liste tudo.
   - Os blocos `horas` e `amostra` do `dados.json` (horas, palavras, linhas, subagentes) só cobrem as conversas ainda
     guardadas, desde `horas.desde`. Se usar um número deles, diga o período; não apresente como o ano inteiro.
     `horas.estimativa_ano` é uma estimativa (as horas da amostra no ritmo dos pedidos do ano): se citar, diga que é.
   - Concreta e calorosa, sem bajulação nem clichê ("jornada", "incrível", "parceria de sucesso"). Pode ter humor leve.
     Termine olhando para o ano que vem.
   - Não cite nome de projeto nem conteúdo de conversa além do primeiro pedido, que já está no wrapped.
   - Se a pessoa só usa o Codex (em `tokens.fontes` só aparece o Codex), o cartão vira "Uma nota do Codex" e a
     assinatura também: escreva como o Codex falando com ela. Os outros cartões trocam "o Claude" por "o Codex" sozinhos.

4. **Monte e abra:**

   ```bash
   python3 "<pasta da skill>/scripts/wrapped.py" montar --abrir
   ```

   Sai `<saida>/claude-wrapped-<ano>.html`, aberto no navegador. Se não abrir sozinho, diga o caminho.

5. **Entregue em poucas linhas:** onde está o arquivo; os 3 números mais fortes (tokens, modelo do ano,
   personalidade); como navegar (toque ou seta para avançar, espaço pausa, o jogo dos tokens espera o chute); e como
   levar pro story: no último cartão, **"Salvar pra story"** gera os cartões principais (tokens, modelo do ano,
   personalidade e o pôster) em PNG 1080×1920, e o ícone de compartilhar no topo salva o cartão da vez. As imagens são
   feitas no próprio navegador, nada é enviado. No computador elas vão para os downloads; no celular, abre o
   compartilhar do sistema. Se o navegador recusar (alguns Safari), diga para abrir o arquivo no Chrome ou no Edge.

## De onde vem o ano inteiro

O Claude Code apaga as conversas com mais de 30 dias por padrão (`cleanupPeriodDays`), então o script junta três fontes:

- **as conversas guardadas** (`projects/**/*.jsonl`): os tokens exatos, as ferramentas, as skills, os pedidos;
- **o resumo do `/stats`** (`stats-cache.json`): os tokens por modelo e a atividade por dia desde o primeiro uso, até
  o dia em que o resumo foi fechado (`fonte.resumo_ate`). Depois desse dia valem as conversas;
- **o histórico de pedidos** (`history.jsonl`): tudo que a pessoa digitou, para o primeiro pedido, os dias, o relógio
  e as skills digitadas.

Do Codex entram as conversas de `sessions/` e `archived_sessions/` e, para as que já saíram do disco, o total de tokens
que o `state_*.sqlite` guarda de cada uma.

Mais de uma máquina: em cada uma, `coletar --exportar bruto.json`; na principal, `coletar --juntar <bruto.json>` (pode
repetir). Os brutos têm de ser da mesma versão da skill (a 1.3 mudou a conta dos tokens).

## Os tokens batem com o /stats

O wrapped soma os tokens do mesmo jeito que o `/stats` do Claude Code: o uso gravado em cada linha de resposta das
conversas (o `stats-cache.json` é essa soma já fechada por dia; o que veio depois sai das conversas, na mesma conta).
Quem rodar `/stats` e olhar "Total tokens" em "All time" vê o mesmo número do Claude Code, se o primeiro uso foi neste
ano. O wrapped fica maior que o `/stats` quando entra o Codex ou outra máquina (`--juntar`), e menor quando parte do
"All time" é de anos anteriores.

Diga isto se a pessoa perguntar o que o número conta: são os tokens que os modelos leram (entrada), releram (cache) e
escreveram (saída). O Claude Code grava a mesma resposta em mais de uma linha da conversa (uma para o raciocínio, uma
para o texto, uma para cada ferramenta), todas com o mesmo uso, e o `/stats` soma todas; por isso o número é maior do
que o de respostas únicas e não serve para estimar custo.

## As horas

O cartão das horas conta o tempo de trabalho: um trecho conta quando há mensagens a menos de 10 minutos uma da outra.
"O Claude trabalhou X horas" ("A IA trabalhou", quando o Codex entra na conta) junta as conversas principais (as que se sobrepõem contam uma vez); "com os agentes em
paralelo" soma cada conversa e cada subagente à parte. Só as conversas ainda guardadas têm o horário de cada mensagem,
então o cartão diz desde quando conta (`horas.desde`). Se elas não cobrem o ano, sai também uma linha com a
estimativa do ano no ritmo dos pedidos (`horas.estimativa_ano`), sempre apresentada como estimativa.

Se `fonte.desde` estiver a menos de 60 dias de hoje e não houver resumo (`fonte.resumo_ate` vazio), o wrapped mostra
"até onde o seu histórico vai". Avise a pessoa e ofereça aumentar `cleanupPeriodDays` no `~/.claude/settings.json` (por
exemplo, 400) para o wrapped do ano que vem ter tudo exato. Só mude o arquivo se ela disser que sim.

## Os cartões

abertura · onde tudo começou (o primeiro pedido, digitado numa caixa de mensagem) · presença (dias, calendário em
pontos, maior sequência) · jogo rápido (chute dos tokens) · a resposta (os tokens do ano, em livros, e a divisão entre
Claude Code e Codex) · as horas (o tempo de trabalho e o dos agentes em paralelo) · modelo do ano (uma carta que vira) · em repeat (top 5 skills e comandos) · nos bastidores (o
recibo do ano: pedidos, conversas, ferramentas, pastas de projeto, modelos, dias) · maior dia · relógio (turno e pico)
· "mais uma coisa" · personalidade (carta, 1 de 12) · a nota do Claude · resumo (pôster, com o "Salvar pra story").

Para gerar as imagens por script (sem clicar), abra o HTML num navegador automatizado e chame
`await window.__retrato('<cartão>')`: devolve o PNG 1080×1920 daquele cartão (`window.__share` lista os quatro da folha).

O cartão de skills some se a pessoa não usou nenhuma, e o da nota some se não houver `nota.txt`. O fundo animado usa
WebGL; onde não houver, entra um gradiente parado e o resto funciona igual.

As 12 personalidades de vibecode saem das proporções (ferramentas, horários, sessões, skills): Rato de terminal,
Fiscal de código, Editor compulsivo, Caçador de docs, Maestro de agentes, Planejador ansioso, Coruja do deploy, Galo do
prompt, Colecionador de skills, Maratonista de sessão, Prompt relâmpago e Escritor de textão (os nomes da 1.3.1). As ferramentas vêm das conversas ainda guardadas.
