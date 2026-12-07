# Space Invaders (Python & Pygame)

A classic arcade Space Invaders implementation built in Python using `pygame`, developed collaboratively using GitHub Issues, feature branches, Pull Request peer reviews, and milestone-based integration.

## Team & Requirement Assignments
| Requirement | Assigned Team Member | Core Modules |
| :--- | :--- | :--- |
| **Requirement 1: Invaders Array & AI Behavior** | **Baljinder Singh** | `alien.py`, `laser.py`, `main.py` |
| **Requirement 2: Player Combat, Collisions & Lives** | **Aaditya Chahuan** | `player.py`, `laser.py`, `main.py` |
| **Requirement 3: Destructible Green Barriers** | **Muhammad Muaz** | `barrier.py`, `main.py` |

## Wiki Navigation
* [[Architecture & Setup]] — Installation, repository layout, and `Game` loop integration
* [[1. Invaders System]] — Three-tier alien formation, horizontal patrol, dynamic speed scaling, and randomized firing (Baljinder Singh)
* [[2. Player & Combat]] — Defender movement, continuous laser fire, collisions, scoring, and lives (Aaditya Chahuan)
* [[3. Destructible Barriers]] — Four green shields and bidirectional projectile erosion (Muhammad Muaz)
* [[Testing & Quality Assurance]] — GitHub Issue/PR peer-review workflow and component test matrix

## Controls & Win/Loss Conditions
* **`Left` / `Right` Arrow:** Move defender horizontally along the bottom edge (`speed = 5`)
* **`Space`:** Fire upward laser projectiles (`500 ms` reload cooldown)
* **Victory:** Reach `4000` points by clearing the full 48-alien fleet
* **Defeat:** Lose all `3` lives to invader lasers, or allow any invader to collide with the defender