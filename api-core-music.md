Zombie Horde 2 implements its own music functions to give more granular control over how and when music should be played.

> [!NOTE]
> The majority of this API has not yet been implemented. At a later stage, `Music::SetMusic` will be extended with features that allows you to replace radio or full server music.

## Music namespace

```c
// Playing music
Music::SetMusic("Foo");
Music::SetMusic("Bar", 1);

// Setting new music
Music::SetDefaultMusic("Baz");
Music::SetDefaultMusic("Qux", 1);
```

Function `SetDefaultMusic` extends how `SetMusic(“*”)` behaves by giving more granular control over default music and allows you to set the new default track to play instead of the track being hardcoded from MAPINFO. Users can then return to this default music through the menu.

API functions:
- `void SetMusic(str track, int order = 0)`
  - **track**: The track to play.
  - **order**: The order of the track. This is similar to what the internal `SetMusic` accepts.
- `void SetDefaultMusic(str track, int order = 0)`
  - **track**: The track to set as the default.
  - **order**: The order of the track. This is similar to what the internal `SetMusic` accepts.
