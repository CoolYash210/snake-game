# 🐍 Neon Snake

A fast, glowing take on the classic Snake game. Eat the pink orbs to grow longer and score — but every bite makes you faster. One wall or one wrong turn into yourself and it's over.

**Single-file HTML5 game. No dependencies, no build step, works offline.**

## 🎮 How to play

Open `index.html` in any browser and press **PLAY**. That's it.

| Action | Controls |
|---|---|
| Move | Arrow keys / `W` `A` `S` `D` |
| Move (phone) | Swipe on the board, or use the on-screen ▲◀▶▼ buttons |
| Pause / resume | `Space`, `P`, `Esc`, or the Pause button |
| Restart | **PLAY AGAIN** button, `Space`, or `Enter` |

## ✨ Features

- **Neon dark UI** — glowing snake with a fading tail, pulsing food orb, subtle grid
- **Speed ramps up** with every orb eaten (live speed multiplier shown under the board)
- **Score & best score** — best is saved in `localStorage` and survives reloads
- **Made for portrait phones** — responsive square board, swipe controls, and a big on-screen D-pad on touch devices
- **Pause** anytime, game-over screen with instant restart
- **Zero dependencies** — plain HTML, CSS, and JavaScript in one file (~13 KB)

## 🛠️ Tech

- HTML5 Canvas for rendering (`requestAnimationFrame` game loop with fixed timestep)
- Vanilla JavaScript — no frameworks or libraries
- CSS custom layout with `dvh` units and safe-area padding for mobile browsers

## 📁 Project structure

```
snake-game/
├── index.html   # the whole game
└── README.md
```

## ▶️ Run locally

```bash
# just open the file
open index.html

# or serve it
python3 -m http.server 8000
# then visit http://localhost:8000
```
