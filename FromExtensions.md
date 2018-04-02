[FromExtensions](FromExtensions) are short-form extensions for byte/string conversion and decompression.  This project is the compliment to [AsExtensions](AsExtensions).

```cs
using System;
using W;

//sample message to compress
var message = "Itaque earum rerum hic tenetur a sapiente delectus, ut aut reiciendis voluptatibus maiores alias consequatur aut perferendis doloribus asperiores repellat.";

//convert to Base64 string
var base64 = message.AsBase64();

//convert to byte array
var data = base64.AsBytes();

//compress the byte array
var compressedData = data.AsCompressed();

//now decompress the byte array
var decompressedData = compressedData.FromCompressed();

//now convert from Base64
var compareToOriginalMessage = decompressedData.FromBase64();

```