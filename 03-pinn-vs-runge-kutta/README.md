# Parte 3 — PINN versus Runge–Kutta

[Voltar ao início](../README.md)

- **Notebook:** [exercicio1.ipynb](exercicio1.ipynb) (já executado; autossuficiente, roda em ~3 min)
- **Resposta à pergunta central:** [resposta_pergunta_central.pdf](resposta_pergunta_central.pdf)
- **Apresentação:** [3_pinn_vs_runge_kutta.pdf](../apresentacoes/3_pinn_vs_runge_kutta.pdf)

## O que o notebook faz

Roda os dois métodos nos três problemas, no mesmo computador e com a mesma régua de erro (o erro
máximo numa grade de 1000 pontos):

- (i) y′ = −50y, y(0) = 1
- (ii) y′ = cos(20t), y(0) = 0
- (iii) coelhos e raposas (Lotka–Volterra), c(0) = 2, r(0) = 1, t ∈ [0, 10]

O RK45 roda com a tolerância do enunciado (10⁻¹⁰) e com dez tolerâncias de 10⁻³ a 10⁻¹², para
comparar a PINN com a curva inteira e não com um ponto escolhido a dedo. A PINN (2 camadas de 32
neurônios, Adam, 200 pontos de colocação) roda com 5 mil iterações, e com três tentativas de
melhorá-la: 20 mil iterações no (iii), peso 100 na condição inicial e curva amarrada no ponto de
partida no (i).

## Resultado

| Problema | RK45 (tol 10⁻¹⁰) | Melhor PINN | RK45 precisa de quantas avaliações para errar igual à PINN |
|---|---|---|:-:|
| (i) | 9·10⁻¹¹ · 884 aval. | 7·10⁻³ · 1 milhão de aval. | 134 |
| (ii) | 6·10⁻¹⁰ · 740 aval. | 1·10⁻³ · 1 milhão de aval. | 122 |
| (iii) | 2·10⁻⁹ · 1.256 aval. | 6·10⁻³ · 4 milhões de aval. | 116 |
