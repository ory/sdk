# Ory.Client.Model.ClientOAuth2TokenExchange

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AccessToken** | **string** | The access token issued by the authorization server. | [optional] 
**CNonceDraft00** | **string** | A nonce for the proof JWT of a verifiable credential request. Present when the &#x60;openid&#x60; and &#x60;userinfo_credential_draft_00&#x60; scopes were granted for an authenticated end-user, which grants such as &#x60;client_credentials&#x60; don&#39;t have. | [optional] 
**CNonceExpiresInDraft00** | **long** | The lifetime of &#x60;c_nonce_draft_00&#x60; in seconds. Present together with &#x60;c_nonce_draft_00&#x60;. | [optional] 
**ExpiresIn** | **long** | The lifetime in seconds of the access token. For example, the value \&quot;3600\&quot; denotes that the access token will expire in one hour from the time the response was generated. | [optional] 
**IdToken** | **string** | The ID token. Present for the &#x60;authorization_code&#x60;, &#x60;refresh_token&#x60;, and &#x60;urn:ietf:params:oauth:grant-type:device_code&#x60; grants when the &#x60;openid&#x60; scope was granted. | [optional] 
**RefreshToken** | **string** | The refresh token, which can be used to obtain new access tokens. Present when the &#x60;offline_access&#x60; or &#x60;offline&#x60; scope was granted and the client may use the &#x60;refresh_token&#x60; grant type. | [optional] 
**Scope** | **string** | The space-delimited scopes granted to the access token. | [optional] 
**TokenType** | **string** | The type of the access token: &#x60;bearer&#x60;, or &#x60;DPoP&#x60; for an access token that is bound to a DPoP key. Compare the value case-insensitively. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

