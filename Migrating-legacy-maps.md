# Migrating legacy maps
Documented is steps on migrating old maps from Zombie Horde 1 into Zombie Horde 2 as legacy maps.

## 1. Gamemode migration
Maps require an entry defined in ZHMAPDEF for the map, with the included gamemode.
Defining a game mode replaces the previous `#import "zegame.acs"` / `#import "zmgame.acs"` syntax added to a map's ACS to define the game mode.

```
Map ZE01
{
	Properties
	{
		GameMode "Escape" | "Survival", // Pick which one applies.
		IsLegacyMap true, // Enable this value to properly mark your map as a legacy map.
	}
}
```

More information about this lump can be found [here](ZHMapdef).

## 2. Texture migration
Zombie Horde 2 has not modified any textures and your map should largely not change. However, there are a handful of textures that were erroneously part of Zombie Horde 1, which have been removed. If you have been affected by this change, please Change these textures.
**Tip**: Should your map be in Hexen format, converting it to UDMF greatly helps with this step. The TEXTMAP lump provided with UDMF maps can easily be modified with find and replace tools.
- Texture `METAL -` and similar textures erroneously ending with a dash have had their dash removed and are now `METAL`.
- Texture `0854 @` and similar textures erroneously ending with an at sign have had their dash removed and are now `0854`.

## 3. Actor migration
A selection of actors from Zombie Horde 1 have been removed and are no longer available. To ensure a clean conversion these actors are by default no longer shown on the map, not even as an error.
It is recommended you replace these actors. For the list of actors that have been removed, please view [this](../blob/main/src/ZombieHorde2Legacy/actors/legacy/removed.dec) DECORATE file which will be up to date with all legacy actors no longer in use.

## (optional) 4. Convert map format from Hexen to UDMF
It is strongly recommended to convert your map to **UDMF** format for better compatibility. UDMF is the modern standard in map formats.
1.  Open your map in **Ultimate Doom Builder**.
2. Go to `Edit -> Map Options`
3.  Go to `Game Configuration`.
4.  Select `Zandronum: Doom 2 (UDMF)`.

Your map will now be converted to use **UDMF** format. Make sure to save.
This ensures all advanced features in Zombie Horde 2 are available and your map is up to date with the correct map format.