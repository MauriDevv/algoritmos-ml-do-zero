# Árvore de Decisão

Um dos algoritmos mais interpretáveis de ML: o modelo aprende uma sequência de perguntas sobre as features e vai dividindo os dados até chegar numa classificação. Dá pra visualizar literalmente cada decisão que ele toma, o que é raro no mundo de ML.

## No notebook

- Implementação própria (numpy), sem `DecisionTreeClassifier` do scikit-learn
- Função de entropia pra medir a "impureza" de um conjunto de rótulos
- Função de divisão (`dividir`) que separa os dados por feature e limiar
- Estrutura de árvore própria (classes `No` e `ArvoreDecisao`) com `max_profundidade` como parâmetro
- Treinamento, cálculo de acurácia no conjunto de treino e visualização da fronteira de decisão

Sem restrição nenhuma, a árvore cresce até classificar perfeitamente cada ponto do treino e aí ela para de generalizar. O parâmetro `max_profundidade` limita o quanto ela pode crescer, e encontrar o valor certo é parte do exercício. É um dos exemplos mais didáticos de bias-variance tradeoff na prática.
