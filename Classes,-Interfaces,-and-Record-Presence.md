# Classes and Interfaces

Mutagen provides C# classes and interfaces for all records it supports.

Here's an example of what an interface for the `Potion` record might look like:
  ```
public interface IPotion : IMajorRecord, IPotionGetter
{
    // Major Record Fields
    FormKey FormKey { get; }
    string? EditorID { get; set; }

    // Spell Fields
    string? Name { get; set; }
    Model? Model { get; set; }
    string? Icon { get; set; }
    IFormIDSetLink<Script> Script { get; }
    
    ...
}
  ```

And its corresponding Getter interface:
  ```
public interface IPotionGetter : IMajorRecordGetter
{
    // Major Record Fields
    FormKey FormKey { get; }
    string? EditorID { get; }

    // Spell Fields
    string? Name { get; }
    Model? Model { get; }
    string? Icon { get; }
    IFormIDSetLinkGetter<Script> Script { get; }
    
    ...
}
```

These two interfaces that are generated for each record are pivotal touchstones of the entire library.  All functionality exposed will typically deal in one of these two types of interfaces, depending on whether the API requires/desires readonly functionality.

Interfaces need implementing classes, so of course Mutagen offers straight classes for use as well:
```
public class Potion : MajorRecord, IPotion
{
    // Major Record Fields
    FormKey FormKey { get; }
    string? EditorID { get; set; }

    // Spell Fields
    string? Name { get; set; }
    Model? Model { get; set; }
    string? Icon { get; set; }
    IFormIDSetLink<Script> Script { get; }
    
    ...

    public Potion(FormKey formKey)
        : base(formKey)
    {
    }

    ...
}
```

Of course, classes are also generated for the concepts of Mods themselves (`OblivionMod`, `SkyrimMod`), as well as subrecords (`Model`), Record Groups, etc.

# Nullability to Indicate Record Presence
## Most Subrecords are Optional
Most Bethesda subrecords are optional; They can be set to a value, or not exist at all.  Mutagen uses a field's nullability to indicate which fields/subrecords are optional.   This leverages one of C#'s newer concepts of [Nullable References](https://docs.microsoft.com/en-us/dotnet/csharp/nullable-references).

**TLDR: Fields can be marked as to whether they are allowed to be null or not**:
```
string RequiredField { get; set; }
string? OptionalField { get; set; }
```

The `RequiredField` cannot be `null`, and always must have some value.  The `OptionalField` is allowed to be `null`.  Mutagen utilizes this distinction to communicate that `OptionalField` is considered "unset" if/when it is `null`.

Going off the earlier `Potion` interface:
- FormKey cannot be null, and must always have a value.
- EditorID, Name, Model, Icon are all optional, and will be null if they are not set.

## Enabling Compile Time Null Safety
Included alongside C# 8's new [Nullable References](https://docs.microsoft.com/en-us/dotnet/csharp/nullable-references) API is some extra compiler features to allow it to do `null` checking for you.  When enabled it eliminates 99.9% of `NullReferenceException`s (Lysol style).  It works by refusing to compile if you to ever access something that could be null if you did not check/handle that possibility.  This effectively eliminates `NullReferenceException`s from ever occurring.

**This feature is an opt-in feature, though, and must be enabled for your project/file/solution consuming Mutagen, too.**  More info can be found in the [[Setting Up Your First Project]] section.