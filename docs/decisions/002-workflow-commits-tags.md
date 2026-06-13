# ADR 002 — Workflow : commits atomiques et tags de version

**Date** : 2026-06-12  
**Statut** : Décidé

## Contexte

CraftGold utilisait un système de capsules (répertoires `00-todo/01-wip/02-done`) pour structurer la progression. Chaque capsule avait son propre README pédagogique, et le déplacement de répertoire (`git mv`) marquait la progression. Ce système a bien servi son objectif pédagogique mais introduisait du bruit dans l'historique git.

## Options évaluées

| Option | Forces | Faiblesses |
|---|---|---|
| **Système de capsules** (hérité de CraftGold) | Très lisible visuellement (état = filesystem), connu | `git mv` systématique, répertoires flottants, couplage fort entre structure et avancement |
| **Commits atomiques + tags** | Historique git = source de vérité de l'avancement, tags = versions installables en un clic, logs propres | Moins visuel sans `git log` ou interface graphique |
| **Issues GitHub** | Kanban intégré à GitHub | Dépend d'une connexion et d'un compte, découplé du code |

## Décision

**Commits atomiques + tags git** : un commit = une étape cohérente, un tag = une version installable.

Chaque tag `vX.Y` déclenche un workflow CI qui attache les zips de build (Lua généré + .toc) à une Release GitHub. Un joueur sans GHC peut installer n'importe quelle version taguée.

Les capsules comme concept organisationnel sont abandonnées. La progression se lit dans `git log --oneline` et dans `ROADMAP.md` (section "Récapitulatif" avec les critères de sortie de chaque jalon).

## Conséquences

- `ROADMAP.md` est le seul document d'avancement — il doit être maintenu à jour.
- Pas de répertoires `00-todo/01-wip/02-done`.
- La discipline de commit (un commit = cohérent) est plus exigeante — voir `AGENTS.md`.
- Les branches `spike/` permettent l'expérimentation sans polluer `main`.
