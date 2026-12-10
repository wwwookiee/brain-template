# brain-template

**English** · [Français](README.fr.md)

A blank "second brain" run by AI agents. One folder holds all your work, organised by project, and [Claude Code](https://claude.com/claude-code) and [Codex](https://github.com/openai/codex) keep it up to date for you: they read it before working, and they save what was decided at the end of every session.

You talk, the agents file. Every new session starts from the files, not from a blank memory.

## Contents

- [How it works](#how-it-works)
- [Requirements](#requirements)
- [Install](#install)
- [Daily use](#daily-use)
- [Folder layout](#folder-layout)
- [Skills](#skills)
- [Automatic save and dream](#automatic-save-and-dream)
- [Updates from the template](#updates-from-the-template)
- [Privacy](#privacy)
- [Credits](#credits)
- [License](#license)

## How it works

```
/init-brain ──► /create-project ──► work ──► /done (by hand or automatic)
  (once)              │                          │
                      │                 dream (daily, automatic)
                      │                          │
              "load project X"  ◄──── /cleanup (monthly) ──► archives/
```

- `AGENTS.md` is the guide every agent reads first: who you are, the layout, the rules. Claude Code and Codex both read it natively.
- Each project has an `About.md` (what it is, where it stands, every decision with its reason) and an optional `Roadmap.md` (checkboxes).
- At the end of a session, `/done` puts each new fact into the project it belongs to, writes the decisions with their reason, ticks the roadmap, adds a line to today's journal, then commits.
- If you forget `/done`, it runs on its own about 20 minutes after the conversation goes quiet.
- Once a day, `dream` merges duplicates and fixes outdated facts. Once a month, `/cleanup` proposes what to archive, merge or update.

## Requirements

- **Claude Code** and/or **Codex**.
- **git**.
- **Node.js**, for the automatic save (`/done` and `dream` running on their own).
- **Python 3**, for the `/cleanup` scan.
- Optional: **GitHub CLI** (`gh`), for a private copy of your brain on GitHub.
- Optional: **trash-cli** (`trash`): agents move files to the trash instead of deleting them.
- Optional: **Obsidian**, to read and search the brain as a vault.

## Install

1. Clone it to `~/brain` (or anywhere; `/init-brain` records the path):

   ```bash
   git clone https://github.com/wwwookiee/brain-template.git ~/brain
   cd ~/brain
   ```

2. Open your agent in the folder (`claude` or `codex`) and type `/init-brain`.

   A short interview (one question at a time, skip what you want): your name and language, your work, where you live, your tech level, how much the agent should do alone, how it should talk to you, your main areas of life and work, your projects in progress, your tools, your goals, and what must never happen without your approval.

   It then:
   - fills the `## Me` section of `AGENTS.md` and the list of areas;
   - creates one folder per area and per project in progress, with the task you most want off your plate at the top of a roadmap;
   - writes how agents should talk to you and how much they do alone (`## Output style`) in your global rules;
   - sets up your global rules in `~/.agents/AGENTS.md`, linked for Codex (`~/.codex/AGENTS.md`) and imported by Claude Code (`~/.claude/CLAUDE.md`);
   - turns this repository into a read-only `template` remote (pushing to it is disabled) and removes these READMEs;
   - commits, and offers to create a **private** GitHub copy.

3. Codex only: trust the project hooks once with `/hooks`, so the automatic save runs.

## Daily use

| You say | What happens |
|---|---|
| `/create-project` or "new project for X" | 5 short questions, then the project folder with `About.md` and `Roadmap.md` |
| "load project X" | Reads the project, tells you where it stands and the next step |
| "list my projects" | Every project with its status, the forgotten ones flagged |
| `/done` or "we're done" | Saves the session into the right projects and commits |
| `/cleanup` | Monthly audit: archive, merge, fix, update from the template |
| "archive X" | Folds the outcome into `About.md` and moves the project to `archives/` |

## Folder layout

```
brain/
├── AGENTS.md              the guide every agent reads first
├── projects/
│   └── <area>/            one folder per area (business, perso...)
│       ├── About.md
│       └── <project>/
│           ├── About.md   status, what it is, current state, decisions
│           ├── Roadmap.md checkboxes, only when there are open tasks
│           ├── files/     text notes
│           ├── assets/    inputs
│           └── output/    deliverables
├── notes/
│   ├── journal/           one file per day (YYYY-MM-DD.md)
│   ├── ideas/             ideas not yet started
│   ├── todos/             loose todos
│   └── resources/         lasting knowledge outside projects
├── archives/              finished projects, read-only
├── .agents/skills/        the brain skills (single source)
├── .claude/               Claude Code: hooks, link to the skills
├── .codex/                Codex: hooks
└── .tmp/                  scratch, ignored by git
```

Folders are created with their first file, never empty. Nothing else goes at the root.

## Skills

The brain's own workflows:

| Skill | What it does |
|---|---|
| `/init-brain` | First-time setup through an interview. Run it once. |
| `/create-project` | Interview, then a new project in the right area |
| `projects` | Load, list or archive a project |
| `/done` | Saves the session: facts, decisions with their reason, roadmap, journal, commit |
| `dream` | Daily consolidation: merges duplicates, fixes outdated facts (automatic) |
| `/cleanup` | Monthly audit of projects, notes, skills and template updates |

General tools that help in the brain:

| Skill | What it does |
|---|---|
| `skill-manager` | Install, create, fix or remove a skill |
| `connect-tool` | Connect a tool (Notion, Stripe...) to every agent through a CLI |
| `grill-me` | Batches of questions to sharpen a plan before building |
| `brainstorm` | Deep research on a topic with parallel agents |
| `show-me` | Explains with the smallest diagram or HTML page |
| `/think` | Read-only answer: no edits, no next steps |
| `setup-node` | Installs Node.js, needed by the automatic save |
| `setup-github` | Installs Git and the GitHub CLI and signs you in, for a private copy |

Skills live in `.agents/skills/` (Codex reads them there); `.claude/skills` is a link to the same folder for Claude Code.

## Automatic save and dream

The hooks in `.claude/settings.json` and `.codex/hooks.json` start `.agents/skills/done/scripts/auto-done.mjs` when a session starts or stops.

- **Automatic `/done`**: a conversation of at least 2 messages, quiet for 20 minutes without `/done`, is saved by a background agent. It asks nothing and only edits files; the script commits only the files it changed, so your own unsaved edits stay out.
- **Dream**: at most once a day, after at least 5 saves, a background agent tidies the brain in a separate copy. The script checks the result and applies it as one commit.
- Failed runs are retried (up to 3 attempts); when one agent hits its usage limit, the other one takes over.

```bash
node .agents/skills/done/scripts/auto-done.mjs status       # what it did and is doing
node .agents/skills/done/scripts/auto-done.mjs undo-dream   # take the last dream back
node .agents/skills/done/scripts/auto-done.mjs schedule     # hourly run, for tools without hooks
```

## Updates from the template

This template keeps improving. Your brain follows it without losing your own content:

- `AGENTS.md` has a `Template:` line with this repository and the commit you last synced.
- `/cleanup` fetches the `template` remote and lists what changed in the skills, hooks and generic rules.
- A file you never touched is updated as is; a file you changed is merged, keeping your lines; your `## Me` section, areas and projects are never touched.
- Nothing is applied before you say yes.

## Privacy

Your brain holds personal data.

- Keep its GitHub copy **private**.
- Never push it back to this public template. `/init-brain` disables pushing to it, and the automatic save refuses to push while the template is still a push remote.
- Nothing leaves your machine (email, message, post, payment, deploy) without your approval: that rule is written in `AGENTS.md`.
- No secrets in the brain: keys go in `.env*` files, which git ignores.

## Credits

Several skills (`cleanup`, `create-project`, `done`, `projects`, `skill-manager`, `connect-tool`, `grill-me`...) are adapted from ai-maxxing-skills by Melvyn Malherbe ([public copy](https://github.com/mcissedev/ai-maxxing-skills)), MIT.

## License

[MIT](LICENSE).
