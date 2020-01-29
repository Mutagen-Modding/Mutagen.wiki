Records commonly have "pointers" to other records via [FormLink](ModKey%2C-FormKey%2C-FormLink#formlinks) members, which are an enhancement wrapper around a FormID.  To look up the record being referenced requires two things:
- **A relative context to look up against**.  Is the lookup relative to a single `Mod`, or a `LoadOrder`?
- **Work to be done** to iterate over all records in a `Mod` or `LoadOrder`, so that it can be determined if the record is present.

In Mutagen, this is handled by creating `LinkingPackage`s.  These help give the user direct control over:
- What to link against
- How long to persist any linking caches

## Creating a LinkingPackage
```
// This LinkingPackage will look inside the Mod for any records
ILinkingPackage<OblivionMod> modLinkingPackage = mod.CreateLinkingPackage();

// This LinkingPackage will look inside the ModList for any records
ILinkingPackage<OblivionMod> modListLinkingPackage = modList.CreateLinkingPackage();
```

An important aspect of LinkingPackages is the context they are attached to:
- **From a Mod:** It will look up records as they exist in that mod.  If a queried record does not explicitly exist in that mod in some form, it will not be located.
- **From a Load Order** It will look up records based on Load Order priority.  A queried record will return the version from the latest mod that contains it.  This is the version that will be loaded and seen in-game.

## Querying a LinkingPackage
A `LinkingPackage` does no work until it is requested to locate a record.  Once a record lookup is requested, it will attempt to do the least amount of work possible to locate the record in the context it was created from.

Here's an example of looking up an NPC's Race.
```
// Get a linking package from some source.
// More details on this later
ILinkingPackage<OblivionMod> linkingPackage = ...;
// Get the first NPC from the mod
var npc = mod.NPCs.Records.First();
if (npc.Race.TryResolve(linkingPackage, out var race))
{
   System.Console.WriteLine($"{npc.EditorID} was of race {race.EditorID}");
}
```

One aspect of this lookup that might not be immediately apparent is that only the `Race` Group will be parsed and cataloged.  This is because the lookup is relative to the `FormLink<Race>` member of `NPC`.  Since it knows the target type it can narrow the work to just the `Race` Group, saving lots of time by skipping all other records.

Linking Packages cache any work done so if a second Race is queried it will return immediately.  If another record type is queried for then the Linking Package will only then do the extra work to catalog records of that type.

Linking Packages relative to ModLists work in a similar manner.  Work will only be done on the type queried for, and additionally, work will only be done as "deep" as needed.  For example, if a ModList has 27 mods and a `Race` lookup finds its match after only processing the top 3 mods, then any further work will be skipped.

Because a Linking Package is just an object the user created, they can choose the pattern that works best for them.  One can be made once for the lifetime of the program, or they can be created and released to GC frequently (at the expense of lost caching work).

One important thing to note about Linking Packages is that they are not "modification safe".  This means that if a Mod or ModList is modified after a Linking Package is created for it, then it is no longer reliable as its caches might now be incorrect.  **New Linking Packages should be constructed after any modifications.**
