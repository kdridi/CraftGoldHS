# ADR 003 — Mode de développement : collaboratif

**Date** : 2026-06-12  
**Statut** : Décidé

## Contexte

CraftGold a été développé en mode **pédagogique strict** : Karim tapait chaque ligne de code, l'agent guidait. CraftGold-hs a été **vibe-codé** entièrement par l'agent, sans relecture fine. CraftGoldHS doit trouver son propre équilibre.

## Options évaluées

| Option | Forces | Faiblesses |
|---|---|---|
| **Pédagogique strict** (CraftGold) | Karim maîtrise chaque ligne de Haskell | Très lent (20 sessions pour 16 capsules) ; Haskell est plus complexe que Lua |
| **Full agentique** (CraftGold-hs) | Rapide | Karim ne comprend pas le code ; problèmes de qualité (dettes visibles dans le POC) |
| **Collaboratif** | L'agent code, Karim relit et arbitre ; concepts expliqués dans docs/concepts/ | Requiert une discipline de relecture |

## Décision

**Mode collaboratif** : l'agent écrit le code en petits incréments TDD, Karim relit et corrige avant de passer à l'étape suivante.

Les concepts Haskell nouveaux (free monad, DataKinds, phantom types, etc.) sont documentés dans `docs/concepts/` à mesure qu'ils apparaissent. Le but n'est pas que Karim tape le code, mais qu'il comprenne les décisions.

## Conséquences

- Chaque commit fait l'objet d'une relecture par Karim avant d'être considéré "done".
- L'agent propose, explique le *pourquoi*, et attend le feu vert.
- `docs/concepts/` grossit au fil des jalons — c'est voulu.
- La vitesse est intermédiaire entre les deux extrêmes.
