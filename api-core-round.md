The round namespace contains functionalities to manage round states.

Round states are used to indicate how far a game has been played.
The states represent the pregame state, playing state and ending state.

## Getting the current game state

```c

// Returns `true` if the current round is the pregame, or playing.
bool isPregameOrPlaying = Round::GetGameIsPregameOrPlaying();

// Returns `true` if the current round is playing.
bool isPlaying = Round::GetGameIsPlaying();

// Returns `true` if the current round is ending.
bool isEnding = Round::GetGameIsEnding();
```
