# Perceptron

O ancestral de tudo. O Perceptron é a unidade mais básica de uma rede neural. Um único neurônio que recebe entradas, multiplica por pesos, soma e passa por uma função de ativação pra produzir uma saída. Antes do MLP, antes do deep learning, veio isso aqui.

## No notebook

- Implementação própria da classe `Perceptron` (numpy), com inicialização de pesos configurável, taxa de aprendizado e número de épocas
- Curva de erro por época (`plot_error`)
- Visualização da fronteira de decisão linear gerada pelo modelo, treinado em `train_dataset1.csv`

Há mais dois pares de datasets (`train/test_dataset2.csv` e `3.csv`) preparados no repositório mas ainda não usados no notebook — próximo passo natural é rodar o mesmo Perceptron neles e comparar o comportamento, principalmente em algum caso não linearmente separável, pra evidenciar a limitação do modelo.

O Perceptron só consegue separar classes que são linearmente separáveis, ou seja, que dá pra dividir com uma linha reta. Quando Minsky e Papert provaram em 1969 que ele não resolve o XOR, o entusiasmo com redes neurais esfriou por décadas. Foi só com o MLP e o backpropagation que as coisas voltaram a andar. Entender o Perceptron é entender por que o MLP existe.
