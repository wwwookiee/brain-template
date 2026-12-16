---
name: brain-brainstorm
description: Deep research on a topic or decision with parallel agents, a skeptical second pass and several points of view, ending in a recommendation with confidence levels and the strongest counter-argument. Use for thorough topic exploration, decision-making research, or when you need battle-tested conclusions.
argument-hint: "[-e] [-f] [--file] <topic or question>"
---

Research the topic below until you can give a recommendation you would defend, with an honest confidence level and the best argument against it. Reply in the user's language. Every key claim carries its source.

Flags, removed from the topic before you start:
- `-e` (economy): do the searches yourself with WebSearch, Context7 and Grep/Glob instead of starting sub-agents. Cheaper, less context.
- `-f` (fast): skip the challenge pass (step 2) and use three points of view instead of five.
- `--file`: save the final result to the project's `output/brainstorm-<topic-slug>-<YYYY-MM-DD>.md` (`.tmp/brainstorm-<topic-slug>-<YYYY-MM-DD>.md` when no project fits) and give the path.

If the topic is ambiguous enough that the research would go in the wrong direction, ask one short question first; otherwise start.

1. Explore wide. Work out the core question, the adjacent areas that could change the answer, and who has a stake in it. Then gather the landscape: current practice and approaches with their trade-offs, what changed in the last 12 months, real-world cases, and the people or sources whose views carry weight. Without `-e`, start the searches as sub-agents in one message so they run in parallel, each with a narrow brief and a compact result back: web research (`websearch`), official docs when the topic is technical (`explore-docs`), and this codebase or brain when it is relevant (`explore-codebase`); when one of these agent types does not exist, use a general one. Keep tangents that could matter; do not judge yet.
2. Challenge what you found (skip with `-f`). For each main finding, ask what evidence backs it, who benefits from it being true, and whether it rests on one source, a small sample, survivorship or recency. Search on purpose for the other side: failures, criticisms, hidden costs, experts who disagree, what the usual discussions leave out. Change your view where the evidence says so, and note which findings got stronger, weaker or reversed.
3. Weigh it from several points of view: what works in practice and the 80/20, the ideal without constraints and whether the gap is worth closing, what could go badly wrong and what would make this wrong, what a veteran would prioritize and the mistakes newcomers make, and the naive questions everyone skips ("why not just…?"). With `-f`, keep the practical, the risk and the veteran views. Look for where they agree (the strongest signal) and where they pull apart (the real trade-off). Use a quick targeted search when a view needs evidence.
4. Conclude. Give the result in this order:
   - What was covered, in two lines (mode, main areas, rough number of sources).
   - The key insights, each with its confidence and the evidence behind it.
   - The recommendation: specific, never a bare "it depends", with the trade-offs accepted, its overall confidence, and what would raise or lower it.
   - The contrarian view: the strongest case against the recommendation, stated as well as its best defender would, and when it would be right.
   - Open questions and the assumptions to validate, with how.
   - Next actions: what to do this week, and the check to run before committing fully.
   - The sources and what each contributed.

Confidence is High when independent sources agree, the finding survived the challenge and the points of view converge; Medium when the evidence is good but has gaps or the views diverge; Low when evidence is thin, views conflict or key assumptions are untested. Say plainly where you are unsure rather than covering it with confident wording.
