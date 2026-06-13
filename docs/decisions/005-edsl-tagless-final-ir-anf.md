# ADR 005 — EDSL : tagless final en façade + IR ANF interne

**Date** : 2026-06-12  
**Statut** : Décidé

## Contexte

Le POC CraftGold-hs utilise un **deep embedding** : la monade `Gen` accumule des nœuds `language-lua` AST dans un State, puis les pretty-printe. C'est simple mais difficile à optimiser (pas de passes), difficile à tester sémantiquement (les golden tests font du string-matching), et difficile à multi-backend (un seul chemin de sortie).

Nous avons besoin d'une architecture qui supporte trois backends (Debug/Release/Dist), des passes de transformation, et des tests sémantiques.

## Options évaluées

| Option | Sources | Forces | Faiblesses |
|---|---|---|---|
| **Tagless final pur** | Carette et al. 2009 | Extensible, pas d'IR explicite | Passes de transformation difficiles, golden tests fragiles |
| **Tagless final + IR ANF** | Inspiré d'Ivory, Feldspar | Façade ergonomique, cœur optimisable, passes propres | Plus de conception initiale |
| **Deep embedding (POC)** | CraftGold-hs actuel | Simple | Pas extensible, un seul backend |
| **Effectful/polysemy (effets algébriques)** | Grok (réponse LLM) | Audacieux, modélisation des effets WoW comme effets purs | Peu de précédents, complexité accrue |

Consensus des LLM (Claude, ChatGPT, Gemini) : tagless final + IR interne.

## Décision

**Tagless final en façade + IR ANF interne.**

La façade tagless final (classes `CraftDSL`, `AsyncDSL`, `WoWVersion`) est ce que le développeur voit et écrit. En dessous, l'instance `LuaGen` réifie le programme en IR ANF. Des passes transforment l'IR. Chaque backend consomme l'IR pour émettre du Lua différent.

Ce design est validé dans des compilateurs Haskell production (Feldspar pour le DSP, Ivory pour les systèmes embarqués).

## Conséquences

- `IR/AST.hs` est le nœud central — il doit être conçu avec soin (voir ARCHITECTURE.md Axe 1).
- Les golden tests portent sur l'IR (stable) plutôt que sur le texte Lua (volatile).
- Ajouter un backend = ajouter un fichier `Backend/Lua51/NouveauBackend.hs`. Aucun code existant modifié.
- La complexité initiale est plus haute que le deep embedding du POC — acceptable en échange de l'extensibilité.

## Point ouvert

Le spike sur le lowering state machine (async imbriqué) est prévu en M2. Si le lowering s'avère trop complexe pour des cas imbriqués, un sous-ensemble du langage sera restreint plutôt que le design abandonné.
