Just like in Zombie Horde 1, Zombie Horde 2 implements an admin mode that can be activated on users. The admin mode allows users to become an "admin" and gives them special features exclusive to those who are considered an admin. These features range from giving items and rewards to manipulating player states and other round specific features.

# Admin mode behavior
When admin mode is enabled on a player, this player will remain an admin until they either leave the server or admin mode is disabled on this player again. This means the player will remain admin, even when the map changes. This behavior also persists when the player dies or spectates.

# Enabling or disabling admin mode
Admin mode has two ways to be enabled or disabled.

## RCON scripts (main)
This is the main way to enable/disable admin mode. As a server moderator with RCON access, you can call one of two scripts:
- `zh2_enableadminplayer`
- `zh2_disableadminplayer`

Both scripts take one argument; the player id to enable/disable admin mode.

### Debug menu (alternative, development only)
For builds that enable development mode (devbuilds, sometimes testbuilds) there is the alternative to enable admin mode through the debug menu, found in Zombie Horde 2's settings. This option will only work in development mode as it is otherwise possible for anybody to get admin mode this way.

# Admin mode features
## Player menu
The player menu is the biggest menu available, and holds many features to manipulate the game towards players.
When opening the menu, you have two ways of handling the admin mode actions.

**For all players**: This means the actions invoked will be invoked for all players in the server. In this menu there will be an additional filter that allows you to invoke behavior based on a specific specie, or for all players.

**Individual players**: By selecting an individual player you will be able to invoke behavior on this player specifically. This will open the same menu as "For all players", but adjusted slightly to single players specifically.

The initial player menu will also come with three options to manage bots.

**Add bot (human)**: adds a human bot to the game.

**Add bot (zombie)**: adds a zombie bot to the game.

**Remove bot**: removes a random bot from the game


When selecting the submenu for individual players or all players, more features become available.

**Allow join**: normally players are prevented from joining after the countdown has ended and initial zombies have been chosen. The "Allow join" setting allows you to omit this system and allows you to join the game as it is going on.

**Powers**: Can be used to apply different powers on players. Note that even though some powers are normally impossible to receive for a specie (i.e. fire on a human), these powers WILL work when given through this option.

**Add armor**: Allows you to add or remove armor. Note that even though Zombie Horde 2 only allows a single armor point, more can be given through this option. This value will be clamped between 0-200. One armor point prevents one scratch from infecting you.

**Give containers**: Allows giving a minor or major reward container, which can then be redeemed for 1 reward. Using "Give items" or "Give rewards" allows giving specific items or rewards otherwise randomly provided through this container.

**Give items**: This is a very big list which allows you to give many different items. These range from inventory items to keys.

**Give rewards**: Allows you to give specific rewards.

## Timer menu
The timer menu holds information about the current timers being defined. It allows you to change the active timer

**Add current timer**: Allows adding or removing time from the current active timer. Note that the timer can't go below 0, and not above the maximum defined value for a timer, as defined in the code.

**Pause timer** / **Resume timer**: Pausing and resuming pauses and resumes the current timer as the name suggests. Can be used to pause the game.

## Round menu
The round menu holds information regarding the current round.

**End game**: When pressing this button, the game will be ended. The game will consider this as a draw, and as such will display the ending for this. The game will additionally write a message indicating the round was ended by an admin.

**Kill unsafe players**: When pressing this button, the game will kill any player not currently in a safezone defined using the [safety](api-core-safety) features.

**Disable round state**: When pressing this button, the game will disable the current round state and point to no state. Please consider not using this button unless you know what you're doing, as disabling the round state can have unexpected consequences.

**<[Round name]>**: When pressing the button of one of the round names, the game will change the current round state to this round. Please consider not using this button unless you know what you're doing, as changing the round state can have unexpected consequences.

**Disable round timer**: When pressing this button, the game will disable the current round timer and point to no timer. Please consider not using this button unless you know what you're doing, as disabling the round timer can have unexpected consequences.

**<[Round timer]>**: When pressing the button of one of the round timers, the game will change the current round timer to this timer. Please consider not using this button unless you know what you're doing, as changing the round timer can have unexpected consequences.

## Resist menu
Lists all available resists on the map. The admin is able to start and stop resists from here.
Note that resists might not correctly start or stop depending on implementation. For a resist to properly start and or stop, the resist must make use of an implementation that allows it to run intendedly, such as through the [RESISTELAPSED](api-core-resists) event. If the resist is inline with a script that calls it and waits for completion, it won't have the intended result.