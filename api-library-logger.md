The logger provides a consistent way to write messages during gameplay or development.
Logging is grouped in a set of functions which allow logging with a specific severity, and a set of functions to target specific players or groups of players.

## Quick Start

```c
/* Logging that logs messages with severities */

Logger::LogDebug("Game", "Initialized a new round.");
Logger::LogInformation("Match", "Picked a new zombie.");
Logger::LogWarning("Round", "Failed to start resist.");
Logger::LogError("Map", "Failed to move to the next map.");
Logger::LogFatal("Mode", "Could not pick zombies.");

/* Logging that target specific players or groups of players. */

// Send to every player.
Logger::LogBold("The round is starting.");

// Send to the activator of the script.
Logger::LogActivator("You are the zombie!");

// Send to everyone except a specific player.
Logger::LogExcept("Player " + str(playerId) + " is the zombie!", playerId);

// Send to a specific player.
Logger::LogTo("You are the last human.", playerId);
```

## Configuring severity

Logging can be configured from the [LOGDEF](api-custom_lumps-logdef), which allows you to configure the global log level, or log levels specific to log sources.

There are two cvars available which you can use to set a hard default on the log level used.
Note that these will always overrite the default levels when set.

**Cvars:**
- `sv_zh2_overridelogseverity`: Sets the log severity used serverside.
- `cl_zh2_overridelogseverity`: Sets the log severity used clientside.

In offline games only `cl_zh2_overridelogseverity` will be used.

**Values:**
- `0, Unspecified`: The cvar will not be used. The game will instead use the severities configured in `LOGDEF`.
- `1, Debug and higher`: Log all messages with severity debug and higher. This means every single message is logged.
- `2, Info and higher`: Log all messages with severity info and higher.
- `3, Warning and higher`: Log all messages with severity warning and higher.
- `4, Error and higher`: Log all messages with severity error and higher.
- `5, Log nothing`: Never log any messages.

## Configuring behaviour

Two cvars can be used to configure the logger's behaviour.

**Cvars:**
- `cl_zh2_offlinedirectlogging`: When enabled, log messages will be send directly rather than following the flow which is used in online games. This makes log messages appear sooner, but this behaviour will be different online.
- `cl_zh2_usebufferedlogging`: When enabled, logging will use a buffer on the client. This buffer ensures log messages appear in order. Disabling this will make log messages appear sooner, but log messages will appear in reverse order.
