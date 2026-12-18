Detecção de Fraudes em Cartões de Crédito
Sobre o projeto

Este projeto tem como objetivo identificar fraudes em transações de cartões de crédito utilizando Python e Machine Learning.

O principal desafio é que existem muito mais transações normais do que fraudulentas. Por isso, a acurácia não é suficiente para avaliar os modelos. É importante observar principalmente a precisão, o recall e o F1-score.

Preparação dos dados

Durante o projeto, realizei as seguintes etapas:

Carregamento da base utilizando Pandas.
Análise das transações normais e fraudulentas.
Criação da variável Amount_log.
Padronização dos valores utilizando StandardScaler.
Separação dos dados em treinamento e teste utilizando train_test_split com stratify.

Modelos utilizados

Foram testados três modelos de Machine Learning:

Regressão Logística.
Random Forest.
XGBoost.
Comparação dos resultados
Modelo	Precisão	Recall	F1-score
Regressão Logística	84%	66%	74%
XGBoost	94%	72%	81%
Random Forest	74%	80%	77%

O XGBoost apresentou a melhor precisão e F1-score. Já o Random Forest conseguiu identificar mais fraudes, apresentando o melhor recall.

Otimização do modelo

Utilizei o GridSearchCV para testar diferentes configurações do Random Forest.

A melhor configuração encontrada foi:

max_depth = 5
n_estimators = 100

Avaliação

Também utilizei a Curva ROC para avaliar o desempenho do modelo, obtendo uma AUC de 0,9284.

Esse resultado indica uma boa capacidade de diferenciar transações normais de fraudulentas.

Limiar de decisão e SHAP

Foi estudada a possibilidade de reduzir o limiar de decisão de 0,5 para 0,3, buscando identificar mais fraudes.

Também foi utilizado o SHAP para entender quais variáveis tiveram maior influência nas previsões do modelo.

Aprendizados

Com este projeto, aprendi a trabalhar com dados desbalanceados, preparar dados, treinar modelos de Machine Learning e comparar resultados utilizando diferentes métricas.

Também aprendi a importância de avaliar corretamente os modelos em problemas de detecção de fraudes.

Melhorias realizadas

Em relação ao conteúdo apresentado nas aulas, fiz alguns ajustes e tive que importar algumas bibliotecas que não tinha, realizei testes com diferentes modelos, comparei seus resultados e explorei a otimização dos parâmetros do Random Forest utilizando GridSearchCV.

Autor

Douglas Rodrigues
