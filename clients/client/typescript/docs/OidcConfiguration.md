# OidcConfiguration

Includes links to several endpoints (for example `/oauth2/token`) and exposes information on supported signature algorithms among others.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**authorization_endpoint** | **string** | The URL of the OAuth 2.0 authorization endpoint. | [default to undefined]
**backchannel_logout_session_supported** | **boolean** | Whether the logout tokens that Ory sends to &#x60;backchannel_logout_uri&#x60; contain a &#x60;sid&#x60; claim that identifies the login session. If &#x60;true&#x60;, ID tokens contain &#x60;sid&#x60; too. | [optional] [default to undefined]
**backchannel_logout_supported** | **boolean** | Whether Ory supports back-channel logout. When an end-user logs out, Ory sends a logout token to the &#x60;backchannel_logout_uri&#x60; of each client that the end-user used. | [optional] [default to undefined]
**claims_parameter_supported** | **boolean** | Whether the authorization endpoint accepts the &#x60;claims&#x60; parameter. Ory does not support it. | [optional] [default to undefined]
**claims_supported** | **Array&lt;string&gt;** | The claims that Ory can include in ID tokens and userinfo responses. The list can be incomplete, because the consent app can add other claims. | [optional] [default to undefined]
**client_id_metadata_document_supported** | **boolean** | Whether this server resolves a client_id that is the URL of a Client ID Metadata Document, as draft-ietf-oauth-client-id-metadata-document section 6 describes. Absent when it does not. | [optional] [default to undefined]
**code_challenge_methods_supported** | **Array&lt;string&gt;** | The PKCE code challenge methods that the authorization endpoint accepts. &#x60;plain&#x60; is listed only if it is enabled. | [optional] [default to undefined]
**credentials_endpoint_draft_00** | **string** | The URL of the verifiable credentials endpoint. | [optional] [default to undefined]
**credentials_supported_draft_00** | [**Array&lt;CredentialSupportedDraft00&gt;**](CredentialSupportedDraft00.md) | The verifiable credentials that Ory can issue. | [optional] [default to undefined]
**device_authorization_endpoint** | **string** | The URL of the OAuth 2.0 device authorization endpoint. | [default to undefined]
**dpop_signing_alg_values_supported** | **Array&lt;string&gt;** | The algorithms that Ory accepts for the signature of a DPoP proof. Present only when DPoP is enabled. | [optional] [default to undefined]
**end_session_endpoint** | **string** | The URL that a client redirects the end-user\&#39;s browser to in order to log the end-user out. | [optional] [default to undefined]
**frontchannel_logout_session_supported** | **boolean** | Whether Ory adds the &#x60;iss&#x60; and &#x60;sid&#x60; query parameters to &#x60;frontchannel_logout_uri&#x60;. If &#x60;true&#x60;, ID tokens contain the &#x60;sid&#x60; claim too. | [optional] [default to undefined]
**frontchannel_logout_supported** | **boolean** | Whether Ory supports front-channel logout. When an end-user logs out, Ory loads the &#x60;frontchannel_logout_uri&#x60; of each client that the end-user used in an iframe. | [optional] [default to undefined]
**grant_types_supported** | **Array&lt;string&gt;** | The grant types that new clients can register. | [optional] [default to undefined]
**id_token_signed_response_alg** | **Array&lt;string&gt;** | The algorithm that Ory uses to sign ID tokens. Not part of OpenID Connect Discovery. | [default to undefined]
**id_token_signing_alg_values_supported** | **Array&lt;string&gt;** | The algorithms that Ory uses to sign ID tokens. | [default to undefined]
**issuer** | **string** | The issuer identifier of Ory. It is the &#x60;iss&#x60; claim of the ID tokens that Ory issues. Clients check that it equals the issuer URL that they appended &#x60;/.well-known/openid-configuration&#x60; to. | [default to undefined]
**jwks_uri** | **string** | The URL of the JSON Web Key Set with the public keys that verify the signatures of ID tokens and other JWTs that Ory issues. | [default to undefined]
**registration_endpoint** | **string** | The URL of the dynamic client registration endpoint. Present only if a client registration URL is configured. | [optional] [default to undefined]
**request_object_signing_alg_values_supported** | **Array&lt;string&gt;** | The algorithms that Ory accepts for the signature of a request object, passed in the &#x60;request&#x60; or &#x60;request_uri&#x60; parameter. &#x60;none&#x60; allows unsigned request objects. | [optional] [default to undefined]
**request_parameter_supported** | **boolean** | Whether the authorization endpoint accepts a request object in the &#x60;request&#x60; parameter. | [optional] [default to undefined]
**request_uri_parameter_supported** | **boolean** | Whether the authorization endpoint accepts a request object by reference in the &#x60;request_uri&#x60; parameter. | [optional] [default to undefined]
**require_request_uri_registration** | **boolean** | Whether a client must register a &#x60;request_uri&#x60; value in its &#x60;request_uris&#x60; before it can use it. | [optional] [default to undefined]
**response_modes_supported** | **Array&lt;string&gt;** | The &#x60;response_mode&#x60; values that the authorization endpoint accepts. | [optional] [default to undefined]
**response_types_supported** | **Array&lt;string&gt;** | The &#x60;response_type&#x60; values that the authorization endpoint accepts. Only &#x60;code&#x60; is listed when the implicit grant is disabled. | [default to undefined]
**revocation_endpoint** | **string** | The URL of the OAuth 2.0 token revocation endpoint. | [optional] [default to undefined]
**revocation_endpoint_auth_methods_supported** | **Array&lt;string&gt;** | The client authentication methods that the revocation endpoint accepts. | [optional] [default to undefined]
**revocation_endpoint_auth_signing_alg_values_supported** | **Array&lt;string&gt;** | The algorithms that the revocation endpoint accepts for the signature of a &#x60;private_key_jwt&#x60; client assertion. | [optional] [default to undefined]
**scopes_supported** | **Array&lt;string&gt;** | The scopes that Ory advertises. Clients can also request other scopes that they are registered for. | [optional] [default to undefined]
**subject_types_supported** | **Array&lt;string&gt;** | The subject identifier types that clients can register. With &#x60;public&#x60;, every client gets the same &#x60;sub&#x60; claim for an end-user. With &#x60;pairwise&#x60;, the &#x60;sub&#x60; claim depends on the client\&#39;s sector: its &#x60;sector_identifier_uri&#x60;, or else the host of its redirect URI. Clients in the same sector get the same &#x60;sub&#x60;. | [default to undefined]
**token_endpoint** | **string** | The URL of the OAuth 2.0 token endpoint. | [default to undefined]
**token_endpoint_auth_methods_supported** | **Array&lt;string&gt;** | The client authentication methods that the token endpoint accepts. | [optional] [default to undefined]
**token_endpoint_auth_signing_alg_values_supported** | **Array&lt;string&gt;** | The algorithms that the token endpoint accepts for the signature of a &#x60;private_key_jwt&#x60; client assertion. | [optional] [default to undefined]
**userinfo_endpoint** | **string** | The URL of the userinfo endpoint. | [optional] [default to undefined]
**userinfo_signed_response_alg** | **Array&lt;string&gt;** | The algorithm that Ory uses to sign userinfo responses for clients that request signed responses. Not part of OpenID Connect Discovery. | [default to undefined]
**userinfo_signing_alg_values_supported** | **Array&lt;string&gt;** | The algorithms that Ory can use to sign userinfo responses. &#x60;none&#x60; means an unsigned JSON response. | [optional] [default to undefined]

## Example

```typescript
import { OidcConfiguration } from '@ory/client';

const instance: OidcConfiguration = {
    authorization_endpoint,
    backchannel_logout_session_supported,
    backchannel_logout_supported,
    claims_parameter_supported,
    claims_supported,
    client_id_metadata_document_supported,
    code_challenge_methods_supported,
    credentials_endpoint_draft_00,
    credentials_supported_draft_00,
    device_authorization_endpoint,
    dpop_signing_alg_values_supported,
    end_session_endpoint,
    frontchannel_logout_session_supported,
    frontchannel_logout_supported,
    grant_types_supported,
    id_token_signed_response_alg,
    id_token_signing_alg_values_supported,
    issuer,
    jwks_uri,
    registration_endpoint,
    request_object_signing_alg_values_supported,
    request_parameter_supported,
    request_uri_parameter_supported,
    require_request_uri_registration,
    response_modes_supported,
    response_types_supported,
    revocation_endpoint,
    revocation_endpoint_auth_methods_supported,
    revocation_endpoint_auth_signing_alg_values_supported,
    scopes_supported,
    subject_types_supported,
    token_endpoint,
    token_endpoint_auth_methods_supported,
    token_endpoint_auth_signing_alg_values_supported,
    userinfo_endpoint,
    userinfo_signed_response_alg,
    userinfo_signing_alg_values_supported,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
