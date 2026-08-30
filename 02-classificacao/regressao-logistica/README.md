# Regressão Logística + Matriz de Confusão

Apesar do nome, regressão logística é um algoritmo de **classificação**. A ideia aqui é prever uma saída binária — sim ou não, 0 ou 1. Usamos a função sigmoide pra transformar a saída em uma probabilidade entre 0 e 1.

Exercício focado em entender quando usar regressão logística no lugar da linear, como interpretar os resultados e, principalmente, como avaliar um classificador além da acurácia bruta usando uma **matriz de confusão**.


## No notebook

- Leitura e tratamento dos dados (preenchimento de idade ausente, normalização)
- Implementação da sigmoide e do modelo de regressão logística
- Treinamento via gradiente descendente
- Split treino/teste com embaralhamento
- Avaliação com **matriz de confusão**: verdadeiros positivos, falsos positivos, verdadeiros negativos e falsos negativos

## Por que regressão logística usa sigmoide

A regressão logística usa a mesma base matemática da linear, mas aplica a função sigmoide σ(z) = 1 / (1 + e^-z) na saída, mapeando qualquer valor real para o intervalo (0, 1). Daí o resultado vira probabilidade, e um threshold (geralmente 0.5) define a classe final.

## Por que a matriz de confusão importa

Acurácia sozinha esconde problemas. A matriz de confusão separa os erros por tipo: quem o modelo achou que sobreviveu mas não sobreviveu (falso positivo), quem sobreviveu mas o modelo não previu (falso negativo), e os acertos em cada classe. No contexto do Titanic, isso mostra se o modelo tem viés pra prever "sobreviveu" demais ou de menos, algo que a acurácia geral não revela.

## Dataset

Titanic (Kaggle) — idade, sexo, classe da cabine e tarifa paga dos passageiros, usados para prever sobrevivência.
