
# ZHMODDEF -> Radio

The `ZHMODDEF` lump allows for defining radio music for Zombie Horde 2. The radio music defined in this category can be used by players that own the radio found on various maps.

The radio's behaviour is further explained [here](Radio).


## Syntax
```
Radio
{
    Track "<LumpName>"
    {
        Name "<Song title>",
        Author "<Artist>",
        Remark "<Extra info>",
    },
    
    ...
}
```
- `Track "<LumpName>"`: The internal lump name of the track.
- `Name "<Song title>"`: The main title displayed when players pick music.
- `Author "<Artist>"`: The artist shown below the title.
- `Remark "<Extra info>"`: Optional extra information about the track.