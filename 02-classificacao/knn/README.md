# KNN

Um dos algoritmos mais intuitivos de ML: para classificar um ponto novo, o modelo simplesmente olha para os K vizinhos mais próximos no espaço de features e vota na classe mais comum entre eles. Sem treino explícito, tudo acontece na hora da predição.

Aplicado num dataset de classificação de tumores (benigno vs. maligno) a partir de tamanho e textura.

## No notebook

- Implementação própria (numpy), sem `KNeighborsClassifier` do scikit-learn: distância euclidiana calculada na mão, busca dos k vizinhos mais próximos e votação majoritária com `Counter`
- Visualização da distribuição dos tumores por classe
- Classificação de um novo ponto (`k=5`), com visualização mostrando a vizinhança usada na decisão

KNN não aprende nada durante o "treino", ele só memoriza os dados. O custo real vem na predição, quando precisa calcular a distância do ponto novo para todos os pontos do dataset.

