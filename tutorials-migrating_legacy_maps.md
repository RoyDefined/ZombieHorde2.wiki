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

More information about this lump can be found [here](api-custom_lumps-zhmapdef).

## 2. Texture migration
Zombie Horde 2 has not modified any textures and your map should largely not change. However, there are a handful of textures that were erroneously part of Zombie Horde 1, which have been removed. If you have been affected by this change, please Change these textures.
**Tip**: Should your map be in Hexen format, converting it to UDMF greatly helps with this step. The TEXTMAP lump provided with UDMF maps can easily be modified with find and replace tools.
- Texture `METAL -` and similar textures erroneously ending with a dash have had their dash removed and are now `METAL`.
- Texture `0854 @` and similar textures erroneously ending with an at sign have had their dash removed and are now `0854`.

## 3. Actor migration
A selection of actors from Zombie Horde 1 have been removed and are no longer available. To ensure a clean conversion these actors are by default no longer shown on the map, not even as an error.
It is recommended you replace these actors. For the list of actors that have been removed, please view [this](../blob/main/src/ZombieHorde2Legacy/actors/legacy/removed.dec) DECORATE file which will be up to date with all legacy actors no longer in use.

## 4. Sound migration
All sounds have had their naming changed and improved to better reference them and to categorize them. If your maps and/or actors use existing sounds, please review them based on where they originated from (core, beta, mappack, testpack, Doom) and look into the related Zombie Horde 2 files for their new names. The names of the sounds will have a similar name as the original.

## 5. Other breaking changes
Despite the support for similar actors and features, there are a few other cases that have been changed. Please review these changes in case your map is affected.
- LOCKDEF **#21** was occupied by a lock for both Castlevania's Night Sapphire and Walkerrr's Old key. Please ensure you change your LOCKDEF index to **#24** when you use Walkerrr's Old key for doors.
- Zombie Horde 2 adds support for both the original and modern version of `ZM21` "City of Silence". Support has been added for both versions of the camera. You can continue using the old camera under DoomedNum **1592**, and you can now use the new one under DoomedNum **1989**.

## (optional) 6. Convert map format from Hexen to UDMF
It is strongly recommended to convert your map to **UDMF** format for better compatibility. UDMF is the modern standard in map formats.
1.  Open your map in **Ultimate Doom Builder**.
2. Go to `Edit -> Map Options`
3.  Go to `Game Configuration`.
4.  Select `Zandronum: Doom 2 (UDMF)`.

Your map will now be converted to use **UDMF** format. Make sure to save.
This ensures all advanced features in Zombie Horde 2 are available and your map is up to date with the correct map format.

**CAUTION:** There are two breaking changes that come with migrations. It is possible there are more.
- Migration changes the behaviour of the [Generic_Ceiling](https://zdoom.org/wiki/Generic_Ceiling) and other crushing action types such as [Ceiling_LowerAndCrush](https://zdoom.org/wiki/Ceiling_LowerAndCrush) to continue lowering when hitting a player. This has a chance of getting players stuck. Make sure your crusher doesn't break, or look into a crusher with a [Crushing mode](https://zdoom.org/wiki/Crushing_mode) which allows you to revert the behaviour back into Hexen mode.
- Migration might break your ladder when it is a middle texture and your `thrust z` action to move upwards is on a separate linedef. Please try fixing this by moving the action on the actual ladder.

## 7. Mapslot migration
Please ensure your map occupies an available mapslot which is not used by a previous map. Please also ensure your map uses a mapslot in a reasonable range. Please ensure escape maps use a mapslot formatted with the `ZExx` prefix and survival maps use a mapslot formatted with the `ZMxx` prefix (xx being an available number).