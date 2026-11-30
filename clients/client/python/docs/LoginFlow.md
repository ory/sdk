# LoginFlow

This object represents a login flow. A login flow is initiated at the \"Initiate Login API / Browser Flow\" endpoint by a client.  Once a login flow is completed successfully, a session cookie or session token will be issued.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**active** | **str** | The active login method  If set contains the login method used. If the flow is new, it is unset. password CredentialsTypePassword oidc CredentialsTypeOIDC totp CredentialsTypeTOTP lookup_secret CredentialsTypeLookup webauthn CredentialsTypeWebAuthn code CredentialsTypeCodeAuth passkey CredentialsTypePasskey profile CredentialsTypeProfile saml CredentialsTypeSAML deviceauthn CredentialsTypeDeviceAuthn identifier_first CredentialsTypeIdentifierFirst link_recovery CredentialsTypeRecoveryLink is a special credential type linked to the link strategy (recovery flow).  It is not used within the credentials object itself. code_recovery CredentialsTypeRecoveryCode | [optional] 
**created_at** | **datetime** | CreatedAt is a helper struct field for gobuffalo.pop. | [optional] 
**expires_at** | **datetime** | ExpiresAt is the time (UTC) when the flow expires. If the user still wishes to log in, a new flow has to be initiated. | 
**id** | **str** | ID represents the flow&#39;s unique ID. When performing the login flow, this represents the id in the login UI&#39;s query parameter: http://&lt;selfservice.flows.login.ui_url&gt;/?flow&#x3D;&lt;flow_id&gt; | 
**id_token_nonce** | **str** | IDTokenNonce is the nonce to request an ID token with when the ID token is obtained outside of this flow, for example from the Google or Apple SDK of a native app, and submitted as &#x60;id_token&#x60;. Pass it to the provider unchanged. It is set when a configured social sign-in provider accepts ID tokens. | [optional] 
**identity_schema** | **str** | IdentitySchema optionally holds the ID of the identity schema that is used for this flow. This value can be set by the user when creating the flow and should be retained when the flow is saved or converted to another flow. | [optional] 
**issued_at** | **datetime** | IssuedAt is the time (UTC) when the flow started. | 
**oauth2_login_challenge** | **str** | Ory OAuth 2.0 Login Challenge.  This value is set using the &#x60;login_challenge&#x60; query parameter of the registration and login endpoints. If set will cooperate with Ory OAuth2 and OpenID to act as an OAuth2 server / OpenID Provider. | [optional] 
**oauth2_login_request** | [**OAuth2LoginRequest**](OAuth2LoginRequest.md) |  | [optional] 
**organization_id** | **str** |  | [optional] 
**refresh** | **bool** | Refresh stores whether this login flow should enforce re-authentication. | [optional] 
**request_url** | **str** | RequestURL is the initial URL that was requested from Ory Kratos. It can be used to forward information contained in the URL&#39;s path or query for example. | 
**requested_aal** | [**AuthenticatorAssuranceLevel**](AuthenticatorAssuranceLevel.md) |  | [optional] 
**return_to** | **str** | ReturnTo contains the requested return_to URL. | [optional] 
**session_token_exchange_code** | **str** | SessionTokenExchangeCode holds the secret code that the client can use to retrieve a session token after the login flow has been completed. This is only set if the client has requested a session token exchange code, and if the flow is of type \&quot;api\&quot;, and only on creating the login flow. | [optional] 
**state** | [**LoginFlowState**](LoginFlowState.md) |  | 
**test_context** | [**LoginFlowTestContext**](LoginFlowTestContext.md) |  | [optional] 
**transient_payload** | **object** | TransientPayload is used to pass data from the login to hooks and email templates | [optional] 
**type** | **str** | The flow type can either be &#x60;api&#x60; or &#x60;browser&#x60;. | 
**ui** | [**UiContainer**](UiContainer.md) |  | 
**updated_at** | **datetime** | UpdatedAt is a helper struct field for gobuffalo.pop. | [optional] 

## Example

```python
from ory_client.models.login_flow import LoginFlow

# TODO update the JSON string below
json = "{}"
# create an instance of LoginFlow from a JSON string
login_flow_instance = LoginFlow.from_json(json)
# print the JSON string representation of the object
print(LoginFlow.to_json())

# convert the object into a dict
login_flow_dict = login_flow_instance.to_dict()
# create an instance of LoginFlow from a dict
login_flow_from_dict = LoginFlow.from_dict(login_flow_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


