# Consumo de Café e Qualidade do Sono

[English](README.md)

Projeto de portfólio de Ciência de Dados de ponta a ponta que investiga a relação entre o consumo de café e a qualidade do sono por meio de análise exploratória, visualização estatística e aprendizado de máquina supervisionado.

## Contexto de negócio

Em um cenário simulado de consultoria, a Health&Life Analytics contrata uma análise para compreender como o consumo de café se relaciona com a qualidade do sono de seus clientes. A empresa deseja identificar se o café é um fator predominante ou se outras características oferecem informações mais relevantes.

**Pergunta de negócio:** Qual é a relevância do consumo de café para a qualidade do sono quando considerados o estresse, a duração do sono e outras características dos clientes?

## Base de dados

Este projeto utiliza o **[Global Coffee Health Dataset](https://www.kaggle.com/datasets/uom190346a/global-coffee-health-dataset)**, disponibilizado publicamente no Kaggle pelo usuário `uom190346a`. A base reúne registros sintéticos elaborados para representar padrões reais de consumo de café, sono e saúde em 20 países; não deve ser interpretada como uma pesquisa com participantes reais.

O conjunto de dados contém **10.000 observações e 16 variáveis originais**, incluindo consumo de café, ingestão de cafeína, duração do sono, estresse, características demográficas, indicadores de saúde e hábitos de vida. A variável-alvo `Sleep_Quality` possui quatro classes: Excellent, Good, Fair e Poor (excelente, boa, regular e ruim).

Arquivo: `data/synthetic_coffee_health_10000(in).csv`.

**Fonte e download:** [Global Coffee Health Dataset — Kaggle](https://www.kaggle.com/datasets/uom190346a/global-coffee-health-dataset).

## Metodologia

| Etapa                                                                          | Escopo                                                                                                                                        |
|--------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| [01 — Análise Exploratória de Dados](01_Exploratory_Data_Analysis.ipynb)       | Qualidade dos dados, valores ausentes, distribuições, outliers, correlações e hipóteses iniciais.                                             |
| [02 — Visualização e Insights de Negócio](02_Visualization_and_Insights.ipynb) | Segmentação, faixas de consumo de café, quartis de cafeína, intervalos de confiança por bootstrap e análise comparativa de sono e estresse.   |
| [03 — Modelagem Preditiva](03_Predictive_Modeling.ipynb)                       | Engenharia de atributos, pipelines de pré-processamento, comparação de modelos, otimização, avaliação, análise de sensibilidade e exportação. |

### Decisões técnicas e desafios

- Distinguir os registros com rótulo explícito `None` de informações realmente ausentes na etapa de modelagem.
- Remover identificadores e atributos potencialmente redundantes, mantendo a ingestão de cafeína como preditor relacionado ao café e derivando atributos que consideram a idade.
- Aplicar imputação pela mediana e one-hot encoding em pipelines ajustados durante o treinamento, evitando ajustar o pré-processamento com dados de validação ou teste. A escala não precisa ser padronizada para os algoritmos baseados em árvores utilizados.
- Utilizar divisão estratificada de 80/20 e validação cruzada estratificada de cinco folds com `GridSearchCV`. Otimizar o F1 macro para atribuir o mesmo peso às quatro classes.
- Avaliar a dependência do modelo em relação ao estresse e à duração do sono por meio de remoção de preditores e importância por permutação. Manter o modelo escolhido pela validação cruzada, sem selecionar pelo desempenho em teste.

## Principais resultados

| Descoberta                        | Resultado                                                                                                   |
|-----------------------------------|-------------------------------------------------------------------------------------------------------------|
| Consumo de café e duração do sono | Correlação de Pearson negativa e fraca (r ≈ −0,190).                                                        |
| Regressão linear simples          | O consumo de café explica apenas 3,62% da variabilidade das horas de sono.                                  |
| Comparação por quartis de cafeína | O quartil superior apresenta, em média, aproximadamente 36 minutos a menos de sono que o inferior.          |
| Estresse e qualidade ruim do sono | Sono ruim ocorre em 100% dos registros de estresse alto e 0% dos de estresse baixo nesta amostra sintética. |

## Resultados de Machine Learning

| Modelo            | F1 macro (CV) | Acurácia (teste) | F1 macro (teste) |
|-------------------|--------------:|-----------------:|-----------------:|
| **Decision Tree** |    **0,9920** |           98,75% |           0,9861 |
| Random Forest     |        0,9915 |           98,80% |           0,9866 |
| CatBoost          |        0,9909 |           99,05% |           0,9891 |

A Árvore de Decisão foi selecionada pelo F1 macro médio da validação cruzada, superando o baseline de classe majoritária (0,1802). Apesar de o CatBoost apresentar métricas superiores no teste, o critério de seleção baseou-se na validação cruzada e não no desempenho em teste.

A importância por permutação e a análise de sensibilidade indicam que o estresse e as horas de sono são os preditores predominantes. A ingestão de cafeína oferece contribuição preditiva incremental limitada no modelo ajustado.

## Conclusão e recomendações de negócio

**O consumo de café está associado a uma menor duração do sono, mas as evidências disponíveis não o identificam como o principal preditor da qualidade do sono.** É possível que exista uma relação indireta por meio da duração do sono, porém esse mecanismo não foi demonstrado causalmente.

A Health&Life Analytics deve investigar o consumo de café juntamente com o estresse e as horas de sono, coletar informações mais detalhadas sobre os horários de ingestão de cafeína e validar essas relações com dados reais independentes antes de considerar aplicações operacionais.

## Limitações

- Dados sintéticos podem conter relações artificiais ou regras de geração da variável-alvo que expliquem as métricas excepcionalmente altas.
- Estresse e horas de sono podem funcionar como proxies da variável-alvo; é necessário verificar sua disponibilidade no momento pretendido da previsão.
- O conjunto de teste influenciou etapas anteriores de seleção de atributos, limitando sua independência. As métricas de teste são exploratórias.
- Correlações e importância preditiva não demonstram causalidade. Os resultados não constituem orientação clínica nem comprovam impacto empresarial real.

## Tecnologias e competências

Python · Jupyter Notebook · Pandas · NumPy · Matplotlib · Seaborn · SciPy · Scikit-learn · CatBoost · Joblib

Limpeza de dados, análise exploratória, interpretação estatística, engenharia de atributos, classificação multiclasse, validação cruzada, otimização de hiperparâmetros, interpretabilidade de modelos, reprodutibilidade e comunicação de insights de negócio.

## Estrutura do repositório

``` text
.
├── data/
│   └── synthetic_coffee_health_10000(in).csv
├── artifacts/                          
├── 01_Exploratory_Data_Analysis.ipynb
├── 02_Visualization_and_Insights.ipynb
├── 03_Predictive_Modeling.ipynb
├── requirements.txt
├── .gitignore
├── README.md
└── README-pt-br.md
```

O notebook de modelagem gera os seguintes arquivos em `artifacts/`: `coffee_health_processed.csv`, `sleep_quality_model.joblib`, `sleep_quality_label_encoder.joblib`, `model_metadata.json` e `grid_search_results.csv`.

## Como reproduzir o projeto

Baixe ou clone o repositório e abra sua pasta raiz no VS Code. Certifique-se de que o dataset está no caminho indicado anteriormente. Com o Python instalado, execute os seguintes comandos no PowerShell:

``` powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

No macOS/Linux, utilize `source .venv/bin/activate` para ativar o ambiente. Se o PowerShell bloquear a ativação, utilize o Prompt de Comando com `.venv\Scripts\activate.bat`.

Selecione `.venv` como kernel do Jupyter e execute os notebooks a partir da pasta raiz em ordem numérica. Cada notebook carrega a base original independentemente. O último exporta o pipeline ajustado de pré-processamento e classificação e os metadados associados. Para realizar inferências, aplique a mesma função `engineer_features` aos dados brutos antes de selecionar as colunas de entrada e utilizar o pipeline.

## Sobre o projeto

Desenvolvido como estudo de caso para portfólio de Ciência de Dados. A empresa e a contratação são ilustrativas; a análise e as métricas apresentadas provêm do conjunto de dados sintético utilizado.
