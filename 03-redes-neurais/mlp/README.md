# MLP — Multilayer Perceptron

A porta de entrada para redes neurais. O MLP é uma rede neural artificial com pelo menos uma camada oculta entre a entrada e a saída; cada neurônio recebe os valores da camada anterior, aplica uma função de ativação e passa o resultado pra frente. É o conceito base de tudo que existe em deep learning hoje.

Este é o projeto mais avançado do portfólio: em vez de usar `MLPClassifier` do scikit-learn, é uma classe `MLPClassifier` própria construída sobre **PyTorch**.

## No notebook

- Classe própria com: número de camadas ocultas configurável, escolha de ativação (`relu`/`tanh`), otimizador (Adam), regularização por dropout, `learning_rate`, `batch_size` e `patience` (early stopping) como parâmetros
- Treinamento com backpropagation via autograd do PyTorch
- Avaliação de acurácia no conjunto de teste
- Curva de treinamento (loss/acurácia por época) e visualização da fronteira de decisão

Durante o treino, a rede faz uma passagem pra frente calculando a predição, mede o erro com uma função de loss, e então propaga esse erro de volta camada por camada (backpropagation) ajustando os pesos via gradiente descendente. Esse ciclo se repete por várias épocas até o erro convergir, ou até o `patience` do early stopping interromper antes do overfitting.
