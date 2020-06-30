Newer Bethesda titles come with the ability for a single string record to have multiple different translations in different languages.  This is provided via the concept of extra `.strings` files, which provide an index to string mapping to alternate translations for a language.  On the mod file binary side, string record contents are replaced with an index that can be used to lookup a value in the strings files for the language desired.

## TranslatedString
Mutagen exposes this functionality via the `TranslatedString` class.  It can be used almost as a string, with its basic get/set accessor.  This will get/set the for language set in `TranslatedString.DefaultLanguage`, which is by default set to English.

```csharp
Npc npc = ...;
System.Console.WriteLine($"English name: {npc.Name}");
npc.Name = "New English Name";
```

### Multi-Language Support
`TranslatedString` also acts as a language dictionary in more advanced usage, allowing access to the alternate strings.
```
Npc npc = ...;
if (npc.Name.TryLookup(Language.French, out var frenchString))
{
    System.Console.WriteLine($"French name: {frenchString}");
}

npc.Name.Set(Language.French, "Lutin");
```

### Data Loading Patterns
`TranslatedString` queries and loads data in a lazy fashion.  Strings files for any given language will not be loaded until they are asked for.   Loose strings file located for per language will be used if present, otherwise BSAs will be searched for the applicable strings language file. 

All operations are threadsafe for `TranslatedString`.