# Reasoning for an Alternate Pattern
One of the downsides of typical importing is that all the data must be read into an object upfront and continues existing in memory until the object is released to the GC.  Many operations only want to process each record once and then move on.  They do not need all the records to exist in memory at the same time and would actually prefer if they weren't.

# Introduction to Overlay Concepts
The Binary Overlay concept is an alternate method of importing/reading mods in an on-demand and transient way.  Here's how it looks:
```
using (var stream = new FileStream("C:/Steam/blah/blah/Oblivion.esm", FileMode.Open))
{
   IOblivionModGetter mod = OblivionMod.CreateFromBinaryOverlay(stream);
}
```
**One noticable difference is that it returns a `Getter` interface.**  You can only read from an overlay.  You cannot modify it.

Another noticable difference is the `using` statement on a FileStream.  **This is because the overlay pattern retains a constant open stream to the file while in use.**  The using statement makes sure to close that connection when we're done.

With the overlay pattern, a mod object is returned almost immediately for use after having done almost no parsing.  As the user accesses members of the mod interface, the **parsing is done on demand for only the member accessed**.  As a record is discarded by the user after processing, it gets released to the GC for cleanup. 

# Concrete Example
It might be useful to walk through a concrete example, and some of the mechanics going on under the hood.  Consider this code:
```
using (var stream = new FileStream("C:/Steam/blah/blah/Oblivion.esm", FileMode.Open))
{
   IOblivionModGetter mod = OblivionMod.CreateFromBinaryOverlay(stream);
   foreach (var potion in mod.Potions.Records)
   {
      if (!potion.EditorID_IsSet) continue;
      System.Console.WriteLine(potion.EditorID);
   }
}
```
This code is intended to print each Potion's Editor ID to the console.

### What work is actually done by this code?
- A file is opened
- A class that implements `IOblivionModGetter` and has a reference to the file stream is instantiated.
- Quick skip-over parsing of the data is done to locate the locations of the Groups in the file.  Any memory used for this is released.
- User accesses the Potion Group.
- A Group overlay object is created, and the Potion Group's raw bytes are read from the file.
- Group overlay object marks all locations of Potion records in its data.
- User loops over all Potions in the Group.
- For each loop iteration, an `IPotionGetter` overlay object is created, pointing to the memory location for that record.
- The potion overlay object marks the location of all subrecords it contains.
- The user checks if the EditorID is set.  The overlay object can tell by whether a location is marked for EDID.
- The user accesses the EditorID member of `IPotionGetter`.
- The EDID subrecord is parsed from the byte array as a string and returned.
- The string is printed to the console.
- After loop is over, the filestream is closed.

### What are some things that were not done?
- No groups besides Potion were parsed. Their top level locations were noted, but no contents were processed.
- No subrecords were parsed, except EDID.
- No object had a reference to all the Potion records, so as to keep their contents in memory.  The Group object simply has a list of locations.  The user has the only reference to any Potion record at any given moment, and as soon as they were done with it was cleaned up.
- No extra code was written by the user to help indicate they were only interested in Potions or EDIDs.  Writing code that accessed Potions was the implicit indication of interest itself.

# Summary Overview

The Binary Overlay concept is a powerful tool that can be used for vast speed/memory improvements for certain jobs.  It is suggested for use in most importing scenarios.  Actual normal record objects should generally be used when constructing new/modified records for output.

### Pros
- Much faster as there is no parsing of fields that are not used.
- No need to specify ahead of time which records will be used.
- Much lower memory footprint as records only exist as the user is interacting with them.

### Cons:
- The source stream must remain open for the lifetime of the overlay.
- Overlays are readonly, so copies to new objects must be made if user wishes to modify contents.
- Parsing is done on access, which means repeated accesses means multiple parsing of the same data.  

# Best Practices
As noted above, the Overlay pattern has the downside that repeated access of properties means repeated parsing of the same data.  While this may sound scary at first, it shouldn't pose much of a problem in most scenarios as parsing is very quick.  Most caching solutions that attempt to "fix" this quality will probably be slower and come with the additional downside of bloating memory usage.

However, this parse-per-access quality does encourage a slightly different coding pattern.  Ideally you still want to access properties as little as possible when you can.  Here are some suggestions and tricks:

### Save to Variable
Here is an example of very slight misuse (when using an Overlay):
```
if (npcOverlay.EditorID != null)
{
    System.Console.WriteLine($"NPC's EditorID was: {npcOverlay.EditorID});
}
```

Why is this bad practice?  Because `npcOverlay.EditorID` was accessed twice, and so the byte to string parsing for EditorID was executed twice.  In reality, this isn't the biggest deal as it's a small amount of data, and the parsing is extremely quick.  But we're here to talk about optimization and best practices.

One simple way to reduce access calls when you know you're going to be doing several in a row is to just save the single access to a variable:
```
var editorID = npcOverlay.EditorID;
if (editorID  != null)
{
    System.Console.WriteLine($"NPC's EditorID was: {editorID});
}
```
This is a simple way to remove the redundant parse.

### TryGet Pattern
It is a common pattern, however, that a member might not be set.  An alternate way of dealing with this is via the TryGet pattern:
```
if (npcOverlay.EditorID.TryGet(out var editorID))
{
    System.Console.WriteLine($"NPC's EditorID was {editorID}");
}
```

This provides a nice if-exists-then-do pattern, where `EditorID` is only parsed once, and then its result exposed for use if it existed.