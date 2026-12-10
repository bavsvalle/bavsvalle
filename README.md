# Bárbara Valente Silveira Valle

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![Scikit--Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-0E6A4C)
![Statsmodels](https://img.shields.io/badge/Statsmodels-8B0000?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-005C84?logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?logo=postgresql&logoColor=white)

**Cientista de Dados Júnior | Modelagem Estatística e Machine Learning | Python e SQL**

Engenheira de Produção, cursando MBA em Data Science & Analytics (USP/Esalq, previsão de conclusão em jun/2027). Foco em modelagem estatística e machine learning clássico, aplicados a dados públicos e a dois casos de fraude (um com dados públicos do Kaggle e outro com dados simulados). Na Systa Systems, atuo como Engenheira de Software Júnior (Dados, IA e QA): avalio a qualidade de um produto de IA que lê documentos financeiros, valido APIs e acompanho métricas dos logs.

## Projetos em destaque

1. **[Regressão Logística: Risco de Encerramento no Varejo (Crédito)](https://github.com/bavsvalle/supervised-learning-varejo-logistica)**: amostra de 60 mil de 1,9 milhão de estabelecimentos (dados abertos de CNPJ). Removi duas fontes de vazamento de dados, usei teste de Wald e eliminação backward. AUC de 0,65 em teste agrupado por CNPJ e na validação cruzada; sem validação fora do tempo.
2. **[Classificação de Fraude em E-commerce: Árvore de Decisão e Ensemble](https://github.com/bavsvalle/sl-fraude-tree)**: 151 mil transações do Kaggle. Árvore podada, Random Forest e XGBoost comparados por PR-AUC (Random Forest: 0,62 no teste). Identifiquei vazamento de dados em dois contadores e os removi do modelo final.
3. **[Classificação de Fraude em Transações de Cartão](https://github.com/bavsvalle/case-fraude)**: gradient boosting em 523 mil transações simuladas, com validação temporal e limiar escolhido por custo de negócio (recall de 64% e precisão de 58% em dezembro). Dados simulados.
4. **[Regressão Linear Múltipla: Matéria-Prima do Biodiesel](https://github.com/bavsvalle/supervised-learning-biodiesel-regressao)**: 4.745 registros da ANP, com VIF, stepwise, Box-Cox e app em Streamlit (Docker). R-quadrado de 0,50; não validado fora da amostra.

## Outros projetos

- **Clusterização e ACM no Biodiesel:** K-Means e hierárquica ([Clusterização](https://github.com/bavsvalle/unsupervised-learning-biodiesel-clustering)) e Análise de Correspondência Múltipla ([ACM](https://github.com/bavsvalle/unsupervised-learning-biodiesel-acm)).
- **Clusterização no Desmatamento (em andamento):** clusterização concluída; modelagem multinível em desenvolvimento (TCC do MBA).
- **ETL e orquestração:** [API REST e MySQL](https://github.com/bavsvalle/etl-api-livros), [ETL de Biodiesel](https://github.com/bavsvalle/etl-biodiesel-python-mysql) e [coleta semanal de clima com Apache Airflow](https://github.com/bavsvalle/apache-airflow-clima).

## Foco em modelagem

- **Supervisionado:** regressão logística e linear múltipla (testes de significância, multicolinearidade, stepwise, Box-Cox) e classificação com árvores, Random Forest, XGBoost e gradient boosting (validação temporal, métricas para classe rara, limiar por custo de negócio).
- **Não supervisionado:** clusterização (K-Means, hierárquica) e Análise de Correspondência Múltipla (ACM).
- **Estatística aplicada:** análise exploratória, testes de normalidade e de hipóteses e controle estatístico de processo (base da Engenharia de Produção).

## Stack

- **Python:** pandas, NumPy, scikit-learn, XGBoost, statsmodels, Matplotlib, Seaborn, SciPy, Plotly, Prince, Streamlit.
- **Dados:** SQL (MySQL, PostgreSQL), SQLAlchemy, DuckDB, ETL, Apache Airflow.
- **Ambiente:** Git, Linux (WSL2/Ubuntu), Conda, Docker.

<picture align="center">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/bavsvalle/bavsvalle/output/github-contribution-grid-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/bavsvalle/bavsvalle/output/github-contribution-grid-snake.svg">
  <img align="center" alt="github contribution grid snake animation" src="https://raw.githubusercontent.com/bavsvalle/bavsvalle/output/github-contribution-grid-snake.svg">
</picture>
