# Escape Room Game

A 2D escape room puzzle game developed with Unity and C# as part of a Game Jam.

![Status](https://img.shields.io/badge/Status-Completed-22C55E?style=for-the-badge)
![Unity](https://img.shields.io/badge/Engine-Unity-000000?style=for-the-badge&logo=unity&logoColor=white)
![CSharp](https://img.shields.io/badge/Language-C%23-68217A?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge)
![Project](https://img.shields.io/badge/Project-Game%20Jam-orange?style=for-the-badge)

## Overview

Escape Room Game is a 2D puzzle game developed during a Game Jam using Unity and C#.

The game is based on the escape room concept, where players explore their surroundings, interact with objects, solve puzzles and unlock doors to progress.

The project was developed within the constraints of a Game Jam, focusing on delivering a complete playable experience within a limited development period.

This repository contains the final Windows build of the game.

## Game Jam Project

Game Jams are events where developers create games within a limited amount of time, encouraging creativity, problem-solving and rapid development.

This project represents a practical experience in game development under time constraints.

The original Game Jam version is considered complete and is preserved in this repository as a finished project.

## Technologies & Tools

<p align="left">
  <img src="https://skillicons.dev/icons?i=cs,unity,git,github" />
</p>

- C#
- Unity Game Engine
- Unity 2D
- Unity Physics 2D
- Unity UI
- TextMeshPro
- Mono Runtime

## Game Features

- 2D gameplay.
- Player movement.
- Environmental interactions.
- Interactive puzzle systems.
- Button-based puzzles.
- Door locking and unlocking.
- Scene transitions.
- Timer system.
- Game menu.
- Victory condition.
- Windows standalone build.

## Gameplay

The main objective is to escape by exploring the environment, interacting with available elements and solving puzzles.

The gameplay combines exploration, interaction and logical problem-solving.

### Core Gameplay Loop

```mermaid
flowchart TD
    A[Start Game] --> B[Explore Environment]
    B --> C[Interact with Objects]
    C --> D[Solve Puzzle]
    D --> E{Puzzle Solved?}
    E -->|No| B
    E -->|Yes| F[Unlock Progression]
    F --> G{Escape Completed?}
    G -->|No| B
    G -->|Yes| H[Victory]
```

## Technical Overview

The game was built using the Unity Engine and compiled as a standalone Windows application.

The build includes the compiled C# game assembly, Unity runtime libraries, scene data and game resources.

### Game Systems

| System | Responsibility |
|---|---|
| Player Movement | Handles player movement and direction |
| Interaction System | Supports interaction with game elements |
| Puzzle System | Handles puzzle interactions and completion |
| Door System | Manages locked and unlocked doors |
| Scene Management | Handles transitions between scenes |
| Timer System | Handles time-related gameplay logic |
| User Interface | Displays menus and interactive elements |
| Victory System | Handles the game completion condition |

## Repository Structure

This repository contains the compiled game rather than the original Unity development project.

```text
Escape-Room-Game/
├── GamejamGame.exe
├── GamejamGame_Data/
│   ├── Managed/
│   │   └── Assembly-CSharp.dll
│   ├── Plugins/
│   ├── Resources/
│   ├── level0
│   ├── level1
│   ├── level2
│   ├── level3
│   ├── level4
│   └── Game Assets
├── MonoBleedingEdge/
├── GamejamGame_BurstDebugInformation_DoNotShip/
├── UnityCrashHandler64.exe
└── UnityPlayer.dll
```

### Build Components

| Component | Description |
|---|---|
| GamejamGame.exe | Main game executable |
| GamejamGame_Data | Game scenes, resources and compiled assemblies |
| Assembly-CSharp.dll | Compiled C# gameplay code |
| MonoBleedingEdge | Managed runtime required by the game |
| UnityPlayer.dll | Unity runtime library |
| UnityCrashHandler64.exe | Unity crash reporting component |

## How to Play

### Requirements

- Windows operating system.
- 64-bit compatible environment.

The Unity Editor is not required to play the compiled game.

### 1. Download the game

Clone the repository:

```bash
git clone https://github.com/SimFLz/Escape-Room-Game.git
```

Alternatively, download the repository as a ZIP file using the GitHub Code menu.

### 2. Extract the files

If downloaded as a ZIP file, extract the entire archive into a local folder.

Keep all game files and directories together.

### 3. Launch the game

Open:

```text
GamejamGame.exe
```

The executable requires its accompanying Unity runtime files and data directories.

Do not move the executable away from the other game files.

## Project Status

**Completed — Game Jam Edition**

This project is considered finished.

The repository preserves the original Game Jam build as a completed game development project.

No additional features or future updates are currently planned.

## Learning Experience

The project represents practical experience with:

- Game development using Unity.
- C# programming in a game development environment.
- 2D gameplay systems.
- Player interaction.
- Puzzle-based game mechanics.
- Scene management.
- Game user interfaces.
- Standalone game builds.
- Development under Game Jam time constraints.

## Source Code Availability

This repository distributes the compiled Windows version of the game.

The original Unity project files, editable scenes and C# source scripts are not included in this repository.

## Author

**Simon Florz Correia**

Software Development Student | C# & .NET | Game Development

[![GitHub](https://img.shields.io/badge/GitHub-SimFLz-181717?style=for-the-badge&logo=github)](https://github.com/SimFLz)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/simflz/)

---

*Created during a Game Jam — from concept to a completed playable experience.*
