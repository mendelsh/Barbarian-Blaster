## Barbarian Blaster

Barbarian Blaster is a small 3D/2.5D tower-defense style game built with **Godot 4.2**.  
You place turrets that automatically track and fire at barbarians marching along a fixed path toward your base.  
If too many barbarians reach the base, you lose; if you hold out, you win.

### Screenshot

![Gameplay screenshot](screenshot.jpeg)

### Gameplay Overview

- **Goal**: Stop waves of barbarians from reaching your base.
- **Base**: Your base (`Base/base.gd`) starts with a limited amount of health; when it reaches 0, the level reloads.
- **Enemies**:
  - Follow a predefined path (`Enemy/enemy.gd` extends `PathFollow3D`).
  - Have health and grant gold when destroyed.
- **Turrets**:
  - Track the most advanced enemy within range and fire projectiles toward it (`Turret/turret.gd`).
  - Fire on a timer; each shot spawns a projectile scene.
- **Economy**:
  - A `Bank` node (`Bank.gd`) tracks your gold.
  - Enemies add gold to the bank when killed; this can be used by UI/logic to buy more turrets or upgrades.
- **Difficulty**:
  - A `DifficultyManager` scene controls how waves or enemy stats scale over time (`DifficultyManager/difficulty_manager.gd`).

### Project Structure

- **Core scenes and config**
  - `project.godot` – Godot 4.2 project file.
  - `BaseLevel.tscn` – Main scene (entry point) referenced by `project.godot`.
  - `Assets/` – 3D models (`.glb`) and textures for the level, enemies, and turrets.
- **Gameplay**
  - `Base/base.tscn` & `Base/base.gd` – The player base; tracks and displays base health.
  - `Enemy/enemy.tscn` & `Enemy/enemy.gd` – Enemy unit that walks along the path and damages the base.
  - `EnemyPath.gd` – Script for the enemy path / spawner logic (attached to a `Path3D`).
  - `Turret/turret.tscn` & `Turret/turret.gd` – Turret that targets and shoots at enemies.
  - `Turret/projectile.tscn` & `Turret/projectile.gd` – Projectile fired by turrets.
  - `TurretManager.gd` – Central logic for managing placed turrets (placement, references to path, etc.).
  - `Bank.gd` – Stores the current gold amount; enemies deposit gold here when they die.
  - `DifficultyManager/difficulty_manager.tscn` & `.gd` – Controls pacing/difficulty (e.g., enemy count, stats, or spawn rate).
  - `RayPickerCamera/ray_picker_camera.tscn` & `.gd` – Camera script for clicking / ray picking into 3D space (e.g., selecting turret placement tiles).
- **UI**
  - `UserInterface/victory_layer.tscn` & `.gd` – A victory overlay that shows when the player wins.
- **Mesh libraries**
  - `MeshLibraries/SpaceLibrary.tres` & `SpaceLibraries.tscn` – Mesh / model libraries used to populate the level.

### Requirements

- **Engine**: Godot **4.2** (or compatible 4.x version).
- **Platform**: Desktop (Windows/macOS/Linux). Export templates are optional but recommended if you want to create standalone builds.

### Running the Game

1. **Install Godot 4.2**  
   Download the Godot 4.2 editor from the official site.

2. **Open the project**
   - Start Godot.
   - Click **Import** / **Scan** and select this project folder (containing `project.godot`).
   - Open `project.godot`.

3. **Run**
   - Press **F5** (or the **Play** button) to run the main scene (`BaseLevel.tscn`).

### Basic Code Concepts

- **Base health**
  - The base stores `max_health` and `current_health` and shows it above the base as 3D text.
  - When `current_health` drops below 1, the current scene is reloaded.
- **Enemies**
  - Each enemy has `max_health`, `current_health`, movement `speed`, and `gold_earnd`.
  - When an enemy’s health hits 0, it plays a damage animation, increases `bank.gold`, and calls `queue_free()` to remove itself.
  - When an enemy reaches the end of the path, it calls `base.take_damage()` and then removes itself.
- **Turrets**
  - Continuously look for the most advanced (`progress`) enemy within `turret_range`.
  - When the fire timer times out and a target exists, the turret:
    - Spawns a projectile instance.
    - Positions it at the cannon muzzle.
    - Sets its travel `direction` based on the turret’s forward vector.

### Controls

- **Mouse**:
  - Left-click (`click` input action) is configured in `project.godot` for interacting with the 3D world (e.g., selecting tiles / placing turrets).
- **Keyboard**:
  - There are no hardcoded movement controls for the player character; interaction is primarily through mouse clicks and UI buttons.

Depending on your current Godot setup, you may want to tweak graphics quality (e.g., MSAA settings) in **Project Settings → Rendering** if performance is an issue.