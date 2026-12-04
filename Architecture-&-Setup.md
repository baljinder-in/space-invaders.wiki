# Architecture & Setup

## Cross-Platform Installation (Linux & Windows)
This project uses `pathlib.Path` for OS-independent asset loading and isolates dependencies inside a Python virtual environment (`.venv`).

### 1. Clone the repository
```bash
git clone https://github.com/baljinder-in/space-invaders.git
cd space-invaders
```

### 2. Create and activate a virtual environment
* **Linux / macOS:**
  ```bash
  python -m venv .venv
  source .venv/bin/activate
  ```
* **Windows (PowerShell):**
  ```powershell
  python -m venv .venv
  .venv\Scripts\activate
  ```

### 3. Install dependencies and launch the game
```bash
pip install -r requirements.txt
python main.py
```

## Repository Structure
```text
space-invaders/
├── imgs/               # PNG sprites for player, aliens, and game graphics
├── alien.py            # Invader sprites, 3-tier types, and movement logic
├── barrier.py          # Destructible green barrier construction and erosion
├── laser.py            # Projectile class for both defender and invaders
├── main.py             # Main 60 FPS game loop, sprite groups, and collision checks
├── player.py           # Defender sprite, horizontal movement, and continuous firing
├── README.md           # Project overview and quick-start guide
├── requirements.txt    # Pinned Pygame dependency
└── .gitignore          # Excludes .venv/ and __pycache__/
```

## Core Game Loop & Sprite Groups
`main.py` initializes a `600x600` display window at 60 FPS and uses a central `Game` controller class to manage entity spawning, updates, and rendering:

* `self.player` (`GroupSingle`): Holds the active `Player` instance at `(screenWidth / 2, screenHeight)`.
* `self.player.sprite.lasers` (`Group`): Managed inside the `Player` class; tracks and draws all active defender projectiles.
* `self.aliens` (`Group`): Holds a `6x8` grid of `Alien` sprites (`yellow` on row 0, `green` on rows 1–2, `red` on rows 3–5).
* `self.blocks` (`Group`): Holds individual `6x6` `Barrier` block sprites generated from `barrier.barrierSprite` across four x-offsets (`70`, `200`, `330`, `460` at `y = 450`).