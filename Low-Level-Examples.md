# Record Navigation Using Header Structs
The following code will open a _simple_ mod file from disk, and print all EditorIDs. 

```cs
var meta = HeaderConstants.Oblivion;
var edid = new RecordType("EDID");
using var stream = new BinaryReadStream(File.Open(path));

// Read/Skip mod header
var modHeader = meta.ReadModHeader(stream);
// stream.Position += meta.ModHeaderLength;

// Read while stream has more data
while (stream.Remaining > 0)
{
    // Read bytes then overlay a GroupHeader struct
    var groupMeta = meta.ReadGroup(stream);

    // Find the final position of the group's data
    var finalPos = stream.Position + groupMeta.ContentLength;

    // Read while still in group's data
    while (stream.Position < finalPos)
    {
        // Note we're switching to "Frame" mechanics, just for kicks
        var majorFrame = meta.ReadMajorRecordFrame(stream);
        
        // Read while major record still has data
        int majorRecordPos = 0;
        while (majorRecordPos < majorFrame.Content.Length)
        {
            var subRecordFrame = meta.SubRecordFrame(majorFrame.Content.Slice(majorRecordPos));
            if (subRecordFrame.Header.RecordType == edid)
            {
                System.Console.WriteLine(BinaryStringUtility.ProcessWholeToZString(subRecordFrame.Content));
            }
            majorRecordPos += subRecordMeta.TotalLength;
        }
    }
}
```

Note that the above code does not handle the complexity of Sub-Groups such as Cells/Worldspaces, and will break if the mod contains those types of records, unless upgraded to also handle them. 

However, it does give an extreme amount of control and flexibility of logic, while still abstracting the error prone concepts of header alignments away from the user.