Exporting a mod is fairly straightforward:
```
OblivionMod mod = new OblivionMod();
// Fill with content
mod.WriteToBinary("C:/MySpecialMod.esp");
```

The only interesting thing to note is that the `WriteToBinary` function is an extension function off of getter interfaces, for example:
`public static void WriteToBinary(IOblivionModGetter mod, string path)`
This means any object that implements the getter interface can be written, whether its a normal OblivionMod object, a Binary Overlay, or even your own custom object.