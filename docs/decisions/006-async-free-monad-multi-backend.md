# ADR 006 — Async WoW : free monad réifiée + lowering différencié par backend

**Date** : 2026-06-12  
**Statut** : Décidé  
**Dépend de** : ADR 005

## Contexte

L'API WoW est événementielle : `QueryAuctionItems` déclenche un scan ; le résultat arrive via `AUCTION_ITEM_LIST_UPDATE`. On ne peut pas bloquer (pas de threads en Lua WoW), et les scripts longs sont tués. Il faut modéliser l'asynchrone de façon testable en Haskell pur et compilable vers du Lua idiomatique.

La demande exacte de Karim : « écrire du Haskell monadique de haut niveau (do-notation, types phantom, pattern matching) qui décrit le *quoi* ; le compilateur transforme ce code en IR, et différentes passes génèrent le Lua final. Le code Haskell ne change jamais — c'est le compilateur qui adapte la sortie au contexte. »

## Options évaluées

| Option | Sources | Forces | Faiblesses |
|---|---|---|---|
| **Coroutines Lua** (émises directement) | ChatGPT, CraftGold-hs POC | Simple à coder, idiomatique WoW | Moins testable côté Haskell pur, un seul backend possible |
| **Free monad + backends multiples** | Claude, Gemini, consensus | Un code Haskell → plusieurs Lua, testable en pur, extensible | Morceau le plus difficile du projet |
| **Effets algébriques** (polysemy/effectful) | Grok | Audacieux, élégant | Peu de précédents appliqués à WoW, complexité accrue |
| **State machine codée à la main** | GitHub Copilot | Contrôle total | Laborieux, pas de code Haskell haut niveau |

## Décision

**Free monad réifiée avec lowering différencié par backend.**

```haskell
data AsyncF next
  = QueryAuctions ItemID (AuctionSnapshot -> next)
  | WaitEvent     EventName (EventPayload -> next)
  | YieldFrame    (() -> next)
  | Pure          next

type ActionM = Free AsyncF
```

Le code métier Haskell est séquentiel et lisible. Le backend Debug lower vers des coroutines Lua, le backend Release vers une state machine explicite.

```
Backend Debug   → coroutine.create / coroutine.yield
Backend Release → if _state == N then ... _state = N+1 end
Backend Dist    → idem Release + noms minifiés
```

## Conséquences

- `DSL/Syntax.hs` contient la définition de `AsyncF` et `type ActionM = Free AsyncF`.
- Le lowering Debug (coroutines) est implémenté en M3.
- Le lowering Release (state machine) est implémenté en M4.
- Les cas imbriqués (`WaitEvent` dans un `for`) nécessitent un spike en M2 — s'ils sont trop complexes à lowerer, on les restreint dans le langage plutôt que d'abandonner l'approche.
- `TestM` interprète `Free AsyncF` en pur (mock des événements WoW) — garantit la testabilité sans jeu.

## Point ouvert (spike M2)

Les continuations imbriquées (ex. : boucle paginée où chaque page attend un événement) peuvent produire des state machines exponentiellement complexes. Le spike évaluera si une normalisation CPS de l'IR résout le problème.
