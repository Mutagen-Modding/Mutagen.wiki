# HeaderConstants
As Bethesda games are released, headers are modified slightly.  They still have a lot in common, but certain things move or the total length changes, or something else that will misalign any common parsing code.

`HeaderConstants` is a class containing all the various alignment information specific to a game.  Things like:
- ModHeaderLength
- HeaderIncludedInLength
- LengthLength (amount of bytes the 'length' section is)
- Etc

`HeaderConstants` also has static instances of itself for each Bethesda game, so that users can look up the specific header details for a specific game.  There is also a `GameMode` enum that can be used to query to get the constants:
```
var oblivionHeaderData = HeaderConstants.Oblivion;
// An alternate way
oblivionHeaderData= HeaderConstants.Get(GameMode.Oblivion);
var headerLength = oblivionHeaderData.MajorConstants.HeaderLength;
```

The usefulness of this "registry" is that code can be written once, while referring to a header meta object to account for differences in the games.  Give the code a different meta object to refer to for the appropriate game, and all the alignment works out.  Thus, the fact that Oblivion's MajorRecord header length is 20 while Skyrim's is 24 won't cause problems for the code.
