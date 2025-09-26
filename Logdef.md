
# Logdef lump
The logdef lump is a custom mod lump. The purpose of the lump is managing logging severities in the application, and it allows the ability to suppress lower severity warnings. This suppression is possible on a global level, or per "log source". A log source in this instance is passed into the logger as a message is being written.

Information about the logger can be found [here](Logger).

## Syntax:
```
LogLevels
{
    Default "Level",
    Override
    {
        { "Source1", "Level", },
        { "Source2", "Level", },
        ...
    }
},
```
- `Default`: Sets the global baseline log level at which all messages must pass.
- `Override`: Sets the log level for a specific log source.

Setting `Override` will take priority over `Default` for that log source.
