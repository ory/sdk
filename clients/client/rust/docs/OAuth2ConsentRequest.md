# OAuth2ConsentRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**acr** | Option<**String**> | The Authentication Context Class Reference value that the login app set when it accepted the login request. | [optional]
**amr** | Option<**Vec<String>**> | The Authentication Methods References values that the login app set when it accepted the login request. | [optional]
**challenge** | **String** | The consent challenge. Use it to get, accept, or reject the consent request. | 
**client** | Option<[**models::OAuth2Client**](oAuth2Client.md)> |  | [optional]
**consent_request_id** | Option<**String**> | The ID of the consent request. | [optional]
**context** | Option<[**serde_json::Value**](.md)> |  | [optional]
**login_challenge** | Option<**String**> | The internal ID of the authorization flow that this consent request belongs to. It differs from the `login_challenge` that the login UI received. To relate a login request and a consent request, use `login_session_id` or data that you pass in `context` when you accept the login request. | [optional]
**login_session_id** | Option<**String**> | The login session ID. It stays the same while the browser reuses a remembered login session, and is a new random value otherwise. Ory uses it as the `sid` claim of the ID token and in OpenID Connect front-channel and back-channel logout. Use it to associate consecutive login requests of the same end-user. | [optional]
**oidc_context** | Option<[**models::OAuth2ConsentRequestOpenIdConnectContext**](oAuth2ConsentRequestOpenIDConnectContext.md)> |  | [optional]
**request_url** | Option<**String**> | The original OAuth 2.0 authorization URL that the OAuth 2.0 client requested to start the authorization code or implicit flow. You typically don't need it, but it's useful to read additional request parameters. | [optional]
**requested_access_token_audience** | Option<**Vec<String>**> | The access token audiences that the OAuth 2.0 client requested. | [optional]
**requested_resources** | Option<**Vec<String>**> | The RFC 8707 resource indicators that the OAuth 2.0 client requested. Approve a resource by including its exact URI in `grant_access_token_audience`. | [optional]
**requested_scope** | Option<**Vec<String>**> | The OAuth 2.0 scopes that the OAuth 2.0 client requested. | [optional]
**skip** | Option<**bool**> | True if a remembered consent covers all requested scopes, audiences, and resources. In that case, don't ask the end-user again, but still accept or reject the consent request. | [optional]
**subject** | Option<**String**> | The user ID of the end-user that authenticated, who now grants or denies the scopes that the OAuth 2.0 client requested. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


