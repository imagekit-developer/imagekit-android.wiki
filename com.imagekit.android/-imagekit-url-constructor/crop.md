[imagekit](../../index.md) / [com.imagekit.android](../index.md) / [ImagekitUrlConstructor](index.md) / [crop](./crop.md)

# crop

`fun crop(cropType: `[`CropType`](../../com.imagekit.android.entity/-crop-type/index.md)`): `[`ImagekitUrlConstructor`](index.md)

Method to decide the final value of height and width of the output image based on the aspect ratio of the input
image and the requested transform.

### Parameters

`cropType` - Accepts value of type CropType. Possible values include maintain_ratio, force, at_least and at_max.
Default value - maintain_ratio

**See Also**

[CropType](../../com.imagekit.android.entity/-crop-type/index.md)

**Return**
the current ImagekitUrlConstructor object.

