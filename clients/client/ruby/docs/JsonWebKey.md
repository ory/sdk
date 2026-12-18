# OryClient::JsonWebKey

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **alg** | **String** | The algorithm that the key is used with, such as &#x60;RS256&#x60; or &#x60;ES256&#x60;. | [optional] |
| **kid** | **String** | The key ID. A JWT names the key that signed it in its &#x60;kid&#x60; header, so that the verifier picks the right key from a key set, for example while keys rotate. | [optional] |
| **kty** | **String** | The key type: &#x60;RSA&#x60;, &#x60;EC&#x60;, &#x60;OKP&#x60; for EdDSA, &#x60;AKP&#x60; for ML-DSA, or &#x60;oct&#x60; for symmetric keys. The value is case-sensitive. |  |
| **use** | **String** | What the key is for: &#x60;sig&#x60; to sign data and verify signatures, or &#x60;enc&#x60; to encrypt data. | [optional] |

## Example

```ruby
require 'ory-client'

instance = OryClient::JsonWebKey.new(
  alg: RS256,
  kid: b2b6c3f1-6e0a-4c4f-8a43-1f8c2d9e7a15,
  kty: RSA,
  use: sig
)
```

