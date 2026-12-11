

# OAuth2ConsentSession

A completed OAuth 2.0 Consent Session.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**consentRequest** | [**OAuth2ConsentRequest**](OAuth2ConsentRequest.md) |  |  [optional] |
|**consentRequestId** | **String** | The ID of the consent request that started this consent session. |  [optional] |
|**context** | **Object** |  |  [optional] |
|**grantAccessTokenAudience** | **List&lt;String&gt;** | Audience Granted  The access token audiences that the end-user approved, including resource URIs. |  [optional] |
|**grantScope** | **List&lt;String&gt;** | Scope Granted  The scopes that the end-user granted to the client. |  [optional] |
|**handledAt** | **OffsetDateTime** |  |  [optional] |
|**remember** | **Boolean** | Remember Consent  Whether Ory reuses this consent for later authorization requests of the same client and end-user. |  [optional] |
|**rememberFor** | **Long** | Remember Consent For  How long, in seconds, counted from the start of the authorization request, Ory reuses this consent. &#x60;0&#x60; means no limit. |  [optional] |
|**session** | [**AcceptOAuth2ConsentRequestSession**](AcceptOAuth2ConsentRequestSession.md) |  |  [optional] |



