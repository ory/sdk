# OryClient::OidcConfiguration

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **authorization_endpoint** | **String** | The URL of the OAuth 2.0 authorization endpoint. |  |
| **backchannel_logout_session_supported** | **Boolean** | Whether the logout tokens that Ory sends to &#x60;backchannel_logout_uri&#x60; contain a &#x60;sid&#x60; claim that identifies the login session. If &#x60;true&#x60;, ID tokens contain &#x60;sid&#x60; too. | [optional] |
| **backchannel_logout_supported** | **Boolean** | Whether Ory supports back-channel logout. When an end-user logs out, Ory sends a logout token to the &#x60;backchannel_logout_uri&#x60; of each client that the end-user used. | [optional] |
| **claims_parameter_supported** | **Boolean** | Whether the authorization endpoint accepts the &#x60;claims&#x60; parameter. Ory does not support it. | [optional] |
| **claims_supported** | **Array&lt;String&gt;** | The claims that Ory can include in ID tokens and userinfo responses. The list can be incomplete, because the consent app can add other claims. | [optional] |
| **client_id_metadata_document_supported** | **Boolean** | Whether this server resolves a client_id that is the URL of a Client ID Metadata Document, as draft-ietf-oauth-client-id-metadata-document section 6 describes. Absent when it does not. | [optional] |
| **code_challenge_methods_supported** | **Array&lt;String&gt;** | The PKCE code challenge methods that the authorization endpoint accepts. &#x60;plain&#x60; is listed only if it is enabled. | [optional] |
| **credentials_endpoint_draft_00** | **String** | The URL of the verifiable credentials endpoint. | [optional] |
| **credentials_supported_draft_00** | [**Array&lt;CredentialSupportedDraft00&gt;**](CredentialSupportedDraft00.md) | The verifiable credentials that Ory can issue. | [optional] |
| **device_authorization_endpoint** | **String** | The URL of the OAuth 2.0 device authorization endpoint. |  |
| **dpop_signing_alg_values_supported** | **Array&lt;String&gt;** | The algorithms that Ory accepts for the signature of a DPoP proof. Present only when DPoP is enabled. | [optional] |
| **end_session_endpoint** | **String** | The URL that a client redirects the end-user&#39;s browser to in order to log the end-user out. | [optional] |
| **frontchannel_logout_session_supported** | **Boolean** | Whether Ory adds the &#x60;iss&#x60; and &#x60;sid&#x60; query parameters to &#x60;frontchannel_logout_uri&#x60;. If &#x60;true&#x60;, ID tokens contain the &#x60;sid&#x60; claim too. | [optional] |
| **frontchannel_logout_supported** | **Boolean** | Whether Ory supports front-channel logout. When an end-user logs out, Ory loads the &#x60;frontchannel_logout_uri&#x60; of each client that the end-user used in an iframe. | [optional] |
| **grant_types_supported** | **Array&lt;String&gt;** | The grant types that new clients can register. | [optional] |
| **id_token_signed_response_alg** | **Array&lt;String&gt;** | The algorithm that Ory uses to sign ID tokens. Not part of OpenID Connect Discovery. |  |
| **id_token_signing_alg_values_supported** | **Array&lt;String&gt;** | The algorithms that Ory uses to sign ID tokens. |  |
| **issuer** | **String** | The issuer identifier of Ory. It is the &#x60;iss&#x60; claim of the ID tokens that Ory issues. Clients check that it equals the issuer URL that they appended &#x60;/.well-known/openid-configuration&#x60; to. |  |
| **jwks_uri** | **String** | The URL of the JSON Web Key Set with the public keys that verify the signatures of ID tokens and other JWTs that Ory issues. |  |
| **registration_endpoint** | **String** | The URL of the dynamic client registration endpoint. Present only if a client registration URL is configured. | [optional] |
| **request_object_signing_alg_values_supported** | **Array&lt;String&gt;** | The algorithms that Ory accepts for the signature of a request object, passed in the &#x60;request&#x60; or &#x60;request_uri&#x60; parameter. &#x60;none&#x60; allows unsigned request objects. | [optional] |
| **request_parameter_supported** | **Boolean** | Whether the authorization endpoint accepts a request object in the &#x60;request&#x60; parameter. | [optional] |
| **request_uri_parameter_supported** | **Boolean** | Whether the authorization endpoint accepts a request object by reference in the &#x60;request_uri&#x60; parameter. | [optional] |
| **require_request_uri_registration** | **Boolean** | Whether a client must register a &#x60;request_uri&#x60; value in its &#x60;request_uris&#x60; before it can use it. | [optional] |
| **response_modes_supported** | **Array&lt;String&gt;** | The &#x60;response_mode&#x60; values that the authorization endpoint accepts. | [optional] |
| **response_types_supported** | **Array&lt;String&gt;** | The &#x60;response_type&#x60; values that the authorization endpoint accepts. Only &#x60;code&#x60; is listed when the implicit grant is disabled. |  |
| **revocation_endpoint** | **String** | The URL of the OAuth 2.0 token revocation endpoint. | [optional] |
| **revocation_endpoint_auth_methods_supported** | **Array&lt;String&gt;** | The client authentication methods that the revocation endpoint accepts. | [optional] |
| **revocation_endpoint_auth_signing_alg_values_supported** | **Array&lt;String&gt;** | The algorithms that the revocation endpoint accepts for the signature of a &#x60;private_key_jwt&#x60; client assertion. | [optional] |
| **scopes_supported** | **Array&lt;String&gt;** | The scopes that Ory advertises. Clients can also request other scopes that they are registered for. | [optional] |
| **subject_types_supported** | **Array&lt;String&gt;** | The subject identifier types that clients can register. With &#x60;public&#x60;, every client gets the same &#x60;sub&#x60; claim for an end-user. With &#x60;pairwise&#x60;, the &#x60;sub&#x60; claim depends on the client&#39;s sector: its &#x60;sector_identifier_uri&#x60;, or else the host of its redirect URI. Clients in the same sector get the same &#x60;sub&#x60;. |  |
| **token_endpoint** | **String** | The URL of the OAuth 2.0 token endpoint. |  |
| **token_endpoint_auth_methods_supported** | **Array&lt;String&gt;** | The client authentication methods that the token endpoint accepts. | [optional] |
| **token_endpoint_auth_signing_alg_values_supported** | **Array&lt;String&gt;** | The algorithms that the token endpoint accepts for the signature of a &#x60;private_key_jwt&#x60; client assertion. | [optional] |
| **userinfo_endpoint** | **String** | The URL of the userinfo endpoint. | [optional] |
| **userinfo_signed_response_alg** | **Array&lt;String&gt;** | The algorithm that Ory uses to sign userinfo responses for clients that request signed responses. Not part of OpenID Connect Discovery. |  |
| **userinfo_signing_alg_values_supported** | **Array&lt;String&gt;** | The algorithms that Ory can use to sign userinfo responses. &#x60;none&#x60; means an unsigned JSON response. | [optional] |

## Example

```ruby
require 'ory-client'

instance = OryClient::OidcConfiguration.new(
  authorization_endpoint: https://{slug}.projects.oryapis.com/oauth2/auth,
  backchannel_logout_session_supported: true,
  backchannel_logout_supported: true,
  claims_parameter_supported: false,
  claims_supported: [&quot;sub&quot;,&quot;email&quot;,&quot;email_verified&quot;,&quot;name&quot;],
  client_id_metadata_document_supported: true,
  code_challenge_methods_supported: [&quot;S256&quot;],
  credentials_endpoint_draft_00: https://{slug}.projects.oryapis.com/credentials,
  credentials_supported_draft_00: null,
  device_authorization_endpoint: https://{slug}.projects.oryapis.com/oauth2/device/auth,
  dpop_signing_alg_values_supported: [&quot;ES256&quot;,&quot;EdDSA&quot;,&quot;PS256&quot;],
  end_session_endpoint: https://{slug}.projects.oryapis.com/oauth2/sessions/logout,
  frontchannel_logout_session_supported: true,
  frontchannel_logout_supported: true,
  grant_types_supported: [&quot;authorization_code&quot;,&quot;implicit&quot;,&quot;client_credentials&quot;,&quot;refresh_token&quot;,&quot;urn:ietf:params:oauth:grant-type:jwt-bearer&quot;,&quot;urn:ietf:params:oauth:grant-type:device_code&quot;],
  id_token_signed_response_alg: [&quot;RS256&quot;],
  id_token_signing_alg_values_supported: [&quot;RS256&quot;],
  issuer: https://{slug}.projects.oryapis.com,
  jwks_uri: https://{slug}.projects.oryapis.com/.well-known/jwks.json,
  registration_endpoint: https://{slug}.projects.oryapis.com/oauth2/register,
  request_object_signing_alg_values_supported: [&quot;none&quot;,&quot;RS256&quot;,&quot;RS384&quot;,&quot;RS512&quot;,&quot;PS256&quot;,&quot;PS384&quot;,&quot;PS512&quot;,&quot;ES256&quot;,&quot;ES384&quot;,&quot;ES512&quot;,&quot;ML-DSA-44&quot;,&quot;ML-DSA-65&quot;,&quot;ML-DSA-87&quot;],
  request_parameter_supported: true,
  request_uri_parameter_supported: true,
  require_request_uri_registration: true,
  response_modes_supported: [&quot;query&quot;,&quot;fragment&quot;,&quot;form_post&quot;],
  response_types_supported: [&quot;code&quot;,&quot;code id_token&quot;,&quot;code token&quot;,&quot;id_token&quot;,&quot;token id_token&quot;,&quot;token&quot;,&quot;token id_token code&quot;],
  revocation_endpoint: https://{slug}.projects.oryapis.com/oauth2/revoke,
  revocation_endpoint_auth_methods_supported: [&quot;client_secret_post&quot;,&quot;client_secret_basic&quot;,&quot;private_key_jwt&quot;,&quot;none&quot;],
  revocation_endpoint_auth_signing_alg_values_supported: [&quot;RS256&quot;,&quot;RS384&quot;,&quot;RS512&quot;,&quot;PS256&quot;,&quot;PS384&quot;,&quot;PS512&quot;,&quot;ES256&quot;,&quot;ES384&quot;,&quot;ES512&quot;,&quot;ML-DSA-44&quot;,&quot;ML-DSA-65&quot;,&quot;ML-DSA-87&quot;],
  scopes_supported: [&quot;offline_access&quot;,&quot;offline&quot;,&quot;openid&quot;,&quot;email&quot;,&quot;profile&quot;],
  subject_types_supported: [&quot;public&quot;,&quot;pairwise&quot;],
  token_endpoint: https://{slug}.projects.oryapis.com/oauth2/token,
  token_endpoint_auth_methods_supported: [&quot;client_secret_post&quot;,&quot;client_secret_basic&quot;,&quot;private_key_jwt&quot;,&quot;none&quot;],
  token_endpoint_auth_signing_alg_values_supported: [&quot;RS256&quot;,&quot;RS384&quot;,&quot;RS512&quot;,&quot;PS256&quot;,&quot;PS384&quot;,&quot;PS512&quot;,&quot;ES256&quot;,&quot;ES384&quot;,&quot;ES512&quot;,&quot;ML-DSA-44&quot;,&quot;ML-DSA-65&quot;,&quot;ML-DSA-87&quot;],
  userinfo_endpoint: https://{slug}.projects.oryapis.com/userinfo,
  userinfo_signed_response_alg: [&quot;RS256&quot;],
  userinfo_signing_alg_values_supported: [&quot;none&quot;,&quot;RS256&quot;]
)
```

