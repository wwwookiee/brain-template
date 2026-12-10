---
name: init-brain
description: First-time setup of a blank brain through an interview (who the user is, their work, areas of life, current projects, tools, goals, rules), then fills AGENTS.md, creates the hubs and first projects, and saves the brain privately. Use when the user types /init-brain, says "initialise mon brain", "set up my brain", or when the `## Me` section of AGENTS.md still holds placeholders.
argument-hint: "[anything to start from, e.g. a short bio]"
metadata:
  internal: true
---

Turn this blank brain into the user's own, so every future agent knows who they are, how they work and where each piece of work goes. Talk to the user in their language, without jargon (never say "slug", "frontmatter", "hub" or "repo" to them: say "area", "folder", "copy on GitHub"). Write every file in English; names (people, products, tools) stay as they wrote them.

1. **Read.** Read `AGENTS.md`. When its `## Me` section is already filled, say so in one line and offer to update only what changed instead of starting over. Note what the argument and the conversation already answer: never ask it again.
2. **Interview.** How to talk to them goes in `## Me`; it also goes in the `## Output style` section of `~/.agents/AGENTS.md` (create the section, change nothing else) only when they want it in every folder, not just the brain.

   Questions: One short question per message, each with an example or choices, in this order. Accept short answers, "skip" and "I don't know"; move on without insisting. Reformulate a vague answer back in one line only when it changes where things go.
   1. Your first name, and the language I should answer in.
   2. What you do: job, business, products or clients, in a few sentences. (for example "freelance designer, 3 regular clients, I sell a Notion template")
   3. Where you are based (city, country), for dates and the timezone.
   4. Are you comfortable with code and the terminal? "Not at all", "a bit", "I'm a developer (which languages?)".
   5. How should I talk to you? (short and direct / detailed; formal or casual; anything that annoys you in AI answers)
   6. The big areas of your life and work you want to organise. (for example "my agency, my SaaS, my health and finance, my job search") Each one becomes an area folder.
   7. The projects already in progress, each in one line with where it stands. (for example "website for client X, almost done") "None" is fine.
   8. The tools you use every day (email, calendar, notes, chat, task manager, code hosting) and which ones agents may read.
   9. Your goals for the next 3 to 12 months, even rough.
   10. What I must never do without asking you. Default: nothing leaves this computer without your OK (email, message, post, payment, push, deploy). Anything you want to pre-approve, like saving the brain to GitHub after each session?
   11. Do you want a private copy of the brain on GitHub (backup, access from other machines)? Yes / no / later.
3. **Confirm.** Show in 5 to 8 lines what you will write: the `## Me` summary, the areas with their folder names (lowercase, dashes), the first projects and where each goes. Apply corrections, then go on without asking again.
4. **Write `AGENTS.md`.** Rename the title to `# <Name>'s brain`. Replace the placeholder lines of `## Me` (rename the section to the user's first name) with short factual bullets: who they are and what they do, location and timezone, tech level and how to talk to them, everyday tools (and which agents may read), goals ("Goals: to fill" when skipped), never-without-asking rules and any pre-approved exception with today's date. Replace the Hubs list with one line per area (`<folder>/`: what goes there, and the main sub-projects), keep `perso/` only when they named personal life, and list standalone projects (projects that fit no area). Touch nothing else in the file.
5. **Create the folders.** For each area, `projects/<area>/About.md` from the `create-project` skill's [references/about-md.md](../create-project/references/about-md.md): one paragraph saying what the area covers and what it does not. For each project in progress, create it like the `create-project` skill does, without its interview: `About.md` filled only with what the user said ("To fill" otherwise), `Roadmap.md` only when they gave next steps. No empty folders, no `notes/` files yet.
6. **Global rules.** The rules for every folder live in one file, `~/.agents/AGENTS.md`, read by both tools: Codex through `~/.codex/AGENTS.md`, Claude Code through an import in `~/.claude/CLAUDE.md`. Set it up without losing anything the user already has:
   1. Create `~/.agents/AGENTS.md` when missing. Add or update its `## Brain` section with the absolute path of this folder.
   2. When `~/.codex/AGENTS.md` is a real file with content, copy that content into `~/.agents/AGENTS.md` (skip what is already there), `trash` the file, then link it: `ln -s ~/.agents/AGENTS.md ~/.codex/AGENTS.md`. Create `~/.codex/` only when Codex is installed.
   3. Make sure `~/.claude/CLAUDE.md` holds the line `@<absolute path of ~/.agents/AGENTS.md>` (create the file when missing, change nothing else in it).
7. **Save.** If the folder is not a git repository, run `git init -b dev`. Trash `README.md` and `README.fr.md` (they only explain the template, and `/cleanup` flags any loose file at the root). If `origin` points to the public template this brain came from, keep it only to fetch updates and make pushing to it impossible, since the brain now holds personal data: `git remote rename origin template` then `git remote set-url --push template DISABLED`. Write its address and the commit you started from in the `Template:` line of `AGENTS.md` (`git rev-parse --short HEAD` before your own commit). Commit everything with `git add -A` and `init: brain for <name>`. When they want a GitHub copy, ask in one line to create a **private** repository named `brain` with `gh repo create <name> --private --source . --push` (stop and tell them to run `gh auth login` when `gh` is not signed in); never create a public one.
8. **Check the automatic save.** `/done` runs on its own through the hooks in `.claude/settings.json`, which need `node`. Codex reads the same hooks from `.codex/hooks.json`, after the user trusts them once with `/hooks` in Codex. Run `node --version`; when it is missing, tell the user in one line that the automatic save needs Node.js, and how to install it for their system.
9. **Report.** In 3 to 5 lines: what the brain now knows, the areas and projects created, and how to use it ("load project X", `/create-project`, `/done` at the end of a session). Offer to start on the first project right now.
