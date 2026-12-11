# OryClient::VerifiableCredentialResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **credential_draft_00** | **String** | The verifiable credential, a JWT signed with the key that signs OpenID Connect ID tokens. Its &#x60;credentialSubject&#x60; contains the end-user&#39;s &#x60;sub&#x60; and the claims of &#x60;session.id_token&#x60;. | [optional] |
| **format** | **String** | The format of the credential. | [optional] |

## Example

```ruby
require 'ory-client'

instance = OryClient::VerifiableCredentialResponse.new(
  credential_draft_00: eyJhbGciOiJSUzI1NiIsImtpZCI6ImIyYjZj…,
  format: jwt_vc_json
)
```

