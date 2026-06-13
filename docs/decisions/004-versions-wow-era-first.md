# ADR 004 — Portabilité WoW : Era-first, abstraction posée dès v0.1

**Date** : 2026-06-12  
**Statut** : Décidé

## Contexte

CraftGoldHS vise potentiellement Classic Era, Classic (Cataclysm), et Retail. Ces versions ont des APIs différentes (QueryAuctionItems vs C_AuctionHouse, GetTradeSkillInfo vs C_TradeSkillUI), des mécaniques différentes (stacks indivisibles en Era vs fractionnaire en Retail), et des versions Lua légèrement différentes (5.1 fork Blizzard dans tous les cas, mais avec quelques extensions en Retail).

## Options évaluées

| Option | Forces | Faiblesses |
|---|---|---|
| **Era-first, abstraction posée** | Architecture multi-version dès le départ ; une seule instance implémentée (ClassicEra) ; pas de refactoring douloureux plus tard | Plus de conception up-front |
| **Multi-version dès le début** | Valide l'abstraction tôt | Double le travail de FFI et de test in-game dès M3 |
| **Era hardcodé** | Le plus rapide à court terme | Refactoring coûteux et risqué quand on voudra ajouter Retail |

## Décision

**Era-first avec l'abstraction posée** : la typeclass `WoWVersion v` et les instances par version existent dans l'architecture dès M0, mais seule `ClassicEra` est implémentée jusqu'à `v1.0`. Les autres versions sont des issues GitHub ouvertes après v1.0.

```haskell
class WoWVersion v where
  interfaceNumber  :: proxy v -> Int
  canBuyFractional :: proxy v -> Bool
  auctionAPI       :: proxy v -> AuctionAPIFlavour
  ...

data ClassicEra  -- Interface 11508, Lua 5.1, QueryAuctionItems
-- data ClassicCata -- Interface 40400 (futur)
-- data Retail     -- Interface 110002 (futur)
```

## Conséquences

- `Target/WoW/Era.hs` est le seul fichier d'instance à créer jusqu'à v1.0.
- Les `.toc` générés pour d'autres versions nécessiteront simplement une nouvelle instance + un nouveau backend dans le build CI.
- Le coût de la couche d'abstraction est modeste (quelques typeclasses + une paire de fichiers d'instance vides).
- La décision d'ajouter Retail sera prise après avoir compris le coût d'intégration de ClassicEra.
