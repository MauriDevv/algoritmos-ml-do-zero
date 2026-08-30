# K-Means

A primeira parada em aprendizado não supervisionado. Diferente dos outros algoritmos do portfólio, aqui não tem label nenhum. O modelo precisa encontrar estrutura nos dados sozinho, agrupando os pontos em K clusters com base na similaridade entre eles.

Aplicado num dataset de segmentação de clientes.

## No notebook

- Implementação própria (numpy), sem `KMeans` do scikit-learn: distância euclidiana calculada na mão e loop de atualização de centróides
- Inicialização aleatória dos centróides escolhendo K pontos do próprio dataset
- Loop de convergência: atribuição de cada ponto ao centróide mais próximo, recalculando os centróides até estabilizar
- Visualização dos clusters formados

O K-Means começa posicionando os centróides aleatoriamente, e dependendo dessa inicialização ele pode convergir pra um mínimo local ruim.
