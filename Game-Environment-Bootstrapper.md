When writing a program that is going to interact with Bethesda mods, there are several things you typically want to interact with:
- Data Folder
- [Load Order](Load-Order)
- Mod Objects to read data from
- [LinkCache](LinkCache) for looking up records

As this is such a common set of items that most programs want access to, Mutagen comes with a convenience bootstrapper object that constructs them all for a typical installation and exposes them all in one place:

```cs
// Create the GameEnvironment object, and clean it up when we're done with the using statement
using var env = GameEnvironment.Typical.Skyrim(SkyrimRelease.SkyrimSE);

// Now we can get straight to work
Console.WriteLine($"Data folder was found to be at: {env.DataFolderPath}");
Console.WriteLine($"Load Order has {env.LoadOrder.Count} mods");

foreach (var weapon in env.LoadOrder.PriorityOrder.Weapon().WinningOverrides())
{
    if (weapon.IdleSound.TryResolve(env.LinkCache, out var idleSound))
    {
        Console.WriteLine($"{weapon} has idle sound {idleSound}");
    }
}
```

# Advanced Usage
The above example just shows the basic one line environment definition to get the typical environment.  If you have custom requirements or want to mix in output mods, etc, be sure to check out the [Environment Construction](https://github.com/Mutagen-Modding/Mutagen/wiki/Environment-Construction) documentation.