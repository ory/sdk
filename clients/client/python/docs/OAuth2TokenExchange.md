# OAuth2TokenExchange


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**access_token** | **str** | The access token issued by the authorization server. | [optional] 
**c_nonce_draft_00** | **str** | A nonce for the proof JWT of a verifiable credential request. Present when the &#x60;openid&#x60; and &#x60;userinfo_credential_draft_00&#x60; scopes were granted for an authenticated end-user, which grants such as &#x60;client_credentials&#x60; don&#39;t have. | [optional] 
**c_nonce_expires_in_draft_00** | **int** | The lifetime of &#x60;c_nonce_draft_00&#x60; in seconds. Present together with &#x60;c_nonce_draft_00&#x60;. | [optional] 
**expires_in** | **int** | The lifetime in seconds of the access token. For example, the value \&quot;3600\&quot; denotes that the access token will expire in one hour from the time the response was generated. | [optional] 
**id_token** | **str** | The ID token. Present for the &#x60;authorization_code&#x60;, &#x60;refresh_token&#x60;, and &#x60;urn:ietf:params:oauth:grant-type:device_code&#x60; grants when the &#x60;openid&#x60; scope was granted. | [optional] 
**refresh_token** | **str** | The refresh token, which can be used to obtain new access tokens. Present when the &#x60;offline_access&#x60; or &#x60;offline&#x60; scope was granted and the client may use the &#x60;refresh_token&#x60; grant type. | [optional] 
**scope** | **str** | The space-delimited scopes granted to the access token. | [optional] 
**token_type** | **str** | The type of the access token: &#x60;bearer&#x60;, or &#x60;DPoP&#x60; for an access token that is bound to a DPoP key. Compare the value case-insensitively. | [optional] 

## Example

```python
from ory_client.models.o_auth2_token_exchange import OAuth2TokenExchange

# TODO update the JSON string below
json = "{}"
# create an instance of OAuth2TokenExchange from a JSON string
o_auth2_token_exchange_instance = OAuth2TokenExchange.from_json(json)
# print the JSON string representation of the object
print(OAuth2TokenExchange.to_json())

# convert the object into a dict
o_auth2_token_exchange_dict = o_auth2_token_exchange_instance.to_dict()
# create an instance of OAuth2TokenExchange from a dict
o_auth2_token_exchange_from_dict = OAuth2TokenExchange.from_dict(o_auth2_token_exchange_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


