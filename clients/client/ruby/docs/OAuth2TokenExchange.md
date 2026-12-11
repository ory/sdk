# OryClient::OAuth2TokenExchange

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **access_token** | **String** | The access token issued by the authorization server. | [optional] |
| **c_nonce_draft_00** | **String** | A nonce for the proof JWT of a verifiable credential request. Present when the &#x60;openid&#x60; and &#x60;userinfo_credential_draft_00&#x60; scopes were granted for an authenticated end-user, which grants such as &#x60;client_credentials&#x60; don&#39;t have. | [optional] |
| **c_nonce_expires_in_draft_00** | **Integer** | The lifetime of &#x60;c_nonce_draft_00&#x60; in seconds. Present together with &#x60;c_nonce_draft_00&#x60;. | [optional] |
| **expires_in** | **Integer** | The lifetime in seconds of the access token. For example, the value \&quot;3600\&quot; denotes that the access token will expire in one hour from the time the response was generated. | [optional] |
| **id_token** | **String** | The ID token. Present for the &#x60;authorization_code&#x60;, &#x60;refresh_token&#x60;, and &#x60;urn:ietf:params:oauth:grant-type:device_code&#x60; grants when the &#x60;openid&#x60; scope was granted. | [optional] |
| **refresh_token** | **String** | The refresh token, which can be used to obtain new access tokens. Present when the &#x60;offline_access&#x60; or &#x60;offline&#x60; scope was granted and the client may use the &#x60;refresh_token&#x60; grant type. | [optional] |
| **scope** | **String** | The space-delimited scopes granted to the access token. | [optional] |
| **token_type** | **String** | The type of the access token: &#x60;bearer&#x60;, or &#x60;DPoP&#x60; for an access token that is bound to a DPoP key. Compare the value case-insensitively. | [optional] |

## Example

```ruby
require 'ory-client'

instance = OryClient::OAuth2TokenExchange.new(
  access_token: ory_at_TEpSNAWpN6S3g…,
  c_nonce_draft_00: ERoqgljmX4YpZm7RCHeXCwgdiunEx8fyyiJbLvq5_vIcnR2L0ojEiudYHgvdrQn-,
  c_nonce_expires_in_draft_00: 3600,
  expires_in: 3599,
  id_token: eyJhbGciOiJSUzI1NiIsImtpZCI6ImIyYjZj…,
  refresh_token: ory_rt_CQt9COfvKvlcY…,
  scope: openid offline_access,
  token_type: bearer
)
```

