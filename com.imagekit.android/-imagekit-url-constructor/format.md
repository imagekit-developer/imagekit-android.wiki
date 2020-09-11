[imagekit](../../index.md) / [com.imagekit.android](../index.md) / [ImagekitUrlConstructor](index.md) / [format](./format.md)

# format

`fun format(format: `[`Format`](../../com.imagekit.android.entity/-format/index.md)`): `[`ImagekitUrlConstructor`](index.md)

Method used to specify the format of the output image. If no output format is specified and
the “Dynamic image format selection” option is selected in your dashboard settings, then the output format is
decided on the basis of the user’s device capabilities and input image format. If dynamic image format selction
is switched off, and no output format is specified then the format of the output image is same as that of the input image.

### Parameters

`format` - Accepts value of type FocusType. Possible values include auto, webp, jpg, jpeg and pnt.
Default value - auto

**See Also**

[Format](../../com.imagekit.android.entity/-format/index.md)

**Return**
the current ImagekitUrlConstructor object.

