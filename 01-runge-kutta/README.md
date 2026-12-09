# Parte 1 — Métodos de Runge–Kutta

[Voltar ao início](../README.md)

- **Notebook:** [rk_na_pratica.ipynb](rk_na_pratica.ipynb) (já executado; roda em segundos)
- **Apresentação:** [1_runge_kutta.pdf](../apresentacoes/1_runge_kutta.pdf)

**Ideia central.** a função pronta do Python que resolve EDOs não é mágica. Ela faz exatamente o
que vimos na aula, e dá para escrevê-la em poucas linhas.

| Parte | O que mostra |
|---|---|
| 1 · O RK4 aberto | um passo do RK4 em y′ = −y, com h = 0,5, batendo com a conta à mão da aula |
| 2 · Erro real e ordem | dividindo h por 2, o erro do Euler cai 2 vezes e o do RK4 cai 16 vezes |
| 3 · O `solve_ivp` aberto | o RK45 de Dormand–Prince reimplementado: escolhe os mesmos passos que o SciPy |
| 4 · EDPs | equação do calor pelo método das linhas: Δt = 0,0016 é estável, Δt = 0,0019 explode |
| Bônus · O cometa | órbita muito excêntrica: o passo fixo falha, o adaptativo encurta o passo perto do Sol |
