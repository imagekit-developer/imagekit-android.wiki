[imagekit](../../index.md) / [com.imagekit.android](../index.md) / [ImagekitUrlConstructor](index.md) / [focus](./focus.md)

# focus

`fun focus(focusType: `[`FocusType`](../../com.imagekit.android.entity/-focus-type/index.md)`): `[`ImagekitUrlConstructor`](index.md)

Method used to specify the focus which is coupled with the extract type of crop mode (crop mode is not needed
if you are using auto focus) to get the area of the input image that should be focussed on to get the output image.

### Parameters

`focusType` - Accepts value of type FocusType. Possible values include center, top, left, bottom, right,
top_left, top_right, bottom_left, bottom_right and auto.
Default value - center

**See Also**

[FocusType](../../com.imagekit.android.entity/-focus-type/index.md)

**Return**
the current ImagekitUrlConstructor object.

