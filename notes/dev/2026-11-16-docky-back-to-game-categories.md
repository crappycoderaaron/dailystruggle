# 2026-11-16 docky: Back to game, app sections, Choose apps

Repo: `crappycoderaaron/docky`, branch `claude/affectionate-faraday-28rql2` (not merged, no PR opened). Follows `2026-11-10-docky-sound-apps-focus-installer.md`.

## Task

Add a Back to game button, sort the installed apps into sections (games, chat, music and so on) with their icons, and put the tick-list of apps in a section that stays hidden until I expand it.

## Result

Done in code. Verified on Linux and on the Windows build runner; still not tried on the real PC with a game running.

## What changed and why

- **Back to game.** One large button at the top of the home, sound and game views. It hands keyboard and mouse back to the running known game; if none is running, to the last fullscreen window that had focus; otherwise to the last app. A minimised game is restored first. The button shows where it will go ("Back to VALORANT") and reads "No game running" when there is nothing to return to.
- **Sections.** Every installed app is sorted into Games, Chat, Music, Browsers or Other from its name and Windows app id. The home screen shows the chosen tiles under those headings; web links get their own.
- **First run.** Pre-picks installed games (up to 12), chat apps, music apps and one browser.
- **Choose apps.** The tick-list moved out of ⚙ into a collapsed "Choose apps" section at the bottom of the home screen. Expanded, it takes the whole height: search box, apps grouped by the same sections, tick, ▲▼ to reorder within a section, 🖥 for "open on Docky's screen". ⚙ keeps web links, the focus option, the target screen and Rescan.
- **Call of Duty** (`cod.exe`) added to the known games.

## Checked

- `pytest` on Linux: 36 tests pass. `ruff check .`: clean.
- UI driven in a headless browser at 480×800: sections render, the chooser expands and collapses, ticking adds a tile to the right section, reorder stays within a section, a link appears under Web links, and the Back to game button shows both its states.
- "Build Windows installer" workflow run by hand on the branch: green, including the packaged app's self-test, which now also runs the Back-to-game lookup and the app sorting against real Windows windows and the real installed-app list.

## Points to note

- **Icons were already real on Windows.** The coloured letters in my earlier screenshots came from the Linux test run, which has no Windows icons. A letter on the real PC means Windows gave no icon for that app; the app id is written to `%LOCALAPPDATA%\Docky\docky.log`.
- **The sorting is by name.** A game Docky has not heard of lands in Other unless it is a Steam shortcut. It can still be ticked there; new names go in `_CATEGORY_HINTS` in `app/apps.py`.
- **Back to game recognises a game by its process name** in `GAME_PROCESSES` (`app/server.py`): Valorant, Ghost Recon Breakpoint, Apex, Call of Duty. For any other game it falls back to the last fullscreen window, which works for borderless games too.
- **`cod.exe` is my best knowledge of the Call of Duty process name**, not checked on a PC with the game installed. If the game-mode header does not appear, check Task Manager for the real name.
- **Borderless / windowed fullscreen is still the mode to use.** Windows has one keyboard focus across all monitors, so touching Discord on the second screen takes focus from the game; Back to game is the way back.
- **Typing in Docky** works only while Choose apps or ⚙ is open.
- **Not built:** using Docky from a phone over Wi-Fi, and popping up the touch keyboard automatically. Both were discussed and are possible; the phone route needs a pairing code first, because Docky runs as admin.

## Open

- Install on the gaming PC and try: Back to game from Discord in a borderless game, and from a minimised exclusive-fullscreen game.
- Decide on phone access.
