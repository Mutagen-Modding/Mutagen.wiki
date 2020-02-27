This is for users that want to clone and build Mutagen's codebase, not for users that want to use Mutagen as a library to do things.

Mutagen currently builds in a slightly abnormal fashion, as it depends on two parent repos.

1)  Clone Mutagen to your computer
2)  Clone both [CSharpExt](https://github.com/Noggog/CSharpExt) (common C# code snippets) and [Loqui](https://github.com/Noggog/Loqui) (the code autogeneration library) **alongside the Mutagen repo**.

```
SomePath/Repos/
   /Mutagen
   /Loqui
   /CSharpExt
```

3)  Check out the "proper" commits inside `Loqui` and `CSharpExt`, referring to `/Mutagen/.harmonize` file to find what they are.  Alternatively, the latest master commit is likely alright as well.
4)  With Visual Studio, open the `Mutagen.sln` inside the Mutagen repo
5)  Build

This setup might be refactored in the future, but is the current state of things.