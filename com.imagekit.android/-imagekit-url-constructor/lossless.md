[imagekit](../../index.md) / [com.imagekit.android](../index.md) / [ImagekitUrlConstructor](index.md) / [lossless](./lossless.md)

# lossless

`fun lossless(flag: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)`): `[`ImagekitUrlConstructor`](index.md)

Method to specify if the output image (if in PNG or WebP format) should be compressed losslessly.
In lossless compression, the output file size would be larger than the regular lossy compression but at the same time,
the perceived quality can be better in certain cases, especially for computer generated graphics.
Using lossless compression is not recommended for photographs.

### Parameters

`flag` - Possible values include true and false. Default value - false

**Return**
the current ImagekitUrlConstructor object.

