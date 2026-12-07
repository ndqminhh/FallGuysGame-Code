# 🎮 Sky Rush — Fall Guys with a Twist!

A colorful, single-player 3D obstacle course game developed in **Unity 6** using **C# and ProBuilder**.

Inspired by Fall Guys, Sky Rush challenges players to navigate floating platforms, avoid moving obstacles, overcome dangerous challenges, and reach the finish line as quickly as possible!

This project was created for **VGP233 — Programming for Game Engines, Assignment 3**.

---

## 🎯 Game Overview

In Sky Rush, players control a 3D character and must complete an obstacle course filled with challenging jumps, rotating hammers, moving platforms, and hazards.

Players must carefully time their movements, activate checkpoints, and reach the finish line to record their final completion time.

**The objective is simple: Reach the finish line as fast as possible!**

## ✨ Features

- **Third-Person Character Controller** — Smooth movement with keyboard controls and a mouse-controlled camera.
- **Animated Character** — A 3D character with Idle, Running, and Jumping animations.
- **Obstacle Course** — Colorful platforms and challenging jumps created with Unity ProBuilder.
- **Rotating Obstacles** — Spinning hammers that can knock the player off platforms.
- **Moving Platforms** — Platforms that move horizontally and transport the player.
- **Knockback System** — Obstacles push the player away when hit.
- **Checkpoint System** — Automatically saves progress and respawns the player after falling.
- **Race Timer** — Tracks the player's completion time.
- **Victory Screen** — Displays the final time after reaching the finish line.
- **Restart System** — Allows players to restart and improve their time.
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
| Escape | Unlock Mouse Cursor |

## 🏁 Level Design

The obstacle course consists of four main stages.

### Stage 1 — Jumping Platforms

Jump between floating platforms while avoiding falling into the void.

### Stage 2 — Spinning Hammer Arena

Navigate an arena filled with rotating hammers that can knock the player off the course.

### Stage 3 — Moving Platforms

Time your jumps and ride moving platforms to cross large gaps.

### Stage 4 — Final Gauntlet

Avoid moving obstacles, cross the final bridge, and reach the finish line!

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Unity 6 | Game Engine |
| C# | Gameplay Programming |
| ProBuilder | 3D Level Design |
| Unity Character Controller | Player Movement and Collision |
| Unity Animator | Character Animations |
| TextMeshPro | Timer and User Interface |
| Universal Render Pipeline (URP) | Graphics and Lighting |
| Git & GitHub | Version Control |

## 📥 How to Play

### Option 1 — Play the Windows Build

1. Download the playable Windows build from the repository's **Releases** section or the included Build folder.
2. Extract the downloaded ZIP if necessary.
3. Open the extracted game folder.
4. Double-click the game's `.exe` file.
5. Start playing!

**Note:** Keep the executable and its accompanying Unity data files in the same folder.

### Option 2 — Run in Unity

1. Clone or download this repository.
2. Open Unity Hub.
3. Click **Add Project from Disk**.
4. Select the downloaded Unity project folder.
5. Open the project using Unity 6.
6. Open `Assets/Scenes/ObstacleCourse.unity`.
7. Press **Play** in the Unity Editor.

## 📂 Project Structure

- **Assets/Animations/** — Animator Controller and animation assets.
- **Assets/ImportedAssets/** — Imported 3D characters and environmental assets.
- **Assets/Scenes/** — Main gameplay scene.
- **Assets/Scripts/Player/** — Player movement, camera and animation scripts.
- **Assets/Scripts/Obstacles/** — Obstacle movement and knockback scripts.
- **Assets/Scripts/Game/** — Checkpoints, timer, game manager and finish logic.
- **Assets/Materials/** — Materials used in the game.
- **Packages/** — Unity package dependencies.
- **ProjectSettings/** — Unity project configuration.

## 🏆 Gameplay Objective

Complete all four stages and reach the finish line in the shortest possible time.

If you fall off the course, you'll respawn at your latest activated checkpoint. The timer continues running, so every mistake counts!

Challenge yourself to improve your completion time.

## 🎨 Assets and Credits

- **Game Engine:** Unity Technologies — Unity 6
- **Character and Environment Assets:** KayKit by Kay Lousberg
- **Level Design:** Unity ProBuilder
- **Programming:** C#
- **Game Concept:** Fall Guys-inspired obstacle course

Third-party assets belong to their respective creators and are used under their applicable licenses.

## 📚 Academic Project

**Course:** VGP233 — Programming for Game Engines  
**Assignment:** Assignment 3 — Fall Guys with a Twist!  
**Game Engine:** Unity 6  
**Genre:** 3D Platformer / Obstacle Course  
**Platform:** Windows PC  
**Game Mode:** Single Player

---

⭐ **Thanks for checking out Sky Rush! Have fun and try to beat your best time!**
