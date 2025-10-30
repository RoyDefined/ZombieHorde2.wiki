The Event Bus is a system created for Zombie Horde 2 that allows you to hook into gameplay events and run your own code when these events get invoked.
By registering callbacks to predefined event keys, you can extend or customize the behavior of your map or game mode. This way your map can quickly and easily respond to events that trigger, instead of resorting to possible polling or other tactics to respond to these changes.


## How it works

- An event is identified by a unique event key, which is a predefined string. See below for the possible keys.
- You provide a script (by name or number) that should be executed when the event is triggered.
- Events may pass zero, one, or more parameters to your script depending on the event type.
- If no scripts are registered, the event is skipped silently. Therefore events may be called regardless if they are subscribed to.
- The Event Bus always takes 1 tic delay to call scripts, meaning they will execute on the next tic (engine behavior/limitation). Remember this with code requiring quick execution.

## Usage

You can hook into events in two ways:

### 1. ZMMAPDEF lump (recommended)
The [ZMMAPDEF page](api-custom_lumps-zhmapdef) explains the usage of the Events category where you can define event hooks declaratively.

Some pages in the wiki (for example [resists](api-core-resists)) include practical examples of using `ZMMAPDEF` to define event behavior.

This is the recommended way of registering events as it provides clarity what events the map makes use of. 

### 2. EventBus namespace
Directly register callbacks in ACS using the provided API.
Quick start:
```c
// Register a callback using one of the many available constants. Call map script `mymap_event_resistelapsed`.
EventBus::AddEventBusCallbackByScriptName(EVENTRESISTELAPSED, "mymap_event_resistelapsed");

// Register a callback by script number. Call map number 15.
EventBus::AddEventBusCallbackByScriptNumber(EVENTPLAYERDIED, 15);

// Trigger an event manually.
EventBus::CallEvent(EVENTPLAYERDIED, 1, 0, 0);
```

API functions:
- `AddEventBusCallbackByScriptName(str eventKey, str scriptName)`
- `AddEventBusCallbackByScriptNumber(str eventKey, int scriptNumber)`
- `CallEvent(str eventKey, raw arg1 = 0, raw arg2 = 0, raw arg3 = 0)`

**Note**: Generally you're adviced not to trigger events yourself unless you add your own custom events. The mod hooks onto these events when you provide the correct gamemode. If you did not provide a gamemode it also does not hook onto these events. Calling internal events will also trigger these scripts.


## Event keys

The following are the predefined events that Zombie Horde 2 exposes through the Event Bus.
You may define your own, custom event, outside of the predefined list.
The list will document the event key, followed by a list of parameters and their respective types. These parameters can then be hooked onto by your script.

- `EVENTROUNDSWITCHED`: Called when the round state switches from one state to the other.
  - `previousIndex` **int**: The index of the previous round state that is being switched away from.
  - `index` **int**: The index of the new round state that is being away to.
- `EVENTTIMERSWITCHED`: Called when the active timer changes.
  - `previousIndex` **int**: The index of the previous timer that is being switched away from.
  - `index` **int**: The index of the new timer that is being switched to.
- `EVENTTIMERSTARTED`: Called when a timer has started.
  - `index` **int**: The index of the timer that has been started.
- `EVENTTIMERPAUSED`: Called when a timer has been paused.
  - `index` **int**: The index of the timer that has been paused.
- `EVENTTIMERRESUMED`: Called when a timer has been resumed after being paused.
  - `index` **int**: The index of the timer that has been resumed.
- `EVENTTIMERSTOPPED`: Called when a timer has been stopped.
  - `index` **int**: The index of the timer that has been stopped.
- `EVENTTIMERELAPSED`: Called when the active timer has elapsed (counted to zero).
  - `index` **int**: The index of the timer that has elapsed.
- `EVENTRESISTSTARTED`: Called when a resist has started.
  - `index` **int**: The index of the resist that has been started.
- `EVENTRESISTSTOPPED`: Called when a resist has stopped.
  - `index` **int**: The index of the resist that has been stopped.
- `EVENTRESISTELAPSED`: Called when a resist has elapsed (counted to zero).
  - `index` **int**: The index of the resist that has elapsed.
- `EVENTPLAYERDIED`: Called when a player has died.
  - `killedId` **int**: The id of the player that died.
  - `killerId` **int**: The id of the player that killed the player. Can be -1, meaning the player was not killed by another player.
  - **NOTE**: The event is called when a _playing_ player died. This is different to a dying player calling a death script as this will also be called when a player joins and gets moved to a dead spectator (as they can't join mid-game). Always use this event when you want to handle on actual players dying which are playing your map.
- `EVENTPLAYERLEFTROUND`: Called when a player leaves the round by disconnecting or spectating.
  - `id`: The id of the player that left.
  - **NOTE**: The event is called when a _playing_ player left. This is different to a player calling the `disconnect` script or `GAMEEVENT_PLAYERLEAVESSERVER` event, as both these instances do not check if the round is active or the player is actually playing the round. Use this event as the main way to trigger behaviour when a player leaves mid-round.
- `EVENTCURED`: Called when a zombie player gets cured back into a human.
  - `id`: The id of the player that got cured.
- `EVENTINFECTED`: Called when a human player gets infected.
  - `id`: The id of the player that got infected.
  - **NOTE**: This event is not related to zombies infecting humans specifically. This event will be called when a player gets infected regardless of the situation. This includes infection by an admin or infection as you are chosen as one of the initial zombies.
- `EVENTPLAYERSPECIECHANGED`: Called when a player's specie type changes.
  - `id`: The id of the player that got cured.
  - `specie`: The specie the player turns into. This will be either human or zombie.
  - **NOTE**: This event is not called when a player initially turns human at the start of the round. This event is only called when the player explicitly gets infected (initial/regular) or cured.
- `EVENTSCRATCHED`: Called when a human player got scratched by a zombie.
  - `attackedId`: The player that got scratched.
  - `attackerId`: The player that scratched.