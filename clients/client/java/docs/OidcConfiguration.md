

# OidcConfiguration

Includes links to several endpoints (for example `/oauth2/token`) and exposes information on supported signature algorithms among others.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**authorizationEndpoint** | **String** | OAuth 2.0 Authorization Endpoint URL |  |
|**backchannelLogoutSessionSupported** | **Boolean** | OpenID Connect Back-Channel Logout Session Required  Boolean value specifying whether the OP can pass a sid (session ID) Claim in the Logout Token to identify the RP session with the OP. If supported, the sid Claim is also included in ID Tokens issued by the OP |  [optional] |
|**backchannelLogoutSupported** | **Boolean** | OpenID Connect Back-Channel Logout Supported  Boolean value specifying whether the OP supports back-channel logout, with true indicating support. |  [optional] |
|**claimsParameterSupported** | **Boolean** | OpenID Connect Claims Parameter Parameter Supported  Boolean value specifying whether the OP supports use of the claims parameter, with true indicating support. |  [optional] |
|**claimsSupported** | **List&lt;String&gt;** | OpenID Connect Supported Claims  JSON array containing a list of the Claim Names of the Claims that the OpenID Provider MAY be able to supply values for. Note that for privacy or other reasons, this might not be an exhaustive list. |  [optional] |
|**clientIdMetadataDocumentSupported** | **Boolean** | Whether this server resolves a client_id that is the URL of a Client ID Metadata Document, as draft-ietf-oauth-client-id-metadata-document section 6 describes. Absent when it does not. |  [optional] |
|**codeChallengeMethodsSupported** | **List&lt;String&gt;** | OAuth 2.0 PKCE Supported Code Challenge Methods  JSON array containing a list of Proof Key for Code Exchange (PKCE) [RFC7636] code challenge methods supported by this authorization server. |  [optional] |
|**credentialsEndpointDraft00** | **String** | OpenID Connect Verifiable Credentials Endpoint  Contains the URL of the Verifiable Credentials Endpoint. |  [optional] |
|**credentialsSupportedDraft00** | [**List&lt;CredentialSupportedDraft00&gt;**](CredentialSupportedDraft00.md) | OpenID Connect Verifiable Credentials Supported  JSON array containing a list of the Verifiable Credentials supported by this authorization server. |  [optional] |
|**deviceAuthorizationEndpoint** | **String** | OAuth 2.0 Device Authorization Endpoint URL |  |
|**dpopSigningAlgValuesSupported** | **List&lt;String&gt;** | DPoP Signing Algorithms Supported  JSON array containing a list of the JWS algorithms supported for DPoP proof JWTs (RFC 9449 Section 5.1). Present only when DPoP is enabled. |  [optional] |
|**endSessionEndpoint** | **String** | OpenID Connect End-Session Endpoint  URL at the OP to which an RP can perform a redirect to request that the End-User be logged out at the OP. |  [optional] |
|**frontchannelLogoutSessionSupported** | **Boolean** | OpenID Connect Front-Channel Logout Session Required  Boolean value specifying whether the OP can pass iss (issuer) and sid (session ID) query parameters to identify the RP session with the OP when the frontchannel_logout_uri is used. If supported, the sid Claim is also included in ID Tokens issued by the OP. |  [optional] |
|**frontchannelLogoutSupported** | **Boolean** | OpenID Connect Front-Channel Logout Supported  Boolean value specifying whether the OP supports HTTP-based logout, with true indicating support. |  [optional] |
|**grantTypesSupported** | **List&lt;String&gt;** | OAuth 2.0 Supported Grant Types  JSON array containing a list of the OAuth 2.0 Grant Type values that this OP supports. |  [optional] |
|**idTokenSignedResponseAlg** | **List&lt;String&gt;** | OpenID Connect Default ID Token Signing Algorithms  Algorithm used to sign OpenID Connect ID Tokens. |  |
|**idTokenSigningAlgValuesSupported** | **List&lt;String&gt;** | OpenID Connect Supported ID Token Signing Algorithms  JSON array containing a list of the JWS signing algorithms (alg values) supported by the OP for the ID Token to encode the Claims in a JWT. |  |
|**issuer** | **String** | OpenID Connect Issuer URL  An URL using the https scheme with no query or fragment component that the OP asserts as its IssuerURL Identifier. If IssuerURL discovery is supported , this value MUST be identical to the issuer value returned by WebFinger. This also MUST be identical to the iss Claim value in ID Tokens issued from this IssuerURL. |  |
|**jwksUri** | **String** | OpenID Connect Well-Known JSON Web Keys URL  URL of the OP&#39;s JSON Web Key Set [JWK] document. This contains the signing key(s) the RP uses to validate signatures from the OP. The JWK Set MAY also contain the Server&#39;s encryption key(s), which are used by RPs to encrypt requests to the Server. When both signing and encryption keys are made available, a use (Key Use) parameter value is REQUIRED for all keys in the referenced JWK Set to indicate each key&#39;s intended usage. Although some algorithms allow the same key to be used for both signatures and encryption, doing so is NOT RECOMMENDED, as it is less secure. The JWK x5c parameter MAY be used to provide X.509 representations of keys provided. When used, the bare key values MUST still be present and MUST match those in the certificate. |  |
|**registrationEndpoint** | **String** | OpenID Connect Dynamic Client Registration Endpoint URL |  [optional] |
|**requestObjectSigningAlgValuesSupported** | **List&lt;String&gt;** | OpenID Connect Supported Request Object Signing Algorithms  JSON array containing a list of the JWS signing algorithms (alg values) supported by the OP for Request Objects, which are described in Section 6.1 of OpenID Connect Core 1.0 [OpenID.Core]. These algorithms are used both when the Request Object is passed by value (using the request parameter) and when it is passed by reference (using the request_uri parameter). |  [optional] |
|**requestParameterSupported** | **Boolean** | OpenID Connect Request Parameter Supported  Boolean value specifying whether the OP supports use of the request parameter, with true indicating support. |  [optional] |
|**requestUriParameterSupported** | **Boolean** | OpenID Connect Request URI Parameter Supported  Boolean value specifying whether the OP supports use of the request_uri parameter, with true indicating support. |  [optional] |
|**requireRequestUriRegistration** | **Boolean** | OpenID Connect Requires Request URI Registration  Boolean value specifying whether the OP requires any request_uri values used to be pre-registered using the request_uris registration parameter. |  [optional] |
|**responseModesSupported** | **List&lt;String&gt;** | OAuth 2.0 Supported Response Modes  JSON array containing a list of the OAuth 2.0 response_mode values that this OP supports. |  [optional] |
|**responseTypesSupported** | **List&lt;String&gt;** | OAuth 2.0 Supported Response Types  JSON array containing a list of the OAuth 2.0 response_type values that this OP supports. Dynamic OpenID Providers MUST support the code, id_token, and the token id_token Response Type values. |  |
|**revocationEndpoint** | **String** | OAuth 2.0 Token Revocation URL  URL of the authorization server&#39;s OAuth 2.0 revocation endpoint. |  [optional] |
|**scopesSupported** | **List&lt;String&gt;** | OAuth 2.0 Supported Scope Values  JSON array containing a list of the OAuth 2.0 [RFC6749] scope values that this server supports. The server MUST support the openid scope value. Servers MAY choose not to advertise some supported scope values even when this parameter is used |  [optional] |
|**subjectTypesSupported** | **List&lt;String&gt;** | OpenID Connect Supported Subject Types  JSON array containing a list of the Subject Identifier types that this OP supports. Valid types include pairwise and public. |  |
|**tokenEndpoint** | **String** | OAuth 2.0 Token Endpoint URL |  |
|**tokenEndpointAuthMethodsSupported** | **List&lt;String&gt;** | OAuth 2.0 Supported Client Authentication Methods  JSON array containing a list of Client Authentication methods supported by this Token Endpoint. The options are client_secret_post, client_secret_basic, client_secret_jwt, and private_key_jwt, as described in Section 9 of OpenID Connect Core 1.0 |  [optional] |
|**userinfoEndpoint** | **String** | OpenID Connect Userinfo URL  URL of the OP&#39;s UserInfo Endpoint. |  [optional] |
|**userinfoSignedResponseAlg** | **List&lt;String&gt;** | OpenID Connect User Userinfo Signing Algorithm  Algorithm used to sign OpenID Connect Userinfo Responses. |  |
|**userinfoSigningAlgValuesSupported** | **List&lt;String&gt;** | OpenID Connect Supported Userinfo Signing Algorithm  JSON array containing a list of the JWS [JWS] signing algorithms (alg values) [JWA] supported by the UserInfo Endpoint to encode the Claims in a JWT [JWT]. |  [optional] |



