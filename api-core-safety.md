Safety is a mechanism commonly used in Escape maps to mark players as "safe" from game-ending functions.
It allows mappers to control which players survive or get eliminated when certain scripted events occur.

## Purpose

- Marks players as **safe** or **unsafe** depending on their position or progression.
- Works in combination with kill functions such as [`KillUnsafePlayers`](api-core-endgame) to end the game.
- Provides a simple way to ensure only players who have reached a certain area survive.

## Game namespace

```c
// Marks the activator as safe.
GetIsSafe(true);

// Marks player id 5 as safe.
GetPlayerIsSafe(5, true);

// Returns if the activator is safe.
bool selfSafe = GetIsSafe();

// Returns if player id 5 is safe.
bool safe = GetPlayerIsSafe(5);
```

- `void SetIsSafe(bool safe)`
  - **safe**: A boolean indicating if the activator should be marked safe or unsafe.
- `void SetPlayerIsSafe(int id, bool safe)`
  - **id**: The id of the player to mark safe.
  - **safe**: A boolean indicating if the player should be marked safe or unsafe.
- `bool GetIsSafe()`
  - Returns a boolean indicating if the activator is safe.
- `bool GetPlayerIsSafe(int id)`
  - **id**: The id of the player to return if safe.
  - Returns a boolean indicating if the player is safe.

## Script Usage
- `script "zh2_script_setissafe" (void)`

Notes on this script:
- Can be directly used on linedefs.
- Script linedef must face the **unsafe** side for the script to correctly handle safety.
- When a player crosses the line:
  - Crossing the safe side marks them safe.
  - Crossing the unsafe side marks them unsafe.

This removes the need for custom ACS when implementing safety boundaries.

## Kill Functions
Safety is checked when calling kill functions.
The most common kill function used with safety is `KillUnsafePlayers`.
See the [end game](api-core-endgame) page for more details.


## Safety Slots

> [!NOTE]
> This feature will be available in a future version.

Safety allows a parameter to indicate the slot, which allow multiple independent safe zones.

- Each slot represents a separate safety area.
- Players can be assigned to a slot using:
  ```c
  // Marks the activator as safe in slot `3`
  SetIsSafe(true, 3);
  ```
- Proceeded by calling a kill function:
  ```c
  Game::KillUnsafePlayers(3);
  ```
- This will kill all players **not** in slot 3, while those in slot 3 remain unaffected.

This will let maps create multiple stages of safety, such as checkpoints or separate routes, that function independently.