# OryClient::CreateJsonWebKeySet

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **alg** | **String** | JSON Web Key Algorithm  The algorithm of the key to generate: &#x60;RS256&#x60;, &#x60;RS384&#x60;, &#x60;RS512&#x60; (4096-bit RSA), &#x60;PS256&#x60;, &#x60;PS384&#x60;, &#x60;PS512&#x60; (2048-bit RSA), &#x60;ES256&#x60; (P-256), &#x60;ES384&#x60; (P-384), &#x60;ES512&#x60; (P-521), or &#x60;EdDSA&#x60; (Ed25519). A Hardware Security Module (HSM) supports only &#x60;RS256&#x60;, &#x60;ES256&#x60;, and &#x60;ES512&#x60;. |  |
| **kid** | **String** | JSON Web Key ID  The key ID of the generated key. If empty, Ory Hydra uses a random UUID. |  |
| **use** | **String** | JSON Web Key Use  The \&quot;use\&quot; (public key use) parameter of the generated key. Ory Hydra generates key pairs for the signature algorithms listed in &#x60;alg&#x60; only, so use &#x60;sig&#x60;, the default. Ory Hydra stores the value as given. |  |

## Example

```ruby
require 'ory-client'

instance = OryClient::CreateJsonWebKeySet.new(
  alg: RS256,
  kid: b2b6c3f1-6e0a-4c4f-8a43-1f8c2d9e7a15,
  use: sig
)
```

