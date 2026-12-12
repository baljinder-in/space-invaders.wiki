## Requirement 3: Destructible Green Barriers (Muhammad Muaz)

**Problem Faced:**  
First, the use of a single still picture for each barrier did not make it easy to know which part of the shield had been hit by a laser or bullet, and remove just that part rather than the whole at a single time.

<img width="301" height="301" alt="image" src="https://github.com/user-attachments/assets/c27c6c9c-55ed-4347-a75e-951fb2ff48af" />


**How It Was Solved:**  
Each bunker was modified to be an array of 6 by 6 green `Barrier` sprites created using the `barrierSprite` character matrix, rather than loading a single barrier image per bunker. Each small block is stored within the `blocks` sprite group so that a player or invader laser can hit a block through a small block and remove the small block, but not the remainder of the block.Each small block is stored within the `blocks` sprite group so that `collisionChecks` can determine if the player/invader laser has hit a block through a small block, and can destroy the small block, but not the rest of the block.

<img width="301" height="301" alt="image" src="https://github.com/user-attachments/assets/488b76ea-d56c-4725-80bc-79581d78da88" />
