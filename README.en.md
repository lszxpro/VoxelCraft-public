[🇧🇷 Português](README.md) | 🇺🇸 **English**
# VoxelCraft

> Prototype in development

A 3D voxel sandbox game that runs straight in the browser, built with Three.js.

Just to be upfront from the start: this is a prototype I'm building through *vibe coding*. I don't hand-code JavaScript or Three.js myself — I come up with the mechanics, decide what goes in, test everything in the browser, and iterate alongside AI agents that write the code.

<!-- Replace screenshot.png in the repo root with your own screenshot of the game -->
![VoxelCraft Screenshot](screenshot.png)

## Play online

You can play it right in your browser via GitHub Pages:

- `https://YOUR-USERNAME.github.io/REPO-NAME/` (`index.html` automatically redirects to `vcraft.html`)
- or directly at `https://YOUR-USERNAME.github.io/REPO-NAME/vcraft.html`

You just need an internet connection when loading it, since Three.js (`r128`) is loaded from a CDN.

## What already works

- **Survival and Creative modes**, with worlds saved locally in your browser (`localStorage`).
- **Three dimensions:** the Overworld (with plains, deserts, swamps, mountains, and snowy peaks), the Sky Dimension, and the Amber Mangrove — which you unlock by activating 9 seals at a Rift Temple and where you fight the final boss (Archon / Hydra).
- **World structures:** Valley Mill, Hunters' Lodge, Ancient Observatory, Lost Caravan, Roots Sanctuary, desert pyramids/sun temples, Sky Altars, and Rift Temples.
- **Survival and crafting:** health, hunger, underwater air, beds to set respawn, inventory, crafting table, furnace, XP, achievements, and a searchable in-game handbook (*How to Play*).
- **Combat and gear:** tiered tools, armor, melee and ranged weapons (Root Bow, Amber Crossbow, and Spore Staff), Lumenite Wings, and compasses to track your destination or tamed mounts.
- **Mobs, mounts, and boats:** passive and wild animals (cows, pigs, sheep, chickens, deer, foxes, boars, bears, tortoises, and fireflies), villagers, surface and cave hostiles, tameable mounts (horses, pigs, Arcane Birds, and dragons), and boats that can even carry a companion.
- **Fluids and visuals:** water and lava flow with decreasing levels, an optional realistic shader, graphics settings, UI themes, and support for both PC and mobile.

## Controls

### PC (keyboard & mouse)

| Key / Button | Action |
| --- | --- |
| `W` `A` `S` `D` | Move |
| `Space` | Jump / swim / ascend (flying or mounted). Double-tap in Creative to toggle flight |
| `Shift` | Crouch / descend (flying or mounted) |
| `Ctrl` | Sprint |
| `Left click` | Break blocks / attack |
| `Right click` | Place blocks / use item / interact |
| `1`–`9` or `Scroll` | Switch hotbar slot |
| `E` | Inventory |
| `Q` | Drop item |
| `V` | Switch camera |
| `C` | Item menu (Creative only) |
| `G` | Mount/dismount or board/leave boat |
| `H` | Board or remove animal/mount from boat |
| `Esc` | Pause / close menus |

### Mobile (touch)

| Control | Action |
| --- | --- |
| Left-side joystick | Move |
| Drag on right side | Look around |
| Side buttons | Jump, attack, and use/interact |
| Backpack icon | Open inventory |

## Running locally

1. Download the ZIP or clone the repo:
   ```bash
   git clone https://github.com/YOUR-USERNAME/REPO-NAME.git
   cd REPO-NAME
   ```
2. Open `vcraft.html` (or `index.html`) in your browser.
3. If your browser complains about opening it directly via `file://`, spin up a quick local server:
   ```bash
   python -m http.server 8000
   ```
   Then open `http://localhost:8000/vcraft.html`.

## How it was made

The game runs on HTML, CSS, and JavaScript with Three.js (`r128`), using procedural textures generated on `<canvas>` and free assets.

As mentioned at the top, the whole codebase was built through *vibe coding*: I design the ideas, test every update, hunt down bugs, and ask for tweaks until it feels right.

## Status & next steps

It's playable and there's plenty to explore, but it's still a prototype — expect bugs and rough edges along the way. Right now the focus is cleaning up extra files in the repository, improving mobile performance, and polishing what's already there.
