# Create New Records
New records can be constructed in a few ways.  Note that a record's FormKey is required during construction, and immutable.  If you want to change the FormKey of a record, a new one should be made.  Any desired fields can be brought over via [CopyIn](Copy-Functionality#deepcopyin) mechanics.
## By Constructor
Any standalone record can be made by using its constructor.
```cs
// Verbose example, showing all the components
var modKey = ModKey.Factory("Oblivion", master: true);
var formKey = new FormKey(modKey, 0x123456);
var potion = new Potion(formKey);
```
## From a Mod's Group
If you have an `IMod` object that you want the record to originate from, you can easily make one from the corresponding `Group`.
```cs
var potion = mod.Potions.AddNew();
```
The new record will have the next available `FormKey` from that mod based on the metadata in its header, and automatically be added to the Group it originated from.  Note this is not applicable to Binary Overlays, as they are getter only interfaces, so this concept is not applicable.  This is instead meant for new Mod objects that have been created for the purpose of modification and eventual export.

## By Duplication
Duplicating a record is the equivalent of creating a fresh record, and then copying in data to match a different record.  This can be done via [CopyIn](Copy-Functionality#deepcopyin) API, but there are some convenience methods for this as well

# Overriding Records
To override a record and modify it, you will want to make a copy of the original record object you want to modify (so that it has the same FormKey as the original), and then add the copy to the Mod object you want to contain the override.

## Deep Copy Then Insert
```cs
var inputMod = ...; // Some mod source
var outputMod = ...; // Some mod to eventually export

// Find the record to override
IPotionGetter firstPotion = inputMod.Potions.First();
// Make a new mutable object that is a copy of the record to override
// Note that this has the same FormKey as the original, so it's considered an "override"
Potion potionCopy = (Potion)firstPotion.DeepCopy();
// Change the name of the record in our override copy
potionCopy.Name = "My Potion";
// Add the override to the mod we want to contain it
outputMod.Potions.Add(potionCopy);
```