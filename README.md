# Expected Goals (xG): qual é a chance de um chute virar gol?

Modelo de machine learning que estima a probabilidade de gol de cada chute, treinado com dados abertos
da StatsBomb e organizado pelas 6 fases da metodologia CRISP-DM.

![Mapa de chutes de Croácia x Brasil](figuras/brasil_croacia_mapa.png)

## O problema
Só cerca de 1 em cada 9 chutes vira gol. Com eventos tão raros, o placar engana sobre quem jogou melhor.
O xG mede a **qualidade das chances**, separando-a da sorte.

## Os dados
- **7.863 chutes** de **314 jogos** de seis torneios de seleções ([StatsBomb Open Data](https://github.com/statsbomb/open-data)).
- **Treino:** Copa do Mundo 2018, Eurocopas 2020 e 2024, Copa América 2024 e Copa Africana 2023.
- **Teste:** Copa do Mundo 2022, que o modelo nunca viu.
- Pênaltis ficam de fora, por terem chance quase fixa.

## Principais descobertas
- **Distância** e **ângulo** são as variáveis mais importantes.
- Cabeçadas parecem converter mais (10,0% contra 8,6%), mas, na mesma distância, convertem bem menos:
  um caso de **Paradoxo de Simpson**.
- Na Copa de 2022, os atacantes aproveitaram as chances claras melhor do que nos torneios do treino.

## Resultados (Copa do Mundo 2022, 1.430 chutes)

| Modelo | Log loss ⬇️ | AUC ⬆️ | xG total (152 gols reais) |
| --- | --- | --- | --- |
| Baseline (taxa média) | 0,341 | 0,500 | 121,4 |
| Logística simples (distância + ângulo) | 0,300 | 0,758 | 124,7 |
| **Logística completa (10 variáveis)** | **0,285** | **0,778** | **133,4** |
| Gradient boosting | 0,287 | 0,767 | 130,4 |
| Referência: xG da StatsBomb | 0,267 | 0,815 | 137,9 |

O modelo escolhido, a regressão logística completa, percorreu cerca de **76% do caminho** entre o
baseline e o xG profissional da StatsBomb no log loss.

## Caso real: Croácia x Brasil (Copa 2022)
O Brasil criou **1,53 de xG** contra **0,68** da Croácia, mas o jogo terminou 1 x 1 e a Croácia
venceu nos pênaltis.

![Corrida de xG](figuras/brasil_croacia_corrida_xg.png)

## Limitações e próximos passos
- O modelo não conhece a posição do goleiro e dos defensores. No gol do Neymar, que driblou o goleiro,
  o modelo deu xG de 0,15, contra 0,47 da StatsBomb.
- Próximo passo: usar o *freeze frame* da StatsBomb, com a posição de cada jogador no momento do chute.

## Como rodar
```bash
pip install statsbombpy mplsoccer pandas numpy scikit-learn matplotlib joblib jupyter
jupyter notebook projeto_xg_crisp_dm.ipynb
```
A primeira execução baixa os dados (cerca de 3 minutos) e salva em `dados/chutes.csv`.

## Créditos
Dados: [StatsBomb Open Data](https://github.com/statsbomb/open-data).