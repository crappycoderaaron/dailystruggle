---
name: plan
description: Start the day with a top three. Use when the user asks to plan today or says what they want to do today.
---
1. Find the most recent earlier note in notes/daily/ and read its Tomorrow section, if there is one.
2. If the user gave three items, use them. Otherwise show the Tomorrow draft as the suggested top three and ask the user to confirm or change it. If there is no draft, ask for three items.
3. Open today's file in notes/daily/ (named YYYY-MM-DD.md), creating it if missing with a "# YYYY-MM-DD" heading.
4. Write a Top three section as a numbered list. Leave any Done section as it is.
5. Commit with the message "plan: <date>".
