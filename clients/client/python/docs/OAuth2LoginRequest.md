# OAuth2LoginRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**challenge** | **str** | The login challenge that this login request was fetched with, the &#x60;login_challenge&#x60; query parameter that Ory appended to the login UI URL. Use it to accept or reject the login request. | 
**client** | [**OAuth2Client**](OAuth2Client.md) |  | 
**oidc_context** | [**OAuth2ConsentRequestOpenIDConnectContext**](OAuth2ConsentRequestOpenIDConnectContext.md) |  | [optional] 
**request_url** | **str** | The original OAuth 2.0 authorization URL that the OAuth 2.0 client requested to start the authorization code or implicit flow. You typically don&#39;t need it, but it&#39;s useful to read additional request parameters. | 
**requested_access_token_audience** | **List[str]** | The access token audiences that the OAuth 2.0 client requested. | [optional] 
**requested_resources** | **List[str]** | The RFC 8707 resource indicators that the OAuth 2.0 client requested. | [optional] 
**requested_scope** | **List[str]** | The OAuth 2.0 scopes that the OAuth 2.0 client requested. | [optional] 
**session_id** | **str** | The login session ID. It stays the same while the browser reuses a remembered login session, and is a new random value otherwise. Ory uses it as the &#x60;sid&#x60; claim of the ID token and in OpenID Connect front-channel and back-channel logout. Use it to associate consecutive login requests of the same end-user. | [optional] 
**skip** | **bool** | True if the browser has a valid remembered login session for &#x60;subject&#x60;. In that case, don&#39;t ask the end-user to log in again: accept the login request with the same &#x60;subject&#x60;, or reject it. False if the end-user must authenticate. | 
**subject** | **str** | The subject of the remembered login session when &#x60;skip&#x60; is true, and empty otherwise. If you accept the login request with a different subject, Ory responds with a &#x60;redirect_to&#x60; URL that restarts the authorization request with &#x60;prompt&#x3D;login&#x60;, so the end-user must log in again. | 

## Example

```python
from ory_client.models.o_auth2_login_request import OAuth2LoginRequest

# TODO update the JSON string below
json = "{}"
# create an instance of OAuth2LoginRequest from a JSON string
o_auth2_login_request_instance = OAuth2LoginRequest.from_json(json)
# print the JSON string representation of the object
print(OAuth2LoginRequest.to_json())

# convert the object into a dict
o_auth2_login_request_dict = o_auth2_login_request_instance.to_dict()
# create an instance of OAuth2LoginRequest from a dict
o_auth2_login_request_from_dict = OAuth2LoginRequest.from_dict(o_auth2_login_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


