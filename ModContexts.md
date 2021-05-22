Mod Contexts are an opt-in advanced feature of most LinkCache functionality.  They act as storage for help context information, and the wiring and logic needed to perform certain actions in a context aware manner.

# Retrieving a ModContext
A more typical [Record Lookup] call returns the record object directly:
```cs
IFormLinkGetter<INpcGetter> myFormLink = ...;

if (myFormLink.TryResolve(myLinkCache, out var record))
{
    Console.WriteLine($"Found npc {record.FormKey} {record.EditorID}, but I don't know what mod contained it");
}
```

This API cannot inform you about what mod contained the record returned.  It just gives you the winning override record, if found.

You can do a slightly different call to instead get a ModContext object, which contains the record object, but also a lot more information:
```cs
IFormLinkGetter<INpcGetter> myFormLink = ...;

if (myFormLink.TryResolveContext<ISkyrimMod, ISkyrimModGetter, INpc, INpcGetter>(myLinkCache, out var context))
{
    Console.WriteLine($"Found npc {context.Record.FormKey} {record.Record.EditorID}, which was found in mod {context.ModKey}");
}
```

Now that we have a ModContext object, we can get access to more information about the context, including which Mod that it came from.

Note:  The API call is much more verbose.  More on that [here](Complex-Call-Signature).

# Parent Concepts

# Deep Record Insertion and Duplication

# Complex Call Signature