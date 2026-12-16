---
name: brain-update
description: Bring the updates of the template the brain came from (skills, hooks, generic rules) into the brain, keeping the user's own changes, and apply only what they approve. Use when the user types /brain-update, says "mets à jour mon brain", "update my brain", "nouvelle version du template", or a session start says template updates are available.
metadata:
  internal: true
---

Keep the brain's tools in step with the template it came from, without ever losing the user's own content. The brain is the folder named in the `## Brain` section of `~/.agents/AGENTS.md` (default `~/brain`): read its `AGENTS.md` first. Talk to the user in their language, without jargon (say "the template" and "your changes", never "remote", "merge" or "commit"). Nothing changes before the user says yes, and nothing is ever pushed to the template.

1. **Check.** Read the `Template:` line of `AGENTS.md` (address, branch, synced commit). When it is missing, the brain was made before updates existed: say so, and offer to add the line with the template address, branch `dev` and the commit the brain matches best (ask when unsure), then stop. When the `template` remote is missing (a brain cloned on another machine), add it from that address and make pushing to it impossible: `git remote set-url --push template DISABLED`. Run `git fetch template <branch>`; when it fails (offline, no access), say so and stop. `git log --oneline <synced>..template/<branch>` lists what is new; nothing means the brain is up to date: say it in one line and stop.
2. **Audit.** Only the files the template ships count: `.agents/skills/`, `.claude/`, `.codex/` and the generic rules of `AGENTS.md`. For each file changed since the synced commit (`git diff --stat <synced> template/<branch> -- .agents .claude .codex AGENTS.md`):
   - not changed in the brain since then (`git diff <synced> HEAD -- <file>` is empty): take it as is;
   - changed on both sides: merge, keeping the user's own lines (`git merge-file`, then read the result);
   - a new skill: add;
   - a skill removed from the template: ask (archive or keep).
   - since 2026-12-16 the brain keeps its rules in `## Brain rules` of its `AGENTS.md` and writes nothing in the global rules but `## Brain`: when `~/.agents/AGENTS.md` still has an `## Output style` written by an older `/brain-init`, offer once to move those lines into `## Brain rules` and remove the section from the global file; do it only on their yes.
   - a skill renamed in the template (`git diff -M --name-status` shows `R`; on 2026-12-15 every skill became `brain-<name>`: `done` → `brain-done`, `update-brain` → `brain-update`, `init-brain` → `brain-init`...): rename the brain's folder with `git mv`, its `name:` and every reference to the old name in the brain's skills and `AGENTS.md`, then apply the change like any other file; the user's own skills keep their name unless they want the prefix too. A renamed `brain-done` changes the hook paths in `.claude/settings.json` and `.codex/hooks.json`: take them with it.
   In `AGENTS.md`, bring in only the changes to the generic rules (Layout, the rules of Projects, Hygiene, the Skills list); never touch the user's own section, their hubs and projects, or the `Template:` line itself. Never bring in `README.md`, `README.fr.md`, `LICENSE`, `projects/`, `notes/` or `brain-init`'s first-time steps into an existing brain. Read every new or changed hook and script before proposing it: it runs on the user's machine, so flag anything that sends data out, deletes files or runs commands the template did not need before.
3. **Propose.** One short numbered list in the chat, one line per file with what it changes, from the template's commit messages and the diff. Say which numbers you recommend and ask in one message: "all", the numbers, or "none".
4. **Do** only what they picked: `git checkout template/<branch> -- <file>` for an untouched file, the merged result otherwise, by hand in `AGENTS.md`. Then set the `Template:` line to `git rev-parse --short template/<branch>`, even when the user turned some changes down, so they are not proposed again.
5. **Save.** Commit only the files you changed with `update: template <short commit>: <what changed>`, and push when the brain has its own GitHub copy. Never push to the template.
6. **Report.** In 2 or 3 lines: what changed, what was turned down, and that a new session picks up the updated skills and rules.

`/brain-cleanup` runs steps 1 and 2 as part of its monthly audit and lists the result in its Updates group; it applies them with step 4.
