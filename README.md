# CraftGoldHS

Add-on World of Warcraft Classic Era pour l'artisanat rentable et le leveling au moindre coût — écrit en **Haskell**, compilé vers **Lua 5.1**.

## Ce que ça fait

- **`/cg analyze`** — identifie les crafts rentables : achat HdV → fabrication → revente avec profit net.
- **`/cg quote <itemId> <qty>`** — cote l'achat exact de composants (couvre les stacks indivisibles de Classic Era via un algorithme de covering knapsack 0/1).
- **`/cg scan`** — scanne l'Hôtel des Ventes et met à jour les prix en temps réel.
- **`/cg level <profession> <objectif>`** — calcule le plan de leveling le moins cher (DP backward sur les probabilités de skill-up).

## Le projet en deux mots

CraftGoldHS est un **compilateur** autant qu'un add-on. Le code source est du Haskell idiomatique — types phantom, tagless final, pattern matching exhaustif. Un pipeline de compilation le transforme en Lua 5.1 dont la forme varie selon le contexte :

```
Haskell (EDSL tagless final)
        │
        ▼ réification → IR ANF → passes
        ├── Backend Debug   → Lua lisible, coroutines, assertions
        ├── Backend Release → Lua state-machine compact
        └── Backend Dist    → Lua minifié, un seul fichier
              │
              ▼
        .lua + .toc  →  Interface/AddOns/CraftGoldHS/
```

Le code métier Haskell ne change jamais selon la cible. Le compilateur adapte la sortie.

## Installation (joueur)

1. Télécharger le zip de la dernière [Release](../../releases/latest).
2. Décompresser dans `World of Warcraft/_classic_era_/Interface/AddOns/`.
3. Lancer WoW, activer l'add-on dans le menu Add-ons.
4. `/cg help` pour la liste des commandes.

Aucun GHC requis. Le Lua généré est inclus dans le zip.

## Installation (développeur)

```bash
# Prérequis
ghcup install ghc 9.10.1
ghcup install cabal latest
brew install lua51        # pour luac5.1 -p en CI

# Build
cabal build

# Générer le Lua pour Classic Era (backend debug)
cabal run craftgold-gen -- --flavor era --backend debug --out dist/Era/

# Tests
cabal test
```

## Structure du projet

```
ARCHITECTURE.md          choix techniques argumentés (EDSL, IR, backends, algos)
ROADMAP.md               jalons M0–M6, tags v0.1–v1.0
AGENTS.md                workflow pour l'agent Pi (contexte de session)
docs/
  VISION.md              objectifs produit, expérience joueur par version
  decisions/             11 ADRs (Architecture Decision Records)
  imported/              connaissances reprises de CraftGold (API WoW, algos)
src/CraftGold/           code source Haskell (EDSL, IR, backends, algos)
app/                     CLI de génération de code
test/                    tests hspec + golden
```

## Généalogie

Ce projet s'appuie sur deux repos antérieurs :

| Repo | Rôle | Ce qu'on en réutilise |
|---|---|---|
| **CraftGold** | Implémentation Lua pédagogique (16 capsules, 20 sessions, 166 tests) | DB de 1 383 recettes, algorithmes validés (knapsack, calculator), docs API WoW sourcées |
| **CraftGold-hs** | POC EDSL (~150 lignes, deep embedding, hello-azeroth en jeu) | Preuve que Haskell → Lua 5.1 fonctionne ; remplacé par cette architecture |

## État d'avancement

Voir [ROADMAP.md](ROADMAP.md) pour le détail des jalons. Résumé rapide :

| Jalon | Tag | Statut |
|---|---|---|
| M0 — Bootstrap (Cabal, CI, hello-azeroth) | v0.1 | ⏳ À faire |
| M1 — Cœur métier pur (Money, DB, Knapsack, DP) | v0.2 | ⏳ À faire |
| M2 — EDSL/IR complet (3 backends) | v0.3 | ⏳ À faire |
| M3 — FFI WoW + async | v0.4 | ⏳ À faire |
| M4 — Backend Release + benchmarks | v0.5 | ⏳ À faire |
| M5 — Leveling planner | v0.6 | ⏳ À faire |
| M6 — Polish + distribution publique | v1.0 | ⏳ À faire |

## Licence

MIT — voir [LICENSE](LICENSE).
