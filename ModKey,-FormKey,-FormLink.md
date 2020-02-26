# ModKey
`ModKey` is just a simple struct of:
- String of a mod's name (without '.esp' or '.esm')
- A boolean of whether or not it is a master

`ModKey`s represent a unique identifier for a mod, as an alternative to a raw string.

### Some API Examples
#### Construction
##### Basic Constructor
```cs
var modKey = new ModKey("Oblivion", master: true);
```

##### Factory Construction
```cs
if (ModKey.TryFactory("Oblivion.esm", out var modKey))
{
   // If conversion successful.
}
else
{
   // An unsuccessful conversion.
   // Might occur if there was an extension typo, like "Oblivion.esz"
}
```

# FormKeys
`FormKey` is a combination of two things:
- A record's ID (without master indices)
- A ModKey

A `FormKey` might be printed to a string as such: `123456:Oblivion.esm`.  The first 6 numbers are the ID (with no mod index), followed by the string name of the mod it originated from. 

### FormKeys Avoid Master Mismatch Bugs
`FormID` concepts are a staple of Bethesda modding, but they can be the source of some confusion and bugs.  This is usually due to the fact that a `FormID`'s master index bits are relative to the mod/loadorder that contains them.  This means a `FormID` contained in one mod can point to a completely different record if used to query into a different mod.  A user has to be very careful and "correct" the master indices to match the mod or context that they want to query into.

Mutagen abstracts away some of the complexity of `FormID`s by exposing `FormKey` objects instead.  There are no Master Indices, but rather a string of the mod's name they originate from.  This means a `FormKey` can never be misinterpreted to point to the wrong record, no matter what context it is used in.

### FormKeys Remove the 255 Mod Limit
As there is no Mod index stored as a byte within a `FormKey`, there is no 255 master limit within Mutagen.  Mods can contain records from >255 number of masters, and `LoadOrders` can contain >255 mods.

However, **note that the limit is still enforced when exporting to Binary**;  When transposed to disk, there is no way around the 255 limit.

### Some API Examples
#### Construction
##### Basic Constructor
```cs
var modKey = new ModKey("Oblivion", master: true);
var formKey = new FormKey(modKey, 0x123456);
```
##### Try Factory
```cs
if (FormKey.TryFactory("123456:Oblivion.esm", out var formKey))
{
   // If conversion successful
}
```

# FormLinks
A `FormLink<T>` is a combination of:
- A FormKey
- A Major Record type `<T>`

In addition to the safety added by `FormKey` concepts, records that have members that "point" to another record utilize `FormLink` objects for an added layer of type safety.  For example, an NPC's `Race` member might be of type: `FormLink<IRace>`, and that link is not allowed to point to or link against any record that is not a `Race`.  A user could not set the `FormLink<IRace>` link to an `IPotion` record.  This would result in a compiler error:
```cs
Potion potion = new Potion(FormKey.Factory();
NPC npc = new NPC(FormKey.Factory();
npc.Race.Set(potion); // Compiler error, as member is `FormLink<Race>`
```

A user can still skirt this safety a small amount, by doing the following:
`npc.Race.Set(potion.FormKey);`

However there is still type safety even in that scenario.  When that malformed link is used to "get" the record, it will return not found as the `FormKey` points to a Potion record, which is not allowed.

### Some API Examples
API for `FormLink`s are covered more in-depth in [[Linking and Record Lookup]]