# Previsão e acerto

Compara o modelo do Chances do Brasileirão com o mercado de apostas nos jogos da Série A de 2021 a 2026, para ver quem previu melhor e se apostar com o modelo daria lucro.

Página: https://1921riuler.github.io/previsao-e-acerto/

- **Método:** [base-futebol-br/analises/previsao](https://github.com/1921riuler/base-futebol-br/tree/main/analises/previsao).
- **Dados:** placares da base-futebol-br e odds de fechamento do football-data.co.uk. Só as medidas derivadas são publicadas.

## Como atualizar

1. Baixe de novo o BRA.csv em `fut_data/dados/externo/football_data/`.
2. Rode `python analises/previsao/analise.py ../previsao-e-acerto/dados.json` na base.
3. Faça o commit do `dados.json`.
