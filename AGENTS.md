# CraftGoldHS — Workflow agent (AGENTS.md)

> Ce fichier est lu par Pi (badlogic/pi-mono) au démarrage de chaque session. Il décrit les conventions, le cycle de travail, et les règles à respecter pour collaborer efficacement sur ce projet.

## Qui travaille ici

**Karim** : décide des priorités, arbitre les choix techniques, valide en jeu, lit et corrige chaque commit.  
**L'agent** (Pi) : propose l'implémentation, écrit le code, les tests, et met à jour la documentation associée au même commit.

Chaque concept Haskell nouveau dans un commit doit être expliqué dans un fichier `docs/concepts/<concept>.md`. L'agent prend l'initiative de le créer.

## Conventions linguistiques

| Contexte | Langue |
|---|---|
| Code source Haskell (identifiants, commentaires inline) | **Anglais** |
| Fichiers Lua générés (identifiants, commentaires de debug) | **Anglais** |
| Messages Git (subject + body) | **Anglais** |
| Noms de fichiers, répertoires | **Anglais** |
| Documentation (`docs/`, `ARCHITECTURE.md`, `ROADMAP.md`, ce fichier) | **Français** |
| Discussions entre Karim et l'agent | **Français** |

## Discipline de commit

**Un commit = une étape cohérente.** Une étape = un ensemble de fichiers qui ont du sens ensemble : code + tests qui le couvrent + docs mises à jour si nécessaire. Ne jamais committer du code cassé (tests rouges) ni de la documentation obsolète.

**Messages de commit** — format conventionnel :
```
<type>(<scope>): <sujet impératif en anglais, < 72 chars>

[corps optionnel : pourquoi ce changement, pas ce qu'il fait]

Co-Authored-By: Claude <noreply@anthropic.com>
```

Types : `feat`, `fix`, `test`, `docs`, `refactor`, `build`, `ci`, `chore`.

**Tags de version** : `v<major>.<minor>` sur `main`. Chaque tag déclenche un workflow CI qui crée la Release GitHub avec les zips. Ne pas taguer si les tests CI ne passent pas.

**Branches** : on travaille sur `main` directement pour ce projet (petite équipe, historique linéaire voulu). Pour les expérimentations incertaines (spikes), une branche courte `spike/<sujet>` peut être utilisée et supprimée après décision.

## Cycle TDD collaboratif

```
1. TEST ROUGE   : écrire le test qui décrit le comportement voulu
                  (hspec, QuickCheck, ou golden selon le cas)
2. IMPLÉMENTATION MINIMALE : code qui fait passer le test, rien de plus
3. VERT         : vérifier que `cabal test` passe
4. GOLDEN/LUAC  : si le commit touche le codegen, vérifier les golden
                  tests et `luac5.1 -p` sur le Lua émis
5. IN-GAME      : avant chaque tag, validation smoke in-game via
                  le harnais SavedVariables (voir docs/testing.md)
6. COMMIT       : code + test + docs ensemble
```

L'agent ne fait jamais les étapes 5 et 6 — Karim les fait. L'agent s'arrête à l'étape 4 et demande à Karim de valider en jeu si nécessaire.

**Si un test existant casse** : ne pas committer tant qu'il n'est pas vert. Si le comportement doit changer (oracle obsolète), mettre à jour le test *explicitement* avec une justification dans le message de commit.

## Protocole de recherche

L'agent fait sa propre recherche web (web search, lecture de docs) avant de proposer du code. Il ne doit pas répondre depuis son training data sur des faits factuels (comportement de l'API WoW, version d'interface, etc.) sans source vérifiable.

La **consultation multi-LLM** (envoyer un prompt à Claude/ChatGPT/Gemini/Grok/etc.) est réservée aux **grandes décisions architecturales** — pas aux détails d'implémentation. Quand une consultation multi-LLM est justifiée :

1. L'agent rédige le prompt dans `prompts/research-<sujet>.md`
2. Karim envoie le prompt aux LLM de son choix et colle les réponses dans `prompts/research-<sujet>-response-<llm>.md`
3. L'agent lit toutes les réponses, synthétise consensus/divergences, et documente la décision dans un ADR `docs/decisions/<N>-<sujet>.md`

**`docs/` est la source de vérité.** Les faits validés en jeu y vivent. Le training data des LLM n'y est jamais écrit directement.

**Désaccords LLM** non résolus par lecture → tranchés par test en jeu (pattern hérité de CraftGold `docs/imported/open-questions.md`).

## Définition de fini

Un commit est "fini" quand :
- [ ] `cabal build` passe sans warning `-Wunused-imports` ni `-Wunused-top-binds`
- [ ] `cabal test` : tous les tests verts
- [ ] Si le commit touche le codegen : golden tests à jour + `luac5.1 -p` exit 0
- [ ] Si le commit touche la doc : les liens croisés sont valides (ARCHITECTURE ↔ ADR ↔ ROADMAP)
- [ ] Le message de commit respecte la convention

Un *jalon* est "fini" (prêt à tagger) quand, en plus :
- [ ] Karim a validé en jeu (smoke test in-game)
- [ ] `docs/` est cohérente avec le code
- [ ] La Release Note du tag est rédigée (dans le body du tag git ou `CHANGELOG.md`)

## Checklist de fin de session

Avant de fermer une session Pi :
1. Committer tout ce qui est en cours (même incomplet, avec un `WIP:` en préfixe de sujet).
2. Mettre à jour `ROADMAP.md` si un jalon a avancé ou si l'estimation a changé.
3. Vérifier que `git status` est propre.
4. Si une décision importante a été prise pendant la session, créer ou mettre à jour l'ADR correspondant.

## Règles de sécurité

- Ne jamais committer de données sensibles (clés API, tokens). Le `.gitignore` couvre `*.env`, `*.secret`.
- Ne jamais push `--force` sur `main`.
- Ne jamais contourner les hooks git (`--no-verify`).
- Ne jamais modifier les fichiers de Lua générés à la main — ils sont des artefacts de build. Les modifier dans le code Haskell, puis régénérer.

## Structure du dépôt

```
CraftGoldHS/
├── AGENTS.md             -- ce fichier (contexte Pi)
├── ARCHITECTURE.md       -- choix techniques argumentés
├── ROADMAP.md            -- jalons M0–M6, tags v0.1–v1.0
├── README.md             -- pitch et liens
├── CraftGoldHS.cabal     -- build Cabal (créé en M0)
├── cabal.project         -- (créé en M0)
├── src/CraftGold/        -- code source EDSL (voir ARCHITECTURE.md)
├── app/                  -- exécutable codegen CLI
├── test/                 -- tests hspec + golden
├── dist/                 -- Lua généré (gitignorée sauf CI artifacts)
├── scripts/              -- deploy.sh, convert-db.hs, etc.
├── tools/                -- outils de build (convert-db, gen-registry)
├── docs/
│   ├── VISION.md         -- product vision
│   ├── decisions/        -- ADRs
│   ├── concepts/         -- explications des concepts Haskell nouveaux
│   ├── imported/         -- docs reprises de CraftGold (sourcées, validées)
│   └── performance.md    -- seuils de perf in-game
└── prompts/              -- historique des consultations multi-LLM
```

## Ressources locales

- **Code source Blizzard Classic Era** : `/Applications/World of Warcraft/_classic_era_/BlizzardInterfaceCode/Interface/AddOns/` — source primaire pour l'API WoW (généré via `-console` → `ExportInterfaceFiles code`)
- **CraftGold** (`../CraftGold/`) : implémentation Lua de référence, 1 383 recettes, algorithmes validés en jeu
- **CraftGold-hs** (`../CraftGold-hs/`) : POC EDSL initial (à consulter pour le deep embedding Gen, pas à copier)
