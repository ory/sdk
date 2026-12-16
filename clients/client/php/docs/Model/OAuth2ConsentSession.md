# # OAuth2ConsentSession

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**consentRequest** | [**\Ory\Client\Model\OAuth2ConsentRequest**](OAuth2ConsentRequest.md) |  | [optional]
**consentRequestId** | **string** | The ID of the consent request that started this consent session. | [optional]
**context** | **object** |  | [optional]
**grantAccessTokenAudience** | **string[]** | The access token audiences that the end-user approved, including resource URIs. | [optional]
**grantScope** | **string[]** | The scopes that the end-user granted to the client. | [optional]
**handledAt** | **\DateTime** |  | [optional]
**remember** | **bool** | Whether Ory reuses this consent for later authorization requests of the same client and end-user. | [optional]
**rememberFor** | **int** | How long, in seconds, counted from the start of the authorization request, Ory reuses this consent. &#x60;0&#x60; means no limit. | [optional]
**session** | [**\Ory\Client\Model\AcceptOAuth2ConsentRequestSession**](AcceptOAuth2ConsentRequestSession.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
