# # JsonWebKey

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**alg** | **string** | The algorithm that the key is used with, such as &#x60;RS256&#x60; or &#x60;ES256&#x60;. | [optional]
**kid** | **string** | The key ID. A JWT names the key that signed it in its &#x60;kid&#x60; header, so that the verifier picks the right key from a key set, for example while keys rotate. | [optional]
**kty** | **string** | The key type: &#x60;RSA&#x60;, &#x60;EC&#x60;, &#x60;OKP&#x60; for EdDSA, &#x60;AKP&#x60; for ML-DSA, or &#x60;oct&#x60; for symmetric keys. The value is case-sensitive. |
**use** | **string** | What the key is for: &#x60;sig&#x60; to sign data and verify signatures, or &#x60;enc&#x60; to encrypt data. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
