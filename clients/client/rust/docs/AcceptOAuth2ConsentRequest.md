# AcceptOAuth2ConsentRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**context** | Option<[**serde_json::Value**](.md)> |  | [optional]
**grant_access_token_audience** | Option<**Vec<String>**> | The access token audiences that the end-user approved. If the consent request lists `requested_resources`, include at least one of them as an exact URI; otherwise, the authorization fails with `invalid_target` when the browser follows `redirect_to`. | [optional]
**grant_scope** | Option<**Vec<String>**> | The scopes that the end-user granted to the client. Should be a subset of `requested_scope`. | [optional]
**remember** | Option<**bool**> | If true, Ory reuses this consent for later authorization requests of the same client and end-user whose requested scopes, audiences, and resources it covers. The next consent request then has `skip` set to true. Ory never reuses consent for requests with `prompt=consent`, or for public clients that use the device flow or a redirect URI that isn't HTTPS or localhost. | [optional]
**remember_for** | Option<**i64**> | How long, in seconds, counted from the start of the authorization request, Ory reuses this consent and lists it in the consent sessions. If `0`, there is no limit. | [optional]
**session** | Option<[**models::AcceptOAuth2ConsentRequestSession**](acceptOAuth2ConsentRequestSession.md)> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


