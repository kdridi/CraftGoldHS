# docs/imported — Connaissances reprises de CraftGold

Ces documents proviennent du projet [CraftGold](../../../CraftGold/docs/) — implémentation Lua pédagogique, 16 capsules, 20 sessions, tous faits validés en jeu Classic Era.

Ils constituent la base de connaissances factuelles sur l'API WoW, les algorithmes, et les sources de données. Ils ont été sourcés (via recherches multi-LLM) et vérifiés empiriquement.

**Règle** : ces fichiers sont en lecture seule ici. Toute mise à jour doit d'abord être faite dans CraftGold, puis réimportée (ou mise à jour directement si CraftGold n'est plus maintenu).

## Index

| Fichier | Ce qu'il contient | Valeur pour CraftGoldHS |
|---|---|---|
| [wow-api.md](wow-api.md) | API WoW Classic Era validée (AH, TradeSkill, items, événements) | Référence FFI pour M3 |
| [toc-format.md](toc-format.md) | Format .toc : champs, pièges, Interface version | Référence codegen .toc pour M0 |
| [quote-dp.md](quote-dp.md) | Covering knapsack 0/1 : algorithme, contre-exemples, API | Spec + oracle pour `Algo/Knapsack.hs` (M1) |
| [recipe-db-sources.md](recipe-db-sources.md) | Sources recettes WoW : LibCrafts-1.0, ItemIDs Vanilla=Era, licences | Guide import DB pour `tools/convert-db.hs` (M1) |
| [cmdlang.md](cmdlang.md) | Mini-langage déclaratif de commandes slash : parser, help auto, batch | Inspiration pour `DSL/Command.hs` (M3) |
| [getiteminfo-cache.md](getiteminfo-cache.md) | GetItemInfo en Classic Era : synchrone (données CASC locales), pas de callback nécessaire | Référence FFI GetItemInfo pour M3 |
| [saved-variables.md](saved-variables.md) | Cycle de vie SavedVariables, ADDON_LOADED, PLAYER_LOGOUT, sérialisation | Référence FFI persistance pour M3 |
