# OryClient::OidcConfiguration

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **authorization_endpoint** | **String** | OAuth 2.0 Authorization Endpoint URL |  |
| **backchannel_logout_session_supported** | **Boolean** | OpenID Connect Back-Channel Logout Session Supported  Boolean value specifying whether the OP can pass a sid (session ID) Claim in the Logout Token to identify the RP session with the OP. If supported, the sid Claim is also included in ID Tokens issued by the OP | [optional] |
| **backchannel_logout_supported** | **Boolean** | OpenID Connect Back-Channel Logout Supported  Boolean value specifying whether the OP supports back-channel logout, with true indicating support. | [optional] |
| **claims_parameter_supported** | **Boolean** | OpenID Connect Claims Parameter Supported  Boolean value specifying whether the OP supports use of the claims parameter, with true indicating support. | [optional] |
| **claims_supported** | **Array&lt;String&gt;** | OpenID Connect Supported Claims  JSON array containing a list of the Claim Names of the Claims that the OpenID Provider MAY be able to supply values for. Note that for privacy or other reasons, this might not be an exhaustive list. | [optional] |
| **client_id_metadata_document_supported** | **Boolean** | Whether this server resolves a client_id that is the URL of a Client ID Metadata Document, as draft-ietf-oauth-client-id-metadata-document section 6 describes. Absent when it does not. | [optional] |
| **code_challenge_methods_supported** | **Array&lt;String&gt;** | OAuth 2.0 PKCE Supported Code Challenge Methods  JSON array containing a list of Proof Key for Code Exchange (PKCE) [RFC7636] code challenge methods supported by this authorization server. Ory Hydra supports only &#x60;S256&#x60;. | [optional] |
| **credentials_endpoint_draft_00** | **String** | OpenID Connect Verifiable Credentials Endpoint  Contains the URL of the Verifiable Credentials Endpoint. | [optional] |
| **credentials_supported_draft_00** | [**Array&lt;CredentialSupportedDraft00&gt;**](CredentialSupportedDraft00.md) | OpenID Connect Verifiable Credentials Supported  JSON array containing a list of the Verifiable Credentials supported by this authorization server. | [optional] |
| **device_authorization_endpoint** | **String** | OAuth 2.0 Device Authorization Endpoint URL |  |
| **dpop_signing_alg_values_supported** | **Array&lt;String&gt;** | DPoP Signing Algorithms Supported  JSON array containing a list of the JWS algorithms supported for DPoP proof JWTs (RFC 9449 Section 5.1). Present only when DPoP is enabled. | [optional] |
| **end_session_endpoint** | **String** | OpenID Connect End-Session Endpoint  URL at the OP to which an RP can perform a redirect to request that the End-User be logged out at the OP. | [optional] |
| **frontchannel_logout_session_supported** | **Boolean** | OpenID Connect Front-Channel Logout Session Supported  Boolean value specifying whether the OP can pass iss (issuer) and sid (session ID) query parameters to identify the RP session with the OP when the frontchannel_logout_uri is used. If supported, the sid Claim is also included in ID Tokens issued by the OP. | [optional] |
| **frontchannel_logout_supported** | **Boolean** | OpenID Connect Front-Channel Logout Supported  Boolean value specifying whether the OP supports HTTP-based logout, with true indicating support. | [optional] |
| **grant_types_supported** | **Array&lt;String&gt;** | OAuth 2.0 Supported Grant Types  JSON array containing a list of the OAuth 2.0 Grant Type values that this OP supports. It lists the grant types that new clients can register, and never lists &#x60;password&#x60;, even where the resource owner password credentials grant is available. | [optional] |
| **id_token_signed_response_alg** | **Array&lt;String&gt;** | OpenID Connect Default ID Token Signing Algorithms  Algorithm used to sign OpenID Connect ID Tokens. This field is not part of OpenID Connect Discovery. |  |
| **id_token_signing_alg_values_supported** | **Array&lt;String&gt;** | OpenID Connect Supported ID Token Signing Algorithms  JSON array containing a list of the JWS signing algorithms (alg values) supported by the OP for the ID Token to encode the Claims in a JWT. |  |
| **issuer** | **String** | OpenID Connect Issuer URL  A URL using the https scheme with no query or fragment component that the OP asserts as its Issuer Identifier. If issuer discovery is supported, this value MUST be identical to the issuer value returned by WebFinger. This also MUST be identical to the iss Claim value in ID Tokens issued from this issuer. |  |
| **jwks_uri** | **String** | OpenID Connect Well-Known JSON Web Keys URL  URL of the OP&#39;s JSON Web Key Set [JWK] document. This contains the signing key(s) the RP uses to validate signatures from the OP. The JWK Set MAY also contain the Server&#39;s encryption key(s), which are used by RPs to encrypt requests to the Server. When both signing and encryption keys are made available, a use (Key Use) parameter value is REQUIRED for all keys in the referenced JWK Set to indicate each key&#39;s intended usage. Although some algorithms allow the same key to be used for both signatures and encryption, doing so is NOT RECOMMENDED, as it is less secure. The JWK x5c parameter MAY be used to provide X.509 representations of keys provided. When used, the bare key values MUST still be present and MUST match those in the certificate. |  |
| **registration_endpoint** | **String** | OpenID Connect Dynamic Client Registration Endpoint URL  URL of the OpenID Connect Dynamic Client Registration endpoint. Present only if a client registration URL is configured. | [optional] |
| **request_object_signing_alg_values_supported** | **Array&lt;String&gt;** | OpenID Connect Supported Request Object Signing Algorithms  JSON array containing a list of the JWS signing algorithms (alg values) supported by the OP for Request Objects, which are described in Section 6.1 of OpenID Connect Core 1.0 [OpenID.Core]. These algorithms are used both when the Request Object is passed by value (using the request parameter) and when it is passed by reference (using the request_uri parameter). | [optional] |
| **request_parameter_supported** | **Boolean** | OpenID Connect Request Parameter Supported  Boolean value specifying whether the OP supports use of the request parameter, with true indicating support. | [optional] |
| **request_uri_parameter_supported** | **Boolean** | OpenID Connect Request URI Parameter Supported  Boolean value specifying whether the OP supports use of the request_uri parameter, with true indicating support. | [optional] |
| **require_request_uri_registration** | **Boolean** | OpenID Connect Requires Request URI Registration  Boolean value specifying whether the OP requires any request_uri values used to be pre-registered using the request_uris registration parameter. | [optional] |
| **response_modes_supported** | **Array&lt;String&gt;** | OAuth 2.0 Supported Response Modes  JSON array containing a list of the OAuth 2.0 response_mode values that this OP supports. | [optional] |
| **response_types_supported** | **Array&lt;String&gt;** | OAuth 2.0 Supported Response Types  JSON array containing a list of the OAuth 2.0 response_type values that this OP supports. It lists only &#x60;code&#x60; when the implicit grant is disabled. |  |
| **revocation_endpoint** | **String** | OAuth 2.0 Token Revocation URL  URL of the authorization server&#39;s OAuth 2.0 revocation endpoint. | [optional] |
| **revocation_endpoint_auth_methods_supported** | **Array&lt;String&gt;** | OAuth 2.0 Revocation Endpoint Authentication Methods  JSON array containing a list of client authentication methods supported by the revocation endpoint. | [optional] |
| **revocation_endpoint_auth_signing_alg_values_supported** | **Array&lt;String&gt;** | OAuth 2.0 Revocation Endpoint Authentication Signing Algorithms  JSON array containing a list of the JWS signing algorithms (alg values) supported by the revocation endpoint for the signature on the JWT used to authenticate the client with the private_key_jwt method. | [optional] |
| **scopes_supported** | **Array&lt;String&gt;** | OAuth 2.0 Supported Scope Values  JSON array containing a list of the OAuth 2.0 [RFC6749] scope values that this server supports. The server MUST support the openid scope value. Servers MAY choose not to advertise some supported scope values even when this parameter is used. | [optional] |
| **subject_types_supported** | **Array&lt;String&gt;** | OpenID Connect Supported Subject Types  JSON array containing a list of the Subject Identifier types that this OP supports. Valid types include pairwise and public. |  |
| **token_endpoint** | **String** | OAuth 2.0 Token Endpoint URL |  |
| **token_endpoint_auth_methods_supported** | **Array&lt;String&gt;** | OAuth 2.0 Supported Client Authentication Methods  JSON array containing a list of Client Authentication methods supported by this Token Endpoint, as described in Section 9 of OpenID Connect Core 1.0. | [optional] |
| **token_endpoint_auth_signing_alg_values_supported** | **Array&lt;String&gt;** | OAuth 2.0 Token Endpoint Authentication Signing Algorithms  JSON array containing a list of the JWS signing algorithms (alg values) supported by the token endpoint for the signature on the JWT used to authenticate the client with the private_key_jwt method. | [optional] |
| **userinfo_endpoint** | **String** | OpenID Connect Userinfo URL  URL of the OP&#39;s UserInfo Endpoint. | [optional] |
| **userinfo_signed_response_alg** | **Array&lt;String&gt;** | OpenID Connect Userinfo Signing Algorithm  Algorithm used to sign OpenID Connect Userinfo Responses. This field is not part of OpenID Connect Discovery. |  |
| **userinfo_signing_alg_values_supported** | **Array&lt;String&gt;** | OpenID Connect Supported Userinfo Signing Algorithm  JSON array containing a list of the JWS [JWS] signing algorithms (alg values) [JWA] supported by the UserInfo Endpoint to encode the Claims in a JWT [JWT]. | [optional] |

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
  request_object_signing_alg_values_supported: [&quot;none&quot;,&quot;RS256&quot;,&quot;ES256&quot;],
  request_parameter_supported: true,
  request_uri_parameter_supported: true,
  require_request_uri_registration: true,
  response_modes_supported: [&quot;query&quot;,&quot;fragment&quot;,&quot;form_post&quot;],
  response_types_supported: [&quot;code&quot;,&quot;code id_token&quot;,&quot;id_token&quot;,&quot;token id_token&quot;,&quot;token&quot;,&quot;token id_token code&quot;],
  revocation_endpoint: https://{slug}.projects.oryapis.com/oauth2/revoke,
  revocation_endpoint_auth_methods_supported: [&quot;client_secret_post&quot;,&quot;client_secret_basic&quot;,&quot;private_key_jwt&quot;,&quot;none&quot;],
  revocation_endpoint_auth_signing_alg_values_supported: [&quot;RS256&quot;,&quot;RS384&quot;,&quot;RS512&quot;,&quot;PS256&quot;,&quot;PS384&quot;,&quot;PS512&quot;,&quot;ES256&quot;,&quot;ES384&quot;,&quot;ES512&quot;],
  scopes_supported: [&quot;offline_access&quot;,&quot;offline&quot;,&quot;openid&quot;,&quot;email&quot;,&quot;profile&quot;],
  subject_types_supported: [&quot;public&quot;,&quot;pairwise&quot;],
  token_endpoint: https://{slug}.projects.oryapis.com/oauth2/token,
  token_endpoint_auth_methods_supported: [&quot;client_secret_post&quot;,&quot;client_secret_basic&quot;,&quot;private_key_jwt&quot;,&quot;none&quot;],
  token_endpoint_auth_signing_alg_values_supported: [&quot;RS256&quot;,&quot;RS384&quot;,&quot;RS512&quot;,&quot;PS256&quot;,&quot;PS384&quot;,&quot;PS512&quot;,&quot;ES256&quot;,&quot;ES384&quot;,&quot;ES512&quot;],
  userinfo_endpoint: https://{slug}.projects.oryapis.com/userinfo,
  userinfo_signed_response_alg: [&quot;RS256&quot;],
  userinfo_signing_alg_values_supported: [&quot;none&quot;,&quot;RS256&quot;]
)
```

