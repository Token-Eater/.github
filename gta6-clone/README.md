# Grand Theft Otto VI 🚗💨

A tiny open-world crime game in the spirit of the classic top-down *GTA 1/2* era —
built as a single self-contained HTML file with zero dependencies and 100% original
assets (everything is drawn procedurally on a canvas).

> This is an original homage, not a clone of any Rockstar game. No Rockstar code,
> art, names, or assets are used.

## Play

Open `index.html` in any modern browser. That's it — no build step, no server needed.

## Controls

| Key | Action |
|-----|--------|
| `W A S D` / arrow keys | Walk / drive |
| `E` | Enter or exit the nearest car |
| `Space` | Handbrake |

## Features

- **Open city** — a 40×40-tile procedurally decorated city with roads, buildings, parks, and a waterfront
- **Carjacking** — walk up to any car and press `E` (this is a crime, and the game treats it as one)
- **Traffic & pedestrians** — AI cars follow the road grid; pedestrians wander and panic when you speed at them
- **Wanted system** — commit crimes to earn up to 5 stars; police cruisers spawn and ram you until the heat dies down
- **Delivery missions** — drive to the pulsing yellow marker to earn cash; a new job spawns each time
- **HUD** — cash, wanted stars, health bar, and a live minimap with police blips and the mission marker
- **Wasted** — lose all your health and you respawn downtown, $100 lighter

## Tech

Plain JavaScript + `<canvas>`, ~600 lines, one file. Tile-based collision, simple car
physics with speed-dependent steering grip, axis-separated wall sliding, and a
distance-culled tile renderer.
