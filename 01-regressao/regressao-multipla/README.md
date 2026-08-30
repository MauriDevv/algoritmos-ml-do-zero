# Regressão Múltipla

Extensão natural da regressão linear simples: ao invés de uma variável de entrada, aqui o modelo lida com múltiplas features ao mesmo tempo para fazer a previsão.

Na regressão simples, a equação é y = a*x + b. Na múltipla, vira y = β₀ + β₁x₁ + β₂x₂ + ... + βₙxₙ. O modelo aprende um coeficiente pra cada feature, e analisar esses coeficientes diz muito sobre quais variáveis realmente influenciam o resultado.

## No notebook

- Explicação da equação normal (`β = (XᵀX)⁻¹Xᵀy`) e o que cada operação de matriz faz
- Exemplo pequeno e manual calculando `β` com numpy, sem lib de ML
- Início da leitura do dataset real (`../kc_house_data.csv`, o mesmo usado em Regressão Linear) com `price`, `bedrooms`, `bathrooms` e `sqft_living` como variáveis


