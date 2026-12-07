# 3. Destructible Barriers

**Assigned Team Member:** Muhammad Muaz  
**Files:** `barrier.py`, `main.py`

## Requirement Scope
> *"The four green barriers should diminish every time they are shot by both the invaders and the defender/player."*

## Implementation Details
1. **Grid-Based Barrier Construction (`Barrier` & `barrierSprite`):**
   * `Barrier(size, x, y)` in `barrier.py` creates a `pygame.sprite.Sprite` with a green `6x6` `pygame.Surface` filled with RGB `(0, 255, 0)`.
   * `barrierSprite` defines a 7-row by 11-column bunker arch matrix using `'x'` characters for solid blocks and spaces `' '` for the lower arch cutout.
2. **Four-Bunker Placement (`Game.spawnBarrier` & `spawnBarriers`):**
   * `self.spawnBarriers(0, 450, 70, 200, 330, 460)` places four identical green bunkers across `y = 450` at horizontal offsets `70`, `200`, `330`, and `460`, adding all individual blocks into `self.blocks`.
3. **Bidirectional Bullet & Invader Erosion (`Game.collisionChecks`):**
   * **Defender Fire:** `pygame.sprite.spritecollide(laser, self.blocks, True)` destroys any barrier block hit by `self.player.sprite.lasers` and calls `laser.kill()`.
   * **Invader Fire:** `pygame.sprite.spritecollide(laser, self.blocks, True)` destroys any barrier block hit by `self.alienLasers` and calls `laser.kill()`.
   * **Invader Contact:** `pygame.sprite.spritecollide(alien, self.blocks, True)` also erodes barrier blocks if the descending alien formation reaches `y = 450`.