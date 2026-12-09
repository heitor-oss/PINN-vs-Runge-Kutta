# Parte 2 — Redes neurais e PINNs

[Voltar ao início](../README.md)

- **Apresentação:** [2_redes_neurais_e_pinns.pdf](../apresentacoes/2_redes_neurais_e_pinns.pdf)

| Arquivo | O que é |
|---|---|
| [redes_neurais.pdf](redes_neurais.pdf) | notas: camadas, pesos e viés, função de ativação, perda, backpropagation, gradiente descendente |
| [pinns.pdf](pinns.pdf) | notas: por que só dados não bastam, o resíduo da equação, pontos de colocação, condição inicial, perda combinada |
| [pinn_conveccao.ipynb](pinn_conveccao.ipynb) | o modo de falha da convecção rápida (Krishnapriyan et al., 2021) e o remédio por currículo |

## O notebook da convecção

u_t + βu_x = 0, x ∈ [0, 2π), t ∈ [0, 1], u(x, 0) = sin x, contorno periódico. Solução exata: sin(x − βt).

| Experimento | Resultado |
|---|---|
| 1 · O penhasco em β | até β ≈ 10 a PINN acerta; a partir de β ≈ 20 o erro encosta em 100% |
| 2 · Subir o peso da condição inicial | a condição inicial passa a ser obedecida, e o erro não se mexe |
| 3 · Onde a física é desobedecida | o resíduo é pequeno nos pontos de treino e ~1000 vezes maior entre eles |
| 4 · Currículo | treinar em β = 1, 5, 10, … partindo da etapa anterior derruba o erro |
| 5 · Capacidade da rede | a mesma rede, treinada com a resposta, erra menos de 1%: o problema é o treino |

O notebook está salvo executado no **modo completo** (`RAPIDO = False`, ~15 min em CPU), o mesmo usado
nos slides. Com `RAPIDO = True` roda em ~5 min, com o mesmo comportamento, mas o currículo fica bem
menos preciso. Os números exatos variam com a versão do PyTorch: nesta execução o currículo levou o
erro em β = 30 de 110% para 12% (nos slides, 5,3%), e a rede supervisionada errou 0,45% (slides: 0,4%).
