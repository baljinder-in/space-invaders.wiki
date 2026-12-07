# Architecture & Setup

## Installation & Environment Setup

### 1. Clone the repository
```powershell
git clone https://github.com/baljinder-in/space-invaders.git
cd space-invaders
```

### 2. Install dependencies and launch
```powershell
pip install -r requirements.txt
python main.py
```

## Repository Structure
```text
space-invaders/
├── font/
│   └── Jersey10-Regular.ttf    # HUD score font
├── imgs/
│   ├── player.png              # Defender ship sprite
│   ├── yellow.png              # Top-row invader sprite (150 pts)
│   ├── green.png               # Mid-row invader sprite (100 pts)
│   ├── red.png                 # Bottom-row invader sprite (50 pts)
│   └── heart.png               # Player life indicator icon
├── alien.py                    # Alien sprite class, point values, and float-based speed update
├── barrier.py                  # Barrier block sprite and 2D shield matrix layout
├── laser.py                    # Shared projectile sprite for player and aliens
├── main.py                     # 600x600 window, 60 FPS loop, Game controller, and collisions
├── player.py                   # Player sprite, keyboard controls, and 500ms laser cooldown
├── requirements.txt            # Pinned Pygame version (>=2.6.0)
└── .gitignore                  # Excludes .venv/ and __pycache__/
```

## System Integration (`main.py`)
`main.py` initializes a `600x600` Pygame display running at `60 FPS` and orchestrates all three requirements inside a single `Game` controller class:
* **`self.player` (`pygame.sprite.GroupSingle`):** Wraps the `Player` instance spawned at `(screenWidth / 2, screenHeight)`.
* **`self.player.sprite.lasers` (`pygame.sprite.Group`):** Tracks upward defender lasers (`speed = -8`).
* **`self.aliens` (`pygame.sprite.Group`):** Tracks the `6x8` formation (48 total aliens), updated each frame with `self.alienDirection` and `self.alienSpeed`.
* **`self.alienLasers` (`pygame.sprite.Group`):** Tracks downward invader lasers (`speed = 6`), triggered every `700 ms` via custom event `ALIENS_FIRING_EVENT`.
* **`self.blocks` (`pygame.sprite.Group`):** Tracks all `6x6` green `Barrier` sprites across four defensive structures.
* **`Game.updateGame()`:** Runs per frame in order: updates `player`, updates `aliens`, runs `aliensBoundaryCheck()`, updates `alienLasers`, resolves `collisionChecks()`, renders HUD (`drawHearts()`, `drawScore()`), and draws all sprite groups.