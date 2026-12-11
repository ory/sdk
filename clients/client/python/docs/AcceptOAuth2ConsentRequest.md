# AcceptOAuth2ConsentRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**context** | **object** |  | [optional] 
**grant_access_token_audience** | **List[str]** | The access token audiences that the end-user approved. If the consent request lists &#x60;requested_resources&#x60;, include at least one of them as an exact URI; otherwise, the authorization fails with &#x60;invalid_target&#x60; when the browser follows &#x60;redirect_to&#x60;. | [optional] 
**grant_scope** | **List[str]** | The scopes that the end-user granted to the client. Should be a subset of &#x60;requested_scope&#x60;. | [optional] 
**remember** | **bool** | If true, Ory reuses this consent for later authorization requests of the same client and end-user whose requested scopes, audiences, and resources it covers. The next consent request then has &#x60;skip&#x60; set to true. Ory never reuses consent for requests with &#x60;prompt&#x3D;consent&#x60;, or for public clients that use the device flow or a redirect URI that isn&#39;t HTTPS or localhost. | [optional] 
**remember_for** | **int** | How long, in seconds, counted from the start of the authorization request, Ory reuses this consent and lists it in the consent sessions. If &#x60;0&#x60;, there is no limit. | [optional] 
**session** | [**AcceptOAuth2ConsentRequestSession**](AcceptOAuth2ConsentRequestSession.md) |  | [optional] 

## Example

```python
from ory_client.models.accept_o_auth2_consent_request import AcceptOAuth2ConsentRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AcceptOAuth2ConsentRequest from a JSON string
accept_o_auth2_consent_request_instance = AcceptOAuth2ConsentRequest.from_json(json)
# print the JSON string representation of the object
print(AcceptOAuth2ConsentRequest.to_json())

# convert the object into a dict
accept_o_auth2_consent_request_dict = accept_o_auth2_consent_request_instance.to_dict()
# create an instance of AcceptOAuth2ConsentRequest from a dict
accept_o_auth2_consent_request_from_dict = AcceptOAuth2ConsentRequest.from_dict(accept_o_auth2_consent_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


