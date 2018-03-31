[AsExtensions](AsExtensions) are short-form extensions for byte/string conversion and compression.  This project is complimented by [FromExtensions](FromExtensions).

```cs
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

var blobString = item.Blob.AsString(); //short-form to convert a byte array to a string (using UTF8)
var blobData = blobString.AsBytes(); //convert a string to a byte array (using UTF8)
var compressed = item.Blob.AsCompressed(); //compresses a byte array
var base64 = blobString.AsBase64(); //converts a string to base64 encoding
var stream = item.Blob.AsStream(); //intializes a new MemoryStream with a byte array
item.As<IDisposable>()?.Dispose(); //simplifies use of the As operator
```