# 🎮 fallguystwists

A colorful, single-player 3D obstacle course game developed using **Unity 6, C#, and ProBuilder**.

Inspired by Fall Guys, players must navigate challenging obstacles, jump between platforms, avoid moving hazards, and reach the finish line as quickly as possible.

This project was developed for **VGP233 — Programming for Game Engines, Assignment 3: Fall Guys with a Twist!**

---

## 🎯 Game Overview

In **fallguystwists**, players control an animated 3D character through a colorful obstacle course featuring rotating hammers, floating platforms, moving obstacles, and checkpoints.

The objective is to complete the course in the shortest possible time without falling off the platforms.

## ✨ Features

- **Third-Person Controls** — Character movement using WASD and a mouse-controlled camera.
- **Animated Character** — Idle, running, and jumping animations.
- **Obstacle Course** — Multiple challenging stages created with Unity ProBuilder.
- **Rotating Hammers** — Spinning obstacles that can knock players off platforms.
- **Moving Platforms** — Horizontally moving platforms that players can ride.
- **Knockback System** — Obstacles push the player when hit.
- **Checkpoint System** — Automatically saves progress and respawns the player after falling.
- **Game Timer** — Tracks the player's total completion time.
- **Victory Screen** — Displays the final completion time.
- **Restart System** — Allows players to restart the course.
- **1920 × 1080 Resolution** — Designed for Full HD gameplay.

## 🎮 Controls

| Key | Action |
|---|---|
| W | Move Forward |
| A | Move Left |
| S | Move Backward |
| D | Move Right |
| Space | Jump |
| Mouse | Rotate Camera |
| Esc | Unlock Mouse Cursor |

## 🏁 Level Design

### Stage 1 — Jumping Platforms
Jump across floating platforms while avoiding falling.

### Stage 2 — Spinning Hammer Arena
Navigate through rotating obstacles that can push the player off the platform.

### Stage 3 — Moving Platforms
Time your movement and ride platforms across large gaps.

### Stage 4 — Final Gauntlet
Avoid moving obstacles, cross the final bridge, and reach the finish line.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Unity 6 | Game Engine |
| C# | Gameplay Programming |
| ProBuilder | Level Design |
| Character Controller | Player Movement |
| Unity Animator | Character Animations |
| TextMeshPro | UI and Timer |
| Universal Render Pipeline | Graphics |
| Git & GitHub | Version Control |

## 📥 Installation & How to Play

### Option 1 — Play the Windows Build

1. Download the Windows build from the repository's Releases section or Build folder.
2. Extract the downloaded files.
3. Open the extracted folder.
4. Run the game's `.exe` file.
5. Enjoy the game!

**Note:** Keep the `.exe` file and all accompanying game data files together.

### Option 2 — Run in Unity

1. Clone this repository.
2. Open Unity Hub.
3. Select **Add Project from Disk**.
4. Choose the project folder.
5. Open the project in Unity 6.
6. Navigate to `Assets/Scenes/ObstacleCourse.unity`.
7. Press Play.

## 📂 Project Structure

```text
Assets/
├── Animations/
├── ImportedAssets/
├── Materials/
├── Prefabs/
├── Scenes/
│   └── ObstacleCourse.unity
├── Scripts/
│   ├── Player/
│   ├── Game/
│   └── Obstacles/
└── UI/

Packages/
ProjectSettings/
```

## 🏆 Game Objective

Complete the obstacle course in the shortest possible time.

Falling off the platform returns the player to the most recently activated checkpoint.

The timer continues running throughout the game and stops when the player reaches the finish line.

Try to improve your completion time with each attempt!

## 🎨 Assets & Credits

- **Game Engine:** Unity 6
- **3D Characters & Environment:** KayKit by Kay Lousberg
- **Level Design:** Unity ProBuilder
- **Programming:** C#

Third-party assets remain the property of their respective creators.

---

⭐ **Thanks for checking out fallguystwists! Have fun!**
