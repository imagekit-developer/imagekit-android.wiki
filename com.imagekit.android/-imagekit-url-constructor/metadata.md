[imagekit](../../index.md) / [com.imagekit.android](../index.md) / [ImagekitUrlConstructor](index.md) / [metadata](./metadata.md)

# metadata

`fun metadata(flag: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)`): `[`ImagekitUrlConstructor`](index.md)

Method used to specify if the output image should contain all the metadata that is initially available from
the original image. Enabling this is not recommended because this metadata is not relevant for rendering on the
web and mobile apps. The only reason where you should enable the metadata option is when you have knowingly wanted
the additional data like camera information, lens information and other image profiles attached to your image.
Possible values include true and false.

### Parameters

`flag` - Default value - false

**Return**
the current ImagekitUrlConstructor object.

