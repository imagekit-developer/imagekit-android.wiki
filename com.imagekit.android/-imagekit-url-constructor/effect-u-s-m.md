[imagekit](../../index.md) / [com.imagekit.android](../index.md) / [ImagekitUrlConstructor](index.md) / [effectUSM](./effect-u-s-m.md)

# effectUSM

`fun effectUSM(radius: `[`Float`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html)`, sigma: `[`Float`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html)`, amount: `[`Float`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html)`, threshold: `[`Float`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html)`): `[`ImagekitUrlConstructor`](index.md)

Unsharp masking (USM) is an image sharpening technique.
Method allows you to apply and control unsharp mask on your images. The amount of sharpening can be controlled
by varying the 4 parameters - radius, sigma, amount and threshold. This results in perceptually better images
compared to just e-sharpen.

### Parameters

`radius` - Possible values include positive floating point values.

`sigma` - Possible values include positive floating point values.

`amount` - Possible values include positive floating point values.

`threshold` - Possible values include positive floating point values.

**Return**
the current ImagekitUrlConstructor object.

