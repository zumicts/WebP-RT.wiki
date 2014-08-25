The WebP wrapper can be access by using the `WebPFormat` class in the SDK.  Go ahead and add a using statement for the `webpWrapper` namespace.

The current stable release has the following methods add your disposal for interacting with the format:

1. ValidateHeadersAsync(`byte[]` input) : `bool`
2. GetSizeAsync(`byte[]` input) : `Size`
3. DecodeToBRGBABufferAsync(`byte[]` input) : `IBuffer`
4. DecodeToJpegStreamAsync(`byte[]` input) : `IRandomAccessStream`
5. DecodeToPngStreamAsync(`byte[]` input) : `IRandomAccessStream`

As you can see all of them take a byte array as input.  This should be the whole WebP file.  All tho for just validating headers you can get away with reading into it the first few bytes, read more about the format [here](https://developers.google.com/speed/webp/).

### Validate
The `ValidateHeadersAsync` method returns true or false each corresponding to the headers being valid or not.  This can be use for testing if the picture is really encoded using the WebP format.

### Get the size
The `GetSizeAsync` method return a `Size` with the Width and Height of the image.  It throws an exception if it doesn't have a valid header.

### Displaying WebP image in the app
The BRGBA method is good it you want to implement a WebP viewer.  It is not recommended to decode and encode to Jpeg or PNG for this purpose as it is both inefficient and ineffective.  Instead decode to a BRGBA array which then can be display using the `WritableBitmap` class.

Here is how this can be done in C#:
    
    ...
    var size = await webp.GetSizeAsync(arr);
    var pixelData = await webp.DecodeToBGRABufferAsync(arr);

    var wb = new WriteableBitmap((int) size.Width, (int) size.Height);
    var pixelStream = wb.PixelBuffer.AsStream();
    await pixelData.AsStream().CopyToAsync(pixelStream);
    ...

After you have your `WritableBitmap` you can set it to the `ImageSource` property of an `Image` or `ImageBrush` control.

### Converting

The other two methods left in the class can be use to convert a WebP image to Jpeg or PNG.  The method just decodes to BRGA and uses the `BitmapEncoder` class to encode to either format.  You can go ahead and skip the middleman and do this yourself but the functionality is already baked in.