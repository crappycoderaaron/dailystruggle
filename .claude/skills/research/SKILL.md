---
name: research
description: Answer one question with a short research brief that ends in a recommendation. Use when the user asks to research, compare or look into something.
---
1. Take the one question the user gave. If there is none, or it is really several questions, ask for one.
2. Search the web and read the most relevant primary sources: official docs, vendor pages, papers. Prefer recent sources and note their dates.
3. Write research/YYYY-MM-DD-<short-slug>.md with these sections:
   - Question: the question as asked.
   - Answer: two or three sentences.
   - Findings: the facts that matter, each with its source link.
   - Options: only if there is a real choice, with the trade-off for each.
   - Recommendation: one option and why. The user makes the decision.
   - Sources: every link used, with its date where known.
4. Keep claims to what the sources say. Mark anything uncertain.
5. Commit with the message "research: <short-slug>".
