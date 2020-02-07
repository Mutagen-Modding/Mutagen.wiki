# What is a Header Struct
In [[C# Span]] the foundational `ref struct` is discussed which acts as a low-level memory "overlay" that can only exist on the stack, but is extremely fast.  Custom `ref structs` with this same functionality are available as well.

Mutagen combines these concepts with [[HeaderConstants]] to define Header Structs that streamline and speed up header parsing.

## Example Header Struct:
```cs
public ref struct MajorRecordHeader
{
    public HeaderConstants Meta { get; }
    public ReadOnlySpan<byte> Span { get; }

    public MajorRecordHeader(HeaderConstants meta, ReadOnlySpan<byte> span)
    {
        this.Meta = meta;
        this.Span = span.Slice(0, meta.MajorConstants.HeaderLength);
    }

    public GameMode GameMode => Meta.GameMode;
    public sbyte HeaderLength => Meta.MajorConstants.HeaderLength;
    public RecordType RecordType => new RecordType(BinaryPrimitives.ReadInt32LittleEndian(this.Span.Slice(0, 4)));
    public uint RecordLength => BinaryPrimitives.ReadUInt32LittleEndian(this.Span.Slice(4, 4));
    public int MajorRecordFlags => BinaryPrimitives.ReadInt32LittleEndian(this.Span.Slice(8, 4));
    public FormID FormID => FormID.Factory(BinaryPrimitives.ReadUInt32LittleEndian(this.Span.Slice(12, 4)));
    public long TotalLength => this.HeaderLength + this.RecordLength;
    public bool IsCompressed => (this.MajorRecordFlags & Mutagen.Bethesda.Constants.CompressedFlag) > 0;
}
```

This Header struct will take in a `ReadOnlySpan<byte>` and scope itself to a MajorRecord's header length worth of bytes.  It refers to the `HeaderConstants` object given to know how many that is.  No parsing work is done.

Once the user accesses fields of this Header Struct, such as `HeaderLength` or `RecordType`, only at that point are the proper bytes parsed to provide the result.  The proper offsets for these fields are again able to be located by referring to the given `HeaderConstants`, if they ever differ.

Upsides:
- User can access the fields they are interested in, **without needing to worry about proper offsetting**.
- **No parsing is done except what the user asks for**.  If `TotalLength` is the only field accessed, then most of the header data will remain unparsed, and that work skipped.
- **Code written with this setup can work with any Bethesda game**, as swapping out `HeaderConstants` will realign everything properly.
- **No data is copied**, as `ref struct`s are simply overlaid on top of the original source bytes.

Downsides:
- These **Header Structs cannot exist outside the stack**.  They cannot be members of a class, or part of an async function.
You can skirt this downside by instead storing a `MemorySlice` pointing to the right section of memory, and overlaying a new Header Struct inside the actual function doing work on that data.

# Example Construction
## From Raw Bytes
Header Structs can be applied on top of any `byte[]` or `ReadOnlySpan<byte>`.  Construction is done via the `HeaderConstants` object they will be aligned to.

```cs
var someBytes = ...;
var meta = HeaderConstants.Skyrim;

MajorRecordHeader header = meta.MajorRecord(someBytes.AsSpan());
System.Console.WriteLine($"Record Type of {header.RecordType} /w Total Record Length: {header.TotalLength}");
```

## From Stream Object
Header Structs can be constructed from `IBinaryReadStream` as well, in `get` or `read` style.

```cs
var someStream = ...;
var meta = HeaderConstants.Skyrim;

MajorRecordHeader header = meta.GetMajorRecord(someStream);
System.Console.WriteLine($"Record Type of {header.RecordType} /w Total Record Length: {header.TotalLength}");

// Print the exact same data, but we "read" it this time, which progresses the stream to past the
// MajorRecord's header data
header = meta.ReadMajorRecord(someStream);
System.Console.WriteLine($"Record Type of {header.RecordType} /w Total Record Length: {header.TotalLength}");
```

# Frames
Frames are just:
- A Header Struct
- The record data content, measured out and exposed as a Span for easy usage

```cs
var someStream = ...;
var meta = HeaderConstants.Skyrim;
var edidType = new RecordType("EDID");

// Extract data of next subrecord into a frame struct
SubRecordFrame frame = meta.ReadSubRecordFrame(someStream);
if (frame.Header.RecordType == edidType)
{
    System.Console.WriteLine($"EDID is {BinaryStringUtility.ProcessWholeToZString(frame.Content)}");
}

// Can continue processing the next record
```

# Variable Struct
When it is uncertain ahead of time if the next section of data is a SubRecord, Group, or MajorRecord, the "Variable" struct can be used instead.  

# Writable Structs
All the above concepts mentioned have been read-only.  Header Structs can be overlaid on top of spans, and read data from them.

There are writable structs as well, which have both getter and setter API.  You can then read a section of data, and then make modifications which will affect the source `byte[]` at the correct indices.