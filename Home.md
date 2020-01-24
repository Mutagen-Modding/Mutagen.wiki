Mutagen is a C# library for analyzing, modifying, and creating Bethesda mods. It offers interfaces and classes for the records that exist at compile time and are first class citizens in C#. With actual members for each field, they get the benefits of type safety, simple live debugging, Intellisense features such as autocomplete. The interfaces offer clean API to the user and abstract away much of the binary record specifics and oddities of how they are stored on disk, but the actual implementation remains very closely tied to the data, offering as much speed as it can by leveraging some of the latest C# features. The entire public facing API is created by code generation, with small manual snippets of code for the one-off special cases. This means the library is able to provide consistent public API with very little manual work when adding new record definitions or upgrading to new internal patterns or tech.

## Goals
What is Mutagen trying to provide?
- Ability to analyze, create, or manipulate esp/esm mod files for Bethesda games in C#.
- Strongly typed objects and fields for all records, which then naturally offer intellisense and type safety.
- User abstraction from complex binary record structures/patterns, when appropriate and beneficial.
- Performance via minimal internal layers between API and underlying work.
- Heavy use of generated code to provide the above goals without requiring verbose manual development or maintenance.