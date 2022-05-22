# Overview
A massive list of code snippets without much contextual explanation.

## Related Reading
Relevant wikis for more detailed reading will be linked.

## Target Game
Most code snippets will assume Skyrim SE, but code should work for any game, generally.

## Preparing the Examples
When `...` is seen, that generally means the example will not cover how that object might have been made.  `...` is not actually valid code to be copied and pasted.

## Var usage
Typically `var` is good to use as the left hand side variable type, like:

`var modKey = ModKey.FromFileName("Skyrim.esm");`

This generally leads to more refactorable code, and the actual type can be found by hovering over in an IDE.
For these code examples, however, types will be made explicit for easier understanding outside of an IDE:

`ModKey modKey = ModKey.FromFileName("Skyrim.esm");`

# Construct a ModKey
```cs
ModKey modKey = ModKey.FromFileName("Skyrim.esm");
modKey = new ModKey("Skyrim", ModType.Plugin);
```
[Related Wiki](https://github.com/Mutagen-Modding/Mutagen/wiki/ModKey%2C-FormKey%2C-FormLink#modkey)

# Get List of Masters From A Mod
## Via MasterReferenceCollection
```cs
IMasterReferenceCollection masterCollection = MasterReferenceCollection.FromPath(pathToMod, GameRelease.SkyrimSE);
Console.WriteLine($"The mod {masterCollection.CurrentMod} has masters:");
foreach (IMasterReferenceGetter master in masterCollection.Masters)
{
    Console.WriteLine($"  {master.Master.FileName}");
}
```
## Via Mod Object
```cs
using ISkyrimModDisposableGetter mod = SkyrimMod.CreateFromBinaryOverlay(pathToMod, SkyrimRelease.SkyrimSE);
Console.WriteLine($"The mod {mod.ModKey} has masters:");
foreach (var master in mod.ModHeader.MasterReferences)
{
    Console.WriteLine($"  {master.Master.FileName}");
}
```

# Convert FormKey to FormID
## Via MasterReferenceCollection
```cs
FormKey formKey = ...;
IMasterReferenceCollection masterCollection = ...;
FormID formID = masterCollection.GetFormID(formKey);
```