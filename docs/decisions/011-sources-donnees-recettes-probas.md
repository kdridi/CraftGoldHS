# ADR 011 — Sources de données : recettes et probabilités de skill-up

**Date** : 2026-06-12  
**Statut** : Décidé (pipeline, pas toutes les sources)

## Contexte

CraftGoldHS a besoin de deux types de données compilées dans l'add-on :

1. **Recettes** : pour chaque profession, la liste des recettes avec itemID output, reagents {itemID, qty}, et plage de skill-up (niveau requis, niveaux orange/jaune/vert/gris).
2. **Probabilités de skill-up** : la probabilité exacte d'obtenir un point de skill en craftant à un niveau donné avec une recette donnée.

## Options évaluées pour les recettes

| Source | Licence | Fiabilité | Effort | Verdict |
|---|---|---|---|---|
| **DB CraftGold** (1 383 recettes, `02-done/16.../src/DB.lua`) | MIT (notre code) | ⭐⭐⭐⭐⭐ (validé en jeu) | Très bas (conversion script) | **Primaire** |
| LibCrafts-1.0 | MIT | ⭐⭐⭐⭐ | Moyen | Référence de vérification |
| Wowhead (scraping) | ❌ propriétaire | ⭐⭐⭐⭐ | Élevé + légal incertain | Fallback si manques |
| wago.tools DB2/CASC | À vérifier | ⭐⭐⭐⭐⭐ (dataminé) | Élevé (décompression) | Long terme |

## Options évaluées pour les probabilités de skill-up

Aucune source ne fait consensus chez les 7 LLM — c'est le point de données le plus incertain du projet.

| Source | Fiabilité | Disponibilité | Verdict |
|---|---|---|---|
| DB2/CASC dataminé (wago.tools) | ⭐⭐⭐⭐⭐ | Incertain (format propriétaire) | À investiguer en M5 |
| Heuristiques par couleur (orange=1.0, jaune≈0.65, vert≈0.30) | ⭐⭐⭐ (approximatif mais cohérent) | Immédiat | **Defaut M5** |
| Crowdsourcing (log des skill-ups en jeu) | ⭐⭐⭐⭐ sur le long terme | Long terme | **Opt-in v2** |

## Décision

**Pipeline à 3 niveaux**, utilisé dans l'ordre de préférence :

1. **Données fiables** : si une source de probabilités exactes est trouvée (DB2, communauté) → l'utiliser.
2. **Heuristiques par couleur** : `orange = 1.0, yellow = 0.65, green = 0.30, gray = 0.0` — cohérent avec les simulateurs existants.
3. **Calibrage empirique opt-in** : l'add-on peut loguer les skill-ups dans `SavedVariables` ; une future fonctionnalité communautaire pourrait affiner les probabilités.

Pour les recettes, la DB CraftGold est convertie en module Haskell généré par `tools/convert-db.hs` (M1).

## Conséquences

- `Data/RecipeDB.hs` est un **module généré** — jamais édité à la main. Source : `DB.lua` de CraftGold.
- `Data/SkillProb.hs` est un **module généré** depuis des données CSV (heuristiques en v1, remplacées par données fiables si trouvées en M5).
- `tools/convert-db.hs` et `tools/gen-skill-prob.hs` sont des scripts de maintenance.
- La DB de CraftGold couvre 8 professions (Blacksmithing, Leatherworking, Tailoring, Engineering, Alchemy, Cooking, Enchanting, Poisons) — suffisant pour v1 (Engineering + Cooking).
- Le point sur les probabilités exactes est une **open question** résolue pendant M5 (voir `ROADMAP.md`).
