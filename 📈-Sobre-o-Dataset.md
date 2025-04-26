# 📈 Sobre o Dataset

O conjunto de dados utilizado neste projeto contém transações realizadas por cartões de crédito na Europa durante setembro de 2013.

- 284.807 transações no total
- 492 transações fraudulentas (0,172%)
- Variáveis principais:
  - `V1` a `V28`: Componentes principais (PCA)
  - `Time`: Tempo em segundos desde a primeira transação
  - `Amount`: Valor monetário da transação
  - `Class`: Variável-alvo (0 = legítima, 1 = fraude)

O dataset é altamente desbalanceado, o que influencia diretamente na escolha de técnicas de balanceamento e métricas de avaliação.
