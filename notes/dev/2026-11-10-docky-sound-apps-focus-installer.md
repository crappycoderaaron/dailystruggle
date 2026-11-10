# 2026-11-10 docky: sound, installed apps, focus, installer

Repo: `crappycoderaaron/docky`, branch `claude/affectionate-faraday-28rql2` (not merged, no PR opened).

## About Docky

Docky is my touchscreen dock for the second monitor on the gaming PC. It is one Windows app (Python backend, a single HTML page shown in its own window) that gives me app tiles, music and sound control, and CPU/GPU temperatures, built so that using it does not pull me out of the game on the main screen. It installs from one `DockySetup.exe`.

Code map:

| File | Job |
|---|---|
| `app/server.py` | Wiring, game detection, temperatures, entry point |
| `app/audio.py` | Master, mic and per-app volume (Windows Core Audio, pycaw) |
| `app/media.py` | Now playing and play/pause/skip (Windows media session API, winrt) |
| `app/apps.py` | Finds installed apps, their icons, launches them |
| `app/winfocus.py` | Keeps focus on the game, moves launched windows to Docky's screen |
| `app/autostart.py` | Start-with-Windows task |
| `app/config.py` | Settings in `%LOCALAPPDATA%\Docky\config.json` |
| `app/dashboard.html` | The whole UI |

## Task

Fix the volume control, show installed programs automatically as icon tiles with a checklist to choose them, stop launches from Docky taking focus from (or minimising) the game, open launched apps on the second screen, pick a better music/sound controller, and rebuild the installer with current tooling.

## Result

Done in code and verified as far as a build server can verify it. Not yet tried on the real PC with a real game, sound card and two monitors (see Open).

## What changed and why

- **Volume.** The old bar was a fixed drawing at 72% with no drag handling, and nothing read the real level back, so it could never move. It now talks to the Windows audio device directly: a draggable slider that shows the true level (also when changed elsewhere), mute, mic mute, and a per-app mixer.
- **Music.** Now-playing title, artist, cover art and play/pause state for whichever player is active (Apple Music, Spotify, a browser tab), using the Windows media session API. Falls back to media keys if that API is unavailable. The old "Recently Played / Made For You / Radio" buttons are gone: they only worked when Apple Music had keyboard focus, which is the opposite of what a dock beside a game needs.
- **Installed apps.** Docky reads the same list the Start menu is built from, so desktop programs, Store apps and Start-menu game shortcuts all appear with their real icons. No more hand-edited install paths in `server.py`.
- **Checklist.** ⚙ opens a searchable list of every installed app. Tick to show, ▲▼ to order, 🖥 to choose whether it opens on Docky's screen. Web links (name + URL) are added in the same place.
- **Focus.** Docky's window no longer takes keyboard focus when touched. When something is opened from Docky while a fullscreen app or a known game has focus, focus is handed straight back. Ghost Recon Breakpoint (`GRB.exe`, `GRB_vulkan.exe`) is added to the known games next to Valorant and Apex.
- **Second screen.** A window opened from Docky is moved to the monitor Docky is on, into the space beside Docky when there is room.
- **Installer.** Inno Setup with the modern wizard that follows Windows light/dark mode, 64-bit install in `Program Files\Docky`, start-with-Windows through a Task Scheduler task (no admin prompt at login), WebView2 check, automatic removal of the old "Aaron's Dashboard" install. A `v*` tag publishes the installer as a GitHub Release.
- **Found along the way.** The installer workflow only ran on a branch called `main`, but the repo's branch is `master`, so pushes never built an installer. The page loaded its Socket.IO script from a CDN (no internet meant a dead dashboard). The server let any web page on the PC connect to it and also served its own source files. The ignore file was named `gitignore` without the dot, so it ignored nothing. All four are fixed.

## Checked

- `pytest` on Linux: 29 tests pass. `ruff check .`: clean.
- The UI driven in a headless browser against the dev server: dragging the slider changed the level and the new level came back to every view, mute, per-app slider, music buttons, checklist tick/search/reorder, adding a link, and the chosen tiles surviving a reload.
- "Build Windows installer" workflow, run by hand on the branch, twice, both green: unit tests on Windows, PyInstaller packaging, Inno Setup compile producing `DockySetup.exe`, and the app's own self-test from source and from the packaged exe. The self-test on the Windows runner found 139 installed apps, extracted icons for 15 of the first 15, reached the media session API, and read monitors and windows.

## Points to note

- **Not tested on real hardware.** The build runner has no sound card, one 1024×768 screen and no game. So setting the real volume, the per-app mixer, focus hand-back and moving windows between monitors have only run as code paths, not been seen working. First thing to do after installing: try each one and read `%LOCALAPPDATA%\Docky\docky.log` if something is off.
- **Use borderless / windowed fullscreen in games.** In exclusive fullscreen, Windows itself minimises the game the moment any other window is activated. Docky restores it right away, but there will be a flicker. Borderless avoids it.
- **Docky is not in the taskbar or Alt+Tab** while it is a no-focus window. Close it with the window's X.
- **Typing in Docky only works inside ⚙ settings.** That is deliberate: settings is the one place it accepts keyboard focus (search box, link URL), and focus goes back when Done is tapped.
- **Leave 🖥 off for games and launchers.** It is off by default for names that look like games (Steam, Riot, Ubisoft, Epic and so on); other apps default to on.
- **A web link opens as a tab in the browser that is already open.** Docky then moves that whole browser window to its screen.
- **If Docky fills a small touchscreen,** there is no room beside it, so an app opened on "Docky's screen" covers Docky. ⚙ → "Open apps on" can point at another screen.
- **Still needs admin.** Reading CPU/GPU sensors requires it. Starting from the Start menu shows a UAC prompt; the sign-in task does not.
- **SmartScreen will warn about the installer.** It is not code-signed. "More info" → "Run anyway".
- **Anti-cheat.** Docky does not read or inject into the game. It only asks Windows to give the game window focus back, and it never attaches to the game's own thread. I have not confirmed how Vanguard reacts in practice.
- **Old paths in `APP_LAUNCHERS` are gone.** Tiles are now chosen in ⚙; the first run pre-ticks Steam, Discord, Valorant, Ubisoft Connect, Apple Music, Spotify and a browser if they are installed.
- **Discord mute/deafen is not wired.** The game-mode MIC button mutes the Windows microphone for everything, not Discord's own mute.
- **`.idea/` is still tracked in git** even though it is now ignored; removing it from the repo is a separate small cleanup.
- The session could not reach `jrsoftware.org`, so Inno Setup syntax was checked against its release notes on GitHub and then by the real compile on the runner.

## Open

- Install on the gaming PC and go through the "not tested on real hardware" list.
- Merge the branch into `master` once it behaves; pushes to `master` then build an installer automatically.
- Add more games to `GAME_PROCESSES` in `app/server.py` as needed.

## Where to get the installer

GitHub → docky → Actions → "Build Windows installer" → latest run on the branch → `DockySetup` artifact. Install and usage details are in the docky repo's `README.md` and `docs/WINDOWS_EXE.md`.
