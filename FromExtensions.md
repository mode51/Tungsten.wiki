[FromExtensions](FromExtensions) are short-form extensions for byte/string conversion and decompression.  This project is the compliment to [AsExtensions](AsExtensions).

```cs
//sample message to compress
var message = "Itaque earum rerum hic tenetur a sapiente delectus, ut aut reiciendis voluptatibus maiores alias consequatur aut perferendis doloribus asperiores repellat.";

var base64 = message.AsBase64(); //convert to Base64 string
var data = base64.AsBytes(); //convert to byte array
var compressedData = data.AsCompressed(); //compress the byte array
var decompressedData = compressedData.FromCompressed(); //now decompress the byte array
var compareToOriginalMessage = decompressedData.FromBase64(); //now convert from Base64

```