# CraftGoldHS — Roadmap

> Statut : fondateur · Voir [docs/VISION.md](docs/VISION.md) pour le *pourquoi*, [ARCHITECTURE.md](ARCHITECTURE.md) pour le *comment*.

## Principe de versioning

**Un commit = une étape cohérente** (code + tests + docs en même temps).  
**Un tag = une version installable** : le zip attaché à la Release GitHub contient le Lua généré (tous backends), le .toc, et un snapshot des docs relatives à cette version.  
Le joueur n'a besoin d'aucun GHC. Il télécharge un zip, le dépose dans `Interface/AddOns/`, joue.

L'historique git *est* la roadmap vivante. Ce document décrit les jalons (groupes de commits) et leurs critères de sortie.

---

## M0 — Bootstrap (`v0.1`)

**Objectif** : le pipeline Haskell → Lua fonctionne de bout en bout sur un exemple trivial. La CI valide chaque push.

### Commits attendus

1. **Scaffold Cabal** : `CraftGoldHS.cabal`, `cabal.project`, `.ghcversion`, `src/` + `app/` + `test/` vides (avec stubs). Dépendances : `base`, `text`, `mtl`, `containers`, `language-lua`, `hspec`, `tasty-golden`.
2. **Core/Types** : `ItemID`, `Money`, `Qty`, `SkillLevel`, `SkillColor`, `CmdName` — newtype + phantom. Tests hspec basiques.
3. **IR/AST** : nœuds ANF minimaux (`ILit`, `IVar`, `ICall`, `ILet`, `IReturn`).
4. **Backend/Lua51/Debug** : émission Lua pour le sous-ensemble nécessaire à hello-azeroth.
5. **Hello-azeroth** : `app/Main.hs` génère `HelloAzeroth.lua` + `CraftGoldHS_Era.toc` via la nouvelle chaîne. Test golden sur le fichier généré.
6. **CI GitHub Actions** : build + hspec + golden + `luac5.1 -p`.
7. **scripts/deploy.sh** : symlink `Interface/AddOns/CraftGoldHS/`.

### Critères de sortie du jalon

- `cabal build` passe sans warning `-Wunused-imports`
- `cabal test` : tous verts
- `luac5.1 -p dist/Era/CraftGoldHS.lua` : exit 0
- L'add-on se charge en jeu Classic Era (Interface 11508), affiche le message dans le chat
- Tag `v0.1` créé, zip attaché à la Release GitHub

### Concepts Haskell introduits

Newtypes, State monad, Writer monad, `language-lua` AST, pretty-printer.

### Effort estimé : 3–5 jours

---

## M1 — Cœur métier pur (`v0.2`)

**Objectif** : toute la logique métier (Money, DB recettes, calculator, quote DP) est implémentée en Haskell pur, testée contre les oracles de CraftGold. Rien de visible en jeu — c'est le fondement des jalons suivants.

### Commits attendus

1. **Money** : formatage (or/argent/cuivre), arithmétique safe (pas d'overflow), parsing. Tests oracles vs CraftGold `src/Money.lua`.
2. **Data/RecipeDB** : script de conversion `tools/convert-db.hs` qui lit le `DB.lua` de CraftGold (1 383 recettes) et produit `Data/RecipeDB.hs` (module Haskell généré). Tests : même nombre de recettes, mêmes reagents.
3. **Algo/Knapsack** : covering knapsack 0/1 (stacks indivisibles). Oracles : les 19 tests Quote de CraftGold `02-done/11-quote-dp/`.
4. **Algo/Calculator** : min(buy, craft) récursif avec mémoïsation et gestion des cycles. Oracles : les 40 tests Calculator.
5. **Interp/TestM** : instance `CraftDSL TestM` complète — permet d'exécuter le code métier sans générer de Lua.
6. **DSL/Syntax** : classes `CraftDSL` + `AsyncDSL` minimales (juste ce que M1 utilise).

### Critères de sortie

- Aucune dépendance à `language-lua` dans `Algo/`, `Core/`, `Interp/TestM` — le cœur est pur.
- Les oracles CraftGold passent tous (même entrée → même résultat numérique).
- `cabal test --test-show-details=streaming` : zéro failure.
- Un binaire CLI `craftgold-calc` qui répond à `craftgold-calc quote 12359 23` (offline, sans WoW).

### Concepts Haskell introduits

Free monad (premiers pas), `Data.Map.Strict`, `Data.IntMap`, `StateT` + mémoïsation, QuickCheck property tests.

### Effort estimé : 8–12 jours

---

## M2 — EDSL/IR complet (`v0.3`)

**Objectif** : l'EDSL peut exprimer toute la logique dont l'add-on a besoin. Le backend Debug émet du Lua lisible et valide pour ces constructions.

### Commits attendus

1. **IR/AST** complet : `ITable`, `IIf`, `IFor`, `IForPairs`, `IMethod`, `IFun` (closures), `IMultiReturn`.
2. **IR/Passes/Rename** : α-renaming, noms frais garantis.
3. **IR/Passes/Validate** : vérifie les arities connues (WoW API : `GetItemInfo` retourne 17 valeurs, `QueryAuctionItems` prend 6 arguments).
4. **Backend/Lua51/Debug** complet : tous les nœuds IR → Lua lisible. Golden tests exhaustifs.
5. **DSL/Syntax** complet : `if_`, `for_`, `forPairs_`, `fun_`, `tableNew`, `tableGet`, `tableSet`, `multiReturn`.
6. **Expressions typées** : `EExp a` avec phantom, opérateurs `(.+.)`, `(.-.)`, `(*.)`, `(./.)`, comparaisons. Empêche de passer un `EExp Money` où on attend `EExp ItemID`.
7. **Backend/Lua51/Release** : state machine pour l'async (lowering de `Free AsyncF`).
8. **Backend/Lua51/Dist** : IR/Passes/DeadCode + minification.

### Critères de sortie

- Golden tests stables sur les 3 backends pour un programme de référence (scan HdV simulé).
- `luac5.1 -p` valide les 3 sorties.
- Un développeur peut écrire un programme EDSL Haskell arbitraire et obtenir du Lua cohérent.

### Concepts Haskell introduits

DataKinds, phantom types (sur les expressions), traversée d'AST avec `Data.Generics` ou pattern matching, `Either` pour les passes.

### Effort estimé : 10–15 jours

---

## M3 — FFI WoW + async (`v0.4`)

**Objectif** : le premier add-on *utile* en jeu. Les commandes `/cg quote`, `/cg detail`, `/cg listing` et `/cg scan` fonctionnent avec des données réelles HdV.

### Commits attendus

1. **Target/WoW/Era** : instance `ClassicEra` complète — mapping des fonctions WoW vers les appels DSL (`GetItemInfo`, `QueryAuctionItems`, `C_Container.*`, `GetTradeSkillInfo`…).
2. **Addon shell** : `CreateFrame`, `RegisterEvent("ADDON_LOADED")`, `SetScript("OnEvent"…)` — boilerplate généré automatiquement.
3. **SavedVariables** : lecture à `ADDON_LOADED`, écriture à `PLAYER_LOGOUT`. Type Haskell `SavedState` sérialisé/désérialisé.
4. **Commandes slash** : `DSL/Command.hs` + générateur de registre. Commandes `help`, `version`.
5. **DSL/Commands/Listing** : `/cg listing add|remove|list|clear`.
6. **DSL/Commands/Detail** : `/cg detail <itemId> [qty]`.
7. **DSL/Commands/Quote** : `/cg quote <itemId> <qty>` — appel au Knapsack avec prix HdV depuis SavedVariables.
8. **AsyncDSL + Scan** : free monad → backend Debug (coroutines) → `/cg scan <itemId>`.
9. **Harnais de test in-game** : module Lua de test généré qui écrit pass/fail dans SavedVariables ; script `tools/read-test-results.sh` qui lit le fichier post-`/reload`.

### Critères de sortie

- `/cg quote 12359 23` retourne le même résultat qu'en CraftGold.
- `/cg scan 12359` scanne l'HdV et peuple les listings en mémoire.
- `/cg detail 12359` affiche l'arbre buy vs craft.
- Harnais in-game : 0 failure.
- Tag `v0.4` : zip contenant le backend Debug uniquement (le backend Release n'est pas encore là).

### Concepts Haskell introduits

Free monad complète, `Cont`, coroutines Lua (du point de vue du codegen), FFI mapping WoW.

### Effort estimé : 15–20 jours

---

## M4 — Backend Release + benchmarks (`v0.5`)

**Objectif** : l'add-on est assez rapide pour être utilisé en jeu sans inconfort. Les performances sont mesurées et publiées.

### Commits attendus

1. **Backend/Lua51/Release** finalisé : state machine pour tout le code async de M3.
2. **Backend/Lua51/Dist** finalisé : minification + bundle.
3. **Interp/BenchM** : instance `BenchM` qui instrumente les passes IR (temps de compilation, taille de sortie).
4. **Benchmarks in-game** : module Lua généré avec `debugprofilestart()` / `debugprofilestop()` autour des chemins chauds (quote, scan step, analyze). Export dans SavedVariables.
5. **Seuils de performance** documentés dans `docs/performance.md` : pas de freeze perceptible (< 16 ms par frame), pas de `script ran too long`.
6. **Comparaison taille** : Debug vs Release vs Dist en octets — tableau dans les Release Notes du tag.

### Critères de sortie

- Le backend Release produit un add-on fonctionnellement équivalent au Debug (même résultats sur oracle).
- Benchmarks in-game publiés dans la Release `v0.5`.
- `luac5.1 -p` valide les 3 sorties.

### Effort estimé : 8–12 jours

---

## M5 — Leveling planner (`v0.6`)

**Objectif** : la killer feature. `/cg level engineering 300` produit un plan chiffré sur prix HdV réels.

### Commits attendus

1. **Data/SkillProb** : probabilités de skill-up par recette et couleur — pipeline 3 niveaux (données sourcées → heuristiques → calibrage). Module généré.
2. **Algo/DP** : DP backward sur le graphe skill (état = niveau de skill, action = recette, coût = espérance). Résout Engineering 1→300 en < 1 s hors jeu.
3. **Algo/Beam** : beam search comme alternative (utile si l'espace d'états grossit avec les cooldowns).
4. **Typeclass Solver** complète : `DP` et `Beam` implémentent `Solver LevelingInput LevelingPlan`.
5. **DSL/Commands/Level** : `/cg level <profession> <target>` — lance le DP hors jeu via CLI, embarque le résultat dans l'add-on via module généré, l'affiche en jeu.
6. **DSL/Commands/ShopList** : `/cg shoplist` — expansion BOM du plan de leveling + cotation knapsack.
7. **Cooldowns** : modélisation dans le plan (recette avec cooldown → contrainte temporelle dans le DP).

### Critères de sortie

- Un plan Engineering 1→300 est produit et jugé crédible par un joueur qui connaît le métier.
- Un plan Cooking 1→300 idem.
- Le coût du plan change quand les prix HdV changent (recalcul sur scan frais).
- Tests : le plan optimal ne dépasse pas le coût d'une stratégie naïve (orange-only).

### Concepts Haskell introduits

Programmation dynamique en Haskell (`Data.Array`), graphes (`Data.Graph`), génération de code à partir de données structurées (module généré à partir du plan).

### Effort estimé : 15–25 jours

---

## M6 — Polish et distribution (`v1.0`)

**Objectif** : l'add-on est utilisable par un joueur lambda qui n'a jamais entendu parler de Haskell.

### Commits attendus

1. **Profit Window** : fenêtre UI (CreateFrame + ScrollFrame) affichant le top 10 des crafts rentables avec détail au clic — parité avec la capsule 17 prévue de CraftGold.
2. **Analyze complet** : `/cg analyze [N]` — top N crafts, classement par profit net.
3. **Full scan HdV** : `/cg fullscan` — scan de 60 000+ items par batches de 250.
4. **Documentation joueur** : `docs/player-guide.md` — installation, premières commandes, FAQ.
5. **GitHub Releases automatisées** : workflow Actions qui crée le zip et la Release à chaque push de tag.
6. **Nettoyage** : suppression du code mort, harmonisation des messages, conformité luacheck zéro-warning.

### Critères de sortie

- Un joueur sans GHC installe l'add-on depuis un zip GitHub en < 2 minutes.
- Toutes les commandes de CraftGold v0 sont reproduites et donnent les mêmes résultats sur les mêmes données.
- La Profit Window s'affiche sans erreur Lua.
- `v1.0` est le premier tag public annoncé.

### Effort estimé : 10–15 jours

---

## Récapitulatif

| Jalon | Tag | Ce que le joueur peut faire | Effort estimé |
|---|---|---|---|
| M0 — Bootstrap | v0.1 | Charger l'add-on, voir le hello | 3–5 j |
| M1 — Cœur pur | v0.2 | CLI offline : `craftgold-calc quote` | 8–12 j |
| M2 — EDSL/IR | v0.3 | EDSL complet, 3 backends stables | 10–15 j |
| M3 — FFI WoW | v0.4 | `/cg quote`, `/cg scan`, `/cg detail` en jeu | 15–20 j |
| M4 — Release | v0.5 | Add-on rapide + benchmarks publiés | 8–12 j |
| M5 — Leveling | v0.6 | `/cg level engineering 300` | 15–25 j |
| M6 — Polish | v1.0 | Distribution publique, UI, documentation | 10–15 j |
| **Total** | | | **69–104 j** |

Hypothèse : une personne à mi-temps (~4 h/jour), avec Pi comme agent collaboratif. Les jalons M0–M2 sont les plus incertains (nouveau territoire technique) ; M3–M6 bénéficient des algorithmes et de la connaissance WoW validés dans CraftGold.

## Points ouverts

Ces points seront tranchés par spike (prototype jetable) pendant les jalons concernés, pas par décision upfront :

- **TH vs script pour le registre de commandes** (prévu M3) : commencer avec le script, évaluer si la friction justifie Template Haskell.
- **Détail du lowering state machine** pour les cas imbriqués (WaitEvent dans un for) : prototype pendant M2.
- **Sources de probabilités de skill-up** : à valider pendant M5 (wago.tools DB2 vs heuristiques).
- **Portabilité Retail** : pas de date, sera une issue GitHub ouverte après v1.0.
