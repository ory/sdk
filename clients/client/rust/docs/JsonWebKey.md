# JsonWebKey

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**alg** | Option<**String**> | The algorithm that the key is used with, such as `RS256` or `ES256`. | [optional]
**kid** | Option<**String**> | The key ID. A JWT names the key that signed it in its `kid` header, so that the verifier picks the right key from a key set, for example while keys rotate. | [optional]
**kty** | **String** | The key type: `RSA`, `EC`, `OKP` for EdDSA, `AKP` for ML-DSA, or `oct` for symmetric keys. The value is case-sensitive. | 
**r#use** | Option<**String**> | What the key is for: `sig` to sign data and verify signatures, or `enc` to encrypt data. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


