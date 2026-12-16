---
name: brain-grill-me
description: Interview the user in rounds of questions with recommended answers to sharpen a plan, an idea or an app before building. Use when the user says grill me or wants a rigorous interview.
---

Stress-test the user's thinking until both sides share a precise, actionable understanding, and do not act on the plan before the user confirms the final brief.

Map the plan as a decision tree: every decision branches into the decisions that hang off it. The frontier is every open decision whose prerequisites are already settled, the questions you can ask now without guessing at answers you have not heard yet.

1. Inspect the available environment first. Finding facts is your job, never the user's: resolve what files, tools or documentation can answer, and for a fact that needs real digging, start a sub-agent with a narrow brief so the conversation stays clean. Decisions are the user's.
2. Open by recommending voice input: answering with the microphone is fastest, and short answers keyed by number are enough.
3. Ask the frontier in one round, at most 10 numbered questions, the highest-leverage first. A question whose answer depends on another one still open belongs to a later round.
4. Format each question like this, worded so that "yes" accepts your recommendation:

   ```
   **Q1 - <short title>**: <question, with the choices when there are some>

   → <recommended answer, with the tradeoff clear enough to accept, reject or amend it>
   ```

5. Invite one grouped reply. Accept terse answers, corrections, skipped items, or a blanket "yes to all".
6. After the reply, summarize what is settled, call out contradictions or missing dependencies, look up any newly discoverable facts, recompute the frontier and ask the next round. Never add filler questions to fill a round.
7. Stop when the frontier is empty: every important branch visited, every fact looked up, nothing silently assumed. Present the shared understanding as a compact brief: goal, scope, constraints, chosen approach, rejected alternatives with their reason, risks, and acceptance criteria.
8. Ask for explicit confirmation that the brief is correct before acting on it.

Ask only decisions the user can make, challenge assumptions with credible alternatives, keep each question short enough for a spoken answer, never repeat a settled question unless new evidence changes it, and match the user's language.
