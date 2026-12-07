# 2. Player & Combat

**Assigned Team Member:** Aaditya Chahuan  
**Files:** `player.py`, `laser.py`, `main.py`

## Requirement Scope
> *"The defender (player) should be able to shoot multiple bullets continuously. Implement collision detection so that invaders are destroyed when successfully shot by the player, and that the player loses a life and respawns (until run out of lives) when shot by an invader."*

## Implementation Details
1. **Defender Movement & Boundary Clamping (`Player.playerInput` & `playerBoundaryDetection`):**
   * Initialized at `(screenWidth / 2, screenHeight)` with `speed = 5`.
   * Reads `pygame.key.get_pressed()` for `K_LEFT` / `K_RIGHT` and clamps `self.rect.left >= 0` and `self.rect.right <= screenWidth`.
2. **Continuous Multi-Bullet Firing (`Player.fireLaser` & `reloadLaser`):**
   * Pressing `K_SPACE` while `self.ready == True` spawns `Laser(self.rect.center, -8, self.screenHeight)` into `self.lasers`.
   * Uses `pygame.time.get_ticks()` with `self.laserTimeout = 500` ms so holding `Space` fires continuous streams of independent bullets without waiting for earlier shots to leave the screen. `Laser.destroyLaser()` automatically calls `self.kill()` once `y <= -50` or `y >= screenHeight + 50`.
3. **Player-to-Invader Collision & Scoring (`Game.collisionChecks`):**
   * Iterates through `self.player.sprite.lasers` and checks `pygame.sprite.spritecollide(laser, self.aliens, True)`.
   * On impact, the alien is destroyed, `self.score` increases by `alien.points`, `self.alienSpeed` increments by `0.07`, and `laser.kill()` removes the projectile. Reaching `4000` points triggers the win condition (`drawScore()`).
4. **Invader-to-Player Collision, Lives & Game Over (`Game.collisionChecks` & `drawHearts`):**
   * Starts with `self.lives = 3`, rendered in the top-right HUD (`x = 500 + live * 30`, `y = 8`) via `heart.png`.
   * Checks `pygame.sprite.spritecollide(laser, self.player, False)` for `self.alienLasers`: removes the laser, decrements `self.lives -= 1`, and ends the game when `self.lives <= 0` (or if an invader collides directly with `self.player`).