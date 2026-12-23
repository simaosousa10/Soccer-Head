# Soccer Head ⚽

**Soccer Head** is a local 2D game built with **Phaser**, inspired by two-player arcade football games.

It offers a quick match on a shared keyboard, with character selection, ball physics, collisions, goals, a scoreboard, a timer, extra time if the match is tied, and an end screen with options to replay the match or return to the menu.

---

## Features

* Start menu with options to play and read the instructions;
* character selection for both players;
* eight characters with sprites and animations;
* local mode for two players on the same keyboard;
* movement, jumping and kicking for both players;
* ball with Arcade physics, collisions and bounces;
* goals with goal detection;
* scoreboard and 60-second timer;
* automatic extra time if the match is tied;
* end screen showing the winner, with options to replay the match or return to the menu.

---

## Demo

<table>
  <tr>
    <td align="center">
      <b>Character selection</b><br />
      <img src="docs/screenshots/character-selection.png" width="400" alt="Character selection screen" />
    </td>
    <td align="center">
      <b>Match start</b><br />
      <img src="docs/screenshots/gameplay.png" width="400" alt="Local match between two players" />
    </td>
  </tr>
  <tr>
    <td align="center">
      <b>Goal scored</b><br />
      <img src="docs/screenshots/gameplay-goal.png" width="400" alt="Match with an updated scoreboard" />
    </td>
    <td align="center">
      <b>End screen</b><br />
      <img src="docs/screenshots/end-screen.png" width="400" alt="End screen showing the winner" />
    </td>
  </tr>
</table>

---

## Controls

| Player   | Move              | Jump     | Kick       |
| -------- | ----------------- | -------- | ---------- |
| Player 1 | `A` / `D`         | `W`      | `S`        |
| Player 2 | Left/right arrows | Up arrow | Down arrow |

---

## Architecture

The game is organised into Phaser scenes, separating the menu, instructions, character selection, match and end screen.

```text
.
├── Assets/              # Images, characters, ball, goals, buttons and scenery
├── cenas/               # Phaser game scenes
├── game.js              # Main Phaser configuration
├── index.html           # Main HTML page
└── phaser.min.js        # Phaser library, included locally
```

### Main scenes

| Scene         | Responsibility                                  |
| ------------- | ----------------------------------------------- |
| `Cena1`       | Loads assets and creates animations.            |
| `CenaMenu`    | Start menu and instructions.                    |
| `CenaSelecao` | Character selection for both players.           |
| `Cena2`       | Main match logic, physics, goals and timer.     |
| `CenaFim`     | End screen, winner and navigation.              |

---

## Tech stack

* **HTML5**: application structure;
* **JavaScript**: game logic and scene control;
* **Phaser**: 2D engine for rendering, input, animations and physics;
* **Phaser Arcade Physics**: collisions, gravity, ball, players and goals;
* **PNG/JPG assets**: characters, scenery, buttons and visual elements.

---

## Running the game

The project is a static web application. It has no backend, build process or dependency manager.

From the repository root, run:

```bash
python -m http.server 8000
```

Then open this address in your browser:

```text
http://localhost:8000
```

You can also use any static HTTP server, such as the **Live Server** extension for VS Code.

> On case-sensitive systems, check that the paths in `index.html` exactly match the folder and file names.

---

## Project status

Academic project developed for the **second Phaser practical assignment (TP2)**.

The current version implements a complete local arcade game, including scenes, assets, animations, physics, two-player gameplay, a scoreboard, a timer and an end screen.

---

## Author

* [Simão Sousa](https://github.com/simaosousa10)
