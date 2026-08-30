# Regressão Linear

É um dos algoritmos mais simples de ML. Tenta encontrar a melhor reta que descreve a relação entre uma variável de entrada e uma de saída. Simples assim. Mas entender bem esse conceito é a base pra coisas mais complexas.

Este projeto tem duas versões, na ordem em que fazem sentido pra aprender:

## 1. `regressao_do_zero.ipynb` — a fórmula na mão

Implementação da regressão linear simples usando só numpy, sem nenhuma biblioteca de ML. As fórmulas de mínimos quadrados (coeficiente `b`, coeficiente de correlação `r`, coeficiente de determinação `R²`) são calculadas manualmente célula por célula, pra entender o que tem por trás da "caixa preta" antes de usar uma lib pronta.

Dataset: `dataset_simples.csv`, um exemplo pequeno e didático (tamanho de imóvel × preço).

## 2. `regressao_kc_housing.ipynb` — mesma lógica, dataset real

Mesma abordagem "na mão" (fórmulas de mínimos quadrados, coeficiente de correlação, R²), agora aplicada ao dataset real King County House Sales — relação entre metragem do imóvel (`sqft_living`) e preço (`price`). Também traz exercícios de correlação entre preço e outras variáveis (banheiros, quartos, andares).

Dataset: `../kc_house_data.csv` (compartilhado com o projeto de Regressão Múltipla, que usa o mesmo dataset com mais variáveis).

## O que fica claro comparando os dois

O primeiro notebook prova o conceito num dataset pequeno e limpo. O segundo mostra a mesma matemática segurando um dataset real, com mais ruído e menos correlação perfeita — o R² cai, e isso é esperado: dados reais raramente têm uma relação linear tão limpa quanto exemplos didáticos.
