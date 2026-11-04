---
name: book
description: Answer from my Interview Prep Book in jobs/interview-prep/. Use when I ask about a topic from the book, say "from my book", "revise <topic>", "explain <topic> for interview", or "quiz me on <topic>".
---
The book is an Obsidian vault of Markdown notes. Read it only through `python3 bin/book` (commands: `find`, `show`, `links`, `qa`, `check`). Reading never changes a file.

## Explain (the default)
1. Run `python3 bin/book find "<topic>"`. Read the best one or two notes with `show`. Follow `links` one hop only if the question needs it.
2. Answer in this order: the brief definition, the key points, a short example only if it helps, then how it ties to my real work. Take the last part from the note's experience callouts and `My Stories.md`.
3. Name the note path or paths you used.
4. Label anything you add that is not in the book as "not in the book".
5. Never present anything on the "Do not claim" list in `My Stories.md` as my experience.

## Quiz
1. Get the questions and answers from `python3 bin/book qa "<note>"`.
2. Ask one question at a time and wait for my attempt.
3. Then show the book's answer and review my attempt in plain words: what I got and what I missed.
4. No scores, tallies, streaks or percentages. Stop when I say so. Do not comment on questions I skip.

## Not in the book
1. If `find` returns nothing, say so plainly and answer briefly, labeled "not in the book".
2. Offer to add a note. Write one only if I say yes. Use the same template and frontmatter (`title`, `tags`, `aliases`) as the other notes, place it in the matching folder, add a row to the Contents table in `Home.md`, and run `python3 bin/book check`. Commit with the message "book: <note name>".

## Always
- Only write to `My Stories.md` with words I give you. Never fill a `[!todo]` with invented experience.
- Never rename a note file: Obsidian links point by note name.
