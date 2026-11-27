# Tom & Jerald

A team-built **C++ side-scrolling game** featuring jetpack movement, fuel management, obstacle avoidance and a custom level editor. Built with **DigiPen's Alpha Engine** as a coursework project, January–March 2026.

## Gameplay Demo


https://github.com/user-attachments/assets/989d8824-52a2-480b-815a-81f060bef837



## At a glance

- Jetpack gameplay with fuel pickups and obstacle collisions.
- A shop with upgrades for health, player size and fuel-related stats.
- A grid-based level editor with tile painting, erasing, horizontal scrolling, text-file export and playtesting.
- Tutorial, custom-level and endless gameplay states, plus settings and high scores.

## My contributions

I'm **Tan Choon Ming (choonzs)**. My work included:

- Developing the initial grid-based level editor, including mouse-driven placement/removal, file export and custom-level integration. Dan subsequently co-developed the editor.
- Implementing shop and upgrade features for health, size, maximum fuel, fuel-pickup frequency and fuel restoration. The final upgrade system was co-authored with Dan.
- Adding fuel pickups and contributing to side-scrolling gameplay integration.
- Refactoring gameplay code into classes, improving code clarity and addressing memory leaks, editor bugs and game-state navigation issues.

This was a collaborative project; these contributions do not represent sole ownership of the game's systems.

## Build and run

### Requirements

- Windows with **Visual Studio 2022**, the **Desktop development with C++** workload, **MSVC v143**, and a **Windows 10 SDK**.
- The Alpha Engine headers, libraries and runtime DLLs are included under `Extern/AlphaEngine/`.

### Steps

1. Clone or download this repository.
2. Open `Tom_and_Jerald.sln` in Visual Studio.
3. Select **x64** and either **Debug** or **Release**.
4. Build the solution, then run the project.

The project copies assets and runtime DLLs into `bin/Debug-x64/` or `bin/Release-x64/`. When launching the executable directly, run it from its output folder so relative asset paths resolve correctly. Keep the copied `Assets` folder and DLLs alongside the executable.

*These instructions were checked against the project settings; a fresh build has not been independently verified as part of this documentation update.*

## Controls

### Gameplay

- **W / Space / Up arrow:** jetpack thrust while fuel is available.
- Use the in-game tutorial to learn fuel management and obstacle avoidance.

### Level editor

- **Left mouse:** select a palette item or paint tiles.
- **Right mouse:** erase tiles.
- **Left / Right arrows:** scroll the level horizontally.
- **E:** export the level.
- **P:** export to preview slot 1 and enter custom-level playtesting.
- **Esc:** return to the main menu.

Exported levels use the relative `MapLevel/` folder. Before exporting, ensure that folder exists in the game's working directory (normally the output folder). **P writes to preview slot 1**, so keep a separate copy of any custom level you want to preserve in that slot.

## Code map

| Area | Files |
| --- | --- |
| Level editing and custom play | `LevelEditor.cpp`, `LevelTile.cpp`, `CustomLevel.cpp` |
| Progression and purchases | `Shop.cpp`, `Upgrades.cpp`, `GameCredits.cpp` |
| Player and gameplay | `Player.cpp`, `Playing.cpp`, `Jetpack Fuel.cpp`, `Obstacle.cpp` |
| Game-state lifecycle | `Main.cpp`, `GameStateManager.cpp` |
| Data and assets | `Assets/` |

Source files are under `Tom_and_Jerald/`; their headers identify authors and co-authors.

## Team and credits

- Tan Choon Ming
- Ng Cher Kai Dan
- Peng Rong Jun Jerald
- Loh Kai Xin
- Ong Jin Ting

Developed at DigiPen Institute of Technology Singapore. See the in-game credits and source-file headers for acknowledgements. Source files carry DigiPen copyright notices; included engine binaries and assets retain their respective ownership.
