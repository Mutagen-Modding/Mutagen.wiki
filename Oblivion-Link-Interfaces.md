# Link Interfaces
Link Interfaces are used by FormLinks to point to several record types at once.  For example, a Container record might be able to contain Armors, Weapons, Ingredients, etc.
An interface might be defined such as 'IItem', which all Armor, Weapon, Ingredients would all implement.
A FormLink<IItem> could then point to all those record types at once easily.
## Interfaces to Concrete
### IOwner
- Faction
- Npc
### IPlaced
- Landscape
- PlacedCreature
- PlacedNpc
- PlacedObject
## Concrete to Interfaces
### Faction
- IOwner
### Npc
- IOwner
### Landscape
- IPlaced
### PlacedCreature
- IPlaced
### PlacedNpc
- IPlaced
### PlacedObject
- IPlaced
