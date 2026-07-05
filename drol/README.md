# DROL '83 — a playable homage

A from-scratch, single-file HTML5 tribute to Brøderbund's 1983 maze shooter
*Drol*. All code, pixel art, level layouts, and sounds here are original —
nothing is copied from the original game.

## Play it

Open [`index.html`](index.html) in any modern browser — no build step, no
dependencies, works offline. Quick options:

```sh
# from the repo root
open drol/index.html            # macOS
xdg-open drol/index.html        # Linux
```

or serve it: `python3 -m http.server` and visit `http://localhost:8000/drol/`.

Works on touch devices too — an on-screen D-pad and fire button appear
automatically.

## How to play

You pilot a small rescue-bot through a wrap-around brick catacomb.

| Control | Action |
| --- | --- |
| Arrow keys / WASD | Fly in four directions |
| Space | Fire (max two bolts on screen) |
| Enter / tap | Start |

- **Rescue** the boy, the girl, and their pet by touching them (+500 each).
  Save all three to clear the sector and advance.
- **Zap** purple creepers (+100) that patrol the floors and red darts (+150)
  that streak across the screen.
- **Dodge** the junk raining down the shafts — axes can be shot (+50),
  steel slabs cannot.
- **The magnet** latches under a floor and drags you toward it. Three hits
  break it (+300). Don't get reeled in.
- 3 lives. Each sector is faster and meaner than the last. Hi-score is kept
  in your browser's local storage.
