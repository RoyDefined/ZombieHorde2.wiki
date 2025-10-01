Zombie teleport spots are a mechanism commonly used in survival maps.
When placing spots, zombies will be able to teleport to these spots using their zombie teleport ability, callable using the keybind with the same name.
The server can choose how often they can do this, and how the feature behaves.

## Adding zombie teleport spots
You can add zombie teleport spots to any map by placing the actor found under `Teleports` with the same name.
The mod has a hardcoded limit of 100 teleport spots per map.
The mod will teleport a zombie to a random active teleport spot.

## Handling zombie teleport spots

> [!NOTE]
> This feature will be available in a future version.

You may manipulate how zombie teleport spots behave by enabling and disabling specific ones.

The following rules apply:
- Zombie teleport spots with Thing ID 0 are always the default chosen zombie teleport spots. When the map starts these will always be available to zombies.
- You can add teleport spots with a different Thing ID to mark them as separate spots.
- Use functions to handle which ones are enabled by referencing these Thing IDs.

### Game namespace

```c
// Set the zombie teleport spots with tid 8 as active.
Game::SetCurrentZombieTeleportSpotTid(8);

// Which teleport spot is currently active?
int tid = Game::GetCurrentZombieTeleportSpotTid();

// Turn off zombie teleports.
Game::DisableZombieTeleportSpots();
```

- `void SetCurrentZombieTeleportSpotTid(int tid)`
  - **tid**: The Thing ID of the zombie teleport spots to enable.
- `int GetCurrentZombieTeleportSpotTid()`
  - Returns the Thing ID of the current active zombie teleport spots. If 0, the default is used.
- `void DisableZombieTeleportSpots()`
  - Disables zombie teleport spots. Zombies will not be able to use the spots when calling this function. To activate them again, use `SetCurrentZombieTeleportSpotTid`.