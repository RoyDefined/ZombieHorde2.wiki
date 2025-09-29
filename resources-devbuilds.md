[Download devbuilds here](https://drive.google.com/drive/folders/1zxcwcMFpdfM-54QIbwt3CDtm77wtyWr-?usp=sharing)

Devbuilds are **not** meant for multiplayer gameplay.
Instead, they are provided for testing your own maps and making sure they work correctly with Zombie Horde 2.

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

### **fakeiwad**
- Zombie Horde 2 does not use Doom II as a base IWAD unlike Zombie Horde 1.
- Zandronum requires the use of an IWad despite these being optional.
- The fake IWad provided exists to satisfy this requirement. It is completely empty.
- Use this as the IWAD when running Zombie Horde 2 devbuilds.

## Versioning

- Devbuilds use their own versioning system, independent from the main Zombie Horde 2 release versions.
- Testing builds update more frequently without affecting the official game version.
- Always use the most recent devbuild for your maps. Only use previous versions for testing possible bugs or other reasons tied to changing behaviour.

## Summary

- Use **Core** for running Zombie Horde 2.
- Use **Editor** only inside Ultimate Doom Builder (exclude when running Zandronum).
- Use **TestMaps** for reference or practice.
- Use **fakeiwad** as the IWAD.
