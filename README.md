<div align="center">

# PINN versus Runge–Kutta

### Redes neurais informadas pela física diante de um método de Runge–Kutta adaptativo

[José Salgado](https://github.com/jssppedra-png) · [Renan Brêttas](https://github.com/renanbrettas) · [Heitor Morais](https://github.com/heitor-oss)

Computação Científica I · Matemática Aplicada · Universidade Federal do Rio de Janeiro · 2026/2

</div>

---

## Resumo

Redes neurais informadas pela física (PINNs) aproximam a solução de uma equação diferencial
minimizando o resíduo da equação em pontos de colocação. Este trabalho compara uma PINN com o método
de Runge–Kutta adaptativo RK45 em problemas de valor inicial, seguindo o protocolo de McGreivy e
Hakim (2024): mesma tolerância, mesmo hardware e mesma métrica de erro. Reproduzimos também o modo
de falha descrito por Krishnapriyan et al. (2021) na equação de convecção e o remédio proposto,
o treinamento por currículo.

**Pergunta central.** Para um problema de valor inicial bem posto, uma PINN consegue igualar um
Runge–Kutta adaptativo em custo × precisão? Se não, em que classe de problemas o método faz sentido?

---

## Conclusão

**Não.** Nos três problemas testados, a PINN perdeu para o RK45 simultaneamente em precisão e em
custo. A melhor PINN de cada problema avaliou a equação mais de mil vezes mais que o RK45 e errou
milhões de vezes mais; para errar tanto quanto ela, o RK45 precisa de apenas 116 a 134 avaliações.

<div align="center">
<img src="docs/img/custo_precisao.png" width="900" alt="Custo × precisão do RK45 e das PINNs nos três problemas">

<sub><b>Figura 1.</b> Custo × precisão. Em azul, o RK45 com tolerâncias de 10⁻³ a 10⁻¹² (a estrela
marca 10⁻¹⁰); em laranja, as PINNs. Pontos abaixo e à esquerda são melhores.</sub>
</div>

| Problema | RK45, tolerância 10⁻¹⁰ | Melhor PINN | Avaliações de que o RK45 precisa para errar igual à PINN |
|---|---|---|:-:|
| (i) y′ = −50y | erro 9·10⁻¹¹, 884 avaliações | erro 7·10⁻³, 1 milhão de avaliações | 134 |
| (ii) y′ = cos(20t) | erro 6·10⁻¹⁰, 740 avaliações | erro 1·10⁻³, 1 milhão de avaliações | 122 |
| (iii) Lotka–Volterra | erro 2·10⁻⁹, 1.256 avaliações | erro 6·10⁻³, 4 milhões de avaliações | 116 |

**Recomendação.** Para problemas diretos de valor inicial, use um integrador clássico. A PINN faz
sentido em outra classe de problemas: problemas inversos (estimar parâmetros da equação a partir de
medições), dados esparsos e ruidosos, e geometrias em que construir uma malha é caro. A discussão
completa está em [`resposta_pergunta_central.pdf`](03-pinn-vs-runge-kutta/resposta_pergunta_central.pdf).

---

## Organização do trabalho

| Parte | Tema | Apresentação | Notebook | Material complementar |
|:-:|---|:-:|:-:|---|
| **1** | Métodos de Runge–Kutta | [slides](apresentacoes/1_runge_kutta.pdf) | [`rk_na_pratica.ipynb`](01-runge-kutta/rk_na_pratica.ipynb) | — |
| **2** | Redes neurais e PINNs | [slides](apresentacoes/2_redes_neurais_e_pinns.pdf) | [`pinn_conveccao.ipynb`](02-redes-neurais-e-pinns/pinn_conveccao.ipynb) | notas sobre [redes neurais](02-redes-neurais-e-pinns/redes_neurais.pdf) e [PINNs](02-redes-neurais-e-pinns/pinns.pdf) |
| **3** | PINN versus Runge–Kutta | [slides](apresentacoes/3_pinn_vs_runge_kutta.pdf) ([pptx](apresentacoes/3_pinn_vs_runge_kutta.pptx)) | [`exercicio1.ipynb`](03-pinn-vs-runge-kutta/exercicio1.ipynb) | [resposta à pergunta central](03-pinn-vs-runge-kutta/resposta_pergunta_central.pdf) |

### Parte 1 — Métodos de Runge–Kutta

Construção do RK4 a partir da série de Taylor, verificação numérica da ordem de convergência,
reimplementação do RK45 de Dormand–Prince (que reproduz passo a passo o `solve_ivp` do SciPy),
estabilidade na equação do calor pelo método das linhas e controle adaptativo de passo numa órbita
muito excêntrica.

<div align="center">
<img src="docs/img/rk_ordem.png" width="420" alt="Erro global em função do passo: Euler com inclinação 1, RK4 com inclinação 4">
<img src="docs/img/rk_cometa_passos.png" width="420" alt="Passos escolhidos pelo RK45 ao longo da órbita do cometa">

<sub><b>Figura 2.</b> À esquerda, a ordem medida: o erro do Euler cai com h e o do RK4 com h⁴.
À direita, o RK45 reduz o passo perto do periélio e o aumenta longe dele.</sub>
</div>

### Parte 2 — Redes neurais e PINNs

Fundamentos de redes neurais e da formulação PINN, e reprodução do modo de falha de Krishnapriyan
et al. (2021) na equação de convecção u_t + βu_x = 0. Para β pequeno a PINN converge; a partir de
β ≈ 20 ela converge para uma solução quase constante, com erro relativo próximo de 100%. Aumentar o
peso da condição inicial não corrige a falha; o treinamento por currículo (β = 1, 5, 10, …, cada
etapa partindo da anterior) recupera a solução, reduzindo o erro em β = 30 de cerca de 110% para 12%.

<div align="center">
<img src="docs/img/conveccao.png" width="860" alt="Convecção com β = 30: solução exata, PINN regular, PINN com peso maior na condição inicial, PINN com currículo e treino supervisionado">

<sub><b>Figura 3.</b> Convecção com β = 30. A PINN com treino regular e a com peso maior na condição
inicial falham; o currículo recupera a solução. O treino supervisionado (0,45% de erro) mostra que a
rede tem capacidade suficiente: o gargalo é a otimização.</sub>
</div>

### Parte 3 — PINN versus Runge–Kutta

Uma PINN mínima (duas camadas ocultas de 32 neurônios, otimizador Adam, 200 pontos de colocação)
comparada ao RK45 em (i) y′ = −50y, (ii) y′ = cos(20t) e (iii) o sistema de Lotka–Volterra. O erro é
medido da mesma forma para os dois métodos (erro máximo numa grade de 1000 pontos), e a PINN é
comparada com a curva custo × precisão completa do RK45, e não com uma única tolerância. Os
resultados estão na [Conclusão](#conclusão).

---

## Reprodutibilidade

Os notebooks estão salvos já executados, com todas as saídas e figuras visíveis no GitHub.

| Notebook | Tempo em CPU | Colab |
|---|:-:|:-:|
| `01-runge-kutta/rk_na_pratica.ipynb` | segundos | [abrir](https://colab.research.google.com/github/heitor-oss/PINN-vs-Runge-Kutta/blob/main/01-runge-kutta/rk_na_pratica.ipynb) |
| `02-redes-neurais-e-pinns/pinn_conveccao.ipynb` | ~15 min (completo) · ~5 min (rápido) | [abrir](https://colab.research.google.com/github/heitor-oss/PINN-vs-Runge-Kutta/blob/main/02-redes-neurais-e-pinns/pinn_conveccao.ipynb) |
| `03-pinn-vs-runge-kutta/exercicio1.ipynb` | ~3 min | [abrir](https://colab.research.google.com/github/heitor-oss/PINN-vs-Runge-Kutta/blob/main/03-pinn-vs-runge-kutta/exercicio1.ipynb) |

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab
```

- O notebook da convecção está salvo no modo completo (`RAPIDO = False`), o mesmo usado nos slides.
  Com `RAPIDO = True` ele roda em cerca de 5 minutos, com o mesmo comportamento qualitativo e um
  currículo menos preciso.
- Os erros do RK45 se repetem em qualquer máquina. Os da PINN variam com a versão do PyTorch e o
  processador, sem alterar as conclusões.
- Enquanto o repositório for privado, o Colab pede autorização de acesso ao GitHub.

<details>
<summary><b>Enunciado</b></summary>

1. Implementar uma PINN mínima (PyTorch ou JAX) para y′ = f(t, y) e resolver
   (i) y′ = −50y, (ii) y′ = cos(20t) e (iii) um sistema não rígido à escolha.
   Comparar com `scipy.integrate.solve_ivp` (RK45, tolerância 10⁻¹⁰) em erro, tempo e número de
   avaliações de f.
2. Reproduzir um dos modos de falha de Krishnapriyan et al. (2021) — advecção com velocidade alta
   ou reação rápida — e o remédio proposto (treinamento por currículo).
3. Escrever a comparação seguindo o protocolo de McGreivy e Hakim (2024) contra *baselines*
   fracos: mesma tolerância, mesmo hardware, mesma métrica de erro. Concluir com uma
   recomendação honesta sobre quando usar cada método.

</details>

---

## Referências

1. M. Raissi, P. Perdikaris, G. E. Karniadakis. Physics-informed neural networks: a deep learning
   framework for solving forward and inverse problems involving nonlinear partial differential
   equations. *Journal of Computational Physics* 378, 2019.
2. A. S. Krishnapriyan, A. Gholami, S. Zhe, R. M. Kirby, M. W. Mahoney. Characterizing possible
   failure modes in physics-informed neural networks. *NeurIPS*, 2021.
3. T. G. Grossmann, U. J. Komorowska, J. Latz, C.-B. Schönlieb. Can physics-informed neural
   networks beat the finite element method? *IMA Journal of Applied Mathematics* 89(1), 2024.
4. N. McGreivy, A. Hakim. Weak baselines and reporting biases lead to overoptimism in machine
   learning for fluid-related partial differential equations. *Nature Machine Intelligence* 6, 2024.
5. E. Hairer, S. P. Nørsett, G. Wanner. *Solving Ordinary Differential Equations I*, 2ª ed. Springer, 1993.
6. J. R. Dormand, P. J. Prince. A family of embedded Runge–Kutta formulae. *Journal of Computational
   and Applied Mathematics* 6(1), 1980.
