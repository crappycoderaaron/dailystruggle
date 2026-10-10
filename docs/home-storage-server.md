# Plan: my own storage server and a throw-and-fetch app

2026-10-10 · @Aaron · proposal to review later, no action taken

## Goal

Host a set-aside part of my PC's disk as my own NAS-like store for personal data, so I can move off other cloud platforms. Build an app that sends files to the server and gets them back. It should work with the dailystruggle functions and, later, with TwentyOne.

## Idea

- Set aside space: a dedicated folder, partition or volume on the Fedora PC, not the whole disk.
- A server on top of it that I can reach from my other devices.
- An app (the interface) to put things in and take things out.
- Private remote access that does not open ports to the internet.
- A backup of the stored data, because one disk is not a safe home on its own.
- It supports the account cleanup: `accounts/inventory.csv` already marks what to keep, move or delete, and the "move" rows are what this server would take.

## What would live there

Files I now keep on other clouds: documents, photos, exports from accounts I am leaving. The Git repo stays the record for notes, logs and workflows and is not replaced by this server.

## Guardrails

- No secrets, ID numbers or bank details in the repo. Server settings in the repo name environment variables only.
- Nothing here reminds or scores. The app and server act only when I use them.
- The server is reached through a private network, not exposed to the public internet, unless I decide otherwise on purpose.

## Options

The three ways to get there are compared in `research/2026-10-10-home-storage.md`, which ends in a recommendation. Nothing is chosen yet.

## Open questions

1. How much disk space to allot, and on which drive?
2. Which devices need to reach it: phone, laptop, both? Is iOS involved?
3. Does the PC stay on all the time, or only when I am using it?
4. Where does the backup go?
5. Do I want the app for the CV-building value, or just to use the storage?

## Not decided

No software installed, no disk changed and no app started. This file only records the intent.
