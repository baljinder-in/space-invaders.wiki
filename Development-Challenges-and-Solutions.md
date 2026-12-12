## Requirement 1: Invaders Array and AI Behavior (Baljinder Singh)

**Problem Faced:**  
After each alien was destroyed, the alien movement speed (`alienSpeed`) was increased by `0.07`, but they were fractional numbers; this did not work well with the rectangle coordinates (`rect`) found in Pygame, which accept only whole numbers. The direct addition of decimals caused the aliens to lose the fractional part, so that small increases in the aliens' speed did not seem to make any difference until they reached the next integer; the fractional part meant that aliens could become misaligned.

<img width="301" height="301" alt="image" src="https://github.com/user-attachments/assets/a7d4f503-6d21-4368-88b6-b025b0809697" />

**How It Was Solved:**  
The horizontal position of each `Alien` sprite was assigned a separate floating point variable (`x`) and set to the initial horizontal position. The `direction` times the `speed` is added to the floating-point member `x` during each frame of the `update` method and then the integer rectangle position (`rect`) is updated by a call to `round`. This simulated fractional acceleration throughout the frames, maintaining the whole fleet on track as they became faster.

<img width="301" height="301" alt="image" src="https://github.com/user-attachments/assets/3f27f3bb-3436-421d-9909-9b4a63e1e085" />

---
## Requirement 2: Player Combat, Collisions, and Lives (Aaditya Chahuan)

**Problem Faced:**  
The initial problem was that many dozens of lasers would spawn in a solid beam every second (in the 60 FPS game loop) when the keyboard was polled inside the game with the Space key held down to allow the defender to shoot multiple bullets continuously. Restricting the player to one bullet on screen at a time, on the other hand, resulted in the bullet shooting one by one.

<img width="301" height="301" alt="image" src="https://github.com/user-attachments/assets/3a312086-26f7-4ed7-9285-f1b71de1ee95" />

**How It Was Solved:**  
The `ready` variable was added to the `Player` class, along with `lastFire` and `laserTimeout` (500 msec). At any time in which `ready` is `True`, pressing `K_SPACE` will spawn a new `Laser` projectile into `lasers`, and set `ready` to `False`, while also setting `lastFire` to the current tick time. The `reloadLaser` method tests `get_ticks` each frame and resets `ready` to `True` after 500 milliseconds which allows for multiple bullets to fire a balanced rate per frame.

<img width="301" height="301" alt="image" src="https://github.com/user-attachments/assets/678b3d09-f541-485f-9624-ab864081af07" />

---
## Requirement 3: Destructible Green Barriers (Muhammad Muaz)

**Problem Faced:**  
First, the use of a single still picture for each barrier did not make it easy to know which part of the shield had been hit by a laser or bullet, and remove just that part rather than the whole at a single time.

<img width="301" height="301" alt="image" src="https://github.com/user-attachments/assets/c27c6c9c-55ed-4347-a75e-951fb2ff48af" />


**How It Was Solved:**  
Each bunker was modified to be an array of 6 by 6 green `Barrier` sprites created using the `barrierSprite` character matrix, rather than loading a single barrier image per bunker. Each small block is stored within the `blocks` sprite group so that a player or invader laser can hit a block through a small block and remove the small block, but not the remainder of the block.Each small block is stored within the `blocks` sprite group so that `collisionChecks` can determine if the player/invader laser has hit a block through a small block, and can destroy the small block, but not the rest of the block.

<img width="301" height="301" alt="image" src="https://github.com/user-attachments/assets/488b76ea-d56c-4725-80bc-79581d78da88" />
