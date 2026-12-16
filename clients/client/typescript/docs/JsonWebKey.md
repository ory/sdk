# JsonWebKey


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**alg** | **string** | The algorithm that the key is used with, such as &#x60;RS256&#x60; or &#x60;ES256&#x60;. | [default to undefined]
**crv** | **string** | The curve of an EC key (&#x60;P-256&#x60;, &#x60;P-384&#x60;, or &#x60;P-521&#x60;) or of an OKP key (&#x60;Ed25519&#x60;). | [optional] [default to undefined]
**d** | **string** | The private exponent of an RSA key, or the private key of an EC or OKP key, base64url-encoded. Present only in private keys. | [optional] [default to undefined]
**dp** | **string** | The first factor CRT exponent of an RSA private key, base64url-encoded. | [optional] [default to undefined]
**dq** | **string** | The second factor CRT exponent of an RSA private key, base64url-encoded. | [optional] [default to undefined]
**e** | **string** | The exponent of an RSA public key, base64url-encoded. | [optional] [default to undefined]
**k** | **string** | The secret of a symmetric (&#x60;oct&#x60;) key, base64url-encoded. | [optional] [default to undefined]
**kid** | **string** | The key ID. A JWT names the key that signed it in its &#x60;kid&#x60; header, so that the verifier picks the right key from a key set, for example while keys rotate. | [default to undefined]
**kty** | **string** | The key type: &#x60;RSA&#x60;, &#x60;EC&#x60;, &#x60;OKP&#x60; for EdDSA, or &#x60;oct&#x60; for symmetric keys. The value is case-sensitive. | [default to undefined]
**n** | **string** | The modulus of an RSA public key, base64url-encoded. | [optional] [default to undefined]
**p** | **string** | The first prime factor of an RSA private key, base64url-encoded. | [optional] [default to undefined]
**q** | **string** | The second prime factor of an RSA private key, base64url-encoded. | [optional] [default to undefined]
**qi** | **string** | The first CRT coefficient of an RSA private key, base64url-encoded. | [optional] [default to undefined]
**use** | **string** | What the key is for: &#x60;sig&#x60; to sign data and verify signatures, or &#x60;enc&#x60; to encrypt data. | [default to undefined]
**x** | **string** | The x coordinate of an EC public key, or the public key of an OKP key, base64url-encoded. | [optional] [default to undefined]
**x5c** | **Array&lt;string&gt;** | The X.509 certificate chain of the key, as base64-encoded DER certificates. They use standard base64, not base64url. The first certificate contains the key. | [optional] [default to undefined]
**x5t** | **string** | The base64url-encoded SHA-1 thumbprint of the X.509 certificate of the key. | [optional] [default to undefined]
**x5tS256** | **string** | The base64url-encoded SHA-256 thumbprint of the X.509 certificate of the key. | [optional] [default to undefined]
**x5u** | **string** | The URL of the X.509 certificate chain of the key. | [optional] [default to undefined]
**y** | **string** | The y coordinate of an EC public key, base64url-encoded. | [optional] [default to undefined]

## Example

```typescript
import { JsonWebKey } from '@ory/client';

const instance: JsonWebKey = {
    alg,
    crv,
    d,
    dp,
    dq,
    e,
    k,
    kid,
    kty,
    n,
    p,
    q,
    qi,
    use,
    x,
    x5c,
    x5t,
    x5tS256,
    x5u,
    y,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
