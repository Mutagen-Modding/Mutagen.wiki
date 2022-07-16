Mutagen has environment bootstrapping API to get situated and coding relative to a game fairly easily.

# Typical Single Game Usage
```cs
using (var env = GameEnvironment.Typical.Skyrim(SkyrimRelease.SkyrimSE))
{
    // Can access its load order, link cache, or other contextual information from `env`
    
    // Let's print the load order as an example
    Console.WriteLine($"Load Order:");
    foreach (var listing in env.LoadOrder.ListedOrder)
    {
        Console.WriteLine($"  {listing}");
    }
}
// Environment is now disposed, so all contained objects are no longer accurate or valid
```

# GameEnvironmentState
The environment object that is given to you has lots of useful contextual items:
- A LoadOrder object with the current load order 
- ReadOnly Mod objects ready for use on the load order object, when they are found to exist
- LinkCache relative to the load order
- Data folder path
- Load order file path (Plugins.txt)
- Creation Club load order file path (Skyrim.ccc)

# Target Game Installation
Not everyone has just one installation of their game.  With tools such as [Wabbajack](https://github.com/wabbajack-tools/wabbajack), users might have dozens of game folders scattered around their system.

Mutagen by default will construct Game Environments relative the game installation registered by Steam, as [described here](https://github.com/Mutagen-Modding/Mutagen/wiki/Game-Locations#sources).

If you intend for your tool to target other ad-hoc game folders, you will need to have some way for the user to provide which game folder they wish to target, and then must use the [Game Environment Builder](https://github.com/Mutagen-Modding/Mutagen/wiki/Environment-Construction#game-environment-builder) to specify the exact data folder you wish to target.

# Synthesis Usage
If you're coding within a [Synthesis Patcher](https://github.com/Mutagen-Modding/Synthesis), you should not make your own environment as described here.  Synthesis provides its own environment-like object to you in its Run function.