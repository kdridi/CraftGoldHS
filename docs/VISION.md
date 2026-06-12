# CraftGoldHS — Vision produit

> Statut : fondateur · Rédigé le 2026-06-12 · Voir [ARCHITECTURE.md](../ARCHITECTURE.md) pour le *comment*, [ROADMAP.md](../ROADMAP.md) pour le *quand*.

## Le produit en une phrase

CraftGoldHS est un add-on World of Warcraft Classic Era qui répond à deux questions que tout artisan se pose : **« quels crafts me rapportent de l'or ? »** et **« combien me coûte de monter ce métier, au minimum ? »** — écrit en Haskell via un EDSL compilé vers Lua 5.1.

## Pourquoi ce projet existe

Le projet poursuit deux ambitions imbriquées :

1. **Produit** : un assistant économique d'artisanat complet pour Classic Era, successeur fonctionnel de [CraftGold](https://github.com/kdridi/CraftGold) (la version Lua pédagogique, 16 capsules, 166 tests).
2. **Démonstration technique** : prouver qu'un add-on de jeu peut être développé comme un compilateur — code métier en Haskell typé, testé en pur, compilé vers du Lua dont la forme s'adapte au contexte (debug lisible, release compact, distribution minifiée). À notre connaissance, personne n'a appliqué le modèle EDSL stagé (Feldspar/Ivory) au développement d'add-ons de jeu vidéo.

La vision produit ci-dessous ne parle que de l'ambition 1. L'ambition 2 est traitée dans ARCHITECTURE.md.

## Objectif A — Gagner de l'or en craftant

Identifier les crafts rentables : acheter les composants à l'Hôtel des Ventes, fabriquer, revendre avec profit.

**Ce que l'add-on doit savoir faire :**

- **Scanner l'HdV** (item ciblé ou full scan) et constituer un instantané des prix réels — pas des moyennes théoriques.
- **Coter un achat exactement.** En Classic Era les stacks sont indivisibles : acheter 23 unités quand l'HdV propose des stacks de 5, 10 et 20 est un problème de *covering knapsack 0/1*, pas une multiplication prix unitaire × quantité. L'algorithme est validé dans CraftGold (`docs/imported/quote-dp.md`).
- **Décider buy vs craft récursivement** : pour chaque composant, comparer le prix HdV au coût de fabrication (qui dépend lui-même de ses composants), avec mémoïsation et gestion des surplus (on craft par lots, les restes ont une valeur).
- **Calculer le profit net** : prix de revente estimé − coût des composants − commission HdV (5 %), et classer les recettes par rentabilité.
- **Produire une liste de courses** : expansion de la nomenclature (bill of materials) agrégée, prête à exécuter à l'HdV.

**Référence de parité** : tout ce que fait CraftGold v0 (`/cg quote`, `/cg analyze`, `/cg scan`, `/cg fullscan`, `/cg shoplist`, `/cg listing`, `/cg detail`) doit exister dans CraftGoldHS à terme — c'est le plancher, pas le plafond.

## Objectif B — Monter chaque métier au moindre coût

Calculer le chemin optimal pour monter une profession de 1 à N. C'est la partie que CraftGold n'a jamais atteinte (capsules 18–21 restées en todo) ; c'est le territoire nouveau de CraftGoldHS.

**Le problème à résoudre :**

- Chaque recette a une plage de skill-up : **orange** (100 %), **jaune** (< 100 %), **verte** (< jaune), **grise** (0 %). Le coût d'un point de skill est donc une *espérance*, pas une constante.
- Le coût des composants vient de l'objectif A (cotation knapsack sur prix HdV réels).
- Les recettes elles-mêmes coûtent : apprentissage au trainer, achat HdV, drop.
- Certains crafts ont des **cooldowns** (24 h+) qui transforment le plan en planning.
- Les **spécialisations** (Gobelin vs Gnomish en Engineering) ouvrent/ferment des branches.

**Ce que l'add-on doit produire** : un plan de leveling chiffré (« de 1 à 300 pour ~X po : craft A de 1 à 35, puis B de 35 à 70… »), recalculable quand les prix bougent, avec la liste de courses correspondante.

**Sources des probabilités de skill-up** : pipeline à trois niveaux — données fiables si disponibles (datamining), sinon heuristiques par couleur, affinées à terme par calibrage empirique. Détail dans ARCHITECTURE.md et l'ADR dédié.

## Périmètre initial

| Dimension | v1 | Extension prévue |
|---|---|---|
| Version WoW | **Classic Era** (Lua 5.1, Interface 11508) | Classic/Cataclysm, Retail — l'architecture le prévoit dès le départ |
| Professions | **Engineering** et **Cooking** | Toutes (la DB de CraftGold couvre déjà 8 professions, 1 383 recettes) |
| Interface | Commandes slash (`/cg …`) | Fenêtre UI (profit window) en fin de roadmap |

Engineering et Cooking ne sont pas un choix au hasard : Engineering est le métier le plus riche en structure (spécialisations, composants intermédiaires profonds), Cooking le plus simple (peu de recettes, composants souvent farmés) — ensemble ils bornent l'espace du problème.

## L'expérience joueur, version par version

Chaque tag git est une version installable (zip = Lua généré + .toc). Ce que le joueur gagne à chaque palier :

| Version | Le joueur peut… |
|---|---|
| v0.1 | Installer l'add-on, voir qu'il se charge (hello + `/cg version`). Le pipeline Haskell→Lua tourne. |
| v0.2 | Rien de plus en jeu — mais le cœur métier (Money, DB recettes, calculator, quote DP) est calculable hors jeu et prouvé contre les résultats de CraftGold. |
| v0.3 | Utiliser `/cg` avec de vraies commandes sur données manuelles (`/cg quote`, `/cg detail`, `/cg listing`). |
| v0.4 | Scanner l'HdV et obtenir des cotations sur prix réels (`/cg scan`, `/cg analyze`). Parité fonctionnelle CraftGold en vue. |
| v0.5 | Même chose, plus vite : build release (state machine, minifié), benchmarks publiés. |
| v0.6 | **Demander un plan de leveling** (`/cg level <profession> <cible>`) — la killer feature. |
| v1.0 | Fenêtre UI, distribution publique (GitHub Releases), documentation joueur. |

## Non-objectifs (v1)

- **Pas de Retail ni Classic progressif** avant que le cœur Era soit stable — l'abstraction multi-version est posée, pas remplie.
- **Pas d'automatisation d'actions protégées** : l'add-on calcule et recommande, le joueur clique. On reste strictement dans les règles Blizzard (pas d'achat automatique, pas de bypass du hardware event).
- **Pas d'UI riche avant les données** : leçon du pivot Session 7 de CraftGold (« données d'abord, interface ensuite »). La fenêtre arrive en dernier.
- **Pas de dépendance à des services externes** en jeu : l'add-on fonctionne avec ses scans locaux. Les données externes (recettes, probabilités) sont compilées dans l'add-on au build.

## Critères de succès

1. **Parité CraftGold** : les commandes de CraftGold v0 reproduites, avec les mêmes résultats sur les mêmes données (oracles : ses 166 tests busted).
2. **Le leveling planner existe** : un plan 1→300 pour Engineering et Cooking, chiffré sur prix réels, jugé crédible par un joueur qui connaît le métier.
3. **Le pipeline tient sa promesse** : un seul code Haskell, trois sorties Lua (debug/release/dist) toutes fonctionnelles en jeu.
4. **Budget CPU respecté** : aucun freeze perceptible en jeu, aucun « script ran too long » (les calculs lourds sont time-slicés ou précalculés).
5. **Installable par un joueur lambda** : télécharger un zip d'une Release GitHub, le déposer dans `Interface/AddOns/`, jouer. Aucun GHC requis.
