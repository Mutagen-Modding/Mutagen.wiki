A Load Order represents a set of mods in a given order, where the mods loaded later "win" and override the records from previous mods.

# Getting the Load Order
If you just want to load the typical load order that the game itself will use:
```csharp
IEnumerable<ModKey> loadOrder = LoadOrder.GetUsualLoadOrder(GameRelease.SkyrimSE, pathToDataFolder);
```

This gives a simple enumerable of the ModKeys in the order they will be loaded.  For certain games like Oblivion, this also relies on timestamps of the files on disk.

You can also load any file in a more direct manner:
```csharp
IEnumerable<ModKey> loadOrder = LoadOrder.FromPath(pathToPluginsFile);
```

# Loading All Mods In a LoadOrder
Usually you want more than just the list of ModKeys in order; You want the associated mods as accessible objects to use.

`LoadOrder` is just a normal object that you could declare and fill yourself, but there are a few convenience methods to do this for you:

```csharp
LoadOrder<IModListing<ISkyrimModGetter>> loadOrder = LoadOrder.Import<SkyrimMod>(
   dataFolder: pathToDataFolder,
   loadOrder: LoadOrder.GetUsualLoadOrder(GameRelease.SkyrimSE, pathToDataFolder),
   gameRelease: GameRelease.SkyrimSE);
```

If you just want the standard datafolder locations, it can be made even more streamlined:

```csharp
var loadOrder = LoadOrder.Import<SkyrimMod>(GameRelease.SkyrimSE);
```

# Priority vs Listed Ordering
`LoadOrder` as a container has a lot of accessors like `TryGetValue(ModKey, out T item)` or `IndexOf(ModKey)` that make it act simultaneously like a dictionary and a list.  It does not expose itself as an `IEnumerable`, though.  Instead, two properties are exposed for when you want to enumerate:
- ListedOrder - Enumerates items in the order they were listed
- PriorityOrder - Enumerates the items so that highest priority comes first (reverse)

Enumeration is exposed like this just for the extra clarification and to reduce confusion of what ordering things are being iterated.  This is very clearly iterating the highest priority mods first, and will probably have `Skyrim.esm` or whatever base game file last:
```csharp
foreach (var mod in loadOrder.PriorityOrder)
{
   // ...
}
```

# Winning Overrides
Lastly, it is very common task to retrieve the highest priority version of each record.  There are extension methods to streamline this:
```csharp
LoadOrder<ModListing<ISkyrimModGetter>> loadOrder = ...;
foreach (var npc in loadOrder.PriorityOrder.WinningOverrides<INpcGetter>())
{
   // Code to process the winning override version each NPC that appears on the loadorder
}
```

If you then want to take winning overrides and add them to your mod with some modifications, this topic is covered more in depth [here](https://github.com/Noggog/Mutagen/wiki/Create,-Duplicate,-and-Override#getoraddasoverride).