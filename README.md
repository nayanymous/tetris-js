# 🟦 Tetris

A fully-featured Tetris game built with vanilla HTML, CSS, and JavaScript, rendered on HTML5 Canvas. No frameworks, no dependencies.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Play%20Now-brightgreen?style=for-the-badge)](https://rakibulislamnayan.github.io/tetris-js)
[![GitHub](https://img.shields.io/badge/GitHub-Source%20Code-181717?style=for-the-badge&logo=github)](https://github.com/rakibulislamnayan/tetris-js)

***

## ✨ Features

| Feature | Details |
|---|---|
| All 7 Tetrominoes | I, O, T, S, Z, J, L each with a unique neon color |
| Ghost piece | Shows exactly where the piece will land |
| Hold piece | Swap the current piece to save for later (C key) |
| Next piece preview | See what's coming before it drops |
| Hard drop | Instantly drop the piece with Space bar |
| Wall kick | Smart rotation near walls and edges |
| Classic Tetris scoring | 1 line = 100pts, 4 lines (Tetris!) = 800pts × level |
| Level progression | Level up every 10 lines cleared |
| 10 speed levels | Board gets faster as you level up |
| High score | Saved in localStorage across sessions |
| Pause / resume | P key or button |
| Mobile controls | Full touch D-pad for mobile play |
| Retro arcade UI | Neon glow, CRT scanlines, Press Start 2P font |
| Zero dependencies | Pure HTML, CSS, JavaScript |

***

## 🚀 Live Demo

👉 [Play it here](https://rakibulislamnayan.github.io/tetris-js)

***

## 📸 Screenshot

![Tetris Screenshot](screenshot.png)

***

## 🕹️ Controls

| Action | Keyboard | Mobile |
|---|---|---|
| Move left / right | ← → | Left / Right buttons |
| Rotate | ↑ | Rotate button |
| Soft drop | ↓ | Soft drop button |
| Hard drop | Space | Hard drop button |
| Hold piece | C | Hold button |
| Pause | P | Pause button |

***

## 🏆 Scoring

| Lines Cleared | Points (× Level) |
|---|---|
| 1 line | 100 |
| 2 lines | 300 |
| 3 lines | 500 |
| 4 lines (Tetris!) | 800 |

***

## 🛠️ Tech Stack

| Technology | Usage |
|---|---|
| HTML5 Canvas | Game board & piece rendering |
| CSS3 | Retro arcade UI, neon glow effects, CRT scanlines |
| Vanilla JavaScript | Game loop, collision, rotation, scoring |
| localStorage | High score persistence |

***

## 🧠 How It Works

### Game loop
`setInterval` drives piece falling at variable speed per level. As the level increases, the interval shortens, from 800ms at level 1 down to 120ms at level 10.

### Collision detection
Every block of the active piece is checked against board boundaries and already-placed cells before each move or rotation is committed.

### Rotation
Piece rotation uses matrix transposition followed by column reversal, that is the standard algorithm for Tetris clockwise rotation.

### Wall kick
When a rotation collides with a wall, the game attempts shifted positions (left or right by one cell) before rejecting the rotation entirely.

### Line clearing
Completed rows are spliced from the board array and an empty row is unshifted to the top, keeping the board state clean.

### Ghost piece
The current piece is simulated falling downward each frame to calculate its landing position, drawn at low opacity so the player can plan ahead.

***

## 📂 Project Structure

```
tetris-js/
├── index.html       ← entire game in one file
├── README.md        ← this file
└── screenshot.png   ← gameplay screenshot
```

***

## ▶️ Run Locally

```bash
git clone https://github.com/rakibulislamnayan/tetris-js.git
cd tetris-js
open index.html
```

***

## 🌐 Deploy to GitHub Pages

1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Set source to `main` branch, `/ (root)`
4. Live at `https://rakibulislamnayan.github.io/tetris-js`

***

## 📌 What I Learned

| Topic | Details |
|---|---|
| Matrix rotation | Implementing Tetris piece rotation with transposition |
| Canvas rendering | Drawing neon glow cells, ghost pieces, shine effects |
| Game loop timing | Variable-speed intervals for level progression |
| Hold & preview systems | Managing multiple piece states simultaneously |
| Wall kick algorithm | Handling edge-case rotations near boundaries |
| CSS neon effects | CRT scanlines, text-shadow glow, arcade aesthetics |

***

## 📬 Connect

Made by **Md. Rakibul Islam Nayan** · [LinkedIn](https://www.linkedin.com/in/rakibul-islam-nayan/) · [GitHub](https://github.com/rakibulislamnayan)

> If you like it, please ⭐ star the repo. It means a lot!
