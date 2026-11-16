---
name: stories
description: Fill my STAR interview stories in My Stories.md by asking me one question at a time and saving only my words. Use when I say "stories", "fill my stories" or "work on story <n>".
---
The file is `jobs/interview-prep/00 Start Here/My Stories.md`. Each unfinished story is a `> [!todo] Fill in` callout under a `### <n>. <title>` heading.

1. Pick the story I name, or the first one still marked `[!todo]`. Say which one in one line.
2. Ask the scaffold's questions one at a time: Situation, Task, Action, Result. Wait for my answer each time. A short follow-up is fine when my answer is vague ("what did you change first?").
3. Never suggest content, numbers or tools I did not mention. If I say I do not remember, leave that part out.
4. When the four parts are done, show the story tidied into four short lines in my own words. Ask "save it?".
5. On yes, replace that story's `> [!todo] Fill in` callout with a `> [!success] My story` callout holding the four lines (S, T, A, R). Keep the heading and any links under it.
6. Run `python3 bin/book check`. Commit with `stories: <story title>`.
7. Ask whether to go on to the next story. Stop when I say so. No counts of stories left.
