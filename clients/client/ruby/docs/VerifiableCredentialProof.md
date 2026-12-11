# OryClient::VerifiableCredentialProof

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **jwt** | **String** | A JWT that carries the public key to bind the credential to in its &#x60;jwk&#x60; header, is signed with the matching private key, and has the &#x60;c_nonce&#x60; value that Ory issued in its &#x60;nonce&#x60; claim. | [optional] |
| **proof_type** | **String** | The type of the proof. Ory supports only &#x60;jwt&#x60;. | [optional] |

## Example

```ruby
require 'ory-client'

instance = OryClient::VerifiableCredentialProof.new(
  jwt: eyJhbGciOiJFUzI1NiIsImp3ayI6eyJhbGci…,
  proof_type: jwt
)
```

