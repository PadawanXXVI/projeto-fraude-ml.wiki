# 📈 Sobre o Dataset

O conjunto de dados utilizado neste projeto contém transações realizadas por cartões de crédito na Europa, durante um período de dois dias em setembro de 2013.

A base foi disponibilizada como parte de uma colaboração entre a Worldline e o Machine Learning Group da Université Libre de Bruxelles (ULB).

---

## 🎯 Contexto

O objetivo principal é permitir a detecção de transações fraudulentas de forma eficiente, evitando que consumidores sejam indevidamente cobrados e reduzindo perdas financeiras para instituições.

O desafio reside no **alto desbalanceamento** entre transações legítimas e fraudulentas, cenário comum em problemas de detecção de fraudes.

---

## 📊 Estrutura do Dataset

- **Número total de transações:** 284.807
- **Número de transações fraudulentas:** 492
- **Fraudes como percentual do total:** 0,172%

### 📂 Principais características:

| Variável | Descrição |
|----------|-----------|
| `Time` | Tempo em segundos desde a primeira transação registrada |
| `Amount` | Valor monetário da transação |
| `Class` | Variável-alvo (0 = legítima, 1 = fraude) |
| `V1` a `V28` | Componentes principais obtidos por transformação PCA (Análise de Componentes Principais) |

As variáveis `V1` a `V28` foram geradas para proteger a confidencialidade dos dados originais, preservando suas informações estatísticas essenciais.

---

## 🧩 Importância da Transformação PCA

A aplicação do PCA (Principal Component Analysis) serviu para:

- Reduzir a dimensionalidade dos dados.
- Preservar a variância essencial.
- Anonimizar os dados originais, garantindo a privacidade das informações sensíveis.

Embora `V1` a `V28` não sejam interpretáveis diretamente, elas retêm padrões úteis para o aprendizado de máquina.

---

## ⚠️ Desafios do Dataset

- **Desbalanceamento severo:** Apenas 0,172% das transações são fraudes.
- **Dificuldade de treinamento:** Modelos tradicionais podem ser tendenciosos para a classe majoritária.
- **Métricas específicas necessárias:** Acurácia comum não é apropriada; métricas como Recall, F1-Score e Área sob a Curva de Precisão-Revocação (AUPRC) são mais adequadas.

---

## 📚 Referência

O dataset foi coletado e estudado na colaboração entre:

- [Machine Learning Group da Université Libre de Bruxelles (ULB)](http://mlg.ulb.ac.be)
- Worldline

Mais detalhes sobre os trabalhos acadêmicos relacionados podem ser encontrados na página oficial:  
https://www.researchgate.net/project/Fraud-detection-5

---
