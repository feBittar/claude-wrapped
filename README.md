# Claude Wrapped

A retrospectiva do seu ano com o Claude Code (e com o Codex, se você usa), no formato de stories da retrospectiva do Spotify. A skill lê o histórico que já está no seu computador e monta um HTML com os cartões: toque para passar.

- o seu primeiro pedido do ano
- em quantos dias você abriu o Claude, o calendário e a sua maior sequência
- um jogo rápido: chute quantos tokens você gastou no ano, e a resposta (na mesma conta do `/stats`)
- quantas horas a IA trabalhou pra você, e quantas os agentes somaram em paralelo
- o seu modelo do ano, numa carta que vira
- as suas skills mais usadas
- o recibo do ano: pedidos, conversas, ferramentas chamadas, pastas de projeto, modelos diferentes
- o seu maior dia e o seu horário de pico
- a sua personalidade Claude (1 de 12)
- uma nota que o próprio Claude escreve sobre o seu ano
- um pôster final, e o botão "Salvar pra story": os cartões principais em PNG 1080×1920, prontos pro story

**Nada sai do seu computador.** O script só lê `~/.claude` e `~/.codex` e grava numa pasta sua. O HTML não carrega nada da internet.

Projeto não oficial, sem vínculo com a Anthropic, a OpenAI ou o Spotify.

## Instalar

### No Claude Code

Cole esta frase na conversa:

```text
Claude, instala a skill que tá nesse repositório pra eu usar em qualquer projeto e confere antes se tá tudo seguro: https://github.com/feBittar/claude-wrapped
```

O Claude lê a skill, diz o que ela faz e copia a pasta para `~/.claude/skills/claude-wrapped/` (no Windows, `.claude\skills\claude-wrapped\` dentro da sua pasta de usuário). Se o `/claude-wrapped` não aparecer depois, feche e abra o Claude Code. Para desinstalar, apague essa pasta.

Precisa do Python 3.9 ou mais novo (já vem no macOS e no Linux; no Windows, instale pelo python.org ou pela Microsoft Store). Nenhum pacote extra.

## Usar

```text
/claude-wrapped
```

O Claude roda o script, escreve a nota sobre o seu ano e abre o wrapped no navegador. Toque (ou use as setas) para passar, espaço pausa. O arquivo fica em `~/claude-wrapped/claude-wrapped-<ano>.html`.

Pra postar: no último cartão, "Salvar pra story" gera os cartões principais (tokens, modelo do ano, personalidade e o pôster) em 1080×1920; o ícone de compartilhar no topo salva o cartão da vez. As imagens são feitas no seu navegador, nada é enviado. No computador vão para os downloads; no celular, abre o compartilhar do sistema. Se o seu navegador recusar, abra o arquivo no Chrome ou no Edge. Poste as imagens, não o arquivo `.html`: ele guarda o seu primeiro pedido do ano e o nome das suas pastas.

Sem o Claude, dá para rodar direto (só não sai a nota):

```bash
python3 ~/.claude/skills/claude-wrapped/scripts/wrapped.py --abrir
```

No Windows, troque `python3` por `py` (ou `python`): lá o `python3` pode só abrir a Microsoft Store.

Opções: `--ano 2026`, `--tz America/Sao_Paulo`, `--saida <pasta>`, `--sem-codex`, `--excluir <trecho da pasta>` (pula projetos) e `--automacao <trecho da pasta>` (projetos em que quem pede é um robô: contam nos tokens, não nos seus pedidos).

Usa o Claude em mais de um computador? Em cada um, `wrapped.py coletar --exportar bruto.json`; no principal, `wrapped.py coletar --juntar bruto.json` (pode repetir) e depois `wrapped.py montar`. Use a mesma versão da skill em todos.

## De onde vem o ano inteiro

O Claude Code apaga as conversas com mais de 30 dias por padrão. Para o ano não virar um mês, o script junta três coisas que continuam no seu computador:

- **as conversas guardadas** (`~/.claude/projects`): os tokens, as ferramentas, as skills, as horas;
- **o resumo do `/stats`** (`~/.claude/stats-cache.json`): os tokens por modelo e a atividade por dia desde o seu primeiro uso;
- **o histórico de pedidos** (`~/.claude/history.jsonl`): tudo que você digitou.

Do Codex entram as conversas de `~/.codex/sessions` e `archived_sessions` e, para as que já saíram do disco, o total de tokens que o banco dele (`state_*.sqlite`) guarda de cada uma.

Se o seu computador não tiver o resumo, o wrapped mostra até onde o histórico vai. Para o do ano que vem ter tudo exato, ponha `"cleanupPeriodDays": 400` no `~/.claude/settings.json` (o Claude faz isso se você pedir).

## Como os números são contados

- **Tokens:** tudo que os modelos leram (entrada), releram (cache) e escreveram (saída) pra você, somando o Claude Code e o Codex.
- **Bate com o `/stats`:** o wrapped soma os tokens do mesmo jeito que o `/stats` do Claude Code (o uso gravado em cada linha de resposta das conversas). O "Total tokens" do `/stats` em "All time" é o seu número do Claude Code, se você começou neste ano; o wrapped fica maior quando entra o Codex ou outro computador. O Claude Code grava a mesma resposta em mais de uma linha (o raciocínio, o texto, cada ferramenta), todas com o mesmo uso, e as duas contas somam todas: o número é maior do que o de respostas únicas e não serve para estimar custo.
- **Horas:** um trecho conta quando há mensagens a menos de 10 minutos uma da outra. "O Claude trabalhou" ("A IA trabalhou", se o Codex entra na conta) junta as conversas principais (as que se sobrepõem contam uma vez); "com os agentes em paralelo" soma cada conversa e cada subagente. Só as conversas ainda guardadas têm o horário de cada mensagem: o cartão diz desde quando conta e, se não for o ano inteiro, mostra também uma estimativa do ano no ritmo dos seus pedidos.
- **Livros:** 1 token ≈ 0,75 palavra; um livro de 250 páginas ≈ 62.500 palavras.
- **Pedidos e dias:** o que você digitou, pelo histórico de pedidos e pelas conversas.
- **Skills:** as skills que o Claude chamou e os comandos `/` que você digitou, fora os do próprio Claude Code (`/clear`, `/model`…).
- **Personalidade:** as proporções das ferramentas (das conversas ainda guardadas), dos horários, das sessões e das skills.

## Créditos

Skill de [@ofelipemart](https://instagram.com/ofelipemart). Fontes Fraunces, Inter e JetBrains Mono, sob a SIL Open Font License (`assets/fonts/OFL.txt`). Código sob a licença MIT.
