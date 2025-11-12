Like with Zombie Horde 1, developing your own map is incredibly easy!

The mod is very beginner friendly when it comes to making a map. You don't even need to write any ACS if you are not comfortable with it.
However, if you are ready for more then the potential is nearly endless, and Zombie Horde 2 provides a wide amount of API functions and scripts for you to use and implement great features with.

This tutorial assumes you are somewhat new to map making, and as such provides a more basic explanation to ensure everybody can follow along.
You will read through the basic features your map can use to give you a ground for your map to be developed on. From there you can pick your own path and extend the map as you want.

Be sure to read up on the API of individual pages for more information on features and its extended documentation.

## Tools
A handful of tools must be downloaded for you to make a map.
- [Zandronum 3.2.1 or later](https://zandronum.com/download) for playing your map.
- [Ultimate Doom Builder](https://ultimatedoombuilder.github.io/) for creating and editing your map.
  - You can also use Slade, though its map editor is less advanced.
- [Slade](https://slade.mancubus.net/) for editing WAD/PK3 files and to add some required lumps.
- The latest devbuild is required to make a map.
  - [Download the latest builds here](https://drive.google.com/drive/folders/1cud3Pq49OylO6ldHsN3APtv0zYH9L7fr?usp=sharing).
  - [Read about different builds here](resources-build_information).

## Map Creation

1. Open Ultimate Doom Builder and create a new map.
    - Format: **UDMF** is required. UDMF is the most modern, feature-rich format and the mod internally expects this format for its tooling.
2. The required resources are described on the [build information](resources-build_information) page.
    - Use **fakeiwad** as the IWAD.
    - Use **Core** for running Zombie Horde 2.
    - Use **Editor** only inside Ultimate Doom Builder (exclude when running Zandronum).
    - The **TestMaps** are not required, and you can skip those.
3. The script type is required to be `BCS (zt-bcc)`. You can skip this if you don't plan on writing ACS. If you do plan on writing ACS, then this script type is mandatory and any other script type is not supported.
    - For more information, see the [BCC wiki](https://github.com/zeta-group/zt-bcc/wiki).
4. Give your map a lump name. There are some rules for this, but you can also do this later.
Read more about what the mod expects in terms of lump naming below.

## Setting your map's lump name / map slot
- Use the `ZExx` prefix for escape maps.
- Use the `ZMxx` prefix for survival maps.
- See below for explanation on what gamemodes are and what game modes the mod implements.
- If your map is not explicitly an escape or survival map, or when the map implements its own gamemode, you want to use a mapslot prefixed with `ZSxx`. This way it is clear your map is a special map.
- New maps that are not migrations should suffix the mapslot with `M` (e.g. ZE01M).
- Please ensure your map occupies an available mapslot which is not used by a previous map.
- Please ensure your map uses a mapslot in a reasonable range.

Summary: Use a reasonable mapslot formatted as `ZExxM`, `ZMxxM` or `ZSxxM` (`xx` being the slot number). You can always set a temporary mapslot and decide on this later.

## Escape vs Survival Maps
The mod implements two game modes that can be played. Maps are generally expected to use these game modes. This behavior might change in the future.

### Escape Maps
Escape maps require the human team to traverse a mostly linear map until they reach the end "safe zone". The safezone is the only place where players survive the map's ending. Anybody outside is killed.
- This game mode type requires the use of ACS.
- Escape maps are generally more simple to make sure to their linear layout. However, more code is involved.
- Escape maps must implement [safety](api-core-safety). Safety marks players as safe from game-ending functions.
- Escape maps are expected to implement [resists](api-core-resists) that challenge human defence against zombies.
- Use [initial zombie spawn spots](mechanics-gamemode-initial_zombie_spawn_spots) for players to teleport to when picked as an initial zombie by the game.
  - Escape maps are generally expected to have zombie teleports. This feature is optional. Not adding these means humans stay on their spot when chosen and this can lead to unexpected infections as other humans might assume they are initially safe.
  - You can use [zombie teleport spots](mechanics-gamemode-zombie_teleport_spots). These are more commonly used on survival maps, but you can also use them on escape maps and control their behavior (i.e. activate/deactivate individual zombie teleport spots) to improve their usefulness.

### Survival Maps
Survival maps require the human team to hide on a large map and avoid being found by Zombies. Some maps might choose to not prioritize hiding as much and might instead require you to enforce team work to hold back zombies at various spots on the map. You must avoid being infected by the zombie team as the map has a timer that counts down until finally reaching zero. When this is reached all zombies will die and you win the round.
- ACS can be completely optional.
- Usually simpler code-wise but may contain more geometry.
- Use [zombie teleport spots](mechanics-gamemode-zombie_teleport_spots) to move zombies back to a central area as a means of escape.
  - This feature is optional, but survival maps are generally expected to have zombie teleports.
- You can use [initial zombie spawn spots](mechanics-gamemode-initial_zombie_spawn_spots). These are more commonly used on escape maps, but you can also use them on survival maps to teleport initial zombies to a different location.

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

- Each map requires 64 player spawns. Make sure your map has these to avoid [telefragging](https://doom.fandom.com/wiki/Telefrag). To easily add 64 player spawns you can use an existing [prefab](resources-prefabs). These files can be opened using Ultimate Doom Builder's prefab loader.

## Finalizing your map
**NOTE:** these steps are optional but help development!

- Best way to provide your map is by doing one of two things
  - Your map is always in a WAD file without any extra resources. Package it inside a [PK3](https://zdoom.org/wiki/Using_ZIPs_as_WAD_replacement) in a `/maps` folder alongside any extra resources in the root or subfolders.
  - Alternatively contain all your resources in the WAD file. These will then be extracted and included in the mod.
- For a good reference on how maps can be provided, take a look at how other maps are done by opening them in Slade. The test maps provided with the [devbuilds](resources-devbuilds) are a good reference.
- Provide extra metadata in the [ZHMAPDEF](api-custom_lumps-zhmapdef) lump, such as a map graphic.
  - Take a screenshot of your map and include it in the PK3, referencing it in the lump.
  - If you don't include this then this will be done for you.

## Submitting your map

Submitting your map and having it accepted allows it to be included in future builds of Zombie Horde 2. This process exists to ensure proper quality maps are being hosted and played to avoid possible malicious intend and to avoid bad maps from being included.

**NOTE:** submission is optional. You are free to host your own server and include your map to be played, outside of official servers.

Submitting your map can be done in two ways.
- **Recommended**: Join the Discord server and provide the map in the contribution channel.
- Make an issue on this repository with the new map.

Your map will be reviewed to ensure it is up to par in terms of quality. It might be possible you will be asked to apply changes.

If your map is accepted, it will be added to the GitHub repository. You will be able to then find it in the [map sources folder](../blob/main/mapsrc/).
**NOTE:** you don't have to do this yourself, this will be done for you.
