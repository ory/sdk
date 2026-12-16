

# OidcConfiguration

Includes links to several endpoints (for example `/oauth2/token`) and exposes information on supported signature algorithms among others.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**authorizationEndpoint** | **String** | The URL of the OAuth 2.0 authorization endpoint. |  |
|**backchannelLogoutSessionSupported** | **Boolean** | Whether the logout tokens that Ory sends to &#x60;backchannel_logout_uri&#x60; contain a &#x60;sid&#x60; claim that identifies the login session. If &#x60;true&#x60;, ID tokens contain &#x60;sid&#x60; too. |  [optional] |
|**backchannelLogoutSupported** | **Boolean** | Whether Ory supports back-channel logout. When an end-user logs out, Ory sends a logout token to the &#x60;backchannel_logout_uri&#x60; of each client that the end-user used. |  [optional] |
|**claimsParameterSupported** | **Boolean** | Whether the authorization endpoint accepts the &#x60;claims&#x60; parameter. Ory does not support it. |  [optional] |
|**claimsSupported** | **List&lt;String&gt;** | The claims that Ory can include in ID tokens and userinfo responses. The list can be incomplete, because the consent app can add other claims. |  [optional] |
|**clientIdMetadataDocumentSupported** | **Boolean** | Whether this server resolves a client_id that is the URL of a Client ID Metadata Document, as draft-ietf-oauth-client-id-metadata-document section 6 describes. Absent when it does not. |  [optional] |
|**codeChallengeMethodsSupported** | **List&lt;String&gt;** | The PKCE code challenge methods that the authorization endpoint accepts. &#x60;plain&#x60; is listed only if it is enabled. |  [optional] |
|**credentialsEndpointDraft00** | **String** | The URL of the verifiable credentials endpoint. |  [optional] |
|**credentialsSupportedDraft00** | [**List&lt;CredentialSupportedDraft00&gt;**](CredentialSupportedDraft00.md) | The verifiable credentials that Ory can issue. |  [optional] |
|**deviceAuthorizationEndpoint** | **String** | The URL of the OAuth 2.0 device authorization endpoint. |  |
|**dpopSigningAlgValuesSupported** | **List&lt;String&gt;** | The algorithms that Ory accepts for the signature of a DPoP proof. Present only when DPoP is enabled. |  [optional] |
|**endSessionEndpoint** | **String** | The URL that a client redirects the end-user&#39;s browser to in order to log the end-user out. |  [optional] |
|**frontchannelLogoutSessionSupported** | **Boolean** | Whether Ory adds the &#x60;iss&#x60; and &#x60;sid&#x60; query parameters to &#x60;frontchannel_logout_uri&#x60;. If &#x60;true&#x60;, ID tokens contain the &#x60;sid&#x60; claim too. |  [optional] |
|**frontchannelLogoutSupported** | **Boolean** | Whether Ory supports front-channel logout. When an end-user logs out, Ory loads the &#x60;frontchannel_logout_uri&#x60; of each client that the end-user used in an iframe. |  [optional] |
|**grantTypesSupported** | **List&lt;String&gt;** | The grant types that new clients can register. |  [optional] |
|**idTokenSignedResponseAlg** | **List&lt;String&gt;** | The algorithm that Ory uses to sign ID tokens. Not part of OpenID Connect Discovery. |  |
|**idTokenSigningAlgValuesSupported** | **List&lt;String&gt;** | The algorithms that Ory uses to sign ID tokens. |  |
|**issuer** | **String** | The issuer identifier of Ory. It is the &#x60;iss&#x60; claim of the ID tokens that Ory issues. Clients check that it equals the issuer URL that they appended &#x60;/.well-known/openid-configuration&#x60; to. |  |
|**jwksUri** | **String** | The URL of the JSON Web Key Set with the public keys that verify the signatures of ID tokens and other JWTs that Ory issues. |  |
|**registrationEndpoint** | **String** | The URL of the dynamic client registration endpoint. Present only if a client registration URL is configured. |  [optional] |
|**requestObjectSigningAlgValuesSupported** | **List&lt;String&gt;** | The algorithms that Ory accepts for the signature of a request object, passed in the &#x60;request&#x60; or &#x60;request_uri&#x60; parameter. &#x60;none&#x60; allows unsigned request objects. |  [optional] |
|**requestParameterSupported** | **Boolean** | Whether the authorization endpoint accepts a request object in the &#x60;request&#x60; parameter. |  [optional] |
|**requestUriParameterSupported** | **Boolean** | Whether the authorization endpoint accepts a request object by reference in the &#x60;request_uri&#x60; parameter. |  [optional] |
|**requireRequestUriRegistration** | **Boolean** | Whether a client must register a &#x60;request_uri&#x60; value in its &#x60;request_uris&#x60; before it can use it. |  [optional] |
|**responseModesSupported** | **List&lt;String&gt;** | The &#x60;response_mode&#x60; values that the authorization endpoint accepts. |  [optional] |
|**responseTypesSupported** | **List&lt;String&gt;** | The &#x60;response_type&#x60; values that the authorization endpoint accepts. Only &#x60;code&#x60; is listed when the implicit grant is disabled. |  |
|**revocationEndpoint** | **String** | The URL of the OAuth 2.0 token revocation endpoint. |  [optional] |
|**revocationEndpointAuthMethodsSupported** | **List&lt;String&gt;** | The client authentication methods that the revocation endpoint accepts. |  [optional] |
|**revocationEndpointAuthSigningAlgValuesSupported** | **List&lt;String&gt;** | The algorithms that the revocation endpoint accepts for the signature of a &#x60;private_key_jwt&#x60; client assertion. |  [optional] |
|**scopesSupported** | **List&lt;String&gt;** | The scopes that Ory advertises. Clients can also request other scopes that they are registered for. |  [optional] |
|**subjectTypesSupported** | **List&lt;String&gt;** | The subject identifier types that clients can register. With &#x60;public&#x60;, every client gets the same &#x60;sub&#x60; claim for an end-user. With &#x60;pairwise&#x60;, the &#x60;sub&#x60; claim depends on the client&#39;s sector: its &#x60;sector_identifier_uri&#x60;, or else the host of its redirect URI. Clients in the same sector get the same &#x60;sub&#x60;. |  |
|**tokenEndpoint** | **String** | The URL of the OAuth 2.0 token endpoint. |  |
|**tokenEndpointAuthMethodsSupported** | **List&lt;String&gt;** | The client authentication methods that the token endpoint accepts. |  [optional] |
|**tokenEndpointAuthSigningAlgValuesSupported** | **List&lt;String&gt;** | The algorithms that the token endpoint accepts for the signature of a &#x60;private_key_jwt&#x60; client assertion. |  [optional] |
|**userinfoEndpoint** | **String** | The URL of the userinfo endpoint. |  [optional] |
|**userinfoSignedResponseAlg** | **List&lt;String&gt;** | The algorithm that Ory uses to sign userinfo responses for clients that request signed responses. Not part of OpenID Connect Discovery. |  |
|**userinfoSigningAlgValuesSupported** | **List&lt;String&gt;** | The algorithms that Ory can use to sign userinfo responses. &#x60;none&#x60; means an unsigned JSON response. |  [optional] |



