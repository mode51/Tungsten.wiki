[AsExtensions](AsExtensions) are short-form extensions for byte/string conversion and compression.  This project is complimented by [FromExtensions](FromExtensions).

```cs
using System;
using W;

//sample base class with explicit IDisposable implementation
public class DataItemBase  : IDisposable
{
    void IDisposable.Dispose() { }
}
//sample class which inherits DataItemBase
public class DataItem : DataItemBase
{
    public byte[] Blob { get; set; }
}
var item = new DataItem();

//short-form to convert a byte array to a string (using UTF8)
var blobString = item.Blob.AsString();

//convert a string to a byte array (using UTF8)
var blobData = blobString.AsBytes();

//compresses a byte array
var compressed = item.Blob.AsCompressed();

//converts a string to base64 encoding
var base64 = blobString.AsBase64();

//intializes a new MemoryStream with a byte array
var stream = item.Blob.AsStream();

//simplifies use of the As operator 
item.As<IDisposable>()?.Dispose();
```