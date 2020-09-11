[imagekit](../../index.md) / [com.imagekit.android](../index.md) / [ImagekitUploader](index.md) / [upload](./upload.md)

# upload

`fun upload(file: Bitmap, fileName: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`, useUniqueFilename: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)` = true, tags: `[`Array`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)`<`[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`>?, folder: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`?, isPrivateFile: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)` = false, customCoordinates: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`? = null, responseFields: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`? = null, signatureHeaders: `[`Map`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)`<`[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`, `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`>? = null, imageKitCallback: `[`ImageKitCallback`](../-image-kit-callback/index.md)`): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)

Method to upload an image to ImageKit.

### Parameters

`image` - The image bitmap that is to be uploaded

`fileName` - The name with which the file has to be uploaded

`useUniqueFilename` - “true” or “false”. If set to true, ImageKit will add a unique code to the filename parameter
to get a unique filename. If false, the image is uploaded with the filename parameter as name. If an image exists
with the same name, this new image will override it. Default is “true”

`tags` - Array of tags e.g tag1,tag2,tag3. The maximum length of all characters should not exceed 500.
% is not allowed. If this field is not specified and the file is overwritten then tags will be removed.

`folder` - The folder path (eg- /images/folder/) in which the image has to be uploaded. Default is “/”

`isPrivateFile` - “true” or “false”. If set to true, the file is marked as private which restricts access to the original
image URL and unnamed image transformations without signed URLs. Without the signed URL, only named transformations work
on private images. Default is “false”

`customCoordinates` - Define an important area in the image. To be passed as a string with
the x and y coordinates of the top-left corner,
and width and height of the area of interest in format x,y,width,height. For example - 10,10,100,100.
Can be used with fo-custom transformation.
If this field is not specified and the file is overwritten, then customCoordinates will be removed.

`responseFields` - Comma-separated values of the fields that you want ImageKit.io to return in response.
For example, set the value of this field to tags,customCoordinates,isPrivateFile,metadata to get value of tags,
customCoordinates, isPrivateFile , and metadata in the response.

`imageKitCallback` - Callback to communicate the result of the upload operation`fun upload(file: `[`File`](https://docs.oracle.com/javase/6/docs/api/java/io/File.html)`, fileName: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`, useUniqueFilename: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)` = true, tags: `[`Array`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)`<`[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`>?, folder: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`?, isPrivateFile: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)` = false, customCoordinates: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`? = null, responseFields: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`? = null, signatureHeaders: `[`Map`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)`<`[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`, `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`>? = null, imageKitCallback: `[`ImageKitCallback`](../-image-kit-callback/index.md)`): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)

Method to upload a file to ImageKit. Permitted types: JPG, PNG, WebP, GIF, PDF, JS, CSS and TXT

### Parameters

`file` - The file that is to be uploaded

`fileName` - The name with which the file has to be uploaded

`useUniqueFilename` - “true” or “false”. If set to true, ImageKit will add a unique code to the filename parameter
to get a unique filename. If false, the image is uploaded with the filename parameter as name. If an image exists
with the same name, this new image will override it. Default is “true”

`tags` - Array of tags e.g tag1,tag2,tag3. The maximum length of all characters should not exceed 500.
% is not allowed. If this field is not specified and the file is overwritten then tags will be removed.

`folder` - The folder path (eg- /images/folder/) in which the image has to be uploaded. Default is “/”

`isPrivateFile` - “true” or “false”. If set to true, the file is marked as private which restricts access to the original
image URL and unnamed image transformations without signed URLs. Without the signed URL, only named transformations work
on private images. Default is “false”

`customCoordinates` - Define an important area in the image. To be passed as a string with
the x and y coordinates of the top-left corner,
and width and height of the area of interest in format x,y,width,height. For example - 10,10,100,100.
Can be used with fo-custom transformation.
If this field is not specified and the file is overwritten, then customCoordinates will be removed.

`responseFields` - Comma-separated values of the fields that you want ImageKit.io to return in response.
For example, set the value of this field to tags,customCoordinates,isPrivateFile,metadata to get value of tags,
customCoordinates, isPrivateFile , and metadata in the response.

`imageKitCallback` - Callback to communicate the result of the upload operation`fun upload(file: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`, fileName: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`, useUniqueFilename: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)` = true, tags: `[`Array`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)`<`[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`>?, folder: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`?, isPrivateFile: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)` = false, customCoordinates: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`? = null, responseFields: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`? = null, signatureHeaders: `[`Map`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)`<`[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`, `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`>? = null, imageKitCallback: `[`ImageKitCallback`](../-image-kit-callback/index.md)`): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)

Method to upload a file from a url to ImageKit. Permitted types: JPG, PNG, WebP, GIF, PDF, JS, CSS and TXT

### Parameters

`fileUrl` - The fileUrl from which to download the file that is to be uploaded

`fileName` - The name with which the file has to be uploaded

`useUniqueFilename` - “true” or “false”. If set to true, ImageKit will add a unique code to the filename parameter
to get a unique filename. If false, the image is uploaded with the filename parameter as name. If an image exists
with the same name, this new image will override it. Default is “true”

`tags` - Array of tags e.g tag1,tag2,tag3. The maximum length of all characters should not exceed 500.
% is not allowed. If this field is not specified and the file is overwritten then tags will be removed.

`folder` - The folder path (eg- /images/folder/) in which the image has to be uploaded. Default is “/”

`isPrivateFile` - “true” or “false”. If set to true, the file is marked as private which restricts access to the original
image URL and unnamed image transformations without signed URLs. Without the signed URL, only named transformations work
on private images. Default is “false”

`customCoordinates` - Define an important area in the image. To be passed as a string with
the x and y coordinates of the top-left corner,
and width and height of the area of interest in format x,y,width,height. For example - 10,10,100,100.
Can be used with fo-custom transformation.
If this field is not specified and the file is overwritten, then customCoordinates will be removed.

`responseFields` - Comma-separated values of the fields that you want ImageKit.io to return in response.
For example, set the value of this field to tags,customCoordinates,isPrivateFile,metadata to get value of tags,
customCoordinates, isPrivateFile , and metadata in the response.

`imageKitCallback` - Callback to communicate the result of the upload operation