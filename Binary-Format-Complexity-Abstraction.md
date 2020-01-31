Bethesda's binary format contains a lot implementation complexities that are unrelated to the actual content of the records.  A lot of times the exposure of these details are a source of confusion, without adding much upside in the way of flexibility or power into the hands of the user.  Mutagen attempts to abstract these complexities away so that the end user is dealing with the distilled record contents more directly, rather than wading through the gritty specifics that only matter in the context of their binary format on disk.

# FormKeys and FormLinks
This topic was covered in detail in the [ModKey, FormKey, FormLink](ModKey%2C-FormKey%2C-FormLink#formkeys) section, and so will not be covered here.

# Record Types
## Four Character Headers

## Alternate Headers

# List Mechanics
There are a lot of varying list formats in the binary format:
- Repeated subrecords, with their Record Header as the delimiter.  Unknown amount.
  (SPLO) records in Oblivion
- Extra subrecord /w the count of items in the list.  This can then be followed by repeated subrecords with Record Headers, or headerless raw data of known lengths.
  (Keyword lists
- 

# Global/Gamesetting types

# PathGrid Point Zipping
