# ADR 010 — Algorithmes : covering knapsack 0/1 (M1) + DP backward (M5)

**Date** : 2026-06-12  
**Statut** : Décidé

## Contexte

CraftGoldHS doit résoudre deux problèmes d'optimisation :

**Problème A (achat)** : acheter exactement `qty` unités d'un item quand l'HdV propose des stacks de tailles variées et indivisibles. C'est un problème de *covering knapsack 0/1* (chaque stack est achetée ou non ; on peut acheter plus que nécessaire et avoir un surplus).

**Problème B (leveling)** : monter une profession de `start` à `target` en minimisant le coût, sachant que les recettes ont des probabilités de skill-up variables (orange = 100%, jaune ≈ 65%, vert ≈ 30%, gris = 0%) et que les composants coûtent de l'or.

## Options évaluées pour chaque problème

**Problème A** :
- Glouton (heuristique) : rapide mais sous-optimal sur des stacks impaires. Prouvé sous-optimal par CraftGold (contre-exemple documenté dans `docs/imported/quote-dp.md`).
- **DP 0/1 covering** : O(qty × nbListings), optimal, testé en jeu dans CraftGold. → **Retenu.**

**Problème B** :

| Algorithme | Applicabilité | Complexité | Verdict |
|---|---|---|---|
| **DP backward** | Haskell pur (précalcul) | O(300 × 200 recettes) ≈ instant | **MVP, M5** |
| A\* / Dijkstra | Haskell pur | O(n log n) | Alternative si graphe sparse |
| Beam search | Haskell pur | O(k × largeur) | Bon si espace grossit (cooldowns) |
| MCTS | Hors jeu seulement | Élevé | Laboratoire M5 optionnel |
| ILP | Hors jeu | Très élevé | Borne de référence théorique |
| Algorithme génétique | Hors jeu | Élevé | Démonstration M6 optionnel |

Consensus des 7 LLM : DP backward pour le MVP, les autres en phase laboratoire.

## Décision

- **M1** : `Algo/Knapsack.hs` — covering knapsack 0/1, typeclass `Solver`.
- **M5** : `Algo/DP.hs` — DP backward pour le leveling planner. `Algo/Beam.hs` si le DP seul ne gère pas les cooldowns.
- **Typeclass `Solver`** posée dès M1 pour que les algorithmes futurs s'intègrent sans modifier le code existant.

Les algorithmes **lourds** (MCTS, génétique) ne tourneront jamais en jeu (risque de `script ran too long`). Le DP tourne hors jeu (précalcul en Haskell) ; seul le résultat (le plan optimal) est embarqué dans l'add-on.

## Conséquences

- Les algorithmes sont des modules purs, indépendants de `DSL/` et `Backend/` — testables en Haskell pur via `TestM`.
- La typeclass `Solver` est définie en M1 ; ajouter un algorithme en M5 = ajouter un module + une instance, pas modifier `Calculator.hs`.
- Les probabilités de skill-up (problème B) viennent d'un pipeline 3 niveaux — voir ADR 011.
