Detecção de Fraudes em Cartões de Crédito com Python
Sobre o projeto

Este projeto tem como objetivo desenvolver modelos de Machine Learning para identificar transações fraudulentas em cartões de crédito.

Foi utilizada uma base de dados real com 284.807 transações, contendo apenas 492 fraudes.

O principal desafio é o desbalanceamento dos dados: aproximadamente 99,83% das transações são legítimas e apenas 0,17% são fraudulentas.

Por isso, a acurácia isolada não é suficiente para avaliar os modelos.

Tecnologias utilizadas
Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn
XGBoost
SHAP
Imbalanced-learn
Base de dados

Dataset: Credit Card Fraud Detection

A base contém:

Time: tempo da transação.
Amount: valor da transação.
V1 a V28: variáveis transformadas por PCA.
Class: variável de classificação (0 = normal, 1 = fraude).
Preparação dos dados

Foram realizadas as seguintes etapas:

Carregamento dos dados com Pandas.
Análise exploratória.
Verificação de valores ausentes.
Análise da proporção de fraudes.
Transformação logarítmica do valor das transações com NumPy.
Padronização com StandardScaler.
Separação entre treino e teste utilizando stratify.
Modelos desenvolvidos

Foram treinados e comparados três algoritmos:

Regressão Logística.
Random Forest.
XGBoost.

Também foram realizados ajustes no limiar de classificação e otimização de hiperparâmetros utilizando GridSearchCV.

Comparação dos resultados

Resultados obtidos no conjunto de teste para a classe de fraude:

Modelo	Precisão	Recall	F1-score
Regressão Logística	0,06	0,92	0,11
Random Forest	0,91	0,79	0,84
XGBoost	0,50	0,85	0,63
Random Forest (limiar 0,3)	0,83	0,85	0,84
Random Forest otimizado	0,27	0,89	0,42
Ajuste do limiar

Foi realizado um teste reduzindo o limiar de decisão de 0,5 para 0,3.

O objetivo foi aumentar a capacidade de identificação de fraudes, mesmo com possível redução da precisão.

Os resultados demonstraram o equilíbrio entre precisão e recall.

Explicabilidade com SHAP

Foi utilizada a biblioteca SHAP para interpretar as decisões do Random Forest otimizado.

Foram analisadas 300 transações do conjunto de teste.

Foram gerados gráficos de importância das variáveis e de impacto das características nas previsões.

Essa análise permite compreender melhor quais variáveis influenciam as decisões do modelo.

Conclusão

O projeto demonstrou a importância de utilizar métricas adequadas em problemas com dados desbalanceados.

A análise mostrou que modelos com alta acurácia podem apresentar comportamentos muito diferentes na identificação de fraudes.

O Random Forest apresentou bons resultados de precisão e F1-score, enquanto o modelo otimizado priorizou o recall, identificando uma parcela maior das fraudes.

O desenvolvimento permitiu aplicar conceitos de análise de dados, Machine Learning, avaliação de modelos e inteligência artificial explicável.

Melhorias futuras
Testar técnicas de undersampling e oversampling.
Comparar outros algoritmos de classificação.
Desenvolver variáveis comportamentais.
Ampliar a otimização de hiperparâmetros.
Investigar diferentes limiares de classificação.
Autor

Projeto de Detecção de Anomalias em Transações em Python
