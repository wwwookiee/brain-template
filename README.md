# brain-template

**English** · [Français](README.fr.md)

A blank "second brain" run by AI agents. One folder holds all your work, organised by project, and [Claude Code](https://claude.com/claude-code) and [Codex](https://github.com/openai/codex) keep it up to date for you: they read it before working, and they save what was decided at the end of every session.

You talk, the agents file. Every new session starts from the files, not from a blank memory.

Based on the brain of Melvyn Malherbe (Melvynx), from his [ai-maxxing-skills](https://github.com/mcissedev/ai-maxxing-skills).

## Contents

- [Quick start](#quick-start)
- [How it works](#how-it-works)
- [Requirements](#requirements)
- [Install (technical)](#install-technical)
- [Daily use](#daily-use)
- [Folder layout](#folder-layout)
- [Skills](#skills)
- [Automatic save and dream](#automatic-save-and-dream)
- [Updates from the template](#updates-from-the-template)
- [Privacy](#privacy)
- [Credits](#credits)
- [License](#license)

## Quick start

Your brain is one folder on your computer where an AI assistant keeps all your work in order: your projects, what was decided, what comes next. You talk to it in plain words, like to a colleague. You never write code or type commands: the assistant does that part and asks you before anything important.

Setting it up takes about 15 minutes, once.

**1. Install an AI assistant that can work on your computer.** Pick one:

- **Claude**: download the [Claude app](https://claude.com/download), sign in, and open the **Code** tab.
- **Codex**: download the [Codex app](https://developers.openai.com/codex/app) (macOS or Windows) and sign in with your ChatGPT account.

Claude needs a paid plan (Pro or above); for Codex, check that your ChatGPT plan includes it. On Windows, the Claude app may first ask you to install Git (a free tool it needs): follow its instructions.

**2. Ask it to download the brain.** Start a new conversation. When the app asks which folder to work in, pick your personal folder (the one with your name, which holds Documents and Downloads). Then copy this sentence and send it:

> Download https://github.com/wwwookiee/brain-template into a folder named `brain` in my home folder.

The assistant may ask to run a few actions on your computer: say yes, it is only downloading. You now have a folder named `brain`.

**3. Open the brain.** Start a **new** conversation, and this time pick the `brain` folder. Always start your conversations from this folder: that is where the assistant finds your brain and its tools.

**4. Introduce yourself (once).** Send:

> Set up my brain.

The assistant asks you about fifteen short questions, one at a time: your name, your work, how it should talk to you, what it must never do without asking. Answer in a few words, or say "skip". When it is done, it creates your folders and offers to keep a private backup on GitHub (a free online storage; it helps you create an account if you don't have one).

**5. Use it every day.** Just talk to it:

- To start something new:
  > New project: a website for my bakery, I'd like it online before summer.
- To pick up where you left off:
  > Load my bakery website project.

  It tells you where things stand and what comes next.
- At the end of the day:
  > We're done, save everything.

  It writes down what was decided and what is left to do. If you forget, it saves on its own about 20 minutes after you stop.

**6. Connect the tools you use (optional).** So the assistant can read your Notion, Stripe, Todoist or Airtable, say:

> Connect my Notion.

It installs what is needed and asks you for an access key (a kind of password the tool gives you), showing you where to find it. The key stays on your computer, outside the brain. Gmail and Google Calendar are not covered yet.

**7. On a new computer.** Install the assistant (step 1), then send:

> Download my private brain from GitHub into a folder named `brain` in my home folder.

Open a new conversation in that `brain` folder and send:

> Set up my brain on this computer.

No questions this time: everything you told it comes with the brain.

**Good to know**

- It never sends an email, posts, pays or publishes anything without your OK.
- You can also say: "list my projects", "tidy up my brain" (once a month), "archive the bakery project", "explain this to me without changing anything".
- Something looks wrong or you don't understand a step? Tell the assistant in your own words, or send it a screenshot: it will help.

## How it works

```mermaid
flowchart LR
    init(["🧭 brain-init<br/>once, an interview"]) --> brain
    new["➕ brain-create-project<br/>a new project"] --> brain

    brain[("🧠 Your brain<br/>About.md · Roadmap.md · journal")]

    subgraph session["💬 Each work session"]
        direction TB
        load["📂 load project X<br/>where things stand"] --> work["🛠️ you work<br/>with the agent"] --> done["💾 brain-done<br/>by hand, or 20 min after"]
    end

    brain --> load
    done --> brain

    dream["🌙 brain-dream<br/>daily, automatic"] -. merges duplicates .-> brain
    cleanup["🧹 brain-cleanup<br/>monthly"] -. tidies .-> brain
    cleanup --> archives[("🗄️ archives/<br/>finished projects")]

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

- `AGENTS.md` is the guide every agent reads first: who you are, the layout, the rules. Claude Code and Codex both read it natively.
- Each project has an `About.md` (what it is, where it stands, every decision with its reason) and an optional `Roadmap.md` (checkboxes).
- At the end of a session, `brain-done` puts each new fact into the project it belongs to, writes the decisions with their reason, ticks the roadmap, adds a line to today's journal, files loose ideas, todos and lasting knowledge in `notes/`, then commits.
- If you forget `brain-done`, it runs on its own about 20 minutes after the conversation goes quiet.
- Once a day, `brain-dream` merges duplicates and fixes outdated facts. Once a month, `brain-cleanup` proposes what to archive, merge or update.

## Requirements

- **Claude Code** and/or **Codex**.
- **git**. Missing? The agent installs it with `brain-setup-github`.
- **Node.js** v20+, for the automatic save (`brain-done` and `brain-dream` running on their own). Missing? The agent installs it with `brain-setup-node`.
- **Python 3**, for the `brain-cleanup` scan. Missing? `brain-init` offers to install it.
- Optional: **GitHub CLI** (`gh`), for a private copy of your brain on GitHub. The agent installs it and signs you in with `brain-setup-github`.
- Optional: **trash-cli** (`trash`): agents move files to the trash instead of deleting them.
- Optional: **Obsidian**, to read and search the brain as a vault.

## Install (technical)

The same steps as the [quick start](#quick-start), by hand.

1. Clone it to `~/brain` (or anywhere; `brain-init` records the path):

   ```bash
   git clone https://github.com/wwwookiee/brain-template.git ~/brain
   cd ~/brain
   ```

2. Open your agent in the folder (`claude` or `codex`) and type `/brain-init` in Claude Code or `$brain-init` in Codex.

   A short interview (one question at a time, skip what you want): your name and language, your work, where you live, your tech level, how much the agent should do alone, how it should talk to you, your main areas of life and work, your projects in progress, your tools, your goals, the one task you want off your plate this week, what must never happen without your approval, and whether you have a GitHub account (if not, it helps you create one and connects it).

   It then:
   - fills the `## Me` section of `AGENTS.md` and the list of areas;
   - creates one folder per area and per project in progress, with the task you most want off your plate at the top of a roadmap;
   - writes how agents should talk to you and how much they do alone in the brain (`## Brain rules` of `AGENTS.md`); `brain-done` adds the rules you give it later;
   - writes the brain's path (`## Brain`) in your global rules `~/.agents/AGENTS.md`, linked for Codex (`~/.codex/AGENTS.md`) and imported by Claude Code (`~/.claude/CLAUDE.md`); it writes nothing else there: the rest of that file stays yours;
   - turns this repository into a read-only `template` remote (pushing to it is disabled) and removes these READMEs and the license;
   - checks Node.js and Python 3, and offers to install what is missing;
   - commits, and offers to create a **private** GitHub copy;
   - ends with a check list of everything it set up.

3. Codex only: trust the project hooks once with `/hooks`, so the automatic save runs.

**On another computer:** clone your private brain (`gh repo clone brain ~/brain`), open your agent in it and say "set up my brain on this computer" (or `brain-init`): no interview, it records the brain in the global rules and reinstalls the tools and the GitHub sign-in (your rules come with the brain).

## Daily use

| You say | What happens |
|---|---|
| `brain-create-project` or "new project for X" | 5 short questions, then the project folder with `About.md` and `Roadmap.md` |
| "load project X" | Reads the project, tells you where it stands and the next step |
| "list my projects" | Every project with its status, the forgotten ones flagged |
| `brain-done` or "we're done" | Saves the session into the right projects and commits |
| `brain-cleanup` | Monthly audit: archive, merge, fix, update from the template |
| `brain-update` or "update my brain" | Brings in the template's new skills and rules, keeping your changes |
| "set up my brain on this computer" | After cloning your private brain on a new computer: records the brain in the global rules, reinstalls the tools and the GitHub sign-in, no interview |
| "update my profile" | Asks only about what changed in your situation or preferences |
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

Skills are written here by their name, like `brain-done`. To call one, type `/brain-done` in Claude Code or `$brain-done` in Codex, or just ask in your own words ("we're done, save everything"): the agent picks the right skill.

The brain's own workflows:

| Skill | What it does |
|---|---|
| `brain-init` | First-time setup through an interview; later, updates your profile or sets the brain up on a new computer |
| `brain-create-project` | Interview, then a new project in the right area |
| `brain-projects` | Load, list or archive a project |
| `brain-done` | Saves the session: facts, decisions with their reason, roadmap, journal, commit |
| `brain-dream` | Daily consolidation: merges duplicates, fixes outdated facts (automatic) |
| `brain-cleanup` | Monthly audit of projects, notes, skills and template updates |
| `brain-update` | Brings in the template's updates, after your yes |

General tools that help in the brain:

| Skill | What it does |
|---|---|
| `brain-skill-manager` | Install, create, fix or remove a skill |
| `brain-connect-tool` | Connect a tool (Notion, Stripe...) to every agent through a CLI |
| `brain-grill-me` | Rounds of questions, each with a recommended answer, to sharpen a plan before building; ends on a brief you confirm |
| `brain-brainstorm` | Deep research with parallel agents and a skeptical second pass, ending on a recommendation with its confidence and the best counter-argument |
| `brain-show-me` | Explains with the smallest diagram or HTML page |
| `brain-think` | Read-only answer: no edits, no next steps |
| `brain-setup-node` | Installs Node.js, needed by the automatic save |
| `brain-setup-github` | Installs Git and the GitHub CLI and signs you in, for a private copy |

Skills live in `.agents/skills/` (Codex reads them there); `.claude/skills` is a link to the same folder for Claude Code.

Every skill is named `brain-<name>`: Claude Code loads a skill of your home folder (`~/.claude/skills`) before a project skill with the same name, so the prefix keeps your own global skills from hiding the brain's. An older brain gets the new names through `brain-update`.

## Automatic save and dream

The hooks in `.claude/settings.json` and `.codex/hooks.json` start `.agents/skills/brain-done/scripts/auto-done.mjs` when a session starts or stops.

- **Automatic `brain-done`**: a conversation of at least 2 messages, quiet for 20 minutes without `brain-done`, is saved by a background agent. It asks nothing and only edits files; the script commits only the files it changed, so your own unsaved edits stay out.
- **Dream**: at most once a day, after at least 5 saves, a background agent tidies the brain in a separate copy. The script checks the result and applies it as one commit.
- Failed runs are retried (up to 3 attempts); when one agent hits its usage limit, the other one takes over.
- `status` shows each run with its turns, time and cost. When a background agent finds the brain broken, it stops and leaves a one-line `.problem` note, which `status` lists.

```bash
node .agents/skills/brain-done/scripts/auto-done.mjs status       # what it did and is doing
node .agents/skills/brain-done/scripts/auto-done.mjs undo-dream   # take the last dream back
node .agents/skills/brain-done/scripts/auto-done.mjs schedule     # hourly run, for tools without hooks
```

## Updates from the template

This template keeps improving. Your brain follows it without losing your own content:

- `AGENTS.md` has a `Template:` line with this repository and the commit you last synced.
- Once a day, at the start of a session, the brain checks the template in the background; when there is something new, the agent tells you in one line.
- `brain-update` (or "update my brain") lists what changed in the skills, hooks and generic rules, then applies what you pick. `brain-cleanup` runs the same check once a month.
- A file you never touched is updated as is; a file you changed is merged, keeping your lines; your `## Me` section, areas and projects are never touched.
- Nothing is applied before you say yes, never automatically: an update changes skills and hooks that run on your machine, so you see them first.

## Privacy

Your brain holds personal data.

- Keep its GitHub copy **private**.
- Never push it back to this public template. `brain-init` disables pushing to it, and the automatic save refuses to push while the template is still a push remote.
- Nothing leaves your machine (email, message, post, payment, deploy) without your approval: that rule is written in `AGENTS.md`.
- No secrets in the brain: keys go in `.env*` files, which git ignores.

## Credits

This brain is based on Melvyn Malherbe's (Melvynx) brain setup, and several skills (`brain-cleanup`, `brain-create-project`, `brain-done`, `brain-projects`, `brain-skill-manager`, `brain-connect-tool`, `brain-grill-me`...) are adapted from his ai-maxxing-skills ([public copy](https://github.com/mcissedev/ai-maxxing-skills)), MIT.

## License

[MIT](LICENSE).
