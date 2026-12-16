# JsonWebKey

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**alg** | **String** | The algorithm that the key is used with, such as `RS256` or `ES256`. | 
**crv** | Option<**String**> | The curve of an EC key (`P-256`, `P-384`, or `P-521`) or of an OKP key (`Ed25519`). | [optional]
**d** | Option<**String**> | The private exponent of an RSA key, or the private key of an EC or OKP key, base64url-encoded. Present only in private keys. | [optional]
**dp** | Option<**String**> | The first factor CRT exponent of an RSA private key, base64url-encoded. | [optional]
**dq** | Option<**String**> | The second factor CRT exponent of an RSA private key, base64url-encoded. | [optional]
**e** | Option<**String**> | The exponent of an RSA public key, base64url-encoded. | [optional]
**k** | Option<**String**> | The secret of a symmetric (`oct`) key, base64url-encoded. | [optional]
**kid** | **String** | The key ID. A JWT names the key that signed it in its `kid` header, so that the verifier picks the right key from a key set, for example while keys rotate. | 
**kty** | **String** | The key type: `RSA`, `EC`, `OKP` for EdDSA, or `oct` for symmetric keys. The value is case-sensitive. | 
**n** | Option<**String**> | The modulus of an RSA public key, base64url-encoded. | [optional]
**p** | Option<**String**> | The first prime factor of an RSA private key, base64url-encoded. | [optional]
**q** | Option<**String**> | The second prime factor of an RSA private key, base64url-encoded. | [optional]
**qi** | Option<**String**> | The first CRT coefficient of an RSA private key, base64url-encoded. | [optional]
**r#use** | **String** | What the key is for: `sig` to sign data and verify signatures, or `enc` to encrypt data. | 
**x** | Option<**String**> | The x coordinate of an EC public key, or the public key of an OKP key, base64url-encoded. | [optional]
**x5c** | Option<**Vec<String>**> | The X.509 certificate chain of the key, as base64-encoded DER certificates. They use standard base64, not base64url. The first certificate contains the key. | [optional]
**x5t** | Option<**String**> | The base64url-encoded SHA-1 thumbprint of the X.509 certificate of the key. | [optional]
**x5t_hash_s256** | Option<**String**> | The base64url-encoded SHA-256 thumbprint of the X.509 certificate of the key. | [optional]
**x5u** | Option<**String**> | The URL of the X.509 certificate chain of the key. | [optional]
**y** | Option<**String**> | The y coordinate of an EC public key, base64url-encoded. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


