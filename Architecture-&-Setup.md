## Install, setup and configure (Windows)
Dependencies are listed in the `requirements.txt` which are isolated within a local python virtual environment called `.venv` with `pygame>=2.6.0`.

1. **Create a clone of the repository:** `git clone https://github.com/baljinder-in/space-invaders.git` and change to the `space-invaders` directory.
2. **Install dependencies and run:** `pip install -r requirements.txt` and then play the game using `python main.py`.

## Repository Structure
* `font/Jersey10-Regular.ttf`: HUD score font
* `imgs/player.png`: Defender ship sprite
* `imgs/yellow.png`: Top-row invader sprite that is worth 150 points
* `imgs/green.png`: Invader sprite located in the middle of the row for 100 points
* `imgs/red.png`: Bottom-row invader sprite worth 100 points
* `imgs/heart.png`: Player life indicator icon
* `alien.py`: Contains alien class, Alien point values, and alien speed (defined by floats)
* `barrier.py`: Layout of the 2D barrier matrix and block sprite for the barrier
* `laser.py`: Shared projectile sprite for player and aliens
* `main.py`: 600 by 600 window, 60 FPS loop, Game controller, and collisions
* `player.py`: player sprite, player's command by keyboard and 500 millisecond laser cool down
* `requirements.txt`: project dependencies listed in here
* `.gitignore`: `.venv/` and `__pycache__/` to exclude from version control

## System Integration (`main.py`)
The `main` module starts a 600 x 600 Pygame display (`screenWidth` and `screenHeight`) with 60 frames per second (`frames`), and arranges the entire three requirements in the `Game` controller class:
* `player` (`GroupSingle`): Wraps the active `Player` sprite that is spawned at the center of the horizontal screen width and the bottom of the screen height.
* `lasers` (`Group`): Holds laser projectiles moving upwards at -8.0 speed.
* `aliens` (`Group`): A group of 6 x 8 aliens (48 aliens, updated each frame with `alienDirection` and `alienSpeed`).
* `alienLasers` (`Group`): Monitors downwards invader missiles moving at 6, firing every 700 milliseconds (msec) on `ALIENS_FIRING_EVENT` custom timer event.
* `blocks` (`Group`): Tracks all 6 by 6 green `Barrier` sprites - across 4 defensive structures.
* `updateGame` Method: Updates all the sprites groups to all the player sprites, all aliens, runs the `aliensBoundaryCheck`, update `alienLasers`, resolve `collisionChecks`, draw the HUD from `drawHearts` and `drawScore`, and draws onto `window`.