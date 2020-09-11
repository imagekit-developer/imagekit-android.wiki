[imagekit](../../index.md) / [com.imagekit.android](../index.md) / [ImagekitUrlConstructor](index.md) / [progressive](./progressive.md)

# progressive

`fun progressive(flag: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)`): `[`ImagekitUrlConstructor`](index.md)

Method to specify if the output JPEG image should be rendered progressively. In progressive rendering,
the client instead of downloading the image row-wise (baseline loading), renders a low-quality pixelated
full image and then gradually keeps on adding more pixels and information to the image. It gives faster-perceived load times.

### Parameters

`flag` - Possible values include true and false. Default value - false

**Return**
the current ImagekitUrlConstructor object.

