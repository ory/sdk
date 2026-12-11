# OAuth2TokenExchange

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**access_token** | Option<**String**> | The access token issued by the authorization server. | [optional]
**c_nonce_draft_00** | Option<**String**> | A nonce for the proof JWT of a verifiable credential request. Present when the `openid` and `userinfo_credential_draft_00` scopes were granted for an authenticated end-user, which grants such as `client_credentials` don't have. | [optional]
**c_nonce_expires_in_draft_00** | Option<**i64**> | The lifetime of `c_nonce_draft_00` in seconds. Present together with `c_nonce_draft_00`. | [optional]
**expires_in** | Option<**i64**> | The lifetime in seconds of the access token. For example, the value \"3600\" denotes that the access token will expire in one hour from the time the response was generated. | [optional]
**id_token** | Option<**String**> | The ID token. Present for the `authorization_code`, `refresh_token`, and `urn:ietf:params:oauth:grant-type:device_code` grants when the `openid` scope was granted. | [optional]
**refresh_token** | Option<**String**> | The refresh token, which can be used to obtain new access tokens. Present when the `offline_access` or `offline` scope was granted and the client may use the `refresh_token` grant type. | [optional]
**scope** | Option<**String**> | The space-delimited scopes granted to the access token. | [optional]
**token_type** | Option<**String**> | The type of the access token: `bearer`, or `DPoP` for an access token that is bound to a DPoP key. Compare the value case-insensitively. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


