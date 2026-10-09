---
name: week
description: Sum up the week's daily notes into a weekly review. Use when the user asks for a weekly review or a summary of the week.
---
1. Pick the ISO week: the current one, or the week the user names.
2. Read that week's files in notes/daily/. If there are none, say so and stop.
3. Write notes/weekly/YYYY-Www.md with these sections:
   - Done: what got done, grouped by theme, in plain bullets.
   - Carried: items that moved from day to day, listed without comment.
   - Next week: a short draft of what could come next.
4. No scores, counts, percentages, streaks or ratings. Describe in words only.
5. Commit with the message "week: YYYY-Www".
