Resists are a mechanism commonly used in escape maps.
They are general timers that force humans to defend an area until the timer expires. Once finished, players may continue.
Resists also invoke logic, such as events, when they end. They allowing mappers to chain events to them.

## Notes

- Resists must be defined first before they can be started. Creation returns the required index.
- Resists may define two tokens that insert special characters into resists.
  - `%t` is considered the time token and **both** labels may implement this. The token is replaced with the current seconds left.
  - `%p` is considered the pluralization token and **both** labels may implement this. The token is replaced with an `s` when the resist has 0 or more than 1 second left. This is useful for pluralizing certain words (i.e. `second` will become `seconds`).
- The returned time is **not** always identical to the defined length when creating resists. Zombie Horde 2 slightly adjusts resist durations to synchronize visuals across clients. This means resists may last slightly longer to appear correctly for all players.

## Defining Resists

### 1. ZHMAPDEF lump (recommended)

Inside the `ZHMAPDEF` entry for your map, use the `Resists` block:

```c
Map ZE01
{
    ...

    Resists
    [
        // The labels are optional.
        { Length 20, },
        {
            Length 60,
            TopReasonLabel "The rescue helicopter is on its way",
            TimeReasonLabel "Resist for \cj%t \cgseconds"
        },
    ],
},
```

- Each entry defines one resist timer.
- **Length**: The length in seconds that the resist must last.
- **TopReasonLabel**: Message shown at the top. Commonly combined with the resist reason.
- **TimeReasonLabel**: Message shown at the bottom. Commonly combined with the time left.

The engine stores these resists and allows them to be started when needed.

### 2. Resist namespace

> [!NOTE]
> This API is **experimental** and may change in future versions.
> Consider using the lump when defining new resists.

```c
int index = Resist::CreateResist(20, "Lowering the wall", "Please hold");
Resist::CreateResistByIndex(3, 20, "Lowering the wall", "Resist for %t second%p");
```
API functions:
- `int CreateResist(int length, str topReasonLabel = "", str timeReasonLabel = "")`
  - **length**: The length in seconds that the resist must last.
  - **topReasonLabel**: Message shown at the top. Commonly combined with the resist reason.
  - **TimeReasonLabel**: Message shown at the bottom. Commonly combined with the time left.
  - Returns the index of the resist that you use to call it.
- `void CreateResistByIndex(int index, int length, str topReasonLabel = "", str timeReasonLabel = "")`
  - **index**: The index of the resist to create.
  - **length**: The length in seconds that the resist must last.
  - **topReasonLabel**: Message shown at the top. Commonly combined with the resist reason.
  - **TimeReasonLabel**: Message shown at the bottom. Commonly combined with the time left.


## Starting Resists
### 1. Resist namespace
```c
int delay = Resist::StartResistByIndex(3);
```
- `int StartResistByIndex(int index)`
  - **index**: The resist index (from the lump or returned by `CreateResist`).
  - Returns the time in tics until the resist ends.

### 2. Script
This is useful when you want a resist to begin immediately when players cross a boundary. It moves away extra ACS that otherwise just exists to call the resist.
- `script "zh2_script_startresist" (int index)`
  - **index**: The resist index (from the lump or returned by `CreateResist`).
  - Place this script on a linedef to start a resist **without extra logic**.

## Handling Resist Completion

### 1. Event Hooking (Recommended)

Use the `Events` block in a `ZHMAPDEF` lump:

```c
Map ZE01
{
    ...

    Events
    [
        { "RESISTELAPSED", "ze01_internal_event_resistelapsed" },
    ],
},
```

When a resist finishes, it will trigger the `RESISTELAPSED` event, which runs the given script.

Example handling script:
```c
script "ze01_internal_event_resistelapsed" (int index)
{
    // Logic to run after the resist ends.
    // Use the index parameter to know which resist ended.
}
```

This method is recommended because:
- It is declarative. Map data describes events clearly and separate from the ACS.
- It allows pausing, stopping, or manually triggering resists from other functions and/or the admin panel.

### 2. Scripted delay
```c
script "Resist3_handler"
{
    Delay(Resist::StartResistByIndex(1));

    // Invoke logic on finish.
}
```