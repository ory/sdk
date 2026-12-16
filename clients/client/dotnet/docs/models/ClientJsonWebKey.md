# Ory.Client.Model.ClientJsonWebKey

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Alg** | **string** | The algorithm that the key is used with, such as &#x60;RS256&#x60; or &#x60;ES256&#x60;. | 
**Kid** | **string** | The key ID. A JWT names the key that signed it in its &#x60;kid&#x60; header, so that the verifier picks the right key from a key set, for example while keys rotate. | 
**Kty** | **string** | The key type: &#x60;RSA&#x60;, &#x60;EC&#x60;, &#x60;OKP&#x60; for EdDSA, or &#x60;oct&#x60; for symmetric keys. The value is case-sensitive. | 
**Use** | **string** | What the key is for: &#x60;sig&#x60; to sign data and verify signatures, or &#x60;enc&#x60; to encrypt data. | 
**Crv** | **string** | The curve of an EC key (&#x60;P-256&#x60;, &#x60;P-384&#x60;, or &#x60;P-521&#x60;) or of an OKP key (&#x60;Ed25519&#x60;). | [optional] 
**D** | **string** | The private exponent of an RSA key, or the private key of an EC or OKP key, base64url-encoded. Present only in private keys. | [optional] 
**Dp** | **string** | The first factor CRT exponent of an RSA private key, base64url-encoded. | [optional] 
**Dq** | **string** | The second factor CRT exponent of an RSA private key, base64url-encoded. | [optional] 
**E** | **string** | The exponent of an RSA public key, base64url-encoded. | [optional] 
**K** | **string** | The secret of a symmetric (&#x60;oct&#x60;) key, base64url-encoded. | [optional] 
**N** | **string** | The modulus of an RSA public key, base64url-encoded. | [optional] 
**P** | **string** | The first prime factor of an RSA private key, base64url-encoded. | [optional] 
**Q** | **string** | The second prime factor of an RSA private key, base64url-encoded. | [optional] 
**Qi** | **string** | The first CRT coefficient of an RSA private key, base64url-encoded. | [optional] 
**X** | **string** | The x coordinate of an EC public key, or the public key of an OKP key, base64url-encoded. | [optional] 
**X5c** | **List&lt;string&gt;** | The X.509 certificate chain of the key, as base64-encoded DER certificates. They use standard base64, not base64url. The first certificate contains the key. | [optional] 
**X5t** | **string** | The base64url-encoded SHA-1 thumbprint of the X.509 certificate of the key. | [optional] 
**X5tS256** | **string** | The base64url-encoded SHA-256 thumbprint of the X.509 certificate of the key. | [optional] 
**X5u** | **string** | The URL of the X.509 certificate chain of the key. | [optional] 
**Y** | **string** | The y coordinate of an EC public key, base64url-encoded. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

