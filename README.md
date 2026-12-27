*This project has been created as part of the 42 curriculum by momahdam, aamajjou.*

# Pac-Man — Ghosts! More ghosts!

A playable recreation of the 1980 arcade game **Pac-Man** in Python, with a neon
"cyberpunk" look, built on the MLX42 graphics library.

## Table of contents

1. [Description](#description)
2. [Instructions](#instructions)
3. [How to play](#how-to-play)
4. [Configuration](#configuration)
5. [Highscore](#highscore)
6. [Maze Generation](#maze-generation)
7. [Implementation](#implementation)
8. [General Software Architecture](#general-software-architecture)
9. [Project Management](#project-management)
10. [Packaging and distribution](#packaging-and-distribution)
11. [Resources](#resources)

---
<p align="center">
  <img src="./assets/pacman_world.gif" width="450" alt="Project Demo">
</p>


## Description

**Goal.** Recreate Pac-Man as a complete game: main menu, levels with mazes, four
autonomous ghosts, pacgums and super-pacgums, lives, a timer, a persistent
highscore table and a cheat mode for peer review. The game is written in Python
with an object-oriented, modular design, and draws everything through
[MLX42](https://github.com/codam-coding-college/MLX42) (loaded with `ctypes`).

**Overview.**

- Each level is a **15 x 15 maze** produced by the assigned *A-Maze-ing* package
  (not written by us). The first level uses a fixed seed, later levels are random.
- Pac-Man starts in the middle of the maze. **Pacgums** (small dots) are placed
  on random corridor cells, and **super-pacgums** (power pellets) in the 4 corners.
- **4 ghosts** start in the 4 corners. The red ghost hunts Pac-Man with a
  breadth-first search (BFS); the others wander. After a super-pacgum, all ghosts
  become edible and run away for 10 seconds.
- Pac-Man keeps his score and lives from one level to the next. Each level is a
  little faster and has more pacgums.
- At the end of a game (win or lose) the player enters a name, the score is saved
  to a JSON file, and the game returns to the main menu.

**Main features**

- Config file (JSON with `#` and `//` comment lines), validated, with safe defaults
- Menu, instructions screen, highscore board, pause, name entry
- Ghost AI with three states (chase, edible, eaten)
- Cheat mode (invincibility) toggled with a key
- Persistent top-10 highscores

---

## Instructions

### Requirements

| Requirement | Notes |
|---|---|
| Python | 3.14 or later (`requires-python` in `pyproject.toml`) |
| [uv](https://docs.astral.sh/uv/) | Package and environment manager used by the Makefile |
| MLX42 shared library | `src/libmlx42.dylib` is bundled (macOS). On Linux/Windows provide `libmlx42.so` / `libmlx42.dll` (see `src/libmlx.py`) |
| A-Maze-ing package | `mazegenerator-2.1.0-py3-none-any.whl` at the repo root, installed automatically by `uv sync` |
| [PyInstaller](https://pyinstaller.org/) | Required to build the Pacman executable |
### Install

```bash
make install        # runs: uv sync
```

`uv sync` creates `.venv/` and installs the dependencies recorded in
`pyproject.toml` and `uv.lock` (including the maze generator wheel).

### Run

```bash
make run            # runs: uv run -m src config.json
```

### Packaging

```bash
make package        # runs:	uv run pyinstaller PacMan.spec

```


The program takes **exactly one argument**: a `.json` configuration file, resolved
relative to the repository root. Without it, it prints a usage message and exits.
Errors (missing file, wrong extension, invalid values) are reported as clear
messages, never as a traceback.

### Other Makefile rules

| Rule | What it does |
|---|---|
| `make install` | Installs dependencies with `uv sync` |
| `make run` | Starts the game with `config.json` |
| `make debug` | Starts the game under Python's debugger (`pdb`) |
| `make clean` | Removes `__pycache__` and `.mypy_cache` directories |
| `make lint` | Runs `flake8 .` and `mypy` with the flags required by the subject |

---

## How to play

### Controls

| Key | Action |
|---|---|
| Arrow keys | Move Pac-Man (he keeps moving until he hits a wall; the next direction is buffered) |
| `P` | Pause / resume |
| `H` | Toggle **cheat mode** (invincible to ghosts) |
| `L` or `W` | Debug shortcuts: end the game immediately and go to name entry |
| `Enter` | Confirm (menu, next level, name entry, back from instructions or scores) |
| `Up` / `Down` | Navigate the main menu |
| `Esc` | Close the game from the main menu |

### Rules 

- Eat **all pacgums and super-pacgums** to clear a level.
- Touching a ghost in chase mode costs one life. At 0 lives the game is over.
- Eating a super-pacgum makes ghosts edible for 10 seconds. Touching an edible ghost
  scores points and sends it back to its corner, where it waits before returning.
- Each level has a time limit (`level_max_time`). When it runs out, Pac-Man loses a
  life and restarts from the middle of the maze.
- Score and remaining lives carry over between levels.

### Scoring

| Event | Points (default) | Config key |
|---|---|---|
| Pacgum | 10 | `points_per_pacgum` |
| Super-pacgum | 50 | `points_per_super_pacgum` |
| Edible ghost | 200 | `points_per_ghost` |

The score never decreases.

### Screens

```
                  +--> SCORES ---(Enter)--+
                  |                       |
MENU --START--> PLAY --(win / lose)--> GAME OVER (name entry) --(Enter)--> MENU
  |                                                                          ^
  +--INSTRUCTIONS ---(Enter)-------------------------------------------------+
  +--QUIT (closes the window)
```

---

## Configuration

The config file is JSON, with these extensions and rules:

- Lines starting with `#` or `//` are comments and are ignored; blank lines too.
  Comments must be on their own line (no inline comments after a value).
- **Missing key** or **invalid value**: a warning is printed, the default is used,
  and the game continues.
- **Invalid JSON** or a root that is not an object: a warning is printed and the
  full default configuration is used.
- **Unknown keys** are ignored.
- A missing config file, or one that is not a `.json` file, stops the program with
  a clear error message.

### Keys and defaults

| Key | Default | Accepted values | Meaning |
|---|---|---|---|
| `lives` | `3` | integer, 1 to 7 | Starting lives |
| `pacgum` | `42` | integer, 11 to 202 | Number of pacgums in level 1 |
| `points_per_pacgum` | `10` | integer > 0 | Points per pacgum |
| `points_per_super_pacgum` | `50` | integer > 0 | Points per super-pacgum |
| `points_per_ghost` | `200` | integer > 0 | Points per edible ghost eaten |
| `seed` | `42` | integer > 0 | Maze seed for **level 1** |
| `level_max_time` | `90` | integer > 30 (seconds) | Time limit of a level |
| `pacman_speed` | `3` | integer > 0 | Pac-Man speed, in cells per second |
| `ghosts_speed` | `2` | integer > 0 | Ghost speed, in cells per second |

### Example

```json
# config.json
{
    "lives": 3,
    "pacgum": 42,
    "points_per_pacgum": 10,
    "points_per_super_pacgum": 50,
    "points_per_ghost": 200,
    "seed": 42,
    "level_max_time": 90,
    "pacman_speed": 3,
    "ghosts_speed": 2
}
```

### Progression between levels

After each level, the next one gets more pacgums (`(203 - pacgum) // 5` more),
Pac-Man is `0.1` cells/s faster and the ghosts `0.2` cells/s faster. Score and
lives are kept.

> The maze size (15 x 15), window size and cell size are constants in
> `src/config/sizes.py`, not config keys.

---

## Highscore

**Where.** `src/scors.json`, next to `__main__.py`. Format:

```json
{
    "scores": [
        { "PLAYER": 1873 },
        { "OTHER": 450 }
    ]
}
```

**How it works.**

1. At the end of a game (win or lose) the **game over scene** asks for a name
   (letters `A-Z` and digits `0-9`, `Backspace` to erase, `Enter` to confirm).
2. The `{name: score}` entry is appended to the file.
3. The **scores scene** (menu → SCORES) loads the file, sorts it by score in
   descending order and draws the **top 10** on an LED-style board.
4. The game over scene also shows the all-time best score.

**Why this design.** A single plain JSON file is human-readable, needs no extra
dependency, is easy to inspect and reset during a peer review (delete or edit the
file), and keeps score entries independent of the game code. The sorting and the
top-10 cut happen when displaying, so saving stays a simple append.

---

## Maze Generation

Mazes are **not** generated by our code. We use the *A-Maze-ing* package assigned
to us by another group, installed unmodified from
`mazegenerator-2.1.0-py3-none-any.whl` (declared in `pyproject.toml` through
`[tool.uv.sources]`, locked in `uv.lock`).

Usage, in `PlayScene.enter()`:

```python
from mazegenerator import MazeGenerator

mazegen = MazeGenerator((COLS, ROWS), seed=self.seed)
self.maze = mazegen.maze
```

- **Size**: `(15, 15)`, from `COLS, ROWS` in `src/config/sizes.py`.
- **Not perfect**: the package's `perfect` parameter defaults to `False`, which
  gives a looped maze where dead ends are removed (Pac-Man-compatible corridors).
- **Seed**: level 1 uses `seed` from the config (default `42`), so it is always the
  same maze. Levels 2 and later use seed `0`, which means random.
- **Format** of `mazegen.maze`: a `maze[y][x]` grid of integers. Each cell is a
  bitmask where a set bit means a wall: `N = 1`, `E = 2`, `S = 4`, `W = 8`.
- **Closed cells** (value `15`) form the "42" in the middle of the maze. They are
  never entered by anything, and `game/closed_cells.py` excludes them when
  placing pacgums.

Everything that depends on the package's interface lives in `PlayScene` and the
`game/` helpers (`can_move`, `has_wall`, `corner_cells`, `choose_dot_cells`), so an
interface change only touches those files.

---

## Implementation

### Game loop

`Window.run()` installs an MLX42 loop hook. On every frame it polls the keyboard,
computes `dt` (seconds since the previous frame) and calls `App.update(dt)`, which
calls the active scene's `update(dt)`. All movement and timers use `dt`, so the
speed does not depend on the frame rate.

### Movement model

Pac-Man and ghosts move on the maze grid with a **cell + progress** model:

- `(x, y)` is the cell they last stood on, `direction` is `"N"`, `"E"`, `"S"` or
  `"W"`, and `progress` (0 to 1) is how far they are towards the next cell.
- Each frame a movement budget of `speed * dt` cells is spent. Decisions
  (new direction) are taken only when exactly on a cell, and movement is blocked
  by the wall bits.
- `position` returns floats in cell units; `layout/to_pixel.py` converts them to
  pixels for drawing, which gives smooth movement.

### Pac-Man (`game/walker.py`)

`Walker` handles movement through corridors only. The player's last pressed
direction is kept as the wanted direction and is taken as soon as the corridor
allows it. Pac-Man can reverse in the middle of a corridor.

### Ghosts (`ghost/ghost.py`)

Each ghost has a state (`GhostState`): `CHASE`, `EDIBLE` or `EATEN`.

| State | Behaviour |
|---|---|
| `CHASE` | Moves towards Pac-Man. The **red** ghost uses BFS (shortest path through the corridors). The other ghosts pick a random open direction. |
| `EDIBLE` | Runs away: at each cell it picks the neighbour **farthest** from Pac-Man (BFS distance), at 0.8 of its normal speed. Lasts 10 s. |
| `EATEN` | Goes back to its corner and waits, then returns to `CHASE`. |

Details:

- BFS is run from Pac-Man's cell over the maze graph; the ghost compares the
  distances of its open neighbours and takes the smallest (chase) or largest (flee).
  Ties are broken randomly with the ghost's own `random.Random`.
- A ghost does not U-turn unless it is a dead end or its state just changed.
- Ghost movement is time-based (`update(dt, player_cell, frozen)`).

### Collisions and rules (`PlayScene.update`)

- **Ghost contact**: `touching()` compares the float positions with a distance of
  `COLLIDE_DIST = 0.5` cell. A `CHASE` ghost costs a life; an `EDIBLE` ghost is
  eaten (`+points_per_ghost`) and respawns.
- **Pacgums**: `Dots.eat()` removes a dot when Pac-Man is within 0.2 cell of its
  centre. Super-pacgums use the same class and make all ghosts edible for 10 s.
- **Time limit**: when `level_max_time` is reached, a life is lost and Pac-Man is
  put back in the middle.
- **Win**: a level is won when no pacgum and no super-pacgum remains.
- **Cheat mode**: while active (key `H`), ghost contact is ignored. The HUD shows
  `CHEAT MODE: ON/OFF`.

### Rendering

Everything is drawn pixel by pixel into `Sprite` objects (wrapping MLX42 images):
the cyberpunk maze walls, Pac-Man (with an animated mouth), ghosts (with animated
feet and a different look per state), dots, text (an 8x8 bitmap font with neon
glow), buttons and the HUD. Sprites are redrawn only when what they show changes
(score, time, mouth frame...).

**HUD**: score, time, cheat-mode indicator and one Pac-Man icon per remaining life.

### Error handling

- Config problems are handled in `config/parse.py` (`ConfigError`) and
  `config/paths.py` (`F_Error`), and reported with a message.
- Exceptions raised during a frame are caught by the window loop, the window is
  closed cleanly, and the message is printed.
- `Window` is used as a context manager so MLX is terminated on exit.

---

## General Software Architecture

### Repository layout

```
.
├── Makefile                 install, run, debug, clean, lint
├── pyproject.toml / uv.lock project and locked dependencies
├── config.json              game configuration (JSON with comments)
├── mazegenerator-2.1.0-py3-none-any.whl   assigned A-Maze-ing package
├── assets/                  PNG backgrounds (menu, instructions, game over, background)
├── docs/                    team notes and project-management files
└── src/
    ├── __main__.py          entry point: parses config, builds the window and scenes
    ├── libmlx.py            MLX42 ctypes bindings
    ├── scors.json           highscores
    ├── config/              constants (sizes, colours, keys, theme...) and the config parser
    ├── font/                8x8 glyph table, text size and pixel helpers
    ├── game/                pure logic, no drawing: Walker, Dots, can_move, has_wall, ...
    ├── render/              MLX wrapper: Window, Sprite, rgba, text helpers, key codes
    ├── layout/              maze cell <-> pixel maths
    ├── build_image/         Image: LED-board background (logo, highscore table)
    ├── ghost/               Ghost class + ghost sprite drawing
    ├── draw/                maze drawing: walls, floor, neon frame, buttons
    ├── app/                 Scene (base class) and App (scene manager)
    └── scenes/              MenuScene, PlayScene, GameOverScene, ScoreScene, Instructions
```

The project follows a **one function or class per file** rule: the file has the
same name as the symbol it defines (`draw/draw_walls.py` → `draw_walls`,
`game/walker.py` → `Walker`).

### Dependency rule

Imports only go in one direction, which avoids circular imports:

```
font, game -> render -> config -> layout -> build_image, ghost, draw -> app -> scenes -> __main__
```

### Main classes and their relationships

| Class | Module | Role |
|---|---|---|
| `Window` | `render/window.py` | MLX window, frame loop with `dt`, keyboard state |
| `Sprite` | `render/sprite.py` | Drawable image: pixels, circles, PNG loading, move/delete |
| `App` | `app/app.py` | Registers scenes by name and switches between them |
| `Scene` | `app/scene.py` | Base class: owns sprites, `enter` / `update` / `exit` |
| `MenuScene`, `PlayScene`, `GameOverScene`, `ScoreScene`, `Instructions` | `scenes/` | The five screens |
| `Walker` | `game/walker.py` | Grid movement of Pac-Man |
| `Dots` | `game/dots.py` | Remaining pacgums / super-pacgums and eating them |
| `Ghost`, `GhostState` | `ghost/ghost.py`, `config/states.py` | Ghost AI, state machine and sprite |
| `Image` | `build_image/image.py` | Builds the LED-style board and logo images |
| `Parse`, `ConfigError` | `config/parse.py` | Config loading and validation |

### Scene flow

`App` holds a dictionary of scene classes. A scene's `update(dt)` returns either
`None` (stay) or `(name, data)`; `App` then calls `exit()` on the current scene,
creates the next one and calls `enter(**data)`. The `data` dictionary (config values,
score, lives, level, final score) is how state travels between scenes.

```
__main__ ──parse config──> App ──> MenuScene ──> PlayScene ──> GameOverScene
                                      │  ^                           │
                                      │  └───────────────────────────┘
                                      ├──> ScoreScene
                                      └──> Instructions
```

`PlayScene` composes `Walker`, `Dots` (pacgums and super-pacgums), four `Ghost`
objects and the maze from `MazeGenerator`, and applies the rules each frame.

---

## Project Management

We split the work between two teammates:

- **momahdam — Core / game logic**: Ghosts + path finding, packaging.
  Readme and other documentations project setup.
- **aamajjou — Interface**: MLX wrapper, rendering, screens and screen
  flow, highscore system, cheat-mode controls, scoring, level and player logic.

The task split is described in [`docs/aamajjou.json`](docs/aamajjou.json) and the
shared work (README, project-management documents, tests, lint) was done together.

All project-management documents are in
[`docs/project_management/`](docs/project_management/):

- timeline and progress tracking
- risk analysis
- team organisation
- acceptance test plan
- blocking points

<!-- TODO: create docs/project_management/ and add the files listed above. -->

---

## Packaging and distribution

<!-- TODO: fill in once the build exists. -->

- Build script / spec: _to be added at the repository root_
- Public build (itch.io / Steam, unlisted): _link to be added_
- In-package instructions: controls, options and configuration

---

## Resources


- [MLX42](https://github.com/codam-coding-college/MLX42) — the graphics library
- [Python `ctypes`](https://docs.python.org/3/library/ctypes.html) — used for the MLX42 bindings
- [uv documentation](https://docs.astral.sh/uv/) — project, environment and lock management
- [Introduction to pathfinding (Red Blob Games)](https://www.redblobgames.com/pathfinding/a-star/introduction.html) — breadth-first search on grids
- [Breadth-first search (Wikipedia)](https://en.wikipedia.org/wiki/Breadth-first_search)
- *The Pac-Man Dossier* (Jamey Pittman) — how the original ghosts behave
- [PEP 8](https://peps.python.org/pep-0008/), [PEP 257](https://peps.python.org/pep-0257/), [PEP 484](https://peps.python.org/pep-0484/) — style, docstrings, type hints


### Use of AI

AI tools were used as an assistant, for debugging the code.
Documentation like README, and spliting tasks of the team members.


<!-- TODO: each teammate should check this table and add anything missing. -->
