# OryClient::VerifiableCredentialPrimingResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **c_nonce** | **String** | The nonce to include in the &#x60;nonce&#x60; claim of the proof JWT. | [optional] |
| **c_nonce_expires_in** | **Integer** | The lifetime of the nonce in seconds. | [optional] |
| **error** | **String** |  | [optional] |
| **error_debug** | **String** |  | [optional] |
| **error_description** | **String** |  | [optional] |
| **error_hint** | **String** |  | [optional] |
| **format** | **String** | The format of the credential. The priming response uses &#x60;jwt_vc&#x60;; send &#x60;jwt_vc_json&#x60; in the credential request. | [optional] |
| **status_code** | **Integer** |  | [optional] |

## Example

```ruby
require 'ory-client'

instance = OryClient::VerifiableCredentialPrimingResponse.new(
  c_nonce: ERoqgljmX4YpZm7RCHeXCwgdiunEx8fyyiJbLvq5_vIcnR2L0ojEiudYHgvdrQn-,
  c_nonce_expires_in: 3600,
  error: missing_proof,
  error_debug: null,
  error_description: Could not issue a verifiable credential because the proof is missing in the request.,
  error_hint: null,
  format: jwt_vc,
  status_code: null
)
```

