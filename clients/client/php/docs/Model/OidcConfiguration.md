# # OidcConfiguration

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**authorizationEndpoint** | **string** | The URL of the OAuth 2.0 authorization endpoint. |
**backchannelLogoutSessionSupported** | **bool** | Whether the logout tokens that Ory sends to &#x60;backchannel_logout_uri&#x60; contain a &#x60;sid&#x60; claim that identifies the login session. If &#x60;true&#x60;, ID tokens contain &#x60;sid&#x60; too. | [optional]
**backchannelLogoutSupported** | **bool** | Whether Ory supports back-channel logout. When an end-user logs out, Ory sends a logout token to the &#x60;backchannel_logout_uri&#x60; of each client that the end-user used. | [optional]
**claimsParameterSupported** | **bool** | Whether the authorization endpoint accepts the &#x60;claims&#x60; parameter. Ory does not support it. | [optional]
**claimsSupported** | **string[]** | The claims that Ory can include in ID tokens and userinfo responses. The list can be incomplete, because the consent app can add other claims. | [optional]
**clientIdMetadataDocumentSupported** | **bool** | Whether this server resolves a client_id that is the URL of a Client ID Metadata Document, as draft-ietf-oauth-client-id-metadata-document section 6 describes. Absent when it does not. | [optional]
**codeChallengeMethodsSupported** | **string[]** | The PKCE code challenge methods that the authorization endpoint accepts. &#x60;plain&#x60; is listed only if it is enabled. | [optional]
**credentialsEndpointDraft00** | **string** | The URL of the verifiable credentials endpoint. | [optional]
**credentialsSupportedDraft00** | [**\Ory\Client\Model\CredentialSupportedDraft00[]**](CredentialSupportedDraft00.md) | The verifiable credentials that Ory can issue. | [optional]
**deviceAuthorizationEndpoint** | **string** | The URL of the OAuth 2.0 device authorization endpoint. |
**dpopSigningAlgValuesSupported** | **string[]** | The algorithms that Ory accepts for the signature of a DPoP proof. Present only when DPoP is enabled. | [optional]
**endSessionEndpoint** | **string** | The URL that a client redirects the end-user&#39;s browser to in order to log the end-user out. | [optional]
**frontchannelLogoutSessionSupported** | **bool** | Whether Ory adds the &#x60;iss&#x60; and &#x60;sid&#x60; query parameters to &#x60;frontchannel_logout_uri&#x60;. If &#x60;true&#x60;, ID tokens contain the &#x60;sid&#x60; claim too. | [optional]
**frontchannelLogoutSupported** | **bool** | Whether Ory supports front-channel logout. When an end-user logs out, Ory loads the &#x60;frontchannel_logout_uri&#x60; of each client that the end-user used in an iframe. | [optional]
**grantTypesSupported** | **string[]** | The grant types that new clients can register. | [optional]
**idTokenSignedResponseAlg** | **string[]** | The algorithm that Ory uses to sign ID tokens. Not part of OpenID Connect Discovery. |
**idTokenSigningAlgValuesSupported** | **string[]** | The algorithms that Ory uses to sign ID tokens. |
**issuer** | **string** | The issuer identifier of Ory. It is the &#x60;iss&#x60; claim of the ID tokens that Ory issues. Clients check that it equals the issuer URL that they appended &#x60;/.well-known/openid-configuration&#x60; to. |
**jwksUri** | **string** | The URL of the JSON Web Key Set with the public keys that verify the signatures of ID tokens and other JWTs that Ory issues. |
**registrationEndpoint** | **string** | The URL of the dynamic client registration endpoint. Present only if a client registration URL is configured. | [optional]
**requestObjectSigningAlgValuesSupported** | **string[]** | The algorithms that Ory accepts for the signature of a request object, passed in the &#x60;request&#x60; or &#x60;request_uri&#x60; parameter. &#x60;none&#x60; allows unsigned request objects. | [optional]
**requestParameterSupported** | **bool** | Whether the authorization endpoint accepts a request object in the &#x60;request&#x60; parameter. | [optional]
**requestUriParameterSupported** | **bool** | Whether the authorization endpoint accepts a request object by reference in the &#x60;request_uri&#x60; parameter. | [optional]
**requireRequestUriRegistration** | **bool** | Whether a client must register a &#x60;request_uri&#x60; value in its &#x60;request_uris&#x60; before it can use it. | [optional]
**responseModesSupported** | **string[]** | The &#x60;response_mode&#x60; values that the authorization endpoint accepts. | [optional]
**responseTypesSupported** | **string[]** | The &#x60;response_type&#x60; values that the authorization endpoint accepts. Only &#x60;code&#x60; is listed when the implicit grant is disabled. |
**revocationEndpoint** | **string** | The URL of the OAuth 2.0 token revocation endpoint. | [optional]
**revocationEndpointAuthMethodsSupported** | **string[]** | The client authentication methods that the revocation endpoint accepts. | [optional]
**revocationEndpointAuthSigningAlgValuesSupported** | **string[]** | The algorithms that the revocation endpoint accepts for the signature of a &#x60;private_key_jwt&#x60; client assertion. | [optional]
**scopesSupported** | **string[]** | The scopes that Ory advertises. Clients can also request other scopes that they are registered for. | [optional]
**subjectTypesSupported** | **string[]** | The subject identifier types that clients can register. With &#x60;public&#x60;, every client gets the same &#x60;sub&#x60; claim for an end-user. With &#x60;pairwise&#x60;, the &#x60;sub&#x60; claim depends on the client&#39;s sector: its &#x60;sector_identifier_uri&#x60;, or else the host of its redirect URI. Clients in the same sector get the same &#x60;sub&#x60;. |
**tokenEndpoint** | **string** | The URL of the OAuth 2.0 token endpoint. |
**tokenEndpointAuthMethodsSupported** | **string[]** | The client authentication methods that the token endpoint accepts. | [optional]
**tokenEndpointAuthSigningAlgValuesSupported** | **string[]** | The algorithms that the token endpoint accepts for the signature of a &#x60;private_key_jwt&#x60; client assertion. | [optional]
**userinfoEndpoint** | **string** | The URL of the userinfo endpoint. | [optional]
**userinfoSignedResponseAlg** | **string[]** | The algorithm that Ory uses to sign userinfo responses for clients that request signed responses. Not part of OpenID Connect Discovery. |
**userinfoSigningAlgValuesSupported** | **string[]** | The algorithms that Ory can use to sign userinfo responses. &#x60;none&#x60; means an unsigned JSON response. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
