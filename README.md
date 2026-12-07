# Toastmaster Timekeeper

Unofficial speech timer for Toastmasters-style meetings (not affiliated with Toastmasters International).
**Beta (live):** https://thjimmyyang.github.io/toastmaster-timekeeper/ (GitHub Pages, repo `thjimmyyang/toastmaster-timekeeper`).
To publish an update: bump `CACHE` in `sw.js`, then commit and push to `main`; Pages rebuilds in about a minute.

## Files
- `index.html`: the whole app (HTML, CSS, JS in one file)
- `manifest.webmanifest`, `icon*.png`, `icon.svg`: install to home screen
- `sw.js`: offline cache (only works over https or localhost). Bump `CACHE` in it when the app changes, so phones pick up the new version.

## Run locally
`python3 -m http.server 8791` in the `toastmaster` folder, then open http://localhost:8791/timer-app/

## Keys (laptop)
Space/Enter start-pause · R reset · ←/→ −/+10 s (Shift: 1 s) · S save to report · H hide clock · F full screen · 1–9 first nine roles · ⌘K / Ctrl+K quick actions · Esc leave focus view

## Version 1 (8 Dec 2026)
Full-screen green/yellow/red, flashing over time (red + 30 s), presets (1–2, 2–3, 4–6, 5–7, Gen Eval 5–6, 8–10, custom),
start from any time (Set time…, ±1 s, ±10 s), dark/light theme, focus view, hide clock, contest ±30 s grace,
optional beep + vibrate, screen kept awake, report with copy/share, offline + installable.

## Version 2 (8 Dec 2026)
- Design pass after the "Fable 5.2 kills AI slop" reel (instagram.com/reel/DgdENCRO_e0): warm neutrals instead of slate/purple,
  serif wordmark, mono uppercase section labels, black/white primary button whose hover shows the next signal time,
  frosted panel, options folded into an accordion, ⌘K command palette.
- Roles from the club agendas (8 Dec Christmas finale, 10 Nov): Speech 5–7, Ice Breaker 4–6, Introduction 1–2, Evaluation 2–3,
  Table Topics 1–2, General Evaluator 5–7, Timekeeper's report 2–3, Grammarian's report 2–3, Word of the Day 1–2,
  Memory Master 4–5, Joke Master 3–4, Educational 5–7, Toastmaster welcome 1–2, Meeting close 1–2.
  Edit roles: add, edit (optional yellow; default halfway), delete, restore defaults. Saved on the device.
- "Started late?" row: type 2:00 and Set, or ±10 s.
- Tested in the preview at 1280×760 and 375×812 (phone emulation). Still to test on a real phone once it is online.

## Version 3 (8 Dec 2026)
- Signal colours: 4 choices per colour (Classic, Deep, Bright, colour-blind safe from the Okabe–Ito set:
  blue #0072B2 / yellow #F0E442 / vermilion #D55E00), plus one-tap palettes. Text colour adapts for contrast.
- "Focus view" renamed **Speaker view** (key V): hides the controls, centres a larger clock.
- Default order starts Introduction, Speech, Evaluation.
- Role picker, three layouts in Options: Top 3 + More (default; "More roles" opens a searchable sheet), Grid, Dropdown.
- Role lists: Taupo Toastmasters 2441 (default; includes Memory Master, Joke Master, Word of the Day),
  Standard club meeting, Speechcraft course. New list / Duplicate / Rename / Delete list / Restore a built-in list.
  Roles can be reordered (↑) so a club's most-used three become the quick buttons.
- Tested at 1280×800 and 375×812: roles, lists, colours, More sheet, Speaker view. No console errors.

## Version 4 (8 Dec 2026): solid "B + C" layout
- No transparency or blur over the signal: solid panel and dialogs, flat background, instant colour change (classic colours).
- While timing (Start pressed): the panel hides; the screen is pure colour + a large clock + three solid white buttons
  (reset, pause/resume, ☰ show all controls). Text on the buttons uses a dark shade of the current signal colour.
  Reset or saving to the report brings back the idle screen. Speaker view removed (this replaces it). Key M toggles the panel.
- Tested at 375×812 and 1280×800: green, yellow, red, menu peek, pause, reset. No console errors.
