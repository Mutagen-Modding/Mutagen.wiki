# FormKeys
`FormKey` is a combination of two things:
- A record's ID (without master indices)
- A string of its master mod's filename

A `FormKey` might be printed to a string as such: `123456:Oblivion.esm`.  The first 6 numbers are the ID (with no mod index), followed by the string name of the mod it originated from. 

### FormKeys Avoid Master Mismatch Bugs
`FormID` concepts are a staple of Bethesda modding, but they can be the source of some confusion and bugs.  This is usually due to the fact that a `FormID`'s master index bits are relative to the mod/modlist that contains them.  This means a FormID contained in one mod can point to a completely different record if used to query into a different mod.  A user has to be very careful and "correct" the master indices to match the mod or context that they want to query into.

Mutagen abstracts away some of the complexity of `FormID`s by exposing `FormKey` objects instead.  There are no Master Indices, but rather a string of the mod's name they originate from.  This means a `FormKey` can never be misinterpreted to point to the wrong record, no matter what context it is used in.

### FormKeys Remove the 255 Mod Limit
As there is no Mod index stored as a byte within a `FormKey`, there is no 255 master limit within Mutagen.  Mods can contain records from >255 number of masters, and `ModLists` can contain >255 mods.

However, **note that the limit is still enforced when exporting to Binary**;  When transposed to disk, there is no way around the 255 limit.

### Some API Examples

# FormLinks
A `FormLink<T>` is a combination of:
- A FormKey
- A Major Record type `<T>`

For example, an NPC's `Race` member might be of type: `FormLink<Race>`