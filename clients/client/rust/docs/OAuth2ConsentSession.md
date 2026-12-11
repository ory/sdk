# OAuth2ConsentSession

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**consent_request** | Option<[**models::OAuth2ConsentRequest**](oAuth2ConsentRequest.md)> |  | [optional]
**consent_request_id** | Option<**String**> | The ID of the consent request that started this consent session. | [optional]
**context** | Option<[**serde_json::Value**](.md)> |  | [optional]
**grant_access_token_audience** | Option<**Vec<String>**> | Audience Granted  The access token audiences that the end-user approved, including resource URIs. | [optional]
**grant_scope** | Option<**Vec<String>**> | Scope Granted  The scopes that the end-user granted to the client. | [optional]
**handled_at** | Option<**String**> |  | [optional]
**remember** | Option<**bool**> | Remember Consent  Whether Ory reuses this consent for later authorization requests of the same client and end-user. | [optional]
**remember_for** | Option<**i64**> | Remember Consent For  How long, in seconds, counted from the start of the authorization request, Ory reuses this consent. `0` means no limit. | [optional]
**session** | Option<[**models::AcceptOAuth2ConsentRequestSession**](acceptOAuth2ConsentRequestSession.md)> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


