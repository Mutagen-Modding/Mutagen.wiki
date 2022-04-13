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
The above examples are very simple mask constructions.  They can get more complex when there are subobjects and/or lists involved.

## Basic Construction
The basic construction of a mask is covered somewhat in the above sections.

### defaultOn Parameter 
When creating a mask, you can either give it `defaultOn: true` where all the fields will be marked `true` by default, and then you can selectively mark fields false as desired.  Inversely, you can give it `defaultOn: false` where all the fields will be marked `false` by default, and you'll need to turn specific fields `true` as needed.

Easy copy of only one field:
```cs
// Only copy Height
var mask = new Npc.TranslationMask(defaultOn: false)
{
    Height = true,
};
```

Easy copy of all but only one field:
```cs
// Copy everything BUT Height
var mask = new Npc.TranslationMask(defaultOn: true)
{
    Height = false,
};
```

### onOverall Parameter
This one has a lot more nuance.  It relates to behavior for a nullable subobject, and gives the user more control as to how those are handled.

It does not have any effect if it is the top level mask.   It only has an effect if it's a submask used within another mask.

To help demonstrate its usage, let's take Skyrim Npc as a case study.  It has a simplified interface of:
```cs
public interface INpc
{
    // A name
    string? Name { get; set; }
    // A nullable subobject
    Destructible? Destructible { get; set; }
    // Other fields
}
```

Consider this:
```cs
rec.DeepCopy(new Npc.TranslationMask(true)
{
    Name = false,
    // Implicit:
    // Destructible = null
});
```
This is an easy way to specify that you want all fields copied except the name.  Destructible's submask object will be left null, but in this case, that means we want to copy it.  (we shouldn't have to define Destructible's subobject in order to bring it over)

Okay, but what about the case when we want to omit Destructible, then?
```cs
// Does this mean to not copy Destructible entirely and leave it null?
// Or that we should copy the destructible subobject, but none of its fields?
rec.DeepCopy(new Npc.TranslationMask(true)
{
    Name = false,
    Destructible = new Destructible.TranslationMask(false)
});
// Not clear
```

Since the above example is not clear, we have the bool `onOverall`, which controls lets us mark that we dont want to copy the entire Destructible object

```
// This will skip Destructible from being considered during the copy altogether
rec.DeepCopy(new Npc.TranslationMask(true)
{
    Name = false,
    Destructible = new Destructible.TranslationMask(doesNotMatter, onOverall: false)
});
```

This is in contrast to this:
```
// This will skip Destructible from being considered during the copy altogether
rec.DeepCopy(new Npc.TranslationMask(true)
{
    Name = false,
    Destructible = new Destructible.TranslationMask(false)
    {
        Stages = true
    }
});
```
This setup has `onOverall` of true, and so the mask will be applied during the copy.
`defaultOn` is false, and so by default it would only copy over the `Stages` member of Destructible, as well as respecting the nullability.  If the source Npc had a null Destructible, the the target will get a null Destructible.

As you can see, `defaultOn = false` still means the mask has effects.  `onOverall = false` is what we'd set if we did not want it to have any effects, and wanted `Destructible` to be not considered whatsoever.

# Best Practices
## Create Once, Use Many
It's best practice to not create a translation mask per call.  As in, try to not make a new mask for every equality call, but rather make the desired mask once ahead of time and reuse it for each equality call if possible.