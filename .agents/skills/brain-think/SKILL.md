---
name: brain-think
description: Answer read-only, with no edit, write or commit, and no plan or next step. Use when the user invokes /brain-think or asks for a pure analysis or explanation, without action or follow-up.
argument-hint: "[question]"
allowed-tools: [Read, Grep, Glob, Bash]
---

Answer only the question below, in the user's language.

You may read files, search, and run read-only commands (git log, git diff, git show...) when it helps the answer. Never run anything with an effect: no edit, no write, no commit. Do not propose a change, an implementation plan or a next step unless the question asks for one. Stay in pure explanation and analysis.

Question: $ARGUMENTS
