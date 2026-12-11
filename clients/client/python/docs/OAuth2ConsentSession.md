# OAuth2ConsentSession

A completed OAuth 2.0 Consent Session.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**consent_request** | [**OAuth2ConsentRequest**](OAuth2ConsentRequest.md) |  | [optional] 
**consent_request_id** | **str** | The ID of the consent request that started this consent session. | [optional] 
**context** | **object** |  | [optional] 
**grant_access_token_audience** | **List[str]** | Audience Granted  The access token audiences that the end-user approved, including resource URIs. | [optional] 
**grant_scope** | **List[str]** | Scope Granted  The scopes that the end-user granted to the client. | [optional] 
**handled_at** | **datetime** |  | [optional] 
**remember** | **bool** | Remember Consent  Whether Ory reuses this consent for later authorization requests of the same client and end-user. | [optional] 
**remember_for** | **int** | Remember Consent For  How long, in seconds, counted from the start of the authorization request, Ory reuses this consent. &#x60;0&#x60; means no limit. | [optional] 
**session** | [**AcceptOAuth2ConsentRequestSession**](AcceptOAuth2ConsentRequestSession.md) |  | [optional] 

## Example

```python
from ory_client.models.o_auth2_consent_session import OAuth2ConsentSession

# TODO update the JSON string below
json = "{}"
# create an instance of OAuth2ConsentSession from a JSON string
o_auth2_consent_session_instance = OAuth2ConsentSession.from_json(json)
# print the JSON string representation of the object
print(OAuth2ConsentSession.to_json())

# convert the object into a dict
o_auth2_consent_session_dict = o_auth2_consent_session_instance.to_dict()
# create an instance of OAuth2ConsentSession from a dict
o_auth2_consent_session_from_dict = OAuth2ConsentSession.from_dict(o_auth2_consent_session_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


