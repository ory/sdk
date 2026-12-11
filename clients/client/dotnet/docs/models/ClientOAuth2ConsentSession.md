# Ory.Client.Model.ClientOAuth2ConsentSession
A completed OAuth 2.0 Consent Session.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ConsentRequest** | [**ClientOAuth2ConsentRequest**](ClientOAuth2ConsentRequest.md) |  | [optional] 
**ConsentRequestId** | **string** | The ID of the consent request that started this consent session. | [optional] 
**Context** | **Object** |  | [optional] 
**GrantAccessTokenAudience** | **List&lt;string&gt;** | Audience Granted  The access token audiences that the end-user approved, including resource URIs. | [optional] 
**GrantScope** | **List&lt;string&gt;** | Scope Granted  The scopes that the end-user granted to the client. | [optional] 
**HandledAt** | **DateTime** |  | [optional] 
**Remember** | **bool** | Remember Consent  Whether Ory reuses this consent for later authorization requests of the same client and end-user. | [optional] 
**RememberFor** | **long** | Remember Consent For  How long, in seconds, counted from the start of the authorization request, Ory reuses this consent. &#x60;0&#x60; means no limit. | [optional] 
**Session** | [**ClientAcceptOAuth2ConsentRequestSession**](ClientAcceptOAuth2ConsentRequestSession.md) |  | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

