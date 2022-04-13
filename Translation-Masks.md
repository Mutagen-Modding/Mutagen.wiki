Several functionalities such as Equality, DeepCopy, and a few others have support for a concept called Translation Masks.  These allow for customization of what members are involved in those operations.

# Equality
Providing a translation mask to an Equality call will control what members are compared when determining equality.

```cs
var mask = new Npc.TranslationMask(defaultOn: false)
{
    Height = true,
    Weight = true,
};

npc.Equals(npc2, mask);
```

The above would compare equality of the Height and Weight of the two Npcs.  All other members would not be considered.

# DeepCopy(In)

```cs
var mask = new Npc.TranslationMask(defaultOn: false)
{
    Height = true,
    Weight = true,
};

npc.DeepCopyIn(npc2, mask);
```

The above would copy in the values of the `Height` and `Weight` from `npc2` into `npc`.  All other members of `npc` would be left untouched.

# Translation Mask Construction

# Best Practices
## Create Once, Use Many
It's best practice to not create a translation mask per call.  As in, try to not make a new mask for every equality call, but rather make the desired mask once ahead of time and reuse it for each equality call if possible.