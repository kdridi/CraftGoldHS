# ADR 007 — Build : Cabal + GHCup

**Date** : 2026-06-12  
**Statut** : Décidé

## Contexte

Le POC CraftGold-hs utilise Stack (lts-23.0, GHC 9.8.4, `language-lua` en extra-deps). Stack est fonctionnel mais considéré comme "legacy" par une partie de la communauté Haskell depuis l'arrivée de Cabal 3.x et GHCup.

## Options évaluées

| Option | Sources | Forces | Faiblesses |
|---|---|---|---|
| **Stack** (POC actuel) | CraftGold-hs | GHC installé, fonctionnel sur la machine | Résolveur séparé (Stackage), `extra-deps` pour `language-lua`, moins standard aujourd'hui |
| **Cabal + GHCup** | Standard moderne, ChatGPT, Claude | Standard Haskell actuel, `cabal.project` + freeze files, HLS s'intègre mieux | Légère migration depuis Stack |
| **Nix flakes** | Gemini, Claude | Reproductibilité totale (GHC + lua5.1 + luacheck pinnés) | Courbe d'apprentissage significative |

## Décision

**Cabal + GHCup.**

GHCup est la façon recommandée d'installer GHC depuis 2022. Cabal 3.x (avec `cabal.project` et `cabal.project.freeze`) couvre les besoins de reproductibilité sans la magie du résolveur Stackage.

GHC cible : **9.10.x** (LTS récent, support GHC2024, meilleur diagnostic d'erreurs).

Un `flake.nix` optionnel peut être ajouté plus tard pour la CI ou les contributeurs qui le souhaitent — ce n'est pas bloquant pour démarrer.

## Conséquences

- `CraftGoldHS.cabal` + `cabal.project` + `cabal.project.freeze` à créer en M0.
- `GHCup install ghc 9.10.x` dans le README.
- `language-lua` est disponible sur Hackage — pas besoin d'`extra-deps`.
- La CI GitHub Actions utilise `haskell-actions/setup@v2`.
- Le POC CraftGold-hs (Stack) n'est pas migré — il reste une référence séparée.
