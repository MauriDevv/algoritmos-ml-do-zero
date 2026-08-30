# Machine Learning — Fundamentos

Coleção de exercícios de Machine Learning implementados majoritariamente **do zero** (numpy, às vezes PyTorch), sem depender de bibliotecas prontas como scikit-learn pra fazer o trabalho pesado. A ideia foi entender o que acontece por trás de cada algoritmo, não só chamar `.fit()`.

Organizado por complexidade e intuito: de **regressão** (prever um valor contínuo) para **classificação** (prever uma categoria), depois **redes neurais** (a base de deep learning) e por fim **aprendizado não supervisionado** (sem rótulo nenhum pra guiar o modelo).

## Estrutura

```
01-regressao/
├── kc_house_data.csv              → dataset compartilhado (King County House Sales)
├── regressao-linear/              → 1 variável de entrada
│   ├── regressao_do_zero.ipynb    → fórmula na mão, dataset didático
│   └── regressao_kc_housing.ipynb → mesma fórmula, dataset real
└── regressao-multipla/            → múltiplas variáveis de entrada (em andamento)

02-classificacao/
├── regressao-logistica/           → saída binária + avaliação via matriz de confusão
├── knn/                           → classificação por vizinhança
└── arvore-decisao/                → classificação por regras interpretáveis

03-redes-neurais/
├── perceptron/                    → um neurônio, fronteira linear
└── mlp/                           → rede multicamada, backprop via PyTorch

04-nao-supervisionado/
└── kmeans/                        → clusterização sem rótulos
```

## Visão geral

| Categoria | Projeto | Tipo de problema | Implementação | Dataset |
|---|---|---|---|---|
| Regressão | Regressão Linear | prever valor contínuo (1 variável) | numpy, do zero | didático + King County House Sales |
| Regressão | Regressão Múltipla | prever valor contínuo (várias variáveis) | numpy, do zero (em andamento) | King County House Sales |
| Classificação | Regressão Logística | classificação binária | numpy, do zero | Titanic |
| Classificação | KNN | classificação por vizinhança | numpy, do zero | Tumores (benigno/maligno) |
| Classificação | Árvore de Decisão | classificação por regras | numpy, do zero | dataset de classificação |
| Redes Neurais | Perceptron | classificação linear (1 neurônio) | numpy, do zero | dataset sintético |
| Redes Neurais | MLP | classificação (rede multicamada) | PyTorch, classe própria | dataset sintético |
| Não supervisionado | K-Means | agrupamento sem rótulo | numpy, do zero | segmentação de clientes |


## Como rodar

Cada notebook é independente. Abra com Jupyter (`jupyter notebook` ou VS Code) dentro da pasta do projeto. Dependências: `numpy`, `matplotlib`, `pandas`; o projeto de MLP também precisa de `torch`.
