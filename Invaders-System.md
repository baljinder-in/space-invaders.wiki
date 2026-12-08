# 1. Invaders System

**Assigned Team Member:** Baljinder Singh  
**Files:** `alien.py`, `laser.py`, `main.py`

## Requirement Scope
> *"The full invaders array should include the three types of aliens. These should move from side to side, and fire at the player at random. Their speed of movement should increase as the invaders are reduced in number (from being shot)."*

## Implementation Details
1. **Three-Tier Alien Formation (`Alien` & `Game.spawnAliens`):**
   * `Game.spawnAliens(rows=6, cols=8)` spawns 48 invaders spaced `60px` horizontally and `48px` vertically starting at `(70, 10)`.
   * Each `Alien(color, x, y)` loads its corresponding sprite (`yellow.png`, `green.png`, `red.png`) and assigns point values totaling `4000` points across the fleet:
     * **Row `0` (8 aliens):** `yellow` (`150` pts each)
     * **Rows `1–2` (16 aliens):** `green` (`100` pts each)
     * **Rows `3–5` (24 aliens):** `red` (`50` pts each)
2. **Side-to-Side Movement & Edge Drop (`Alien.update` & `Game.aliensBoundaryCheck`):**
   * `self.alienDirection` starts at `1` (moving right).
   * Each `Alien` stores a floating-point horizontal position (`self.x = float(self.rect.x)`) and updates via `self.x += direction * speed` followed by `self.rect.x = round(self.x)` for smooth fractional speed increments.
   * When any invader touches `screenWidth` (`600`) or `0`, `aliensBoundaryCheck()` flips `self.alienDirection` (`-1` or `1`) and drops the entire formation downward by `2px` (`alien.rect.y += 2`).
3. **Dynamic Speed Scaling (`Game.alienSpeed` & `collisionChecks`):**
   * `self.alienSpeed` initializes at `1.0` and is passed into `self.aliens.update(self.alienDirection, self.alienSpeed)` every frame.
   * Whenever a player laser destroys an invader in `collisionChecks()`, `self.alienSpeed` increases by `0.07` per alien eliminated—progressively accelerating the surviving fleet up to ~`4.29x` speed as the last invaders remain.
4. **Randomized Invader Firing (`Game.aliensFiring`):**
   * A Pygame timer (`ALIENS_FIRING_EVENT = pygame.USEREVENT + 1`) triggers every `700 ms`.
   * `aliensFiring()` uses `secrets.choice(self.aliens.sprites())` to pick a random surviving invader and spawns a downward `Laser(randomAlien.rect.center, 6, screenHeight)` into `self.alienLasers`.