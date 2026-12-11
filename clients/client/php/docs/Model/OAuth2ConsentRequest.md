# # OAuth2ConsentRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**acr** | **string** | The Authentication Context Class Reference value that the login app set when it accepted the login request. | [optional]
**amr** | **string[]** | The Authentication Methods References values that the login app set when it accepted the login request. | [optional]
**challenge** | **string** | The consent challenge. Use it to get, accept, or reject the consent request. |
**client** | [**\Ory\Client\Model\OAuth2Client**](OAuth2Client.md) |  | [optional]
**consentRequestId** | **string** | The ID of the consent request. | [optional]
**context** | **object** |  | [optional]
**loginChallenge** | **string** | The internal ID of the authorization flow that this consent request belongs to. It differs from the &#x60;login_challenge&#x60; that the login UI received. To relate a login request and a consent request, use &#x60;login_session_id&#x60; or data that you pass in &#x60;context&#x60; when you accept the login request. | [optional]
**loginSessionId** | **string** | The login session ID. It stays the same while the browser reuses a remembered login session, and is a new random value otherwise. Ory uses it as the &#x60;sid&#x60; claim of the ID token and in OpenID Connect front-channel and back-channel logout. Use it to associate consecutive login requests of the same end-user. | [optional]
**oidcContext** | [**\Ory\Client\Model\OAuth2ConsentRequestOpenIDConnectContext**](OAuth2ConsentRequestOpenIDConnectContext.md) |  | [optional]
**requestUrl** | **string** | The original OAuth 2.0 authorization URL that the OAuth 2.0 client requested to start the authorization code or implicit flow. You typically don&#39;t need it, but it&#39;s useful to read additional request parameters. | [optional]
**requestedAccessTokenAudience** | **string[]** | The access token audiences that the OAuth 2.0 client requested. | [optional]
**requestedResources** | **string[]** | The RFC 8707 resource indicators that the OAuth 2.0 client requested. Approve a resource by including its exact URI in &#x60;grant_access_token_audience&#x60;. | [optional]
**requestedScope** | **string[]** | The OAuth 2.0 scopes that the OAuth 2.0 client requested. | [optional]
**skip** | **bool** | True if a remembered consent covers all requested scopes, audiences, and resources. In that case, don&#39;t ask the end-user again, but still accept or reject the consent request. | [optional]
**subject** | **string** | The user ID of the end-user that authenticated, who now grants or denies the scopes that the OAuth 2.0 client requested. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
