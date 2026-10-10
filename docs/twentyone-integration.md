# Plan: dailystruggle as a function of TwentyOne

2026-10-10 · @Aaron · proposal to review later, no action taken

## Goal

TwentyOne is my own local AI assistant. I want everything dailystruggle does (daily plan, shutdown, weekly review, research briefs, and the job, account and baseline systems that come later) to be a function of TwentyOne. When I build an interface for TwentyOne, those functions are already in it and run on a local model I own.

## Idea

- dailystruggle stays the plain-file record: Markdown, CSV and YAML that open without any AI.
- Each workflow is already a skill folder in `.claude/skills/`. TwentyOne loads those same folders instead of copying them, so the logic lives in one place.
- File handling, counting and formatting stay in scripts. The model only judges and drafts, which keeps each job small enough for a local model (roadmap, "How a workflow stays portable").
- Anything from outside the repo goes through an MCP server, so TwentyOne and Claude Code can both call it. A small MCP server over the repo (read note, write note, append row) would be the single door for the interface.
- The interface later calls the same skills by name. Swapping the engine changes the one line that picks it, nothing else.
- The rules in `AGENTS.md` carry over: no secrets in the repo, never remind or score, nothing runs unless I call it.

## What I do not know yet

TwentyOne was not readable when this was written, so nothing below is assumed about it.

- What it is built with, and how it loads tools or skills today.
- Which local model it runs and on what hardware.
- Whether it already has a plugin or tool format that skills would need to map onto.
- Where the interface will run: desktop, browser or phone.

## Questions to answer when I review

1. Should TwentyOne read this repo directly on disk, or go through the MCP server only?
2. Do the skills stay in `.claude/skills/`, or move to a neutral folder both engines read?
3. Which skill goes first as the test? The roadmap's check is: the same skill runs by hand, through the runner, and on a small model.

## Not decided

No code, no merge of repos and no change to the skills has been made. This file only records the intent.
