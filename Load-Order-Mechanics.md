A Load Order represents a set of mods in a given order, where the mods loaded later "win" and override the records from previous mods.

# ModListing
`ModListing` is a small struct of:
- [ModKey](ModKey%2C-FormKey%2C-FormLink#modkey)
- Nullable reference to a `Mod` object.  (Null if it couldn't be found/loaded)

# LoadOrder

