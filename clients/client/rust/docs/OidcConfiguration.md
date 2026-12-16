# OidcConfiguration

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**authorization_endpoint** | **String** | The URL of the OAuth 2.0 authorization endpoint. | 
**backchannel_logout_session_supported** | Option<**bool**> | Whether the logout tokens that Ory sends to `backchannel_logout_uri` contain a `sid` claim that identifies the login session. If `true`, ID tokens contain `sid` too. | [optional]
**backchannel_logout_supported** | Option<**bool**> | Whether Ory supports back-channel logout. When an end-user logs out, Ory sends a logout token to the `backchannel_logout_uri` of each client that the end-user used. | [optional]
**claims_parameter_supported** | Option<**bool**> | Whether the authorization endpoint accepts the `claims` parameter. Ory does not support it. | [optional]
**claims_supported** | Option<**Vec<String>**> | The claims that Ory can include in ID tokens and userinfo responses. The list can be incomplete, because the consent app can add other claims. | [optional]
**client_id_metadata_document_supported** | Option<**bool**> | Whether this server resolves a client_id that is the URL of a Client ID Metadata Document, as draft-ietf-oauth-client-id-metadata-document section 6 describes. Absent when it does not. | [optional]
**code_challenge_methods_supported** | Option<**Vec<String>**> | The PKCE code challenge methods that the authorization endpoint accepts. `plain` is listed only if it is enabled. | [optional]
**credentials_endpoint_draft_00** | Option<**String**> | The URL of the verifiable credentials endpoint. | [optional]
**credentials_supported_draft_00** | Option<[**Vec<models::CredentialSupportedDraft00>**](credentialSupportedDraft00.md)> | The verifiable credentials that Ory can issue. | [optional]
**device_authorization_endpoint** | **String** | The URL of the OAuth 2.0 device authorization endpoint. | 
**dpop_signing_alg_values_supported** | Option<**Vec<String>**> | The algorithms that Ory accepts for the signature of a DPoP proof. Present only when DPoP is enabled. | [optional]
**end_session_endpoint** | Option<**String**> | The URL that a client redirects the end-user's browser to in order to log the end-user out. | [optional]
**frontchannel_logout_session_supported** | Option<**bool**> | Whether Ory adds the `iss` and `sid` query parameters to `frontchannel_logout_uri`. If `true`, ID tokens contain the `sid` claim too. | [optional]
**frontchannel_logout_supported** | Option<**bool**> | Whether Ory supports front-channel logout. When an end-user logs out, Ory loads the `frontchannel_logout_uri` of each client that the end-user used in an iframe. | [optional]
**grant_types_supported** | Option<**Vec<String>**> | The grant types that new clients can register. | [optional]
**id_token_signed_response_alg** | **Vec<String>** | The algorithm that Ory uses to sign ID tokens. Not part of OpenID Connect Discovery. | 
**id_token_signing_alg_values_supported** | **Vec<String>** | The algorithms that Ory uses to sign ID tokens. | 
**issuer** | **String** | The issuer identifier of Ory. It is the `iss` claim of the ID tokens that Ory issues. Clients check that it equals the issuer URL that they appended `/.well-known/openid-configuration` to. | 
**jwks_uri** | **String** | The URL of the JSON Web Key Set with the public keys that verify the signatures of ID tokens and other JWTs that Ory issues. | 
**registration_endpoint** | Option<**String**> | The URL of the dynamic client registration endpoint. Present only if a client registration URL is configured. | [optional]
**request_object_signing_alg_values_supported** | Option<**Vec<String>**> | The algorithms that Ory accepts for the signature of a request object, passed in the `request` or `request_uri` parameter. `none` allows unsigned request objects. | [optional]
**request_parameter_supported** | Option<**bool**> | Whether the authorization endpoint accepts a request object in the `request` parameter. | [optional]
**request_uri_parameter_supported** | Option<**bool**> | Whether the authorization endpoint accepts a request object by reference in the `request_uri` parameter. | [optional]
**require_request_uri_registration** | Option<**bool**> | Whether a client must register a `request_uri` value in its `request_uris` before it can use it. | [optional]
**response_modes_supported** | Option<**Vec<String>**> | The `response_mode` values that the authorization endpoint accepts. | [optional]
**response_types_supported** | **Vec<String>** | The `response_type` values that the authorization endpoint accepts. Only `code` is listed when the implicit grant is disabled. | 
**revocation_endpoint** | Option<**String**> | The URL of the OAuth 2.0 token revocation endpoint. | [optional]
**revocation_endpoint_auth_methods_supported** | Option<**Vec<String>**> | The client authentication methods that the revocation endpoint accepts. | [optional]
**revocation_endpoint_auth_signing_alg_values_supported** | Option<**Vec<String>**> | The algorithms that the revocation endpoint accepts for the signature of a `private_key_jwt` client assertion. | [optional]
**scopes_supported** | Option<**Vec<String>**> | The scopes that Ory advertises. Clients can also request other scopes that they are registered for. | [optional]
**subject_types_supported** | **Vec<String>** | The subject identifier types that clients can register. With `public`, every client gets the same `sub` claim for an end-user. With `pairwise`, the `sub` claim depends on the client's sector: its `sector_identifier_uri`, or else the host of its redirect URI. Clients in the same sector get the same `sub`. | 
**token_endpoint** | **String** | The URL of the OAuth 2.0 token endpoint. | 
**token_endpoint_auth_methods_supported** | Option<**Vec<String>**> | The client authentication methods that the token endpoint accepts. | [optional]
**token_endpoint_auth_signing_alg_values_supported** | Option<**Vec<String>**> | The algorithms that the token endpoint accepts for the signature of a `private_key_jwt` client assertion. | [optional]
**userinfo_endpoint** | Option<**String**> | The URL of the userinfo endpoint. | [optional]
**userinfo_signed_response_alg** | **Vec<String>** | The algorithm that Ory uses to sign userinfo responses for clients that request signed responses. Not part of OpenID Connect Discovery. | 
**userinfo_signing_alg_values_supported** | Option<**Vec<String>**> | The algorithms that Ory can use to sign userinfo responses. `none` means an unsigned JSON response. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


