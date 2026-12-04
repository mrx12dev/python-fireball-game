# MRX Fireball 🔥 — 2D Planetary Endless-Runner Arcade Game

A fast-paced 2D planetary endless-runner and orbital arcade game built from scratch in **Python** using **Pygame Community Edition (`pygame-ce`)**. Leap across rotating planets, warp through wormholes, trigger checkpoints, and survive escalating hazards in both Standard and Rogue modes—packaged with sound effects and standalone Windows executable support.

---

## ✨ FEATURES

- **Planetary Orbital Gameplay:** Launch between dynamic orbiting planets with smooth momentum, collision physics, and responsive one-button / keyboard controls.
- **Rogue Mode:** High-stakes endless survival mode with procedurally escalating difficulty, tighter planet spacing, and permadeath tension.
- **Special Celestial Mechanics:**
  - **Golden Planets:** High-value bonus targets that boost score multipliers and reward precision jumps.
  - **Wormholes:** Instant spatial warps that teleport the fireball across the starfield to new orbital paths.
  - **Checkpoints:** Mid-run save beacons that preserve progress during intense runs.
- **Audio & Visual Polish:** Custom retro-arcade sound effects (`pygame.mixer`), particle trails, high-contrast dark space aesthetics, and local high-score tracking.
- **Standalone Executable Support:** Ready to run directly via Python or package into a standalone Windows `.exe` via PyInstaller.

---

## 🛠️ LANGUAGES & TECHNOLOGIES USED

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pygame-CE](https://img.shields.io/badge/Pygame--CE-00B140?style=for-the-badge&logo=python&logoColor=white)

- **Python:** Core game loop, state machine (Menu, Standard Mode, Rogue Mode, Game Over), orbital physics calculations, and procedural entity spawning.
- **Pygame-CE (`pygame-ce`):** 2D hardware-accelerated rendering, sprite/vector drawing, collision detection, input handling, and sound effects playback.
- **PyInstaller (Optional):** Bundles the game and assets into a standalone Windows `.exe` release.

---

### 👤 Author

**Mohamed Kammou (MRX)**
- **GitHub:** [@mrx12dev](https://github.com/mrx12dev)
- **LinkedIn:** [Mohamed Kammou](https://www.linkedin.com/in/mohamedkammou/)
- **Email:** [mrxmk700@gmail.com](mailto:mrxmk700@gmail.com)

---

## 📁 PROJECT STRUCTURE

```text
python-fireball-game/
├── main.py             # Entry point, main game loop, physics & rendering engine
├── assets/             # Sound effects (.wav/.ogg), fonts, & game icons
├── requirements.txt    # Python dependencies (pygame-ce)
└── README.md           # Project documentation
