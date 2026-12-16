README.md
Detecção de Fraudes em Cartões de Crédito com Python
Sobre o projeto

Este projeto tem como objetivo desenvolver modelos de Machine Learning para identificar transações fraudulentas em cartões de crédito.

Foi utilizada uma base de dados real com 284.807 transações, contendo informações sobre valores, tempo e variáveis transformadas por PCA.

O principal desafio é o desbalanceamento dos dados: aproximadamente 99,83% das transações são normais e apenas 0,17% são fraudulentas.

Por esse motivo, a acurácia não é suficiente para avaliar o desempenho dos modelos. O foco principal está nas métricas Recall, Precision e F1-score.

Base de dados

Dataset: Credit Card Fraud Detection

A base contém:

Time: tempo decorrido entre as transações.
Amount: valor da transação.
V1 até V28: variáveis transformadas por PCA.
Class: classificação da transação (0 = normal; 1 = fraude).
Tecnologias utilizadas
Python
Pandas
NumPy
Scikit-learn
Matplotlib
Seaborn
XGBoost
SHAP
Etapas desenvolvidas
Carregamento e exploração dos dados.
Análise de valores ausentes.
Análise da proporção de fraudes.
Transformação logarítmica da variável Amount com np.log1p.
Padronização das variáveis com StandardScaler.
Separação dos dados em treino e teste utilizando stratify.
Treinamento e comparação de modelos.
Ajuste do limiar de decisão.
Otimização de hiperparâmetros com GridSearchCV.
Modelos avaliados

Foram utilizados três algoritmos:

Regressão Logística.
Random Forest.
XGBoost.
Resultados obtidos
Regressão Logística
Precisão da classe fraude: 0,06
Recall: 0,92
F1-score: 0,11
Random Forest
Precisão da classe fraude: 0,91
Recall: 0,79
F1-score: 0,84
XGBoost
Precisão da classe fraude: 0,50
Recall: 0,85
F1-score: 0,63
Random Forest com limiar 0,3
Precisão: 0,83
Recall: 0,85
F1-score: 0,84
Random Forest otimizado com GridSearchCV

Melhores parâmetros encontrados:

max_depth: 5
min_samples_split: 2
n_estimators: 100

Resultados no conjunto de teste:

Precisão: 0,27
Recall: 0,89
F1-score: 0,42

Recall médio na validação cruzada: 0,8579.

Conclusão

O projeto demonstrou a importância de utilizar métricas adequadas para problemas com dados desbalanceados.

A acurácia isoladamente pode esconder a dificuldade de identificar fraudes.

O ajuste do limiar de decisão e a utilização de pesos para a classe minoritária permitiram explorar diferentes relações entre precisão e recall.

Os resultados mostram que aumentar a identificação de fraudes pode gerar também mais falsos positivos, sendo necessário avaliar o equilíbrio entre essas métricas.

Próximas melhorias
Finalizar a interpretação das variáveis utilizando SHAP.
Comparar técnicas de undersampling e oversampling.
Testar novos hiperparâmetros.
Desenvolver novas variáveis de comportamento das transações.
Comparar outros algoritmos de classificação.
Autor

Projeto desenvolvido como parte do desafio de Machine Learning da DIO.
