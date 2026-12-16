# brain-template

[English](README.md) · **Français**

Un « second cerveau » vierge, tenu par des agents IA. Un seul dossier contient tout ton travail, rangé par projet, et [Claude Code](https://claude.com/claude-code) et [Codex](https://github.com/openai/codex) le tiennent à jour pour toi : ils le lisent avant de travailler, et ils enregistrent ce qui a été décidé à la fin de chaque session.

Tu parles, les agents rangent. Chaque nouvelle session repart des fichiers, pas d'une mémoire vide.

Basé sur le brain de Melvyn Malherbe (Melvynx), issu de ses [ai-maxxing-skills](https://github.com/mcissedev/ai-maxxing-skills).

## Sommaire

- [Démarrage rapide](#démarrage-rapide)
- [Comment ça marche](#comment-ça-marche)
- [Prérequis](#prérequis)
- [Installation (technique)](#installation-technique)
- [Au quotidien](#au-quotidien)
- [Organisation des dossiers](#organisation-des-dossiers)
- [Skills](#skills)
- [Sauvegarde automatique et dream](#sauvegarde-automatique-et-dream)
- [Mises à jour du template](#mises-à-jour-du-template)
- [Confidentialité](#confidentialité)
- [Crédits](#crédits)
- [Licence](#licence)

## Démarrage rapide

Ton brain, c'est un dossier sur ton ordinateur dans lequel un assistant IA range tout ton travail : tes projets, ce qui a été décidé, ce qui reste à faire. Tu lui parles avec tes mots, comme à un collègue. Tu n'écris jamais de code et ne tapes aucune commande : l'assistant s'en charge et te demande avant toute chose importante.

L'installation prend environ 15 minutes, une seule fois.

**1. Installe un assistant IA qui peut travailler sur ton ordinateur.** Choisis-en un :

- **Claude** : télécharge l'[application Claude](https://claude.com/download), connecte-toi et ouvre l'onglet **Code**.
- **Codex** : télécharge l'[application Codex](https://developers.openai.com/codex/app) (macOS ou Windows) et connecte-toi avec ton compte ChatGPT.

Claude demande un abonnement payant (Pro ou plus) ; pour Codex, vérifie que ton abonnement ChatGPT l'inclut. Sur Windows, l'application Claude peut d'abord te demander d'installer Git (un outil gratuit dont elle a besoin) : suis ses instructions.

**2. Demande-lui de télécharger le brain.** Ouvre une nouvelle conversation. Quand l'application te demande dans quel dossier travailler, choisis ton dossier personnel (celui à ton nom, qui contient Documents et Téléchargements). Puis copie cette phrase et envoie-la :

> Télécharge https://github.com/wwwookiee/brain-template dans un dossier `brain` de mon dossier personnel.

L'assistant peut te demander l'autorisation de faire quelques actions sur ton ordinateur : dis oui, il ne fait que télécharger. Tu as maintenant un dossier `brain`.

**3. Ouvre le brain.** Ouvre une **nouvelle** conversation, et cette fois choisis le dossier `brain`. Démarre toujours tes conversations depuis ce dossier : c'est là que l'assistant trouve ton brain et ses outils.

**4. Présente-toi (une seule fois).** Envoie :

> Initialise mon brain.

L'assistant te pose une quinzaine de questions courtes, une à la fois : ton prénom, ton travail, comment il doit te parler, ce qu'il ne doit jamais faire sans te demander. Réponds en quelques mots, ou dis « passe ». À la fin, il crée tes dossiers et propose de garder une sauvegarde privée sur GitHub (un espace de stockage en ligne gratuit ; il t'aide à créer un compte si tu n'en as pas).

**5. Utilise-le au quotidien.** Parle-lui simplement :

- Pour démarrer quelque chose de nouveau :
  > Nouveau projet : un site pour ma boulangerie, je voudrais qu'il soit en ligne avant l'été.
- Pour reprendre là où tu t'étais arrêté :
  > Charge le projet du site de la boulangerie.

  Il te dit où on en est et quelle est la prochaine étape.
- En fin de journée :
  > On a fini, sauvegarde tout.

  Il note ce qui a été décidé et ce qui reste à faire. Si tu oublies, il sauvegarde tout seul environ 20 minutes après que tu as arrêté.

**6. Branche tes outils (facultatif).** Pour que l'assistant puisse lire ton Notion, Stripe, Todoist ou Airtable, dis :

> Branche mon Notion.

Il installe ce qu'il faut et te demande une clé d'accès (une sorte de mot de passe que l'outil te donne), en te montrant où la trouver. La clé reste sur ton ordinateur, en dehors du brain. Gmail et Google Agenda ne sont pas encore pris en charge.

**7. Sur un nouvel ordinateur.** Installe l'assistant (étape 1), puis envoie :

> Télécharge mon brain privé depuis GitHub dans un dossier `brain` de mon dossier personnel.

Ouvre une nouvelle conversation dans ce dossier `brain` et envoie :

> Installe mon brain sur cet ordinateur.

Pas de questions cette fois : tout ce que tu lui as dit arrive avec le brain.

**Bon à savoir**

- Il n'envoie jamais d'e-mail, ne publie rien, ne paie rien sans ton accord.
- Tu peux aussi dire : « liste mes projets », « range mon brain » (une fois par mois), « archive le projet boulangerie », « explique-moi sans rien changer ».
- Quelque chose te semble bizarre ou tu ne comprends pas une étape ? Dis-le à l'assistant avec tes mots, ou envoie-lui une capture d'écran : il t'aidera.

## Comment ça marche

```mermaid
flowchart LR
    init(["🧭 brain-init<br/>une fois, un interrogatoire"]) --> brain
    new["➕ brain-create-project<br/>un nouveau projet"] --> brain

    brain[("🧠 Ton brain<br/>About.md · Roadmap.md · journal")]

    subgraph session["💬 Chaque séance de travail"]
        direction TB
        load["📂 charge le projet X<br/>où on en est"] --> work["🛠️ tu travailles<br/>avec l'agent"] --> done["💾 brain-done<br/>à la main, ou 20 min après"]
    end

    brain --> load
    done --> brain

    dream["🌙 brain-dream<br/>chaque jour, automatique"] -. fusionne les doublons .-> brain
    cleanup["🧹 brain-cleanup<br/>chaque mois"] -. range .-> brain
    cleanup --> archives[("🗄️ archives/<br/>projets terminés")]

    classDef once fill:#ede9fe,stroke:#7c3aed,color:#1e1b4b
    classDef core fill:#dbeafe,stroke:#2563eb,color:#0c1e3e,stroke-width:2px
    classDef step fill:#ecfdf5,stroke:#059669,color:#052e16
    classDef auto fill:#fef3c7,stroke:#d97706,color:#3b2006
    classDef store fill:#f1f5f9,stroke:#64748b,color:#0f172a
    class init,new once
    class brain core
    class load,work,done step
    class dream,cleanup auto
    class archives store
```

- `AGENTS.md` est le guide que chaque agent lit en premier : qui tu es, l'organisation, les règles. Claude Code et Codex le lisent tous les deux nativement.
- Chaque projet a un `About.md` (ce que c'est, où il en est, chaque décision avec sa raison) et, si besoin, un `Roadmap.md` (cases à cocher).
- En fin de session, `brain-done` range chaque nouveau fait dans le projet qu'il concerne, écrit les décisions avec leur raison, coche la roadmap, ajoute une ligne au journal du jour, range les idées, todos et savoirs durables dans `notes/`, puis fait un commit.
- Si tu oublies `brain-done`, il se lance tout seul environ 20 minutes après la fin de la conversation.
- Chaque jour, `brain-dream` fusionne les doublons et corrige les faits dépassés. Chaque mois, `brain-cleanup` propose quoi archiver, fusionner ou mettre à jour.

## Prérequis

- **Claude Code** et/ou **Codex**.
- **git**. Absent ? L'agent l'installe avec `brain-setup-github`.
- **Node.js** v20+, pour la sauvegarde automatique (`brain-done` et `brain-dream` lancés tout seuls). Absent ? L'agent l'installe avec `brain-setup-node`.
- **Python 3**, pour l'analyse de `brain-cleanup`. Absent ? `brain-init` propose de l'installer.
- Optionnel : **GitHub CLI** (`gh`), pour une copie privée de ton brain sur GitHub. L'agent l'installe et te connecte avec `brain-setup-github`.
- Optionnel : **trash-cli** (`trash`) : les agents mettent les fichiers à la corbeille au lieu de les supprimer.
- Optionnel : **Obsidian**, pour lire et chercher dans le brain comme dans un coffre.

## Installation (technique)

Les mêmes étapes que le [démarrage rapide](#démarrage-rapide), à la main.

1. Clone-le dans `~/brain` (ou ailleurs : `brain-init` enregistre le chemin) :

   ```bash
   git clone https://github.com/wwwookiee/brain-template.git ~/brain
   cd ~/brain
   ```

2. Ouvre ton agent dans le dossier (`claude` ou `codex`) et tape `/brain-init` dans Claude Code ou `$brain-init` dans Codex.

   Un court interrogatoire (une question à la fois, tu peux en passer) : ton prénom et ta langue, ton métier, où tu vis, ton niveau technique, ce que l'agent fait seul, comment il doit te parler, tes grands domaines de vie et de travail, tes projets en cours, tes outils, tes objectifs, la tâche dont tu veux te débarrasser cette semaine, ce qui ne doit jamais se faire sans ton accord, et si tu as un compte GitHub (sinon il t'aide à en créer un et le connecte).

   Ensuite il :
   - remplit la section `## Me` d'`AGENTS.md` et la liste des domaines ;
   - crée un dossier par domaine et par projet en cours, avec en tête d'une roadmap la tâche dont tu veux le plus te débarrasser ;
   - écrit comment les agents doivent te parler et ce qu'ils font seuls dans le brain (`## Brain rules` d'`AGENTS.md`) ; `brain-done` y ajoute ensuite les règles que tu lui donnes ;
   - inscrit le chemin du brain (`## Brain`) dans tes règles globales `~/.agents/AGENTS.md`, reliées à Codex (`~/.codex/AGENTS.md`) et importées par Claude Code (`~/.claude/CLAUDE.md`) ; il n'y écrit rien d'autre : le reste de ce fichier reste à toi ;
   - transforme ce repo en remote `template` en lecture seule (le push y est désactivé) et supprime ces README et la licence ;
   - vérifie Node.js et Python 3, et propose d'installer ce qui manque ;
   - fait un commit, et propose de créer une copie GitHub **privée** ;
   - termine par une checklist de tout ce qu'il a mis en place.

3. Codex uniquement : approuve une fois les hooks du projet avec `/hooks`, pour que la sauvegarde automatique tourne.

**Sur un autre ordinateur :** clone ton brain privé (`gh repo clone brain ~/brain`), ouvre ton agent dedans et dis « installe mon brain sur cet ordinateur » (ou `brain-init`) : pas d'interrogatoire, il inscrit le brain dans les règles globales et réinstalle les outils et la connexion GitHub (tes règles arrivent avec le brain).

## Au quotidien

| Tu dis | Ce qui se passe |
|---|---|
| `brain-create-project` ou « nouveau projet pour X » | 5 questions courtes, puis le dossier du projet avec `About.md` et `Roadmap.md` |
| « charge le projet X » | Lit le projet, te dit où il en est et la prochaine étape |
| « liste mes projets » | Tous les projets avec leur statut, les oubliés signalés |
| `brain-done` ou « on a fini » | Enregistre la session dans les bons projets et fait un commit |
| `brain-cleanup` | Audit mensuel : archiver, fusionner, corriger, mettre à jour depuis le template |
| `brain-update` ou « mets à jour mon brain » | Récupère les nouveaux skills et règles du template, en gardant tes modifications |
| « installe mon brain sur cet ordinateur » | Après avoir cloné ton brain privé sur un nouvel ordinateur : inscrit le brain dans les règles globales, réinstalle les outils et la connexion GitHub, sans interrogatoire |
| « mets à jour mon profil » | Ne repose que les questions sur ce qui a changé |
| « archive X » | Résume le résultat dans `About.md` et déplace le projet dans `archives/` |

## Organisation des dossiers

```
brain/
├── AGENTS.md              le guide que chaque agent lit en premier
├── projects/
│   └── <domaine>/         un dossier par domaine (business, perso...)
│       ├── About.md
│       └── <projet>/
│           ├── About.md   statut, description, état actuel, décisions
│           ├── Roadmap.md cases à cocher, seulement s'il reste des tâches
│           ├── files/     notes texte
│           ├── assets/    fichiers reçus
│           └── output/    livrables
├── notes/
│   ├── journal/           un fichier par jour (AAAA-MM-JJ.md)
│   ├── ideas/             idées pas encore lancées
│   ├── todos/             todos en vrac
│   └── resources/         savoir durable hors projet
├── archives/              projets terminés, en lecture seule
├── .agents/skills/        les skills du brain (source unique)
├── .claude/               Claude Code : hooks, lien vers les skills
├── .codex/                Codex : hooks
└── .tmp/                  brouillons, ignoré par git
```

Les dossiers sont créés avec leur premier fichier, jamais vides. Rien d'autre à la racine.

## Skills

Les skills sont écrits ici par leur nom, comme `brain-done`. Pour en lancer un, tape `/brain-done` dans Claude Code ou `$brain-done` dans Codex, ou demande simplement avec tes mots (« on a fini, sauvegarde tout ») : l'agent choisit le bon skill.

Les workflows propres au brain :

| Skill | Ce qu'il fait |
|---|---|
| `brain-init` | Première configuration par interrogatoire ; ensuite, met à jour ton profil ou installe le brain sur un nouvel ordinateur |
| `brain-create-project` | Interrogatoire, puis un nouveau projet dans le bon domaine |
| `brain-projects` | Charger, lister ou archiver un projet |
| `brain-done` | Enregistre la session : faits, décisions avec leur raison, roadmap, journal, commit |
| `brain-dream` | Consolidation quotidienne : fusionne les doublons, corrige les faits dépassés (auto) |
| `brain-cleanup` | Audit mensuel des projets, notes, skills et mises à jour du template |
| `brain-update` | Applique les mises à jour du template, après ton accord |

Les outils généraux utiles dans le brain :

| Skill | Ce qu'il fait |
|---|---|
| `brain-skill-manager` | Installer, créer, corriger ou supprimer un skill |
| `brain-connect-tool` | Brancher un outil (Notion, Stripe...) à tous les agents via une CLI |
| `brain-grill-me` | Des séries de questions, chacune avec une réponse recommandée, pour affiner un plan avant de construire ; finit par un résumé à valider |
| `brain-brainstorm` | Recherche approfondie avec des agents en parallèle et une contre-enquête, qui finit par une recommandation, son niveau de confiance et le meilleur contre-argument |
| `brain-show-me` | Explique avec le plus petit schéma ou la plus petite page HTML |
| `brain-think` | Réponse en lecture seule : aucune modification, pas de suite proposée |
| `brain-setup-node` | Installe Node.js, nécessaire à la sauvegarde automatique |
| `brain-setup-github` | Installe Git et la CLI GitHub et te connecte, pour une copie privée |

Les skills sont dans `.agents/skills/` (Codex les lit là) ; `.claude/skills` est un lien vers ce même dossier pour Claude Code.

Chaque skill s'appelle `brain-<nom>` : Claude Code charge un skill de ton dossier personnel (`~/.claude/skills`) avant un skill de projet du même nom, donc le préfixe empêche tes propres skills globaux de masquer ceux du brain. Un brain plus ancien reçoit les nouveaux noms via `brain-update`.

## Sauvegarde automatique et dream

Les hooks de `.claude/settings.json` et `.codex/hooks.json` lancent `.agents/skills/brain-done/scripts/auto-done.mjs` au début et à la fin de chaque session.

- **`brain-done` automatique** : une conversation d'au moins 2 messages, silencieuse depuis 20 minutes sans `brain-done`, est enregistrée par un agent en arrière-plan. Il ne pose aucune question et modifie seulement les fichiers ; le script ne commit que les fichiers qu'il a changés, donc tes propres modifications non enregistrées restent hors du commit.
- **Dream** : au plus une fois par jour, après au moins 5 sauvegardes, un agent en arrière-plan range le brain dans une copie séparée. Le script vérifie le résultat et l'applique en un seul commit.
- Un échec est retenté (3 tentatives au total) ; quand un agent atteint sa limite d'usage, l'autre prend le relais.
- `status` affiche chaque passage avec ses tours, sa durée et son coût. Quand un agent en arrière-plan trouve le brain cassé, il s'arrête et laisse une note `.problem` d'une ligne, que `status` liste.

```bash
node .agents/skills/brain-done/scripts/auto-done.mjs status       # ce qu'il a fait et fait en ce moment
node .agents/skills/brain-done/scripts/auto-done.mjs undo-dream   # annuler le dernier dream
node .agents/skills/brain-done/scripts/auto-done.mjs schedule     # passage toutes les heures, pour les outils sans hooks
```

## Mises à jour du template

Ce template continue d'évoluer. Ton brain le suit sans perdre ton contenu :

- `AGENTS.md` a une ligne `Template:` avec ce repo et le dernier commit synchronisé.
- Une fois par jour, au début d'une session, le brain vérifie le template en arrière-plan ; s'il y a du nouveau, l'agent te le dit en une ligne.
- `brain-update` (ou « mets à jour mon brain ») liste ce qui a changé dans les skills, les hooks et les règles génériques, puis applique ce que tu choisis. `brain-cleanup` fait la même vérification une fois par mois.
- Un fichier que tu n'as jamais modifié est mis à jour tel quel ; un fichier que tu as modifié est fusionné en gardant tes lignes ; ta section `## Me`, tes domaines et tes projets ne sont jamais touchés.
- Rien n'est appliqué sans ton accord, jamais automatiquement : une mise à jour change des skills et des hooks qui tournent sur ta machine, tu les vois d'abord.

## Confidentialité

Ton brain contient des données personnelles.

- Garde sa copie GitHub **privée**.
- Ne le pousse jamais vers ce template public. `brain-init` y désactive le push, et la sauvegarde automatique refuse de pousser tant que le template est encore un remote de push.
- Rien ne quitte ta machine (email, message, publication, paiement, déploiement) sans ton accord : cette règle est écrite dans `AGENTS.md`.
- Pas de secrets dans le brain : les clés vont dans des fichiers `.env*`, ignorés par git.

## Crédits

Ce brain est basé sur celui de Melvyn Malherbe (Melvynx), et plusieurs skills (`brain-cleanup`, `brain-create-project`, `brain-done`, `brain-projects`, `brain-skill-manager`, `brain-connect-tool`, `brain-grill-me`...) sont adaptés de ses ai-maxxing-skills ([copie publique](https://github.com/mcissedev/ai-maxxing-skills)), sous licence MIT.

## Licence

[MIT](LICENSE).
