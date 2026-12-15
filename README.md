# EMOM

Cronômetro de treino EMOM (*Every Minute on the Minute*) em uma única página HTML, sem dependências.

- Sessões de 10 ou 20 minutos.
- Escolha de exercícios (flexão, barra fixa, agachamento e outros, ou adicione os seus) e repetições por minuto.
- Minuto combinado (vários exercícios no mesmo minuto, com repetições ajustáveis por minuto ou "deste minuto em diante") ou um exercício por minuto, em rodízio ou sorteio equilibrado.
- Contagem regressiva grande; toque na tela ao terminar as repetições e o app mostra o descanso até o próximo minuto.
- Bipes nos 3 últimos segundos e na virada do minuto, vibração, tela sempre acesa.
- No descanso, ajuste das repetições do próximo minuto (ou dele até o fim).
- Resumo no fim (reps por exercício, tempo médio de execução, descanso médio) e histórico local.

Uso: abra `index.html` no navegador do celular. Atalhos no computador: espaço = feito, `p`/Esc = pausa.

## Histórico

Tela de histórico (`#historico`): calendário com intensidade por dia, repetições por semana e evolução por exercício. Com um token fine-grained (só este repositório, Contents: Read and write), cada sessão é gravada em `dados/historico.csv` pela API do GitHub e lida de volta ao abrir o app. Sem token, os dados ficam no `localStorage`; dá para exportar/importar em CSV (`data,hora,minutos_sessao,minutos_feitos,completa,exercicio,repeticoes`) para backup ou para levar a outro aparelho.
