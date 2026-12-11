# OAuth2LoginRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**challenge** | **String** | The login challenge that this login request was fetched with, the `login_challenge` query parameter that Ory appended to the login UI URL. Use it to accept or reject the login request. | 
**client** | [**models::OAuth2Client**](oAuth2Client.md) |  | 
**oidc_context** | Option<[**models::OAuth2ConsentRequestOpenIdConnectContext**](oAuth2ConsentRequestOpenIDConnectContext.md)> |  | [optional]
**request_url** | **String** | The original OAuth 2.0 authorization URL that the OAuth 2.0 client requested to start the authorization code or implicit flow. You typically don't need it, but it's useful to read additional request parameters. | 
**requested_access_token_audience** | Option<**Vec<String>**> | The access token audiences that the OAuth 2.0 client requested. | [optional]
**requested_resources** | Option<**Vec<String>**> | The RFC 8707 resource indicators that the OAuth 2.0 client requested. | [optional]
**requested_scope** | Option<**Vec<String>**> | The OAuth 2.0 scopes that the OAuth 2.0 client requested. | [optional]
**session_id** | Option<**String**> | The login session ID. It stays the same while the browser reuses a remembered login session, and is a new random value otherwise. Ory uses it as the `sid` claim of the ID token and in OpenID Connect front-channel and back-channel logout. Use it to associate consecutive login requests of the same end-user. | [optional]
**skip** | **bool** | True if the browser has a valid remembered login session for `subject`. In that case, don't ask the end-user to log in again: accept the login request with the same `subject`, or reject it. False if the end-user must authenticate. | 
**subject** | **String** | The subject of the remembered login session when `skip` is true, and empty otherwise. If you accept the login request with a different subject, Ory responds with a `redirect_to` URL that restarts the authorization request with `prompt=login`, so the end-user must log in again. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


