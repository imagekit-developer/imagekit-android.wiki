[imagekit](../../index.md) / [com.imagekit.android](../index.md) / [ImagekitUrlConstructor](index.md) / [trim](./trim.md)

# trim

`fun trim(flag: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)`): `[`ImagekitUrlConstructor`](index.md)

Method to specify if the redundant pixels of the original image need to be removed. It uses a default logic
to identify the redundant surrounding region and removes it. This transformation is useful for images that have
a solid / nearly-solid background and the object in the center. This transformation will trim
the background from the edges, leaving only the central object in the picture.

### Parameters

`flag` - Possible values include true and false.

**Return**
the current ImagekitUrlConstructor object.

**See Also**

[trim](./trim.md)

`fun trim(value: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`): `[`ImagekitUrlConstructor`](index.md)

Method to specify the number of redundant pixels of the original image that need to be removed.
This transformation is useful for images that have a solid / nearly-solid background and the object in the center.
This transformation will trim the background from the edges, leaving only the central object in the picture.

### Parameters

`value` - Number of pixels from the edge that need to be removed across all four sides.

**Return**
the current ImagekitUrlConstructor object.

**See Also**

[trim](./trim.md)

