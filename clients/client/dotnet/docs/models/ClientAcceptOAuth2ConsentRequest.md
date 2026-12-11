# Ory.Client.Model.ClientAcceptOAuth2ConsentRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Context** | **Object** |  | [optional] 
**GrantAccessTokenAudience** | **List&lt;string&gt;** | The access token audiences that the end-user approved. If the consent request lists &#x60;requested_resources&#x60;, include at least one of them as an exact URI; otherwise, the authorization fails with &#x60;invalid_target&#x60; when the browser follows &#x60;redirect_to&#x60;. | [optional] 
**GrantScope** | **List&lt;string&gt;** | The scopes that the end-user granted to the client. Should be a subset of &#x60;requested_scope&#x60;. | [optional] 
**Remember** | **bool** | If true, Ory reuses this consent for later authorization requests of the same client and end-user whose requested scopes, audiences, and resources it covers. The next consent request then has &#x60;skip&#x60; set to true. Ory never reuses consent for requests with &#x60;prompt&#x3D;consent&#x60;, or for public clients that use the device flow or a redirect URI that isn&#39;t HTTPS or localhost. | [optional] 
**RememberFor** | **long** | How long, in seconds, counted from the start of the authorization request, Ory reuses this consent and lists it in the consent sessions. If &#x60;0&#x60;, there is no limit. | [optional] 
**Session** | [**ClientAcceptOAuth2ConsentRequestSession**](ClientAcceptOAuth2ConsentRequestSession.md) |  | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

