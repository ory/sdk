# OidcConfiguration

Includes links to several endpoints (for example `/oauth2/token`) and exposes information on supported signature algorithms among others.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**authorization_endpoint** | **str** | OAuth 2.0 Authorization Endpoint URL | 
**backchannel_logout_session_supported** | **bool** | OpenID Connect Back-Channel Logout Session Supported  Boolean value specifying whether the OP can pass a sid (session ID) Claim in the Logout Token to identify the RP session with the OP. If supported, the sid Claim is also included in ID Tokens issued by the OP | [optional] 
**backchannel_logout_supported** | **bool** | OpenID Connect Back-Channel Logout Supported  Boolean value specifying whether the OP supports back-channel logout, with true indicating support. | [optional] 
**claims_parameter_supported** | **bool** | OpenID Connect Claims Parameter Supported  Boolean value specifying whether the OP supports use of the claims parameter, with true indicating support. | [optional] 
**claims_supported** | **List[str]** | OpenID Connect Supported Claims  JSON array containing a list of the Claim Names of the Claims that the OpenID Provider MAY be able to supply values for. Note that for privacy or other reasons, this might not be an exhaustive list. | [optional] 
**client_id_metadata_document_supported** | **bool** | Whether this server resolves a client_id that is the URL of a Client ID Metadata Document, as draft-ietf-oauth-client-id-metadata-document section 6 describes. Absent when it does not. | [optional] 
**code_challenge_methods_supported** | **List[str]** | OAuth 2.0 PKCE Supported Code Challenge Methods  JSON array containing a list of Proof Key for Code Exchange (PKCE) [RFC7636] code challenge methods supported by this authorization server. Ory Hydra supports only &#x60;S256&#x60;. | [optional] 
**credentials_endpoint_draft_00** | **str** | OpenID Connect Verifiable Credentials Endpoint  Contains the URL of the Verifiable Credentials Endpoint. | [optional] 
**credentials_supported_draft_00** | [**List[CredentialSupportedDraft00]**](CredentialSupportedDraft00.md) | OpenID Connect Verifiable Credentials Supported  JSON array containing a list of the Verifiable Credentials supported by this authorization server. | [optional] 
**device_authorization_endpoint** | **str** | OAuth 2.0 Device Authorization Endpoint URL | 
**dpop_signing_alg_values_supported** | **List[str]** | DPoP Signing Algorithms Supported  JSON array containing a list of the JWS algorithms supported for DPoP proof JWTs (RFC 9449 Section 5.1). Present only when DPoP is enabled. | [optional] 
**end_session_endpoint** | **str** | OpenID Connect End-Session Endpoint  URL at the OP to which an RP can perform a redirect to request that the End-User be logged out at the OP. | [optional] 
**frontchannel_logout_session_supported** | **bool** | OpenID Connect Front-Channel Logout Session Supported  Boolean value specifying whether the OP can pass iss (issuer) and sid (session ID) query parameters to identify the RP session with the OP when the frontchannel_logout_uri is used. If supported, the sid Claim is also included in ID Tokens issued by the OP. | [optional] 
**frontchannel_logout_supported** | **bool** | OpenID Connect Front-Channel Logout Supported  Boolean value specifying whether the OP supports HTTP-based logout, with true indicating support. | [optional] 
**grant_types_supported** | **List[str]** | OAuth 2.0 Supported Grant Types  JSON array containing a list of the OAuth 2.0 Grant Type values that this OP supports. It lists the grant types that new clients can register, and never lists &#x60;password&#x60;, even where the resource owner password credentials grant is available. | [optional] 
**id_token_signed_response_alg** | **List[str]** | OpenID Connect Default ID Token Signing Algorithms  Algorithm used to sign OpenID Connect ID Tokens. This field is not part of OpenID Connect Discovery. | 
**id_token_signing_alg_values_supported** | **List[str]** | OpenID Connect Supported ID Token Signing Algorithms  JSON array containing a list of the JWS signing algorithms (alg values) supported by the OP for the ID Token to encode the Claims in a JWT. | 
**issuer** | **str** | OpenID Connect Issuer URL  A URL using the https scheme with no query or fragment component that the OP asserts as its Issuer Identifier. If issuer discovery is supported, this value MUST be identical to the issuer value returned by WebFinger. This also MUST be identical to the iss Claim value in ID Tokens issued from this issuer. | 
**jwks_uri** | **str** | OpenID Connect Well-Known JSON Web Keys URL  URL of the OP&#39;s JSON Web Key Set [JWK] document. This contains the signing key(s) the RP uses to validate signatures from the OP. The JWK Set MAY also contain the Server&#39;s encryption key(s), which are used by RPs to encrypt requests to the Server. When both signing and encryption keys are made available, a use (Key Use) parameter value is REQUIRED for all keys in the referenced JWK Set to indicate each key&#39;s intended usage. Although some algorithms allow the same key to be used for both signatures and encryption, doing so is NOT RECOMMENDED, as it is less secure. The JWK x5c parameter MAY be used to provide X.509 representations of keys provided. When used, the bare key values MUST still be present and MUST match those in the certificate. | 
**registration_endpoint** | **str** | OpenID Connect Dynamic Client Registration Endpoint URL  URL of the OpenID Connect Dynamic Client Registration endpoint. Present only if a client registration URL is configured. | [optional] 
**request_object_signing_alg_values_supported** | **List[str]** | OpenID Connect Supported Request Object Signing Algorithms  JSON array containing a list of the JWS signing algorithms (alg values) supported by the OP for Request Objects, which are described in Section 6.1 of OpenID Connect Core 1.0 [OpenID.Core]. These algorithms are used both when the Request Object is passed by value (using the request parameter) and when it is passed by reference (using the request_uri parameter). | [optional] 
**request_parameter_supported** | **bool** | OpenID Connect Request Parameter Supported  Boolean value specifying whether the OP supports use of the request parameter, with true indicating support. | [optional] 
**request_uri_parameter_supported** | **bool** | OpenID Connect Request URI Parameter Supported  Boolean value specifying whether the OP supports use of the request_uri parameter, with true indicating support. | [optional] 
**require_request_uri_registration** | **bool** | OpenID Connect Requires Request URI Registration  Boolean value specifying whether the OP requires any request_uri values used to be pre-registered using the request_uris registration parameter. | [optional] 
**response_modes_supported** | **List[str]** | OAuth 2.0 Supported Response Modes  JSON array containing a list of the OAuth 2.0 response_mode values that this OP supports. | [optional] 
**response_types_supported** | **List[str]** | OAuth 2.0 Supported Response Types  JSON array containing a list of the OAuth 2.0 response_type values that this OP supports. It lists only &#x60;code&#x60; when the implicit grant is disabled. | 
**revocation_endpoint** | **str** | OAuth 2.0 Token Revocation URL  URL of the authorization server&#39;s OAuth 2.0 revocation endpoint. | [optional] 
**revocation_endpoint_auth_methods_supported** | **List[str]** | OAuth 2.0 Revocation Endpoint Authentication Methods  JSON array containing a list of client authentication methods supported by the revocation endpoint. | [optional] 
**revocation_endpoint_auth_signing_alg_values_supported** | **List[str]** | OAuth 2.0 Revocation Endpoint Authentication Signing Algorithms  JSON array containing a list of the JWS signing algorithms (alg values) supported by the revocation endpoint for the signature on the JWT used to authenticate the client with the private_key_jwt method. | [optional] 
**scopes_supported** | **List[str]** | OAuth 2.0 Supported Scope Values  JSON array containing a list of the OAuth 2.0 [RFC6749] scope values that this server supports. The server MUST support the openid scope value. Servers MAY choose not to advertise some supported scope values even when this parameter is used. | [optional] 
**subject_types_supported** | **List[str]** | OpenID Connect Supported Subject Types  JSON array containing a list of the Subject Identifier types that this OP supports. Valid types include pairwise and public. | 
**token_endpoint** | **str** | OAuth 2.0 Token Endpoint URL | 
**token_endpoint_auth_methods_supported** | **List[str]** | OAuth 2.0 Supported Client Authentication Methods  JSON array containing a list of Client Authentication methods supported by this Token Endpoint, as described in Section 9 of OpenID Connect Core 1.0. | [optional] 
**token_endpoint_auth_signing_alg_values_supported** | **List[str]** | OAuth 2.0 Token Endpoint Authentication Signing Algorithms  JSON array containing a list of the JWS signing algorithms (alg values) supported by the token endpoint for the signature on the JWT used to authenticate the client with the private_key_jwt method. | [optional] 
**userinfo_endpoint** | **str** | OpenID Connect Userinfo URL  URL of the OP&#39;s UserInfo Endpoint. | [optional] 
**userinfo_signed_response_alg** | **List[str]** | OpenID Connect Userinfo Signing Algorithm  Algorithm used to sign OpenID Connect Userinfo Responses. This field is not part of OpenID Connect Discovery. | 
**userinfo_signing_alg_values_supported** | **List[str]** | OpenID Connect Supported Userinfo Signing Algorithm  JSON array containing a list of the JWS [JWS] signing algorithms (alg values) [JWA] supported by the UserInfo Endpoint to encode the Claims in a JWT [JWT]. | [optional] 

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


