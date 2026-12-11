# Ory.Client.Model.ClientOAuth2LoginRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Challenge** | **string** | The login challenge that this login request was fetched with, the &#x60;login_challenge&#x60; query parameter that Ory appended to the login UI URL. Use it to accept or reject the login request. | 
**VarClient** | [**ClientOAuth2Client**](ClientOAuth2Client.md) |  | 
**RequestUrl** | **string** | The original OAuth 2.0 authorization URL that the OAuth 2.0 client requested to start the authorization code or implicit flow. You typically don&#39;t need it, but it&#39;s useful to read additional request parameters. | 
**Skip** | **bool** | True if the browser has a valid remembered login session for &#x60;subject&#x60;. In that case, don&#39;t ask the end-user to log in again: accept the login request with the same &#x60;subject&#x60;, or reject it. False if the end-user must authenticate. | 
**Subject** | **string** | The subject of the remembered login session when &#x60;skip&#x60; is true, and empty otherwise. If you accept the login request with a different subject, Ory responds with a &#x60;redirect_to&#x60; URL that restarts the authorization request with &#x60;prompt&#x3D;login&#x60;, so the end-user must log in again. | 
**OidcContext** | [**ClientOAuth2ConsentRequestOpenIDConnectContext**](ClientOAuth2ConsentRequestOpenIDConnectContext.md) |  | [optional] 
**RequestedAccessTokenAudience** | **List&lt;string&gt;** | The access token audiences that the OAuth 2.0 client requested. | [optional] 
**RequestedResources** | **List&lt;string&gt;** | The RFC 8707 resource indicators that the OAuth 2.0 client requested. | [optional] 
**RequestedScope** | **List&lt;string&gt;** | The OAuth 2.0 scopes that the OAuth 2.0 client requested. | [optional] 
**SessionId** | **string** | The login session ID. It stays the same while the browser reuses a remembered login session, and is a new random value otherwise. Ory uses it as the &#x60;sid&#x60; claim of the ID token and in OpenID Connect front-channel and back-channel logout. Use it to associate consecutive login requests of the same end-user. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

