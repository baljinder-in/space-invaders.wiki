# Testing & Quality Assurance

## Collaborative GitHub Workflow & Peer Review Process
To ensure independent component development and smooth integration into `main`, our team followed a continuous Issue-to-Pull-Request workflow:
1. **Issue & Milestone Tracking:** Each requirement was broken down into tracked GitHub Issues assigned to **Baljinder Singh**, **Aaditya Chahuan**, and **Muhammad Muaz**.
2. **Isolated Feature Branches:** Developers created dedicated branches linked to their active Issue rather than committing directly to `main`.
3. **Timely Pull Requests, Peer Reviews & Merges:** Whenever a feature was completed, the developer opened a Pull Request (`closes #<issue_number>`) and requested a review from a teammate or the full team. Before merging into `main`, teammates verified the changes locally, approved the PR, and merged features incrementally so `main` always remained stable and up to date.
4. **Team Gameplay Testing:** All three members built and tested the game on Windows to verify frame stability, controls, collisions, and end-to-end integration.

## Component & Integration Test Matrix

| Test ID | Component | Test Scenario | Expected Outcome | Actual Result | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-01** | Invaders (`#1`) | Launch game and verify initial fleet layout | 48 aliens spawn in 6 rows x 8 cols (1 yellow, 2 green, 3 red rows) | Spawns cleanly at `(70, 10)` with exact color tiers | **Pass** |
| **TC-02** | Invaders (`#1`) | Let fleet reach right (`600px`) and left (`0px`) edges | Fleet reverses `alienDirection` and steps down `2px` without clipping off-screen | Reverses cleanly at both edges and descends | **Pass** |
| **TC-03** | Invaders (`#1`) | Shoot multiple aliens and observe remaining fleet velocity | `self.alienSpeed` increases by `0.07` per kill using float `self.x` positioning | Remaining invaders visibly accelerate smoothly as count drops | **Pass** |
| **TC-04** | Invaders (`#1`) | Observe enemy firing over 10 seconds | Random surviving aliens fire downward white lasers every `700 ms` | `ALIENS_FIRING_EVENT` fires from random aliens | **Pass** |
| **TC-05** | Player (`#2`) | Hold `Left` and `Right` arrows to screen borders | Ship moves at `5 px/frame` and stops flush at `x = 0` and `x = 600` | Clamped accurately within window bounds | **Pass** |
| **TC-06** | Player (`#2`) | Hold `Space` continuously while moving | Multiple lasers fire every `500 ms` and despawn past `y = -50` | Continuous multi-bullet stream works smoothly | **Pass** |
| **TC-07** | Combat (`#2`) | Shoot yellow, green, and red aliens | Both laser and alien disappear; score adds `150`, `100`, or `50` pts | Accurate collision removal and HUD score updates | **Pass** |
| **TC-08** | Combat (`#2`) | Get hit by 3 alien lasers | Each hit removes 1 heart icon; 3rd hit triggers Game Over | Hearts decrement from 3 to 0 and exit cleanly | **Pass** |
| **TC-09** | Barriers (`#3`) | Fire player lasers upward into each of the 4 green barriers | Individual `6x6` green blocks disappear on impact; laser stops | Blocks erode block-by-block without piercing through | **Pass** |
| **TC-10** | Barriers (`#3`) | Allow alien lasers to strike the top of the 4 green barriers | Top barrier blocks erode on impact and block incoming enemy shots | Alien lasers destroy single blocks and vanish | **Pass** |