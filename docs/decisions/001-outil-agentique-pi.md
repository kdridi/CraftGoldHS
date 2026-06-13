# ADR 001 — Outil agentique : Pi (badlogic/pi-mono)

**Date** : 2026-06-12  
**Statut** : Décidé

## Contexte

CraftGoldHS est développé en collaboration avec un agent de codage. Le choix de l'outil conditionne le format du fichier de contexte projet (AGENTS.md), la façon de lancer des sessions, et les providers LLM disponibles.

## Options évaluées

| Option | Forces | Faiblesses |
|---|---|---|
| **Claude Code** (Anthropic CLI) | Intégré à cette session de planning, très compétent sur l'architecture | Lié au provider Anthropic, pas de multi-LLM natif par session |
| **Pi** (badlogic/pi-mono) | Open-source, multi-provider (Anthropic, OpenAI, Google…), lit AGENTS.md comme contexte, containerisation disponible | Moins connu, dépend de Node.js, relativement récent |
| **Cursor / Windsurf** | IDE complet, autocomplétion riche | Couplé à un IDE spécifique, moins scriptable |

## Décision

**Pi** est l'outil principal pour les sessions de développement.

Raisons :
- L'API multi-provider permet de consulter plusieurs LLM depuis une même session (utile pour le protocole de recherche).
- Le fichier `AGENTS.md` est la convention de contexte projet de Pi — ce fichier existe déjà dans le repo.
- Open-source, scriptable, adaptable.

## Conséquences

- `AGENTS.md` à la racine du repo est le fichier de contexte lu par Pi à chaque session.
- Le workflow multi-LLM (prompts dans `prompts/`) reste manuel (Karim envoie aux LLM, colle les réponses) mais Pi synthétise.
- Claude Code (cet outil) reste disponible pour les phases de planning et de recherche initiale.
