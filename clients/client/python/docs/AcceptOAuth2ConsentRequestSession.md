# AcceptOAuth2ConsentRequestSession


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**access_token** | **object** | Custom claims for the access token and for the tokens that later refresh grants issue. Token introspection returns them in &#x60;ext&#x60;. If the client uses JWT access tokens, the claims are part of the token, so anyone who has the token can read them. Don&#39;t put secrets here. | [optional] 
**id_token** | **object** | Custom claims for the OpenID Connect ID token and the userinfo response. Anyone who has the ID token can read them, so don&#39;t put secrets here. They can&#39;t override standard claims such as &#x60;sub&#x60;, &#x60;iss&#x60;, &#x60;aud&#x60;, &#x60;exp&#x60;, &#x60;acr&#x60;, and &#x60;amr&#x60;. | [optional] 

## Example

```python
from ory_client.models.accept_o_auth2_consent_request_session import AcceptOAuth2ConsentRequestSession

# TODO update the JSON string below
json = "{}"
# create an instance of AcceptOAuth2ConsentRequestSession from a JSON string
accept_o_auth2_consent_request_session_instance = AcceptOAuth2ConsentRequestSession.from_json(json)
# print the JSON string representation of the object
print(AcceptOAuth2ConsentRequestSession.to_json())

# convert the object into a dict
accept_o_auth2_consent_request_session_dict = accept_o_auth2_consent_request_session_instance.to_dict()
# create an instance of AcceptOAuth2ConsentRequestSession from a dict
accept_o_auth2_consent_request_session_from_dict = AcceptOAuth2ConsentRequestSession.from_dict(accept_o_auth2_consent_request_session_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


