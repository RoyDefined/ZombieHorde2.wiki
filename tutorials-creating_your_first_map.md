Like with Zombie Horde 1, developing your own map is incredibly easy.
Only a few things are required, but the potential for maps go way beyond what will be explained.
This tutorial assumes you are somewhat new to map making, and as such provides a more basic explanation to ensure everybody can follow along.
You will read through the basic features your map can use to give you a ground for your map to be developed on. From there you can pick your own path and extend the map as you want.

Be sure to read up on the API of individual pages for more information on features and its extended documentation.

## Tools
A handful of tools must be downloaded for you to make a map.
- [Zandronum 3.2.1 or later](https://zandronum.com/download) for playing your map.
- [Ultimate Doom Builder](https://ultimatedoombuilder.github.io/) for creating and editing your map.
  - You can also use Slade, though its map editor is less advanced.
- [Slade](https://slade.mancubus.net/) for editing WAD/PK3 files and to add some required lumps.
- The latest [devbuild](resources-devbuilds) which contains the mod code and some helpful files.

## Map Creation

1. Open Ultimate Doom Builder and create a new map.
    - Format: **Hexen** or **UDMF** (UDMF is recommended as it is the most modern, feature-rich format).
2. Add the resources as specified on the [devbuilds](resources-devbuilds) page.
    - The test maps are not required, and you can skip those.
3. The script type is required to be `BCS (zt-bcc)`.
    - Any other script type is unsupported.
    - This script type is used by Zombie Horde 2, and extends the existing ACS language.
    - For more information, see the [BCC wiki](https://github.com/zeta-group/zt-bcc/wiki).
4. Give your map a lump name. Please read below on how to do this.

## Setting your map's lump name / map slot
When deciding on your map's mapslot, there are a few things you should take into consideration.
- Generally Zombie Horde maps get prefixed with `ZExx` for escape maps, and `ZMxx` for survival maps (xx being an available number). See below for explanation on what game modes the mod implements.
- If your map is not explicitly an escape or survival map, or when the map implements its own gamemode, you want to use a mapslot prefixed with `ZSxx`. This way it is clear your map is a special map.
- Your map's mapslot should have the `M` suffix indicating the map is modern and not a legacy map. For example, the map "Death Volcano" exists under `ZE02M` as it is a modern variant of "Paradise Island" under mapslot `ZE02`.
- Please ensure your map occupies an available mapslot which is not used by a previous map.
- Please ensure your map uses a mapslot in a reasonable range.
- Not sure what lump name to give your map, or if the lump is taken? This can always be modified later.

Summary: Use a reasonable mapslot formatted as `ZExxM`, `ZMxxM` or `ZSxxM` (`xx` being the slot number). You can always set a temporary mapslot and decide on this later,

## Escape vs Survival Maps
The mod implements two game modes that can be played. The mod does not explicitly require you to use these game modes, and you can implement your own. However, maps are generally expected to use these game modes. This behaviour might change in the future.

### Escape Maps
Escape maps require the human team to traverse a mostly linear map until they reach the end "safe zone". The safezone is the only place where players survive the map's ending. Anybody outside is killed.
- Escape maps are generally more simple to make sure to their linear layout. However, more code is involved.
- Escape maps must implement [safety](api-core-safety). Safety marks players as safe from game-ending functions.
- Escape maps are expected to implement [resists](api-core-resists) that challenge human defence against zombies.
- Use [initial zombie spawn spots](mechanics-gamemode-initial_zombie_spawn_spots) for players to teleport to when picked as an initial zombie by the game.
  - This feature is optional, but escape maps are generally expected to have zombie teleports. Not adding these means humans stay on their spot when chosen and this can lead to unexpected infections as other humans might assume they are initially safe.
  - Generally [zombie teleport spots](mechanics-gamemode-zombie_teleport_spots) are more commonly used on survival maps, but you can also use them on escape maps and control their behavior (i.e. activate/deactivate individual zombie teleport spots) to improve their usefulness.

### Survival Maps
Survival maps require the human team to hide on a large map and avoid being found by Zombies. Some maps might choose to not prioritize hiding as much and might instead require you to enforce team work to hold back zombies at various spots on the map. You must avoid being infected by the zombie team as the map has a timer that counts down until finally reaching zero. When this is reached all zombies will die and you win the round.
- Usually simpler code-wise but may contain more geometry. A survival map can work without a single line of code.
- Use [zombie teleport spots](mechanics-gamemode-zombie_teleport_spots) to move zombies back to a central area as a means of escape.
  - This feature is optional, but survival maps are generally expected to have zombie teleports.
  - Generally [initial zombie spawn spots](mechanics-gamemode-initial_zombie_spawn_spots) are more commonly used on escape maps, but you can also use them on survival maps to teleport initial zombies to a different location.

## Requirements for your map

- Add a [map definition in a MAPINFO](https://zdoom.org/wiki/MAPINFO/Map_definition) lump using Slade with your map's name:
```
map <LumpName> "My first map"
{
}
```

- Each map must have a [ZHMAPDEF](api-custom_lumps-zhmapdef) lump, added using Slade:
```
Map <MapName>
{
	Properties
	{
		GameMode "Survival|Escape" // Pick which one applies.
	}
}
```

- Each map requires 64 player spawns. Make sure your map has these to avoid [telefragging](https://doom.fandom.com/wiki/Telefrag). To easily add 64 player spawns you can use an existing [prefab](resources-prefabs) which can be inserted using Ultimate Doom Builder.

## Finalizing your map
- Best way to provide your map:
  - Your map is always in a WAD file.
  - Package it inside a [PK3](https://zdoom.org/wiki/Using_ZIPs_as_WAD_replacement) in a `/maps` folder alongside any extra resources in the root or subfolders.
    - Slade makes it very easy to do this.
    - You can also do this yourself. Make a folder and place your content inside of it. You can zip this folder and rename the extension to `.pk3` for the same result.
- For a good reference on how maps can be provided, take a look at how other maps are done by opening them in Slade. The test maps provided with the [devbuilds](resources-devbuilds) are a good reference.
- [ZHMAPDEF](api-custom_lumps-zhmapdef) supports extra information such as graphics.
  - Take a screenshot of your map and include it in the PK3, referencing it in the lump.
  - If you don't do this your map will not have a visual image during map voting.
  - See the wiki page for additional information.
