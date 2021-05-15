Lastly, it is very common task to retrieve the highest priority version of each record.  There are extension methods to streamline this:
```csharp
LoadOrder<ModListing<ISkyrimModGetter>> loadOrder = ...;
foreach (var npc in loadOrder.PriorityOrder.WinningOverrides<INpcGetter>())
{
   // Code to process the winning override version each NPC that appears on the loadorder
}
```

If you then want to take winning overrides and add them to your mod with some modifications, this topic is covered more in depth [here](https://github.com/Mutagen-Modding/Mutagen/wiki/Create,-Duplicate,-and-Override#getoraddasoverride).