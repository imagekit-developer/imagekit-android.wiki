[imagekit](../../index.md) / [com.imagekit.android](../index.md) / [ImageKit](./index.md)

# ImageKit

`class ImageKit`

### Properties

| [context](context.md) | `val context: Context` |

### Functions

| [uploader](uploader.md) | `fun uploader(): `[`ImagekitUploader`](../-imagekit-uploader/index.md) |
| [url](url.md) | `fun url(path: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`, urlEndpoint: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)` = mSharedPrefUtil.getImageKitUrlEndpoint(), transformationPosition: `[`TransformationPosition`](../../com.imagekit.android.entity/-transformation-position/index.md)` = mSharedPrefUtil.getTransformationPosition()): `[`ImagekitUrlConstructor`](../-imagekit-url-constructor/index.md)<br>`fun url(src: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`, transformationPosition: `[`TransformationPosition`](../../com.imagekit.android.entity/-transformation-position/index.md)` = mSharedPrefUtil.getTransformationPosition()): `[`ImagekitUrlConstructor`](../-imagekit-url-constructor/index.md) |

### Companion Object Properties

| [IK_VERSION_KEY](-i-k_-v-e-r-s-i-o-n_-k-e-y.md) | `const val IK_VERSION_KEY: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |

### Companion Object Functions

| [getInstance](get-instance.md) | `fun getInstance(): `[`ImageKit`](./index.md) |
| [init](init.md) | `fun init(context: Context, publicKey: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`, urlEndpoint: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`, transformationPosition: `[`TransformationPosition`](../../com.imagekit.android.entity/-transformation-position/index.md)` = TransformationPosition.PATH, authenticationEndpoint: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`? = null): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |

