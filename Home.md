# Space Invaders (Python and Pygame)

A space invaders type arcade game coded in Python using the Pygame library, created together in a collaborative manner by using GitHub Issues, feature branches, peer review by way of Pull Request and milestone based integration.

## Team and Requirement Assignments
| Requirement | Assigned Team Member | Core Modules |
| :--- | :--- | :--- |
| **Requirement 1: Invaders Array and AI Behavior** | **Baljinder Singh** | `alien.py`, `laser.py`, `main.py` |
| **Requirement 2: Player Combat, Collisions, and Lives** | **Aaditya Chahuan** | `player.py`, `laser.py`, `main.py` |
| **Requirement 3: Destructible Green Barriers** | **Muhammad Muaz** | `barrier.py`, `main.py` |

## Wiki Navigation
* [[Architecture & Setup]] — Installation, repository layout, and main game loop integration
* [[1. Invaders System]] — The game features three-tier alien formation, horizontal alien patrolling, dynamic speed scaling and random firing (Baljinder Singh)
* [[2. Player & Combat]] — Defender movement, continuous laser fire, collisions, scoring, and lives (Aaditya Chahuan)
* [[3. Destructible Barriers]] — Four green shields and bidirectional projectile erosion (Muhammad Muaz)
* [[Testing & Quality Assurance]] — GitHub Issue and Pull Request peer-review workflow and component test matrix

## Controls and Win or Loss Conditions
* **Left and Right Arrow Keys:** Defender will move horizontally from the bottom edge at 5 pixels per frame.
* **Space Key:** Fire up laser projectiles with 500 millisecond `laserTimeout` reload cooldown
* **Victory Condition:** Score 4000 points by destroying all 48 aliens
* **Defeat Condition:** If you lose ALL 3 lives to invader lasers or if an invader hits the defender directly you lose.