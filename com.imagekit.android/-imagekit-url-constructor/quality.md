[imagekit](../../index.md) / [com.imagekit.android](../index.md) / [ImagekitUrlConstructor](index.md) / [quality](./quality.md)

# quality

`fun quality(quality: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`): `[`ImagekitUrlConstructor`](index.md)

Method to specify the output quality of the lossy formats like JPG and WebP. A higher quality number means a
larger size of the output image with high quality. A smaller number means low quality image at a smaller size.

### Parameters

`quality` - Accepts integer value between 1 and 100.
Default value is picked from the dashboard settings. It is set to 80.

**Return**
the current ImagekitUrlConstructor object.

