# ADR 008 — Open-closed : registre de commandes slash généré par script

**Date** : 2026-06-12  
**Statut** : Décidé

## Contexte

L'add-on exposera une dizaine de commandes slash (`/cg quote`, `/cg scan`, `/cg level`…). Deux problèmes : (1) éviter un registre central modifié à chaque nouvelle commande (violation open-closed), et (2) générer le `help` automatiquement.

## Options évaluées

| Option | Sources | Forces | Faiblesses |
|---|---|---|---|
| **Template Haskell** (TH) pour découverte automatique | ChatGPT, GitHub Copilot | Zéro friction pour le développeur, aucun fichier généré | Compilation moins transparente, debugging TH difficile, magie |
| **Script de découverte + module généré** | Claude (Anthropic), consensus LLM | Transparent, debuggable, pas de magie | Un fichier généré à maintenir dans le build |
| **Registre central statique** | N/A (anti-pattern) | Simple à écrire | Viole open-closed : chaque nouvelle commande = modifier le registre |

## Décision

**Script de découverte + module généré** en v1 ; spike Template Haskell possible en M4 si la friction devient pénible.

À la phase build (avant `cabal build`) :
1. `tools/gen-registry.hs` parcourt `src/CraftGold/DSL/Commands/` et collecte toutes les instances exportées de `SlashCommand`.
2. Il génère `src/CraftGold/DSL/Generated/CommandRegistry.hs`.
3. Ce fichier est compilé normalement.

```haskell
-- généré automatiquement — ne pas éditer à la main
module CraftGold.DSL.Generated.CommandRegistry where
import CraftGold.DSL.Commands.Quote   (QuoteCommand(..))
import CraftGold.DSL.Commands.Scan    (ScanCommand(..))
import CraftGold.DSL.Commands.Level   (LevelCommand(..))

allCommands :: [AnySlashCommand]
allCommands = [AnyCmd QuoteCommand, AnyCmd ScanCommand, AnyCmd LevelCommand]
```

Ajouter une commande = créer `Commands/MaNouvelle.hs` + instance `SlashCommand`. Le registre est régénéré au prochain build. Aucun autre fichier modifié.

## Conséquences

- `tools/gen-registry.hs` est un script Haskell pur (runnable avec `runghc`).
- `src/CraftGold/DSL/Generated/` est gitignorée (artefact de build).
- La step CI `gen-registry` précède `cabal build`.
- Si le script devient une source de friction (multi-module, types complexes), on évalue TH à ce moment-là.
