# Predicting Employee Attrition — tentativas, prós e contras
Paulo conduz, IA auxilia. Prazo 31/12/2026. Métrica ROC AUC.
Melhor público: v3, 0,83718. Melhor OOF: v11, 0,83614. Posição 1.663 (22/12/2026).

## v1 MVP LightGBM 5-fold — OOF 0,83539, leaderboard 0,83705
Prós: baseline rápido, validado, pipeline reutilizável.
Contras: modelo único, sem ensemble.

## v2 Feature engineering (16 features) — OOF abaixo da v1, não submetida
Prós: hipótese razoável, testada barato.
Contras: features adicionaram ruído, correlação 0,997 com a v1.

## v3 Ensemble lgbm+xgb+cat — OOF 0,83597, leaderboard 0,83718 (melhor)
Prós: maior ganho real (+0,00058 OOF), diversidade de modelos.
Contras: 3x custo de treino.

## v4 Multi-seed rank average — OOF 0,83601, leaderboard 0,83717
Prós: OOF levemente maior, mais estável.
Contras: ganho dentro do ruído, não superou a v3 no leaderboard.

## v5 Target encoding — OOF 0,83325, não submetida
Prós: técnica clássica pra categóricas.
Contras: piorou -0,00272, códigos inteiros já funcionavam.

## v6 Tuning — OOF 0,83598, não submetida
Prós: busca sistemática de hiperparâmetros.
Contras: empate com a v3, teto não é de hiperparâmetro.

## v7 Stacking + MLP embeddings — OOF 0,83574, não submetida
Prós: família diferente, meta-modelo honesto com CV no OOF.
Contras: MLP fraca (0,83203) puxou a combinação pra baixo.

## v8 Degraus inteiros + prior do dataset original — screening abaixo da v1
Prós: evidência de notebooks públicos, screening barato economizou ensemble.
Contras: sinal já capturado pelas árvores, prior sozinho AUC 0,81639.

## v9 Adversarial + blend — AUC 0,50062 sem shift, blend salvo não submetido
Prós: descartou shift com evidência, blend de graça.
Contras: correlações 0,999+, modelos concordam em tudo.

## v10 Pseudo-labeling + treino 100% — leaderboard 0,83710
Prós: ataca o test direto, usa 100% dos dados.
Contras: abaixo da v3, sem validação OOF.

## v11 Bagging 5 seeds — OOF 0,83614, leaderboard 0,83716 (submetida 22/12 com ok de Paulo)
Prós: melhor OOF das 11 versões, delta +0,00017 sobre a v3; reduz variância.
Contras: 75 treinos, 2h42 no Colab CPU; público ficou abaixo da v3 (0,83718, melhor segue v3, posição 1.663 em 22/12).

## v12 Dados sintéticos imitando o gerador — OOF 0,83565, não submetida
Prós: atacou a hipótese do gerador (bootstrap + jitter, professor ensemble rotulando milhões de sintéticas com rótulo suave, aluno GBDT); screening passou no gate.
Contras: delta -0,00031 vs v3 e -0,00048 vs v11; arquivo salvo saiu com 216.000 linhas em vez de 299.867, nem submeteria assim.

## Benchmarking dos notebooks públicos (22/12)
O topo público (~0,83955, dezenas empatados) é rank-fitting sobre arquivos públicos de outros competidores, com pesos/resíduos escolhidos pelo score público e cópia da ordem de um arquivo-âncora. Os próprios autores admitem que não há OOF independente e que o privado pode andar ao contrário. Não copiamos: é overfit no split público, não modelo melhor. Ideias honestas e transferíveis (dados sintéticos em escala, modelo generativo por campo, source-match, TE de pares) foram avaliadas; a v12 testou a do gerador.

## Lição
12 abordagens bateram no mesmo teto (~0,836 OOF). O limite parece ser do dado sintético, não do modelo. Chegamos ao topo das possibilidades honestas; o que vale é o desenvolvimento humano, sem trapaça.
