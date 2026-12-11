# OAuth2TokenExchange


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**access_token** | **string** | The access token issued by the authorization server. | [optional] [default to undefined]
**c_nonce_draft_00** | **string** | A nonce for the proof JWT of a verifiable credential request. Present when the &#x60;openid&#x60; and &#x60;userinfo_credential_draft_00&#x60; scopes were granted for an authenticated end-user, which grants such as &#x60;client_credentials&#x60; don\&#39;t have. | [optional] [default to undefined]
**c_nonce_expires_in_draft_00** | **number** | The lifetime of &#x60;c_nonce_draft_00&#x60; in seconds. Present together with &#x60;c_nonce_draft_00&#x60;. | [optional] [default to undefined]
**expires_in** | **number** | The lifetime in seconds of the access token. For example, the value \&quot;3600\&quot; denotes that the access token will expire in one hour from the time the response was generated. | [optional] [default to undefined]
**id_token** | **string** | The ID token. Present for the &#x60;authorization_code&#x60;, &#x60;refresh_token&#x60;, and &#x60;urn:ietf:params:oauth:grant-type:device_code&#x60; grants when the &#x60;openid&#x60; scope was granted. | [optional] [default to undefined]
**refresh_token** | **string** | The refresh token, which can be used to obtain new access tokens. Present when the &#x60;offline_access&#x60; or &#x60;offline&#x60; scope was granted and the client may use the &#x60;refresh_token&#x60; grant type. | [optional] [default to undefined]
**scope** | **string** | The space-delimited scopes granted to the access token. | [optional] [default to undefined]
**token_type** | **string** | The type of the access token: &#x60;bearer&#x60;, or &#x60;DPoP&#x60; for an access token that is bound to a DPoP key. Compare the value case-insensitively. | [optional] [default to undefined]

## Example

```typescript
import { OAuth2TokenExchange } from '@ory/client';

const instance: OAuth2TokenExchange = {
    access_token,
    c_nonce_draft_00,
    c_nonce_expires_in_draft_00,
    expires_in,
    id_token,
    refresh_token,
    scope,
    token_type,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
