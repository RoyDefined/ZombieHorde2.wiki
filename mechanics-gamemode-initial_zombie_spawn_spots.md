Initial zombie spawn spots are a mechanism commonly used in escape maps.
When placing spots, humans will be teleported to this spot when chosen as one of the initial zombies for that map. After that they are infected and may proceed with the map.

## Adding initial zombie spawn spots
You can add initial zombie spawn spots to any map by placing the actor found under `Teleports` with the same name.
The mod has a hardcoded limit of 50 teleport spots per map.
The mod will teleport a human to spawn spot based on its spawn id, meaning spots with a lower id are used first.

> [!CAUTION]
> If the mod does not have enough spawn spots to choose from, it will wrap around and pick previously occupied spots. This will cause [telefragging](https://doom.fandom.com/wiki/Telefrag). Place enough spots to ensure all zombies are properly teleported. This limitation will be addressed in a future version.