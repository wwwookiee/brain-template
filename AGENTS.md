# My brain

Personal command center, run by agents. Everything is organised by **project**. Claude Code and Codex both read this file natively, so it is the single guide for every agent. Never create a `CLAUDE.md`.

## Me

- Who I am, what I do, where I am based (timezone).
- Products or businesses I run.
- Tech level and the tools I use every day.
- Never without asking: nothing leaves the machine without approval (email, message, post, payment, push, deploy).
- Goals: to fill.

## Layout

- `AGENTS.md`: this guide.
- `projects/`: one folder per project, each with its `About.md`.
- `notes/`: `journal/` (one file per day, `YYYY-MM-DD.md`), `ideas/` (ideas not yet started), `todos/` (loose todos not tied to a project), `resources/` (lasting knowledge that belongs to no project: a tool sheet, a how-to, a reading summary, one file per topic).
- `.agents/skills/`: the brain skills, only for this folder; `.claude/skills` is one link to it.
- `archives/`: finished projects, read-only (created with the first archive).
- Global rules (every folder, not only the brain): `~/.agents/AGENTS.md`, the single source; `~/.codex/AGENTS.md` links to it and `~/.claude/CLAUDE.md` imports it. It belongs to the user: the brain only keeps its `## Brain` section there, and its own rules live in `## Brain rules` of this file.
- Template: `https://github.com/wwwookiee/brain-template` (branch `dev`), synced at `<commit>`. The generic skills and rules come from there; `/brain-update` brings in its updates (a session start says when there are some, and `/brain-cleanup` checks them monthly).
- `.tmp/`: scratch, logs, screenshots, delete freely (created when needed, ignored by git).
- Optional: open the brain as an Obsidian vault to read, search and tick roadmaps (`.obsidian/` is git-ignored).

Nothing else belongs at the root. No loose files, no new top-level folders. Never create a folder before there is something to put in it.

## Projects

Every piece of work belongs to a project folder in `projects/<slug>/` (lowercase, dashes). Before creating one, look for an existing project or hub that fits.

Hubs (sub-projects go inside, not next to them):

- `perso/`: health, finance, home, travel (only once there is something personal)

Standalone projects: none yet.

Each project has:

- `About.md` (required): status + what it is, key ids/links, current state. Read it first, update it when something important changes.
- `Roadmap.md` (optional): plain checkbox todo list, only if the project has real open tasks.
- `files/` for text notes, `assets/` for inputs, `output/` for deliverables, each created with its first file only.

Status lifecycle: `active` while working, `paused` when parked, `done` when shipped. A `done` project moves to `archives/<slug>/` (keep the folder intact).

## Hygiene

- A todo for a project goes in its `Roadmap.md`. An idea not yet started goes in `notes/ideas/`, a loose todo in `notes/todos/`, knowledge worth keeping that belongs to no project in `notes/resources/<topic>.md` (add to an existing topic file before creating one). Knowledge about one project stays in that project.
- A process to repeat later becomes a skill (with `brain-skill-manager`), never a saved prompt: no `prompts/` folder.
- One fact, one place. Update `About.md` or an existing file before creating a new one.
- Every decision is written with its reason in the project's `About.md` (`## Decisions`), and so is every option that was rejected, so no agent redoes it. Read those lines before proposing a change.
- No per-step reports, status dumps or `final-v2.md` files. When a task is finished, fold the useful result into `About.md` and delete the rest.
- Every skill that says "push" means the brain's own private copy only. Never push to the public template (`git remote -v` shows `brain-template` for push): do not push, and point the user to `/brain-init`.
- Scratch, screenshots and logs go in `.tmp/` or the project `output/`, never at the root.
- File names: `Title Case.md` or lowercase-with-dashes, `.md` for text.
- Delete by moving to the trash, never permanently. Archive instead of deleting anything with value.
- When you notice duplicates or a project living outside its hub, move it and fix the paths that pointed to it.

## Skills

The brain skills live in this folder: `.agents/skills/<name>/`, the single source (`.claude/skills` is a link to it, never real copies there). A skill only for the brain goes here too; one wanted in every folder goes in `~/.agents/skills/`. Every skill here is named `brain-<name>`, because Claude Code loads a global skill (`~/.claude/skills`) before a project one of the same name; the prefix keeps them apart. Create or fix a skill with `brain-skill-manager`.

- `/brain-init`: first-time setup, an interview that fills `## Me`, the hubs and the first projects. Run it once on a blank brain.
- `/brain-create-project`: a short interview, then the project folder with its `About.md` and `Roadmap.md`. Use it for every new project.
- `brain-projects`: load, list or archive a project ("load project X").
- `/brain-done`: at the end of a work session, updates the project's `About.md` (with the reason behind each decision), `Roadmap.md` and today's journal, then commits the brain. When the user forgets, it runs on its own in the background about 20 minutes after the conversation goes quiet.
- `brain-dream`: consolidates recent knowledge, merges duplicate facts.
- `brain-setup-node` / `brain-setup-github`: install Node.js (needed by the automatic save) or Git and the GitHub CLI (for a private copy of the brain).
- `/brain-cleanup`: proposes what to archive, merge or move. Offer it when `projects/` holds projects untouched for 60 days.
- `/brain-update`: brings in the template's new skills, hooks and generic rules, keeping the user's own changes, after their yes. Offer it when a session start says template updates are available.
- `brain-skill-manager`: install, update, create or fix a skill.
- `brain-connect-tool`: connect a tool (Notion, Stripe...) to every agent through its CLI or a small API CLI, then a skill.
- `brain-grill-me`: an interview in batches of questions to sharpen a plan or an idea before building.
- `brain-brainstorm`: deep iterative research on a topic, with parallel agents and a skeptical synthesis.
- `brain-show-me`: explain a topic with the smallest diagram or HTML page that makes the point.
- `/brain-think`: read-only answer, no edits and no next steps.
