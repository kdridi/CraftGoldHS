# ADR 009 — Stratégie de tests : 4 anneaux

**Date** : 2026-06-12  
**Statut** : Décidé

## Contexte

CraftGold testait via busted (Lua) + assertions in-game SavedVariables. CraftGoldHS doit tester à la fois le code Haskell (logique métier, codegen) et le Lua généré (syntaxe, exécution en jeu). Les 166 tests busted de CraftGold sont des oracles précieux.

## Décision

**4 anneaux de tests**, chacun avec un outil et un périmètre distinct.

### Anneau 1 — Pur Haskell (hspec + QuickCheck)

Via l'instance `TestM`. Teste la logique métier sans générer de Lua. Rapide, ne nécessite pas WoW.

```haskell
describe "Knapsack.solve" $ do
  it "oracle CraftGold: quote(12359, 23) avec listings = 117 copper" $ do
    let result = solve knapsack (QInput 12359 23 testListings)
    result `shouldBe` Money 117
```

Les valeurs de référence viennent des 166 tests busted de CraftGold (`02-done/*/test/`) convertis en assertions hspec.

### Anneau 2 — Golden tests (tasty-golden)

Stabilité du codegen. Un programme de référence (scan + analyze + quote) est compilé ; le Lua émis est comparé à un fichier `.golden`. Toute régression de codegen casse un golden test.

```
test/Golden/
  scan-analyze.debug.golden
  scan-analyze.release.golden
  scan-analyze.dist.golden
```

Les goldens portent sur l'IR (stable) et sur le Lua émis (un par backend).

### Anneau 3 — Validation syntaxique (luac5.1 + luacheck)

Dans la CI uniquement (pas dans `cabal test`). Vérifie que le Lua généré est syntaxiquement valide et conforme Lua 5.1.

```yaml
- run: luac5.1 -p dist/era/CraftGoldHS.lua
- run: luacheck dist/era/CraftGoldHS.lua --no-max-line-length
```

### Anneau 4 — Smoke in-game (SavedVariables)

Avant chaque tag. Un module Lua de test généré (depuis les tests hspec de l'anneau 1, via l'instance `LuaGen`) s'exécute en jeu et écrit les résultats dans `SavedVariables`. Un script `tools/read-test-results.sh` lit le fichier après `/reload`.

C'est le seul anneau que Karim exécute manuellement (l'agent ne peut pas lancer WoW).

## Conséquences

- Les anneaux 1, 2, 3 tournent en CI à chaque push.
- L'anneau 4 est le critère de sortie des jalons, pas du quotidien.
- `tasty-golden` et `hspec` sont des dépendances de test dans le `.cabal`.
- `luac5.1` doit être installé sur les runners CI (via `brew install lua51` ou apt).
- La conversion des 166 tests busted de CraftGold en assertions hspec est une tâche explicite dans M1.
