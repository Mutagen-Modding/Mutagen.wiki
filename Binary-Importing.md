All records are generated with the ability to create themselves from their binary format.  Typically you would only do this from the a mod class, like so:
```
string path = "C:/Steam/blah/blah/Oblivion.esm";
OblivionMod mod = OblivionMod.CreateFromBinary(path);
```
At this point, the entire mod will have been loaded into memory via classes created to store all the various fields and records.   You can then begin to interact with the mod object.  While this feature sounds fundamental, it is overshadowed and depreciated somewhat by the Binary Overlay concepts, which will be covered later.