
# ZHMODDEF -> Items

The `ZHMODDEF` lump allows for defining metadata for items specific to Zombie Horde 2. In this category you define numerous different properties that define how the mod makes use of items.


## Syntax
```
Items
{
	Item "<ClassName>"
	{
		IsWeaponItem,
		IsInventoryItem,
		IsKeyItem,
		
		HumanOwned,
		ZombieOwned,
		
		GiveOnHuman <amount>,
		GiveOnZombie <amount>,
		GiveOnSpawn <amount>,
		
		Graphic "<Name>",
		Label "<Display name>",
		Description "<Display description>",
		
		BloodSeverity <int>,
		BloodTics <int>,
	},
	
	...
}
```
- `Item "<ClassName>"`: The DECORATE class name of the item/weapon/key.
- **Type & Ownership**
  - `IsWeaponItem`: Marks an item as a weapon.
  - `IsInventoryItem`: Marks a consumable/utility item.
  - `IsKeyItem`: Marks a key-like pickup used for progression.
  - `HumanOwned` / `ZombieOwned`: Which team naturally owns/uses the item.
- **Give rules**
  - `GiveOnHuman <amount>`: The amount player are provided when they turn human.
  - `GiveOnZombie <amount>`: The amount players are provided when they turn zombie.
  - `GiveOnSpawn <amount>`: Like `GiveOnHuman`, but only when they spawned. Any subsequent changes to human are not given the item.
- **Take rules**
  - `TakeOnPanic`: Item is taken from the player when they panic.
- **Presentation**
  - `Graphic "<Name>"`: Graphic which will be displayed in the hud.
  - `Label "<Text>"`: Friendly item name for players.
  - `Description "<Text>"`: Short description/tip.
- **Blood effect tuning**
  - `BloodSeverity <int>`: Intensity of the blood effect when the weapon were to hit a player.
  - `BloodTics <int>`: Duration of the effect when the weapon hit a player.