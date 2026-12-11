# OAuth2ConsentRequestOpenIDConnectContext


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**acr_values** | **List[str]** | The Authentication Context Class Reference values requested in the OAuth 2.0 authorization request. OpenID Connect defines this parameter to express which level of authentication, such as two-factor authentication, is required.  OpenID Connect defines it as follows: &gt; Requested Authentication Context Class Reference values. Space-separated string that specifies the acr values that the Authorization Server is being requested to use for processing this Authentication Request, with the values appearing in order of preference. The Authentication Context Class satisfied by the authentication performed is returned as the acr Claim Value, as specified in OpenID Connect Core 1.0, Section 2. The acr Claim is requested as a Voluntary Claim by this parameter. | [optional] 
**display** | **str** | Specifies how the Authorization Server displays the authentication and consent user interface pages to the End-User. The defined values are: - page: The Authorization Server SHOULD display the authentication and consent UI consistent with a full User Agent page view. If the display parameter is not specified, this is the default display mode. - popup: The Authorization Server SHOULD display the authentication and consent UI consistent with a popup User Agent window. The popup User Agent window should be of an appropriate size for a login-focused dialog and should not obscure the entire window that it is popping up over. - touch: The Authorization Server SHOULD display the authentication and consent UI consistent with a device that leverages a touch interface. - wap: The Authorization Server SHOULD display the authentication and consent UI consistent with a \&quot;feature phone\&quot; type display.  The Authorization Server MAY also attempt to detect the capabilities of the User Agent and present an appropriate display. | [optional] 
**id_token_hint_claims** | **Dict[str, object]** | The claims of the ID token that the client sent in the &#x60;id_token_hint&#x60; parameter as a hint about the End-User&#39;s current or past authenticated session with the client. | [optional] 
**login_hint** | **str** | A hint about the login identifier the End-User might use to log in, if necessary. This hint can be used by an RP if it first asks the End-User for their e-mail address (or other identifier) and then wants to pass that value as a hint to the discovered authorization service. This value MAY also be a phone number in the format specified for the phone_number Claim. The use of this parameter is optional. | [optional] 
**ui_locales** | **List[str]** | The End-User&#39;s preferred languages and scripts for the user interface, from the space-separated &#x60;ui_locales&#x60; parameter of the authorization request, ordered by preference. Each value is a BCP 47 (RFC 5646) language tag. For instance, the request value \&quot;fr-CA fr en\&quot; represents a preference for French as spoken in Canada, then French (without a region designation), followed by English (without a region designation). An error SHOULD NOT result if some or all of the requested locales are not supported by the OpenID Provider. | [optional] 

## Example

```python
from ory_client.models.o_auth2_consent_request_open_id_connect_context import OAuth2ConsentRequestOpenIDConnectContext

# TODO update the JSON string below
json = "{}"
# create an instance of OAuth2ConsentRequestOpenIDConnectContext from a JSON string
o_auth2_consent_request_open_id_connect_context_instance = OAuth2ConsentRequestOpenIDConnectContext.from_json(json)
# print the JSON string representation of the object
print(OAuth2ConsentRequestOpenIDConnectContext.to_json())

# convert the object into a dict
o_auth2_consent_request_open_id_connect_context_dict = o_auth2_consent_request_open_id_connect_context_instance.to_dict()
# create an instance of OAuth2ConsentRequestOpenIDConnectContext from a dict
o_auth2_consent_request_open_id_connect_context_from_dict = OAuth2ConsentRequestOpenIDConnectContext.from_dict(o_auth2_consent_request_open_id_connect_context_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


