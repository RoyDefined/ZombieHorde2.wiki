The `ZHMAPDEF` lump is a custom definition file used by Zombie Horde 2 to describe map-specific configuration.  
It allows you to define multiple different properties for your map in a lump rather than using ACS.

## Syntax
```
Map <MapName>
{
    Properties
    {
        GameMode "Survival|Escape",
        IsLegacyMap true|false,
        IsNew true|false,
        Graphic "<Name>",
    },

    Events
    [
        { "<EventName>", "<ScriptName>" },
        ...
    ],

    Resists
    [
        {
            Length <Seconds>,
            TopReasonLabel "<Text>",
            TimeReasonLabel "<Text>",
        },
        ...
    ],
}
```
### Properties
Properties contains information that defines the map. Unlike everything else defined for a map, this information is always loaded and available in the ACS.
- `GameMode`: Which game mode this map uses. By setting this gamemode the code will set up your map for that gamemode.
- `IsLegacyMap`: Marks if the map is carried over from Zombie Horde 1. Enabling this will draw "legacy map!" in the map voting screen. Additionally, zombies will by default use the old zombie skin on this map.
- `IsNew`: Marks if the map is new. Enabling this will draw "new!" in the map voting screen.
- `Graphic`: Reference to a graphic used in map voting.
   - Recommended image format is PNG.
   - Minimal size must be `512x300`. You can adjust images using the [TEXTURES](https://zdoom.org/wiki/TEXTURES) lump, but make sure the image is not smaller.

When making a new map, `GameMode` is **required**.

### Events
Events allow defining script hooks that must be invoked when that event triggers. It allows very easy implementations based on events happening on the map, when required.
A full list of all events can be found [here](api-core-events).
The EventName must be one of these events, and the ScriptName must be a valid script name.

### Resists
Resists allow defining resists commonly used in escape maps. More information about resists can be found [here](api-core-resists). This includes explanation on writing resists and calling resists.
-`Length`: Duration of the resist in seconds.
-`TopReasonLabel`: The message that is displayed at the top. Commonly used for the main resist reason.
-`TimeReasonLabel`: The message that is displayed at the bottom. Commonly used to display the time.

The length of a resist is **required**. The labels can be ommitted.