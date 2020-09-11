[imagekit](../../index.md) / [com.imagekit.android](../index.md) / [ImagekitUrlConstructor](index.md) / [overlayX](./overlay-x.md)

# overlayX

`fun overlayX(overlayX: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`): `[`ImagekitUrlConstructor`](index.md)

Method used to provide more granular control over the positioning of the overlay image on the input image.
The top left corner of the input image is considered as (0,0) and the bottom right corner is considered as (w, h)
where w is the width and h is the height of the input image.
Negative values are supported with a leading capital N in front of the value provided. The value provided
is subtracted from the original dimension of the image &amp; positioned accordingly.

### Parameters

`overlayX` - Possible values include all integers.

**Return**
the current ImagekitUrlConstructor object.
or the overlay focus has already been applied

