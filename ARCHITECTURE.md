# CraftGoldHS — Architecture technique

> Statut : fondateur · Voir [docs/VISION.md](docs/VISION.md) pour le *quoi*, [ROADMAP.md](ROADMAP.md) pour le *quand*, [docs/decisions/](docs/decisions/) pour les ADRs détaillés.

## Vue d'ensemble

CraftGoldHS est un **compilateur** autant qu'un add-on. Le code source du développeur est du Haskell idiomatique (do-notation, types phantom, pattern matching exhaustif). Ce code ne change jamais selon la cible. Un pipeline de compilation le transforme en Lua 5.1 dont la forme varie selon le contexte de déploiement.

```
Haskell (tagless final)
        │
        ▼ réification (CraftDSL → Free monad IR)
     IR ANF
        │
        ├── Passes (renommage, validation, dead-code)
        │
        ├─► Backend Debug   → Lua lisible, coroutines, assertions runtime
        ├─► Backend Release → Lua state-machine compact
        └─► Backend Dist    → Lua minifié + bundle
              │
              ▼
        .lua + .toc
              │
              ▼
    Interface/AddOns/CraftGoldHS/   (symlink ou zip)
```

Le code Haskell du développeur décrit le *quoi* (comportement métier). Les backends décident du *comment* (représentation Lua). On peut ajouter un backend sans toucher une ligne du code métier.

## Carte des modules

```
src/
└── CraftGold/
    ├── Core/
    │   └── Types.hs          -- phantom types fondamentaux
    ├── DSL/
    │   ├── Syntax.hs         -- classes tagless final (CraftDSL, AsyncDSL…)
    │   └── Command.hs        -- déclaration de commandes slash
    ├── IR/
    │   ├── AST.hs            -- nœuds ANF (Let, App, If, Table, Event…)
    │   ├── Passes/
    │   │   ├── Rename.hs     -- génération de noms frais (α-renaming)
    │   │   ├── Validate.hs   -- vérifications sémantiques (types, arity)
    │   │   └── DeadCode.hs   -- élimination du code mort (phase Dist)
    │   └── Lower.hs          -- fonctions de lowering partagées
    ├── Backend/
    │   └── Lua51/
    │       ├── Debug.hs      -- émission Lua lisible avec coroutines
    │       ├── Release.hs    -- émission Lua state-machine
    │       └── Dist.hs       -- minification + bundle en un fichier
    ├── Target/
    │   └── WoW/
    │       ├── API.hs        -- class WoWVersion v + fonctions communes
    │       └── Era.hs        -- instance ClassicEra (Lua 5.1, Interface 11508)
    ├── Algo/
    │   ├── Solver.hs         -- typeclass Solver (interface commune)
    │   ├── Knapsack.hs       -- covering knapsack 0/1 (achat de stacks)
    │   ├── Calculator.hs     -- min(buy, craft) récursif avec mémo
    │   ├── DP.hs             -- programmation dynamique backward (leveling)
    │   └── Beam.hs           -- beam search (phase M5)
    ├── Interp/
    │   ├── TestM.hs          -- instance TestM (pur, pour hspec/QuickCheck)
    │   └── BenchM.hs         -- instance BenchM (instrumentation)
    └── Data/
        ├── RecipeDB.hs       -- DB de 1 383 recettes (module généré)
        └── SkillProb.hs      -- probabilités de skill-up par couleur/recette
```

```
app/
└── Main.hs                   -- CLI codegen : --flavor era|retail --backend debug|release|dist
test/
├── Spec.hs                   -- entrée hspec
├── Core/                     -- tests des types et newtypes
├── Algo/                     -- tests des algorithmes (avec oracles CraftGold)
├── IR/                       -- tests des passes IR
└── Golden/                   -- golden tests sur le Lua émis
```

## Axe 1 — L'EDSL tagless final

### Pourquoi tagless final

Le tagless final (Carette, Kiselyov & Shan 2009) représente le programme comme une famille de classes de types paramétrées par un interpréteur `m`. Le même code source peut être évalué par `TestM` (retourne une valeur Haskell pure, pour les tests), `LuaGen` (retourne de l'IR ANF, pour la compilation), ou `BenchM` (instrumente et mesure). Aucune réification explicite, extensible par ajout d'une classe.

```haskell
-- DSL/Syntax.hs
class Monad m => CraftDSL m where
  printMsg   :: Text -> m ()
  getItemInfo :: ItemID -> m (Maybe ItemInfo)
  registerCmd :: CmdName -> (Args -> m ()) -> m ()

class CraftDSL m => AsyncDSL m where
  queryAuctions :: ItemID -> m AuctionSnapshot
  waitEvent     :: EventName -> m ()
```

```haskell
-- Interp/TestM.hs
newtype TestM a = TestM (StateT TestEnv (Writer [LogEntry]) a)

instance CraftDSL TestM where
  printMsg msg  = tell [LogPrint msg]
  getItemInfo i = gets (M.lookup i . teItems)
  registerCmd _ _ = pure ()
```

```haskell
-- Backend/Lua51/Debug.hs (réification en IR puis Lua)
newtype LuaGen a = LuaGen (WriterT [IRNode] (State GenState) a)

instance CraftDSL LuaGen where
  printMsg msg = emitCall "print" [strLit msg]
  ...
```

### IR ANF (A-Normal Form)

L'IR est une représentation intermédiaire en A-Normal Form : toute valeur intermédiaire est liée à un nom local avant usage. Cela simplifie les passes (chaque nœud a au plus un effet) et génère du Lua plus lisible.

```haskell
-- IR/AST.hs
data IRExpr
  = ILit  Literal
  | IVar  Name
  | ICall Name [IRExpr]          -- appel de fonction
  | IMethod IRExpr Name [IRExpr] -- appel de méthode (f:m(...))
  | ITable [(IRKey, IRExpr)]     -- table Lua

data IRStmt
  = ILet   Name IRExpr           -- local x = expr
  | IAssign LValue IRExpr        -- x = expr
  | IIf    IRExpr [IRStmt] [IRStmt]
  | IFor   Name IRExpr IRExpr [IRStmt]
  | IReturn [IRExpr]
  | IEmit  IRStmt                -- échappement (code Lua brut, dernier recours)

data IRNode = IRFun Name [Name] [IRStmt]   -- function f(a, b) ... end
```

### Passes IR

Les passes traversent l'IR et le transforment. Chaque passe est une fonction pure `[IRNode] -> Either PassError [IRNode]`.

| Passe | Phase | Effet |
|---|---|---|
| `Rename` | toutes | Génère des noms frais garantis uniques (`_cg0`, `_cg1`…) |
| `Validate` | Debug, Release | Vérifie les appels WoW (arity, types attendus) |
| `DeadCode` | Dist | Supprime les nœuds jamais référencés |
| `Minify` | Dist | Renomme en `a`, `b`, `c`…, supprime commentaires |

### Backends Lua51

Les trois backends prennent le même IR et produisent du Lua différent :

**Debug** — Lua lisible, commentaires source, coroutines pour l'async, assertions runtime, noms préservés.

```lua
-- [CraftGoldHS] queryAuctions: itemId=12359
local _scan_co = coroutine.create(function()
  QueryAuctionItems("", 0, 0, false, false, false)
  coroutine.yield()  -- attend AUCTION_ITEM_LIST_UPDATE
  -- ... traitement
end)
```

**Release** — State machine compacte, aucun commentaire, aucune assertion, noms courts.

```lua
local _st = 0
local function _tick()
  if _st == 0 then
    QueryAuctionItems("", 0, 0, false, false, false)
    _st = 1
  elseif _st == 1 and _lastEvt == "AUCTION_ITEM_LIST_UPDATE" then
    _st = 2
    -- ...
  end
end
```

**Dist** — Tout minifié, un seul fichier, noms à une lettre.

## Axe 2 — Portabilité multi-version

### Décision : Era-first, abstraction posée dès v0.1

L'abstraction multi-version est posée dans le code dès le départ (pas de retro-fit douloureux), mais une seule instance est implémentée : `ClassicEra`. Les autres instances viennent une fois le cœur stable.

```haskell
-- Target/WoW/API.hs
class WoWVersion v where
  interfaceNumber  :: proxy v -> Int
  canBuyFractional :: proxy v -> Bool
  auctionAPI       :: proxy v -> AuctionAPIFlavour
  tradeskillAPI    :: proxy v -> TradeSkillAPIFlavour
  auctionFee       :: proxy v -> Money -> Money    -- commission HdV

-- Target/WoW/Era.hs
data ClassicEra
instance WoWVersion ClassicEra where
  interfaceNumber  _ = 11508
  canBuyFractional _ = False      -- stacks indivisibles → covering knapsack
  auctionAPI       _ = QueryAuctionItemsAPI
  tradeskillAPI    _ = GetTradeSkillInfoAPI
  auctionFee       _ gold = gold `div` 20  -- 5%
```

Les `.toc` sont générés pour chaque version activée au build :

```
dist/
  ClassicEra/CraftGoldHS.toc     # ## Interface: 11508
  Retail/CraftGoldHS.toc         # ## Interface: 110002  (futur)
```

## Axe 3 — Représentation des données

| Type Haskell | Lua (Debug) | Lua (Release/Dist) | Notes |
|---|---|---|---|
| `ItemID` (newtype Int) | `number` | `number` | Phantom type — sécurité compile-time seulement |
| `Money` (newtype Int64, copper) | `number` | `number` | Toujours en copper, format or/argent/cuivre à l'affichage |
| `Qty` (newtype Int) | `number` | `number` | |
| `SkillLevel` (newtype Int) | `number` | `number` | |
| `SkillColor` | `"orange"` / `"yellow"` / `"green"` / `"gray"` | `3` / `2` / `1` / `0` | Strings en debug = lisible, ints en release = rapide |
| `Maybe a` (non imbriqué) | `nil` | `nil` | Cas dominant : `GetItemInfo` retourne nil si item inconnu |
| `Maybe (Maybe a)` | `{tag=1, val=x}` / `{tag=0}` | `{1,x}` / `{0}` | Tagged union pour éviter l'ambiguïté nil/nil |
| `Either e a` | `{ok=true, val=x}` | `{true,x}` | Erreurs structurées, pas de `error()` |
| Record Haskell | Table nommée `{id=42, name="…"}` | Table positionnelle `{42,"…"}` | Lisibilité debug, compacité release |
| `[a]` (liste) | Table 1-based Lua | Table 1-based | Paradigme Lua standard |
| `Map k v` | Table hash Lua | Table hash | `Data.Map` côté Haskell, table associative côté Lua |
| Multiretours WoW (`GetItemInfo` × 17) | Type produit `ItemInfo` | idem | Toujours destructuré immédiatement en IR |

### Types phantom

```haskell
-- Core/Types.hs
newtype ItemID    = ItemID    Int    deriving (Eq, Ord, Show)
newtype Money     = Money     Int64  deriving (Eq, Ord, Show, Num)
newtype Qty       = Qty       Int    deriving (Eq, Ord, Show, Num)
newtype SkillLevel = SkillLevel Int  deriving (Eq, Ord, Show, Num)
newtype CmdName   = CmdName   Text   deriving (Eq, Ord, Show)

data SkillColor = Orange | Yellow | Green | Gray
  deriving (Eq, Ord, Show, Enum, Bounded)
```

Le compilateur Haskell empêche de confondre `ItemID 42` et `Money 42` — ces types disparaissent en Lua (ils deviennent des scalaires), mais les bugs sont détectés à la compilation.

## Axe 4 — Async et événements

### Le problème

L'API WoW est fondamentalement événementielle. `QueryAuctionItems` déclenche un scan asynchrone ; le résultat arrive via `AUCTION_ITEM_LIST_UPDATE`. On ne peut pas bloquer (pas de threads en Lua WoW), et les scripts longs sont tués.

### La solution : free monad réifiée + lowering différencié par backend

Le code Haskell décrit l'enchaînement de manière séquentielle, avec une free monad :

```haskell
-- DSL/Syntax.hs
data AsyncF next
  = QueryAuctions ItemID (AuctionSnapshot -> next)
  | WaitEvent     EventName (EventPayload -> next)
  | YieldFrame    (() -> next)
  | Pure          next
  deriving Functor

type ActionM = Free AsyncF

-- Utilisation (code métier, identique quelle que soit la cible)
scanAndAnalyze :: ItemID -> ActionM [ProfitResult]
scanAndAnalyze itemId = do
  snapshot <- queryAuctions itemId
  let results = analyze snapshot
  pure results
```

Ce code ne change jamais. Le backend décide comment le lowerer :

- **Debug** → coroutines Lua (un `coroutine.yield` par `WaitEvent`)
- **Release** → state machine explicite (un entier de phase par continuation)
- **Dist** → state machine + noms à une lettre

Cela satisfait la demande exacte : « un seul code Haskell, trois sorties Lua dont la forme s'adapte ».

## Axe 5 — Système de commandes slash

### Principe open-closed

Ajouter une commande = ajouter un module `DSL/Commands/XXX.hs` + une instance `SlashCommand`. Pas de registre central modifié à la main.

```haskell
-- DSL/Command.hs
class SlashCommand cmd where
  commandName   :: cmd -> Text
  commandSyntax :: cmd -> Text
  commandHelp   :: cmd -> Text
  commandAction :: cmd -> Args -> m ()

-- DSL/Commands/Quote.hs
data QuoteCommand = QuoteCommand
instance SlashCommand QuoteCommand where
  commandName   _ = "quote"
  commandSyntax _ = "/cg quote <itemId> <qty>"
  commandHelp   _ = "Cote le coût d'achat exact (covering knapsack)"
  commandAction _ args = runQuote args
```

Le registre central est **généré au build** par un script Haskell qui découvre toutes les instances exportées — pas de Template Haskell en v1 (moins de magie, compilation plus transparente), un spike TH est prévu si la friction devient pénible.

## Axe 6 — Algorithmes

### Interface commune

```haskell
-- Algo/Solver.hs
class Solver s input output where
  solve :: s -> input -> output
```

Chaque algorithme est un module indépendant. Ajouter un algorithme = ajouter un fichier, pas modifier un `case`.

### Algorithmes retenus et leur rôle

| Module | Algorithme | Rôle | Phase |
|---|---|---|---|
| `Knapsack.hs` | Covering knapsack 0/1 | Coût exact d'achat de stacks indivisibles | M1 |
| `Calculator.hs` | Récursion min(buy,craft) avec mémo | Décision buy vs craft par item | M1 |
| `DP.hs` | DP backward (skill → recettes → coût) | Leveling planner optimal | M5 |
| `Beam.hs` | Beam search | Alternative DP si l'espace grossit | M5 |

Les algorithmes lourds (DP, MCTS) tournent **hors jeu en Haskell pur** pour le précalcul ; seuls les résultats sont embarqués dans l'add-on. Le time-slicing via `OnUpdate` est réservé aux algos qui *doivent* tourner en jeu (scanner HdV).

**Ce qui ne sera pas implémenté en v1** : ILP (trop lourd même hors jeu), MCTS in-game (budget CPU insuffisant), algorithmes génétiques (expérimental, phase M5+ optionnelle).

### Sources de données — probabilités de skill-up

Pipeline à trois niveaux (ordre de préférence) :

1. **Données fiables** : DB2/CASC dataminé (wago.tools), ou tables vérifiées par la communauté.
2. **Heuristiques par couleur** : orange = 1.0, jaune ≈ 0.65, vert ≈ 0.30, gris = 0.0 (consensus des LLM, aligné avec les simulateurs existants).
3. **Calibrage empirique** : opt-in dans l'add-on — log des skill-ups, export en SavedVariables, agrégation communautaire. Ambition de long terme.

La DB de recettes de CraftGold (1 383 recettes, 8 professions, `02-done/16-profit-analyzer-v2/src/DB.lua`) est la source primaire ; elle sera convertie en module Haskell généré `Data/RecipeDB.hs`.

## Axe 7 — Gestion des erreurs

```haskell
-- Haskell
lookupRecipe :: ItemID -> Either RecipeError Recipe
lookupRecipe itemId =
  maybe (Left $ RecipeNotFound itemId) Right $
    M.lookup itemId recipeDB
```

Le Lua généré n'utilise **jamais** `error()` pour les erreurs utilisateur. La convention est `return nil, "ErrCode"` — compatible avec le style idiomatique WoW et testable sans pcall.

```lua
-- Généré (debug)
local function CG_lookup_recipe(itemId)
  local recipe = CG_DB[itemId]
  if recipe == nil then
    return nil, "RecipeNotFound"
  end
  return recipe, nil
end
```

## Axe 8 — Tests (4 anneaux)

| Anneau | Outil | Ce qu'il vérifie | Phase |
|---|---|---|---|
| 1 — Pur Haskell | hspec + QuickCheck | Logique métier via `TestM` | Chaque commit |
| 2 — Golden | tasty-golden | Stabilité de l'IR et du Lua émis (le texte ne régresse pas) | Chaque commit |
| 3 — Syntaxe | `luac5.1 -p` + luacheck | Le Lua généré est syntaxiquement valide et conforme Lua 5.1 | CI |
| 4 — In-game | SavedVariables + script de lecture | L'add-on s'exécute en jeu sans erreur | Avant chaque tag |

**Oracles** : les résultats du Quote DP de CraftGold (76 tests busted, `02-done/11-quote-dp/`) et du Calculator (40 tests) servent de valeurs de référence pour les golden tests de CraftGoldHS. Même entrée → même sortie numérique garantit la parité.

## Axe 9 — Build et CI

### Build local (Cabal + GHCup)

```
cabal run craftgold-gen -- --flavor era --backend debug --out dist/Era/
```

Produit : `dist/Era/CraftGoldHS.lua` + `dist/Era/CraftGoldHS.toc`.

Un script `scripts/deploy.sh` crée le symlink `Interface/AddOns/CraftGoldHS/ → dist/Era/` pour le développement local. Relance automatique possible via `watchexec cabal build`.

### CI GitHub Actions

```yaml
jobs:
  build:
    strategy:
      matrix:
        flavor: [era]          # retail ajouté quand l'instance existe
        backend: [debug, release, dist]
    steps:
      - uses: haskell-actions/setup@v2
        with: { ghc-version: '9.10.x', cabal-version: 'latest' }
      - run: cabal build
      - run: cabal test
      - run: cabal run craftgold-gen -- --flavor ${{ matrix.flavor }} --backend ${{ matrix.backend }}
      - run: luac5.1 -p dist/${{ matrix.flavor }}/CraftGoldHS.lua
```

Artefacts uploadés : les 3 zips par flavor, attachés en Release lors d'un push de tag.

## Axe 10 — Logging et debugging

Deux niveaux distincts :

**Codegen (Haskell)** : logs de compilation sur stderr (`Data.Map` d'alertes par passe) — visible au développeur, pas au joueur.

**Runtime (Lua)** :
- Mode debug : assertions inline, `print()` vers le chat WoW.
- Mode release : silencieux sauf erreur.
- Mode debug : capture dans `SavedVariables` via buffer circulaire de 500 entrées (pattern hérité de CraftGold capsule 03).

## Conventions de nommage

| Élément | Convention | Exemple |
|---|---|---|
| Module Haskell | `CraftGold.<Domaine>.<Sujet>` | `CraftGold.Algo.Knapsack` |
| Fonction Haskell exportée | `camelCase`, verbe | `solveKnapsack`, `queryAuctions` |
| Fonction Lua générée | `CG_snake_case` | `CG_solve_knapsack` |
| Variable locale Lua (IR) | `_cg<N>` (debug), `_<N>` (dist) | `_cg0`, `_3` |
| Phantom types | PascalCase, sans préfixe | `ItemID`, `Money`, `SkillLevel` |
| Fichier `.toc` | `CraftGoldHS_<Version>.toc` | `CraftGoldHS_Era.toc` |
| Tag git / Release | `v<major>.<minor>` | `v0.4`, `v1.0` |
