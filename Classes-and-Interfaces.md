### Basic Classes and Interfaces (Getter/Setter) for All Records
Mutagen provides C# classes and interfaces for all records it supports.

Here's an example of what an interface for the `Potion` record might look like:
  ```
public interface IPotion : IMajorRecord, IPotionGetter
{
    string Name { get; set; }
    bool Name_IsSet { get; set; }
    
    Model Model { get; set; }
    bool Model_IsSet { get; set; }
    
    String Icon { get; set; }
    bool Icon_IsSet { get; set; }
    
    IFormIDSetLink<Script> Script { get; }
    
    IngredientFlag Flags { get; set; }
    
    ...
}
  ```

And its corresponding Getter interface:
  ```
public interface IPotionGetter : IMajorRecordGetter
{
    string Name { get; }
    bool Name_IsSet { get; }
    
    Model Model { get; }
    bool Model_IsSet { get; }
    
    String Icon { get; }
    bool Icon_IsSet { get; }
    
    IFormIDSetLinkGetter<Script> Script { get; }
    
    IngredientFlag Flags { get; }
    
    ...
}
```

These two interfaces that are generated for each record are pivotal touchstones of the entire library.  All functionality exposed will typically deal in one of these two types of interfaces, depending on whether the API requires/desires readonly functionality.

Interfaces need implementing classes, so of course Mutagen offers straight classes for use as well:
```
public class Potion : MajorRecord, IPotion
{
    string Name { get; set; }
    bool Name_IsSet { get; set; }
    
    Model Model { get; set; }
    bool Model_IsSet { get; set; }
    
    String Icon { get; set; }
    bool Icon_IsSet { get; set; }
    
    IFormIDSetLink<Script> Script { get; }
    
    IngredientFlag Flags { get; set; }
    
    ...

    public Potion(FormKey formKey)
        : base(formKey)
    {
    }

    ...
}
```

Of course, classes are also generated for the concepts of Mods themselves (`OblivionMod`, `SkyrimMod`), as well as subrecords (`Model`), Record Groups, etc.

Here is a visual example of what you can expect when interacting with these classes via Visual Studio.  Notice there is autocomplete, and all the available fields for any given record are displayed, along with their types be
