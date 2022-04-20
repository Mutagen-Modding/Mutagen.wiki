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