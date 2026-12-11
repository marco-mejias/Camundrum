# CAMUNDRUM 🎥 - Puzzle C++ Game made in Godot / Jenova Framework

A 3D puzzle platformer about one level read from three cameras: **side**, **top** and **iso**.
Every switch of camera changes the rules of the world. In side the level is a classic platformer, in top the back wall becomes the floor of a top-down game, and in iso the real 3D depth comes back.
The whole game logic is written in C++ through the **Jenova Framework**, which runs native C++ scripts inside Godot 4.7. This project was a deep dive into gameplay architecture, level design and game feel, built around one strong idea: depth is flattened when you look from the side or from above, but the world never forgets it.

### The GIFs look a bit laggy due to compression techniques, sorry for the inconvenience

<img width="720" alt="The same level in side, top and iso" src="media/three_views.gif" />

**[Download the latest Windows build](https://github.com/marco-mejias/Camundrum/releases/latest)** (unzip and run `Camundrum.exe`, no installation needed).


## 🛠️ Technologies

* Godot Engine 4.7
* Jenova Framework (C++ scripting for Godot)
* C++ / MSVC
* Jolt Physics
* Godot Shading Language
* GitHub

---

## 🧠 How It Was Built

Camundrum is my own project: I came up with the concept and designed every mechanic, the rules each one follows in each of the three views, and all nine levels. I directed how the game should look and feel, played and tested it constantly, found the bugs and exploits, and decided how each one should be fixed.

I used **Claude (Anthropic's AI assistant, through Claude Code)** as a programming assistant: it wrote sections of the C++ code and some of the visual effects from my designs and instructions, and every change went through my review and playtesting before it stayed. The design documents in [`docs/`](docs) record the process: the rules as they were agreed, the decisions taken along the way and why.

---

## 💡 Core Elements

<img width="1008" height="918" alt="camundrum-gif-4" src="https://github.com/user-attachments/assets/c42f3c0f-3aac-4d25-9b04-e14e4ee87315" />


The systems I would like to highlight:

### 1. Three Views, One World (Depth System)
The heart of the game is a depth system that lets the player switch camera at any time, even mid-air.
On entering side or top, every element of the level (player, crates, blocks...) is pushed onto the board and remembers the depth it had. On returning to iso, everything goes back to its remembered depth while keeping where it moved to.
Before any switch, the system lays out the next arrangement and checks it for overlaps. If the switch would trap the player or a crate inside a solid, it is refused with clear feedback instead of breaking the level.

### 2. Player Controller & Game Feel
The player has three movement modes, one per view: platforming with gravity in side, free top-down movement in top, and full 3D movement in iso.
Movement is tuned with acceleration and braking curves, coyote time, jump buffering and variable jump height. On top of that sits a layer of juice: squash and stretch, leaning, dust, screen feedback, sounds, and an x-ray dot pattern that shows the player when a wall hides them.
While the world turns between views, controls are locked so the player never acts on a half-built layout.

### 3. Puzzle Elements
Each mechanic is its own reusable scene and C++ script, following a shared contract (react to a view change, freeze during a switch, reset on restart):
* **Crates** that can be pushed in rows, stacked as stairs, carried by rivers and dropped into holes.
* **Rivers and waterfalls** that rebuild themselves for each view and animate the current being cut and flowing again.
* **Fans** that push you away from the board in iso, blow you into the void in side, and work as a jump button in top that lets you climb onto walls.
* **Real holes in the board** that only matter when something lives on that floor.
* **View blocks and view flags**, solid or counting only in one camera.
* **Plates on the ground and on the board, doors, and...robots?** A robot drives itself and, in iso, keeps the line of the last flat view it came from.
* **Activatable platforms** that wait as see-through ghosts until a plate turns them solid.
* Prototypes kept in the sandbox: floor swaps, depth lifts, turntables, levers, wall buttons and spikes.
  
<img width="720" alt="The wind cannon: the crate drops into the well and is blown onto the plate" src="media/wind_cannon.gif" />

### 4. Camera, Levels & Menus
A camera controller animates between the three cameras and frames every level automatically from its size.
A level controller loads levels in order, unlocks them as you progress and saves your progress, while the UI handles the main menu, level select, pause and level-complete screens.
An audio controller plays the game's sound effects on separate Effects and Interface buses, and the options screen sets their volumes, the screen shake and fullscreen, saved between sessions.
Behind every level, neon pyramids drift and change with the view: whole pyramids in iso, rolling triangles in side, tips seen from above in top. In top the pieces themselves turn so they are seen from above.
Each view also has its own look: blocks are bevelled with tile seams and soft shadows, side is a straight profile where the top edge of every platform lights up, and in top a river stops and pours into the first hole on its way.

<img width="1902" height="922" alt="camundrum-gif-2" src="https://github.com/user-attachments/assets/4d7012d6-c55b-499b-80a4-ad4e913c588b" />

---

## ⚙️ Game Architecture & Systems

The codebase follows one rule: **one controller, one job**, with the GameManager as the only connector between them.

* **GameManager:** Holds the game state and routes everything. Commands go down as method calls, events come up as signals.
* **InputController:** Reads the keyboard and turns it into game requests (move, jump, switch view, interact, restart, pause).
* **PlayerController:** Movement, death and respawn, with one mode per view.
* **DepthController:** Flattens and restores depth, checks every switch before it happens, and handles special layouts (floor swaps, depth lifts, raised bodies).
* **CameraController:** Three camera poses with animated transitions and automatic level framing.
* **LevelController:** Level lists, loading, progress saving and cutting real holes into the board.
* **UIController & AudioController:** Menus, screens and sound.
* **Level elements:** Wire to each other locally inside each level scene (a plate opening a door never passes through the GameManager).

### Working with Jenova
Jenova compiles C++ scripts attached to Godot nodes from inside the editor. Its rules shaped the code: the state of each element lives in node metadata, scripts talk through signals and groups, and shared helpers live in common headers (`scripts/shared`).
Physics queries are done with box tests on the collision shapes instead of area overlap lists, which proved unreliable for bodies that stand still or are teleported between views.

---

## 🧩 Game Design & Level Flow

Every puzzle is built on reading the same space in three different ways:

| | Side | Top | Iso |
|---|---|---|---|
| Gravity | Down | None | Down |
| The player moves in | Left / right, jumps | Freely across the board | Left / right and depth, jumps |
| Depth | Flattened | Flattened | Real |
| A block is | A platform | A wall | A solid object |

* **Align in one view, use it in another:** Crates of different heights are lined up in iso, then climbed as stairs in side.
* **Walls that are not walls:** A wall that blocks you in top may be a platform you can jump over in side.
* **Remembered depth:** What you move in top keeps its depth, so the iso view can surprise you.
* **Holes and void:** The void is part of the scenery. It only swallows what lives on its floor.
* **Wind and water:** Fans and rivers move you and your crates differently in every camera.

### Content & Level Design
Levels are single scenes built on a 1-unit grid from reusable element scenes, starting from a level template.
They are played in order from the level select and unlock one after another. Each level can choose its starting view and goal flags can belong to one view only, which works as a way to limit how a level is solved.

The nine levels: **First Steps**, **Crate Stairs**, **Plate and Door**, **Wind Cannon**, **River and Fan**, **Glass Lift**, **Robot Steps**, **The Border** and **Crazy Boxes**. The test rooms used while building each mechanic are kept in `scenes/levels/sandbox`.

<img width="400" alt="In top the river stops and the crate waits on the plate" src="media/river_in_top.gif" /> <img width="400" alt="The fan works as a jump in top" src="media/fan_jump.gif" />

### 🎮 Controls

| Input | Action |
|---|---|
| A / D | Move left / right |
| W / S | Top: move up / down. Iso: move in depth |
| Space | Jump (side and iso) |
| 1 / 2 / 3 | Switch to side / top / iso |
| E | Interact |
| R | Restart level |
| Esc | Pause |
| F11 | Fullscreen on / off |

---

## 🚀 Build Instructions

**Prerequisites:**
* Windows x64
* Godot 4.7 with the [Jenova Framework](https://github.com/Jenova-Framework/J.E.N.O.V.A) (MSVC build)

**Steps:**
1. Clone the repository.
2. Open the project folder with the Jenova build of Godot 4.7.
3. Open Jenova's **Package Manager** and install the packages the project lists: *Microsoft Compiler Bridge (MSVC-Bridge)* and *Godot SDK 4.7.0 (MSVC)*.
4. Click **Jenova → Build** to compile the C++ scripts.
5. Run the project (F5). The main scene is `scenes/game.tscn`.

To export, use **Project → Export → Windows Desktop**. If Godot cannot find its export template, point *Custom Template → Release* to `windows_release_x86_64.exe` in the `editor_data/export_templates` folder of the Jenova Godot build.

---

## 📄 License

All rights reserved: the code and content are published to be read and evaluated, not reused. See [LICENSE](LICENSE).

---

## 📚 Documentation

* [`docs/DESIGN.md`](docs/DESIGN.md): rules of the three views, every mechanic and how to make levels.
* [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md): the modules, what each one owns and how they talk.
* [`docs/GAMEFEEL.md`](docs/GAMEFEEL.md): how the movement, camera, menus and visuals were tuned.
