# AcceptOAuth2LoginRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**acr** | **str** | The Authentication Context Class Reference value of this login, which Ory sets as the &#x60;acr&#x60; claim of the ID token. Use it to express, for example, that the end-user authenticated with two-factor authentication. Ory doesn&#39;t check it against the requested &#x60;acr_values&#x60;. | [optional] 
**amr** | **List[str]** | The Authentication Methods References values of this authentication session: the methods the end-user used to authenticate. For example, if &#x60;acr&#x60; indicates two-factor authentication, &#x60;amr&#x60; can express that the end-user used a password and a one-time code. | [optional] 
**context** | **object** |  | [optional] 
**extend_session_lifespan** | **bool** | Extend OAuth2 login session lifespan  If true and &#x60;skip&#x60; is true, Ory extends the existing login session and its cookie to &#x60;remember_for&#x60; seconds from now, or to the authentication session lifespan if &#x60;remember_for&#x60; is &#x60;0&#x60;. Use it, for example, to keep &#x60;prompt&#x3D;none&#x60; requests working. If &#x60;skip&#x60; is false, Ory ignores this field. | [optional] 
**force_subject_identifier** | **str** | The subject identifier that clients with &#x60;subject_type: pairwise&#x60; receive in the ID token and from the userinfo endpoint, instead of the one Ory computes with the [pairwise identifier algorithm](https://openid.net/specs/openid-connect-core-1_0.html#PairwiseAlg). Access tokens and token introspection keep the real subject. Ory ignores this field for other clients.  Send the same value on every login of this end-user to this client, including when &#x60;skip&#x60; is true. Otherwise, the end-user&#39;s &#x60;sub&#x60; changes and &#x60;id_token_hint&#x60; checks can fail. | [optional] 
**identity_provider_session_id** | **str** | The ID of the end-user&#39;s session at the identity provider (Ory Kratos). If Ory is configured with the Ory Kratos admin URL, which is always the case in Ory Network, Ory ends this session when the login session ends through OpenID Connect logout or when you revoke the login session by &#x60;sid&#x60;. Ory stores it only when &#x60;skip&#x60; is false. | [optional] 
**remember** | **bool** | If true, Ory remembers the login session in a browser cookie. The next authorization request from this browser then returns a login request with &#x60;skip&#x60; set to true. If false, Ory doesn&#39;t set the cookie and ends a login session that the browser already has. Ory ignores this field when &#x60;skip&#x60; is true. | [optional] 
**remember_for** | **int** | How long, in seconds, Ory remembers the login session when &#x60;remember&#x60; is true. If &#x60;0&#x60;, Ory uses the authentication session lifespan (&#x60;ttl.authentication_session&#x60;, 30 days by default). Larger values are reduced to that lifespan. When &#x60;skip&#x60; is true, Ory uses this value only if &#x60;extend_session_lifespan&#x60; is true. | [optional] 
**subject** | **str** | The user ID of the end-user that authenticated. | 

## Example

```python
from ory_client.models.accept_o_auth2_login_request import AcceptOAuth2LoginRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AcceptOAuth2LoginRequest from a JSON string
accept_o_auth2_login_request_instance = AcceptOAuth2LoginRequest.from_json(json)
# print the JSON string representation of the object
print(AcceptOAuth2LoginRequest.to_json())

# convert the object into a dict
accept_o_auth2_login_request_dict = accept_o_auth2_login_request_instance.to_dict()
# create an instance of AcceptOAuth2LoginRequest from a dict
accept_o_auth2_login_request_from_dict = AcceptOAuth2LoginRequest.from_dict(accept_o_auth2_login_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


