# EMOM: contexto do projeto

> Resumo até 17/12/2026. Este arquivo é carregado automaticamente pelo Claude Code. Atualize quando algo estrutural mudar.
> Sugestão de treinos e análise do histórico: `docs/treinos.md`.

## O que é

Cronômetro de treino **EMOM** (*Every Minute on the Minute*) de uso pessoal: no começo de cada minuto o dono faz as repetições combinadas e descansa o resto do minuto. Sessões de 10 ou 20 minutos, com exercícios de peso do corpo (flexão, barra fixa, agachamento e outros que ele adiciona, como "Pike pushup", "RDL com elástico" e "Desenvolvimento com criança").

## Como trabalhar com o dono

- Conversa em **português**, respostas diretas, críticas antes de concordar, sem elogios vazios.
- Este é o único repositório do projeto. Commits direto na `main` foram o fluxo usado até aqui.
- Ele prefere o app **o mais simples possível**: decidir o exercício e cronometrar de forma muito destacada.

## Onde roda

| Lugar | Endereço | Histórico |
|---|---|---|
| **Artefato do Claude** (uso principal desde 15/12) | https://claude.ai/artifact/BCZz1Gz8TwqHL5QZ2CQe4A (slug `5298e4fb-d3ee-4dad-98aa-6b9c99b35153`) | Banco do artefato, coleção `sessoes`, uma sessão por documento |
| GitHub Pages | https://flaviosbertapps.github.io/emom/ | `dados/historico.csv` no repositório, via API do GitHub com token fine-grained (Contents: Read and write) |

O mesmo `index.html` serve aos dois: ao abrir, ele pede `claude.use('db')`; se existir, usa o banco do artefato e esconde a parte do GitHub. Fora do Claude, usa o token do GitHub (se configurado) ou só o `localStorage`.

**Publicar uma versão nova do artefato**: copiar `index.html` para fora do repositório (o publicador só lê o scratchpad) e chamar `publish_files` com o slug e a versão viva. Capacidades declaradas: `db` (regra `sessoes`: read/write `owner`) e `downloads`. Ao ganhar uma capacidade nova, declarar antes de publicar o código que a usa.

**Ler o histórico do dono**: `db_list` no slug acima, coleção `sessoes`.

## Arquitetura

Um único `index.html`, sem build nem dependências (só Google Fonts: Barlow e Barlow Condensed).

- **Treinos salvos** (`cfg.workouts`, atual em `cfg.cur`): cada um guarda duração, formato, ordem, ajustes e `{id:{on,reps}}` por exercício; o catálogo de exercícios (`cfg.ex`) é comum. `save()` copia o estado da tela para o treino atual. Treinos com `rot:true` entram no rodízio: ao abrir, o app seleciona o seguinte ao do último registro com `t`. Hoje são Treino A e B do programa em `docs/treinos.md` (migração `cfg.prog=2` trocou os A/B/C anteriores; `cfg.prog=3` os passou para um exercício por minuto, 12 min); "Livre" guarda o estado de antes dos treinos e fica fora do rodízio.
- **Configuração** (`localStorage` `emom.cfg`): duração (livre: 5, 6, 8, 10, 12, 15, 20), formato (`combo` = todos os exercícios no mesmo minuto; `single` = um por minuto em rodízio ou sorteio equilibrado), exercícios com repetições padrão e ajustes por minuto (`ov`, chave `minuto:id`).
- **Plano**: lista de minutos; cada minuto é uma lista de `{e, reps}`. Os dois formatos viram a mesma estrutura, então a tela de treino é uma só.
- **Treino**: 5 s de preparação; relógio por `performance.now()` descontando pausas. Toque na tela avança para o próximo exercício do minuto; depois do último entra o descanso, com −/+ para ajustar o **próximo** minuto (ou "Manter até o fim"). Repetição zerada sai do minuto. Bipes (WebAudio) nos 3 últimos segundos e na virada, vibração, Wake Lock e tela cheia quando o navegador deixa.
- **Registro** (`localStorage` `emom.log`, espelhado no banco/CSV): `{d:'AAAA-MM-DD', h:'HH:MM', min, done, full, ex:{nome: reps}, t: nome do treino}`. Chave da sessão = `d + ' ' + h` (id no banco: `d_h`, com `'` trocado por `+`). Exclusões ficam em `emom.del` para não voltarem numa sincronização.
- **Histórico** (`#historico`): calendário com 4 tons por repetições do dia, dias seguidos, reps por semana (12 semanas, por exercício), evolução por exercício (minigráfico, melhor sessão, média das 3 últimas × 3 anteriores), lista de sessões com apagar, CSV (baixar/copiar/importar).
- **CSV**: `data,hora,minutos_sessao,minutos_feitos,completa,exercicio,repeticoes,treino` (a coluna `treino` é opcional na importação), uma linha por exercício de cada sessão.
- **Migração**: sessões das primeiras versões (`emom.hist`, data em texto) são convertidas uma vez (`emom.histMigrated`). Foi assim que as duas sessões de 15/12 voltaram.

Regras de contagem: minutos já passados contam inteiros; o minuto em que a sessão foi encerrada conta só os exercícios marcados como feitos. `done` = minutos começados.

## Teste

Playwright (Chromium já instalado) em viewport de celular 390×844, abrindo `file:///…/index.html`. Para o banco do artefato, simular `window.claude.use` com `addInitScript`; para o GitHub, interceptar `api.github.com` com `page.route`. Conferir `pageerror` vazio.

## Limitações conhecidas

- O app não sabe se as repetições foram feitas; só registra o plano (com os ajustes) e os toques.
- Se os exercícios não couberem no minuto, ele vira o minuto sem avisar.
- No artefato, Wake Lock, tela cheia e áudio dependem do visualizador do Claude.
- Artefato e GitHub Pages têm históricos separados; o CSV é a ponte manual.
- A evolução compara reps por sessão; sessões curtas ou encerradas cedo distorcem a seta.

## Próximos passos candidatos (nenhum decidido)

1. Evolução em reps por minuto em vez de por sessão.
2. Aviso quando o minuto não foi concluído a tempo.
