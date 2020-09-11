[imagekit](../../index.md) / [com.imagekit.android](../index.md) / [ImagekitUrlConstructor](index.md) / [dpr](./dpr.md)

# dpr

`fun dpr(dpr: `[`Float`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html)`): `[`ImagekitUrlConstructor`](index.md)

Method to specify the device pixel ratio to be used to calculate the dimension of the output image. It is useful
when creating image transformations for devices with high density screens (DPR greater than 1) like the iPhone.
The DPR option works only when either the height or the width or both are specified for resizing the image
If the resulting height or width after considering the specified DPR value is less than 1px or more than 5000px
then the value of DPR is not considered and the normal height or width specified in the transformation string is used.

### Parameters

`dpr` - Possible values: 0.1 to 5.0

**Return**
the current ImagekitUrlConstructor object.

