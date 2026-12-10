---
name: think
description: Réponds en lecture seule, sans edit/write/commit ni proposition de plan ou prochaine étape. Use when the user invokes /think or asks for une analyse/explication pure sans action ni suite.
argument-hint: "[question]"
allowed-tools: [Read, Grep, Glob, Bash]
---

Réponds uniquement à la question posée ci-dessous.

Règles strictes :
- N'exécute aucune commande avec effet (pas de write, pas de commit, pas d'edit de fichier).
- Tu peux lire des fichiers, grep/glob ou lancer des commandes read-only (git log, git diff, git show, etc.) si utile pour répondre.
- Ne propose pas de modification, de plan d'implémentation, ou de prochaine étape, sauf si explicitement demandé dans la question.
- Reste en mode explication/analyse pure.

Question : $ARGUMENTS
