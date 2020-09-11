[imagekit](../../index.md) / [com.imagekit.android.retrofit](../index.md) / [ApiInterface](./index.md)

# ApiInterface

`interface ApiInterface`

### Functions

| [getSignature](get-signature.md) | `abstract fun getSignature(url: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`!, headerMap: `[`MutableMap`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-mutable-map/index.html)`<`[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`!, `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`!>!, expire: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`!): Single<`[`SignatureResponse`](../../com.imagekit.android.entity/-signature-response/index.md)`!>!`<br>`abstract fun getSignature(url: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`!, expire: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`!): Single<`[`SignatureResponse`](../../com.imagekit.android.entity/-signature-response/index.md)`!>!` |
| [uploadImage](upload-image.md) | `abstract fun uploadImage(file: Part!, publicKey: Part!, signature: Part!, expire: Part!, token: Part!, fileName: Part!, useUniqueFileName: Part!, tags: Part!, folder: Part!, isPrivateFile: Part!, customCoordinates: Part!, responseFields: Part!): Single<ResponseBody!>!` |

