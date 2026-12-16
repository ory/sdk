# OidcConfiguration

Includes links to several endpoints (for example `/oauth2/token`) and exposes information on supported signature algorithms among others.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**authorization_endpoint** | **str** | The URL of the OAuth 2.0 authorization endpoint. | 
**backchannel_logout_session_supported** | **bool** | Whether the logout tokens that Ory sends to &#x60;backchannel_logout_uri&#x60; contain a &#x60;sid&#x60; claim that identifies the login session. If &#x60;true&#x60;, ID tokens contain &#x60;sid&#x60; too. | [optional] 
**backchannel_logout_supported** | **bool** | Whether Ory supports back-channel logout. When an end-user logs out, Ory sends a logout token to the &#x60;backchannel_logout_uri&#x60; of each client that the end-user used. | [optional] 
**claims_parameter_supported** | **bool** | Whether the authorization endpoint accepts the &#x60;claims&#x60; parameter. Ory does not support it. | [optional] 
**claims_supported** | **List[str]** | The claims that Ory can include in ID tokens and userinfo responses. The list can be incomplete, because the consent app can add other claims. | [optional] 
**client_id_metadata_document_supported** | **bool** | Whether this server resolves a client_id that is the URL of a Client ID Metadata Document, as draft-ietf-oauth-client-id-metadata-document section 6 describes. Absent when it does not. | [optional] 
**code_challenge_methods_supported** | **List[str]** | The PKCE code challenge methods that the authorization endpoint accepts. &#x60;plain&#x60; is listed only if it is enabled. | [optional] 
**credentials_endpoint_draft_00** | **str** | The URL of the verifiable credentials endpoint. | [optional] 
**credentials_supported_draft_00** | [**List[CredentialSupportedDraft00]**](CredentialSupportedDraft00.md) | The verifiable credentials that Ory can issue. | [optional] 
**device_authorization_endpoint** | **str** | The URL of the OAuth 2.0 device authorization endpoint. | 
**dpop_signing_alg_values_supported** | **List[str]** | The algorithms that Ory accepts for the signature of a DPoP proof. Present only when DPoP is enabled. | [optional] 
**end_session_endpoint** | **str** | The URL that a client redirects the end-user&#39;s browser to in order to log the end-user out. | [optional] 
**frontchannel_logout_session_supported** | **bool** | Whether Ory adds the &#x60;iss&#x60; and &#x60;sid&#x60; query parameters to &#x60;frontchannel_logout_uri&#x60;. If &#x60;true&#x60;, ID tokens contain the &#x60;sid&#x60; claim too. | [optional] 
**frontchannel_logout_supported** | **bool** | Whether Ory supports front-channel logout. When an end-user logs out, Ory loads the &#x60;frontchannel_logout_uri&#x60; of each client that the end-user used in an iframe. | [optional] 
**grant_types_supported** | **List[str]** | The grant types that new clients can register. | [optional] 
**id_token_signed_response_alg** | **List[str]** | The algorithm that Ory uses to sign ID tokens. Not part of OpenID Connect Discovery. | 
**id_token_signing_alg_values_supported** | **List[str]** | The algorithms that Ory uses to sign ID tokens. | 
**issuer** | **str** | The issuer identifier of Ory. It is the &#x60;iss&#x60; claim of the ID tokens that Ory issues. Clients check that it equals the issuer URL that they appended &#x60;/.well-known/openid-configuration&#x60; to. | 
**jwks_uri** | **str** | The URL of the JSON Web Key Set with the public keys that verify the signatures of ID tokens and other JWTs that Ory issues. | 
**registration_endpoint** | **str** | The URL of the dynamic client registration endpoint. Present only if a client registration URL is configured. | [optional] 
**request_object_signing_alg_values_supported** | **List[str]** | The algorithms that Ory accepts for the signature of a request object, passed in the &#x60;request&#x60; or &#x60;request_uri&#x60; parameter. &#x60;none&#x60; allows unsigned request objects. | [optional] 
**request_parameter_supported** | **bool** | Whether the authorization endpoint accepts a request object in the &#x60;request&#x60; parameter. | [optional] 
**request_uri_parameter_supported** | **bool** | Whether the authorization endpoint accepts a request object by reference in the &#x60;request_uri&#x60; parameter. | [optional] 
**require_request_uri_registration** | **bool** | Whether a client must register a &#x60;request_uri&#x60; value in its &#x60;request_uris&#x60; before it can use it. | [optional] 
**response_modes_supported** | **List[str]** | The &#x60;response_mode&#x60; values that the authorization endpoint accepts. | [optional] 
**response_types_supported** | **List[str]** | The &#x60;response_type&#x60; values that the authorization endpoint accepts. Only &#x60;code&#x60; is listed when the implicit grant is disabled. | 
**revocation_endpoint** | **str** | The URL of the OAuth 2.0 token revocation endpoint. | [optional] 
**revocation_endpoint_auth_methods_supported** | **List[str]** | The client authentication methods that the revocation endpoint accepts. | [optional] 
**revocation_endpoint_auth_signing_alg_values_supported** | **List[str]** | The algorithms that the revocation endpoint accepts for the signature of a &#x60;private_key_jwt&#x60; client assertion. | [optional] 
**scopes_supported** | **List[str]** | The scopes that Ory advertises. Clients can also request other scopes that they are registered for. | [optional] 
**subject_types_supported** | **List[str]** | The subject identifier types that clients can register. With &#x60;public&#x60;, every client gets the same &#x60;sub&#x60; claim for an end-user. With &#x60;pairwise&#x60;, the &#x60;sub&#x60; claim depends on the client&#39;s sector: its &#x60;sector_identifier_uri&#x60;, or else the host of its redirect URI. Clients in the same sector get the same &#x60;sub&#x60;. | 
**token_endpoint** | **str** | The URL of the OAuth 2.0 token endpoint. | 
**token_endpoint_auth_methods_supported** | **List[str]** | The client authentication methods that the token endpoint accepts. | [optional] 
**token_endpoint_auth_signing_alg_values_supported** | **List[str]** | The algorithms that the token endpoint accepts for the signature of a &#x60;private_key_jwt&#x60; client assertion. | [optional] 
**userinfo_endpoint** | **str** | The URL of the userinfo endpoint. | [optional] 
**userinfo_signed_response_alg** | **List[str]** | The algorithm that Ory uses to sign userinfo responses for clients that request signed responses. Not part of OpenID Connect Discovery. | 
**userinfo_signing_alg_values_supported** | **List[str]** | The algorithms that Ory can use to sign userinfo responses. &#x60;none&#x60; means an unsigned JSON response. | [optional] 

## Example

```python
from ory_client.models.oidc_configuration import OidcConfiguration

# TODO update the JSON string below
json = "{}"
# create an instance of OidcConfiguration from a JSON string
oidc_configuration_instance = OidcConfiguration.from_json(json)
# print the JSON string representation of the object
print(OidcConfiguration.to_json())

# convert the object into a dict
oidc_configuration_dict = oidc_configuration_instance.to_dict()
# create an instance of OidcConfiguration from a dict
oidc_configuration_from_dict = OidcConfiguration.from_dict(oidc_configuration_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


