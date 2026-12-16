# OAuth2LogoutRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**challenge** | **str** | The logout challenge. Use it to get, accept, or reject the logout request. | [optional] 
**client** | [**OAuth2Client**](OAuth2Client.md) |  | [optional] 
**expires_at** | **datetime** | The time after which the logout request can no longer be accepted or rejected. | [optional] 
**request_url** | **str** | The path and query of the original logout request. | [optional] 
**requested_at** | **datetime** | The time at which the logout was requested. | [optional] 
**rp_initiated** | **bool** | True if a client started the logout and identified itself with an &#x60;id_token_hint&#x60;. False if the end-user opened the logout URL without one. | [optional] 
**sid** | **str** | The ID of the login session to log out. | [optional] 
**subject** | **str** | The user ID of the end-user whose logout was requested. | [optional] 

## Example

```python
from ory_client.models.o_auth2_logout_request import OAuth2LogoutRequest

# TODO update the JSON string below
json = "{}"
# create an instance of OAuth2LogoutRequest from a JSON string
o_auth2_logout_request_instance = OAuth2LogoutRequest.from_json(json)
# print the JSON string representation of the object
print(OAuth2LogoutRequest.to_json())

# convert the object into a dict
o_auth2_logout_request_dict = o_auth2_logout_request_instance.to_dict()
# create an instance of OAuth2LogoutRequest from a dict
o_auth2_logout_request_from_dict = OAuth2LogoutRequest.from_dict(o_auth2_logout_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


