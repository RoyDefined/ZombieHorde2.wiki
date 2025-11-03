**Zombie Horde 2 provides three different build types.**
- Beta builds
- Devbuilds
- Testbuilds

Please choose the right version based on your needs.
The latest version of each build type can be found on Google Drive.
[Download latest versions here](https://drive.google.com/drive/folders/1cud3Pq49OylO6ldHsN3APtv0zYH9L7fr?usp=sharing)

## Beta builds
The beta builds are the main builds of Zombie Horde 2, and exist to be used for hosting. Beta builds are provided in two different formats.

### Single pk3 file
The pk3 is the main mod file which contains every single resource you need to play the mod. Playing it is as simple as dragging it into your wads folder and joining a server.

### Mod package
The other version is the mod package. Are you a new player looking for help setting the mod up, or would you like to have everything available to you to quickly get started? The mod package consists of everything you need by providing the mod, IWAD, engine and server browser needed to search and play Zombie Horde 2 servers. The package comes included with a text file which will help you setting up Doomseeker, linking Zandronum and mod files, and joining servers. Be sure to download it for the best help.

## Devbuilds
Devbuilds are provided for testing your own maps and making sure they work correctly with Zombie Horde 2.
Devbuilds are **not** meant for multiplayer gameplay. These builds enforce restrictions and features specific for testing and these impact the experience of players.

Each devbuild contains several files with different purposes:

### **Core**
- The main PK3 file representing the mod itself.
- Contains all necessary code and resources.
- **Required**: Without this, Zombie Horde 2 will not run.
- Always load this file when testing maps.

### **Editor**
- **Optional** designed for use with **Ultimate Doom Builder**.
- Suppresses many warnings and errors to make editing smoother.
- Hides unused actors, and adds helper actors such as the remaining 9–64 player spawns.
- **Important:**
  - This file is **not** compatible with Zandronum.
  - When loading this file into Ultimate Doom Builder, always check the `Exclude this resource from testing parameters` checkbox so it doesn’t get loaded with Zandronum.

### **TestMaps**
- **Optional** PK3 file containing example maps.
- Includes both Escape and Survival gamemodes.
- Also contains a general testing area.
- Useful as a reference when building your own maps.
Summary

### In short
- Use **Core** for running Zombie Horde 2.
- Use **Editor** only inside Ultimate Doom Builder (exclude when running Zandronum).
- Use **TestMaps** for reference or practice.
- Use **fakeiwad** as the IWAD.

## Testbuilds
Testbuilds are versions made independetly of beta builds and are used for testing new features or otherwise testing the mod online before they are to be added in a new beta release.
Testbuilds are **not** meant for multiplayer gameplay. These builds enforce restrictions and features specific for testing and these impact the experience of players.
Testbuilds will remain mostly internal, and you can apply as a tester to test new features using these testbuilds.

## Other info

### **fakeiwad**
- Zombie Horde 2 does not use Doom II as a base IWAD unlike Zombie Horde 1.
- Zandronum requires the use of an IWad despite these being optional.
- The fake IWad provided exists to satisfy this requirement. It is completely empty.
- Use this as the IWAD when running Zombie Horde 2 devbuilds.

## Versioning

- Devbuilds and testbuilds use their own versioning system, independent from the Zombie Horde 2 beta build releases.
- The independence of builds mean that releases of certain build types might also be more frequent. For example, devbuilds might release more often as more modding features are being released.
- Always use the most recent devbuild for your maps. Only use previous versions for testing possible bugs or other reasons tied to changing behaviour.
