[imagekit](../../index.md) / [com.imagekit.android](../index.md) / [ImagekitUrlConstructor](index.md) / [colorProfile](./color-profile.md)

# colorProfile

`fun colorProfile(flag: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)`): `[`ImagekitUrlConstructor`](index.md)

Method used to specify if the output image should contain the color profile that is initially available
from the original image. It is recommended to remove the color profile before serving the image on web and apps.
However, in cases where you feel that the image looks faded or washed-out after using ImageKit and want to preserve
the colors in your image, then you should set this option to true. Possible values include true and false.

### Parameters

`flag` - Default value - false

**Return**
the current ImagekitUrlConstructor object.

