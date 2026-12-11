# OAuth2Client

OAuth 2.0 Clients are used to perform OAuth 2.0 and OpenID Connect flows. Usually, OAuth 2.0 clients are generated for applications which want to consume your OAuth 2.0 or OpenID Connect capabilities.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**access_token_strategy** | **string** | OAuth 2.0 Access Token Strategy  The strategy used to generate access tokens. Valid options are &#x60;jwt&#x60; and &#x60;opaque&#x60;. Ory recommends &#x60;opaque&#x60;, see https://www.ory.com/docs/oauth2-oidc/jwt-access-token. Setting the strategy here overrides the global setting in &#x60;strategies.access_token&#x60;. With &#x60;jwt&#x60;, the &#x60;pairwise&#x60; subject type is not available. Dynamic client registration cannot set this field. | [optional] [default to undefined]
**allowed_cors_origins** | **Array&lt;string&gt;** | OAuth 2.0 Client Allowed CORS Origins  One or more origins (scheme://host[:port]) which are allowed to make CORS requests for this client to the public OAuth 2.0 endpoints, such as the token endpoint. These origins are allowed in addition to the server\&#39;s CORS origins (&#x60;serve.public.cors.allowed_origins&#x60;). CORS must be enabled on the server (&#x60;serve.public.cors.enabled&#x60;) for this to work. | [optional] [default to undefined]
**audience** | **Array&lt;string&gt;** | OAuth 2.0 Client Audience  An allow-list defining the audiences this client is allowed to request tokens for. An audience limits the applicability of an OAuth 2.0 Access Token to, for example, certain API endpoints. The value is a list of URLs, which must not contain whitespace.  A requested audience matches an entry if it has the same scheme and host and the same path or a path below it. Other values, such as URNs, must match exactly. With dynamic client registration, an omitted audience is set to the server\&#39;s &#x60;oidc.dynamic_client_registration.default_audience&#x60;, and an update that omits it keeps the current value. | [optional] [default to undefined]
**authorization_code_grant_access_token_lifespan** | **string** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. | [optional] [default to undefined]
**authorization_code_grant_id_token_lifespan** | **string** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. | [optional] [default to undefined]
**authorization_code_grant_refresh_token_lifespan** | **string** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. | [optional] [default to undefined]
**backchannel_logout_session_required** | **boolean** | OpenID Connect Back-Channel Logout Session Required  Boolean value specifying whether the RP requires that a sid (session ID) Claim be included in the Logout Token to identify the RP session with the OP when the backchannel_logout_uri is used. If omitted, the default value is false. Ory always includes the &#x60;sid&#x60; claim, so this field has no effect. | [optional] [default to undefined]
**backchannel_logout_uri** | **string** | OpenID Connect Back-Channel Logout URI  RP URL that will cause the RP to log itself out when sent a Logout Token by the OP. | [optional] [default to undefined]
**client_credentials_grant_access_token_lifespan** | **string** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. | [optional] [default to undefined]
**client_id** | **string** | OAuth 2.0 Client ID  The client ID. It is immutable. If you omit it, Ory generates a UUID. Dynamic client registration always generates the ID and ignores a value you send. | [optional] [default to undefined]
**client_name** | **string** | OAuth 2.0 Client Name  The human-readable name of the client to be presented to the end-user during authorization. | [optional] [default to undefined]
**client_secret** | **string** | OAuth 2.0 Client Secret  The client secret in plain text. Ory stores only a hash of it and returns the secret only in the response to the request that sets it: &#x60;createOAuth2Client&#x60;, &#x60;setOAuth2Client&#x60; and &#x60;patchOAuth2Client&#x60; when they set a new secret, &#x60;rotateOAuth2ClientSecret&#x60;, and &#x60;createOidcDynamicClient&#x60;. If you omit it when you create a client, Ory generates a random secret. The secret must be at least 6 bytes long, and no longer than 72 bytes when the server hashes secrets with bcrypt. Ory does not return the secret of a public client, whose &#x60;token_endpoint_auth_method&#x60; is &#x60;none&#x60;. Dynamic client registration does not accept this field. | [optional] [default to undefined]
**client_secret_expires_at** | **number** | OAuth 2.0 Client Secret Expires At  Client secrets do not expire, so the value is always 0. | [optional] [default to undefined]
**client_uri** | **string** | OAuth 2.0 Client URI  The URL of a web page that provides information about the client. Consent UIs can show it to the end-user as a link. It must use the &#x60;http&#x60; or &#x60;https&#x60; scheme. | [optional] [default to undefined]
**contacts** | **Array&lt;string&gt;** | OAuth 2.0 Client Contact  An array of strings representing ways to contact people responsible for this client, typically email addresses. | [optional] [default to undefined]
**created_at** | **string** | OAuth 2.0 Client Creation Date  The time at which the client was created. | [optional] [default to undefined]
**device_authorization_grant_access_token_lifespan** | **string** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. | [optional] [default to undefined]
**device_authorization_grant_id_token_lifespan** | **string** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. | [optional] [default to undefined]
**device_authorization_grant_refresh_token_lifespan** | **string** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. | [optional] [default to undefined]
**frontchannel_logout_session_required** | **boolean** | OpenID Connect Front-Channel Logout Session Required  Boolean value specifying whether the RP requires that iss (issuer) and sid (session ID) query parameters be included to identify the RP session with the OP when the frontchannel_logout_uri is used. If omitted, the default value is false. Ory always includes both parameters, so this field has no effect. | [optional] [default to undefined]
**frontchannel_logout_uri** | **string** | OpenID Connect Front-Channel Logout URI  RP URL that will cause the RP to log itself out when rendered in an iframe by the OP. An iss (issuer) query parameter and a sid (session ID) query parameter MAY be included by the OP to enable the RP to validate the request and to determine which of the potentially multiple sessions is to be logged out; if either is included, both MUST be. | [optional] [default to undefined]
**grant_types** | **Array&lt;string&gt;** | OAuth 2.0 Client Grant Types  An array of OAuth 2.0 grant types the client is allowed to use. Can be one of:  - Client Credentials Grant: &#x60;client_credentials&#x60; - Authorization Code Grant: &#x60;authorization_code&#x60; - OpenID Connect Implicit Grant (deprecated!): &#x60;implicit&#x60; - Refresh Token Grant: &#x60;refresh_token&#x60; - JWT Bearer Grant (RFC 7523): &#x60;urn:ietf:params:oauth:grant-type:jwt-bearer&#x60; - OAuth 2.0 Device Code Grant: &#x60;urn:ietf:params:oauth:grant-type:device_code&#x60; - Resource Owner Password Credentials Grant (deprecated!): &#x60;password&#x60;, if the server supports it  If omitted, the client can only use the Authorization Code Grant. | [optional] [default to undefined]
**implicit_grant_access_token_lifespan** | **string** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. | [optional] [default to undefined]
**implicit_grant_id_token_lifespan** | **string** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. | [optional] [default to undefined]
**jwks** | [**JsonWebKeySet**](JsonWebKeySet.md) |  | [optional] [default to undefined]
**jwks_uri** | **string** | OAuth 2.0 Client JSON Web Key Set URL  The URL of the client\&#39;s JSON Web Key Set. Ory uses its keys to verify the client\&#39;s &#x60;private_key_jwt&#x60; client assertions and signed request objects. Set either &#x60;jwks_uri&#x60; or &#x60;jwks&#x60;, not both. Clients that use &#x60;private_key_jwt&#x60; must set one of them. | [optional] [default to undefined]
**jwt_bearer_grant_access_token_lifespan** | **string** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. | [optional] [default to undefined]
**logo_uri** | **string** | OAuth 2.0 Client Logo URI  The URL of the client\&#39;s logo. It must use the &#x60;http&#x60; or &#x60;https&#x60; scheme. | [optional] [default to undefined]
**metadata** | **object** |  | [optional] [default to undefined]
**owner** | **string** | OAuth 2.0 Client Owner  A free-form string that identifies the owner of the client, for example a team or an organization. | [optional] [default to undefined]
**policy_uri** | **string** | OAuth 2.0 Client Policy URI  The URL of a human-readable privacy policy document that describes how the deployment organization collects, uses, retains, and discloses personal data. It must use the &#x60;http&#x60; or &#x60;https&#x60; scheme. | [optional] [default to undefined]
**post_logout_redirect_uris** | **Array&lt;string&gt;** | OAuth 2.0 Client Post-Logout Redirect URIs  The URLs to which the client may ask Ory to redirect the end-user\&#39;s browser after a logout, using the &#x60;post_logout_redirect_uri&#x60; parameter. Each URL must have the scheme, host, and port of one of the client\&#39;s redirect URIs. | [optional] [default to undefined]
**redirect_uris** | **Array&lt;string&gt;** | OAuth 2.0 Client Redirect URIs  The redirect URIs that the client may use in authorization requests. | [optional] [default to undefined]
**refresh_token_grant_access_token_lifespan** | **string** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. | [optional] [default to undefined]
**refresh_token_grant_id_token_lifespan** | **string** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. | [optional] [default to undefined]
**refresh_token_grant_refresh_token_lifespan** | **string** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. | [optional] [default to undefined]
**registration_access_token** | **string** | OpenID Connect Dynamic Client Registration Access Token  The registration access token for &#x60;getOidcDynamicClient&#x60;, &#x60;setOidcDynamicClient&#x60;, and &#x60;deleteOidcDynamicClient&#x60;. Send it as a bearer token. Ory returns it only when it creates the client, through &#x60;createOidcDynamicClient&#x60; or &#x60;createOAuth2Client&#x60;, and after each &#x60;setOidcDynamicClient&#x60; call, which replaces the previous token. Ory stores only a hash of the token, so you can\&#39;t retrieve it later. | [optional] [default to undefined]
**registration_client_uri** | **string** | OpenID Connect Dynamic Client Registration URL  The URL for getting, updating, or deleting the client with OpenID Connect Dynamic Client Registration. Ory returns it when it creates the client. | [optional] [default to undefined]
**request_object_signing_alg** | **string** | OpenID Connect Request Object Signing Algorithm  The algorithm that request objects from this client must be signed with. Ory rejects request objects signed with another algorithm. If empty, Ory accepts any supported algorithm, including &#x60;none&#x60;. | [optional] [default to undefined]
**request_uris** | **Array&lt;string&gt;** | OpenID Connect Request URIs  The URLs of request objects that the client may pass in the &#x60;request_uri&#x60; authorization parameter. A &#x60;request_uri&#x60; must exactly match one of them. Ory fetches the request object from the URL. | [optional] [default to undefined]
**response_types** | **Array&lt;string&gt;** | OAuth 2.0 Client Response Types  An array of the OAuth 2.0 response type strings that the client can use at the authorization endpoint. Possible values are:  - &#x60;code&#x60; for Authorization Code Grant. - &#x60;token&#x60; or &#x60;id_token&#x60; or &#x60;token id_token&#x60; for OpenID Connect Implicit Grant (not recommended). - &#x60;code token&#x60; or &#x60;code id_token&#x60; or &#x60;code token id_token&#x60; for OpenID Connect Hybrid Flow (not recommended).  If omitted, the client can only use &#x60;code&#x60;. | [optional] [default to undefined]
**scope** | **string** | OAuth 2.0 Client Scope  A space-separated list of scope values (as described in Section 3.3 of OAuth 2.0 [RFC6749]) that the client can use when requesting access tokens. If omitted, the client gets the scope set in the server\&#39;s &#x60;oidc.dynamic_client_registration.default_scope&#x60; configuration, which defaults to &#x60;offline_access offline openid&#x60;. | [optional] [default to undefined]
**sector_identifier_uri** | **string** | OpenID Connect Sector Identifier URI  An HTTPS URL of a JSON file that contains an array of redirect URIs. Ory fetches the file when the client is saved and requires every entry of &#x60;redirect_uris&#x60; to be listed in it. Ory uses the URL to compute pairwise subject identifiers. Pairwise clients with more than one redirect URI must set it. | [optional] [default to undefined]
**skip_consent** | **boolean** | Skip Consent  Tells the consent UI to accept consent for this client without asking the end-user. Ory includes the client in the consent request; Ory\&#39;s hosted consent UI honors this flag, and a custom consent UI must check &#x60;client.skip_consent&#x60; itself. Only the admin API can set this field. | [optional] [default to undefined]
**skip_logout_consent** | **boolean** | Skip Logout Consent  Tells the logout UI to accept logout requests of this client without asking the end-user. Ory includes the client in the logout request; Ory\&#39;s hosted logout UI honors this flag, and a custom logout UI must check &#x60;client.skip_logout_consent&#x60; itself. Only the admin API can set this field. | [optional] [default to undefined]
**subject_type** | **string** | OpenID Connect Subject Type  The subject identifier type of the ID tokens and userinfo responses for this client: &#x60;public&#x60; or &#x60;pairwise&#x60;. The &#x60;subject_types_supported&#x60; Discovery parameter lists the types this server supports. If omitted, &#x60;public&#x60; is used if the server supports it. &#x60;pairwise&#x60; is not available for clients that use JWT access tokens. | [optional] [default to undefined]
**token_endpoint_auth_method** | **string** | OAuth 2.0 Token Endpoint Authentication Method  Requested Client Authentication method for the Token Endpoint. The options are:  - &#x60;client_secret_basic&#x60;: (default) Send the client ID and secret as HTTP Basic credentials in the &#x60;Authorization&#x60; header, each &#x60;application/x-www-form-urlencoded&#x60; encoded first. - &#x60;client_secret_post&#x60;: Send &#x60;client_id&#x60; and &#x60;client_secret&#x60; as &#x60;application/x-www-form-urlencoded&#x60; parameters in the HTTP body. - &#x60;private_key_jwt&#x60;: Authenticate with a JWT signed with the client\&#39;s private key. - &#x60;none&#x60;: Used for public clients (native apps, mobile apps) which cannot keep secrets.  Creating a client with any other method, such as &#x60;client_secret_jwt&#x60;, or changing a client to one fails with &#x60;invalid_client_metadata&#x60;. | [optional] [default to 'client_secret_basic']
**token_endpoint_auth_signing_alg** | **string** | OAuth 2.0 Token Endpoint Signing Algorithm  Requested Client Authentication signing algorithm for the Token Endpoint, used with the &#x60;private_key_jwt&#x60; authentication method. Supported values are &#x60;RS256&#x60;, &#x60;RS384&#x60;, &#x60;RS512&#x60;, &#x60;PS256&#x60;, &#x60;PS384&#x60;, &#x60;PS512&#x60;, &#x60;ES256&#x60;, &#x60;ES384&#x60;, and &#x60;ES512&#x60;. Ory rejects client assertions signed with any other algorithm. If you omit this field, Ory requires &#x60;RS256&#x60;. | [optional] [default to undefined]
**tos_uri** | **string** | OAuth 2.0 Client Terms of Service URI  The URL of a human-readable terms of service document for the client that describes a contractual relationship between the end-user and the client that the end-user accepts when authorizing the client. It must use the &#x60;http&#x60; or &#x60;https&#x60; scheme. | [optional] [default to undefined]
**updated_at** | **string** | OAuth 2.0 Client Last Update Date  The time at which the client was last updated. | [optional] [default to undefined]
**userinfo_signed_response_alg** | **string** | OpenID Connect Userinfo Signed Response Algorithm  The algorithm for signing userinfo responses. With &#x60;RS256&#x60;, the userinfo endpoint returns a signed JWT. With &#x60;none&#x60;, the default, it returns the claims as a JSON object with the &#x60;application/json&#x60; content type. Supported values are &#x60;none&#x60; and &#x60;RS256&#x60;. | [optional] [default to undefined]

## Example

```typescript
import { OAuth2Client } from '@ory/client';

const instance: OAuth2Client = {
    access_token_strategy,
    allowed_cors_origins,
    audience,
    authorization_code_grant_access_token_lifespan,
    authorization_code_grant_id_token_lifespan,
    authorization_code_grant_refresh_token_lifespan,
    backchannel_logout_session_required,
    backchannel_logout_uri,
    client_credentials_grant_access_token_lifespan,
    client_id,
    client_name,
    client_secret,
    client_secret_expires_at,
    client_uri,
    contacts,
    created_at,
    device_authorization_grant_access_token_lifespan,
    device_authorization_grant_id_token_lifespan,
    device_authorization_grant_refresh_token_lifespan,
    frontchannel_logout_session_required,
    frontchannel_logout_uri,
    grant_types,
    implicit_grant_access_token_lifespan,
    implicit_grant_id_token_lifespan,
    jwks,
    jwks_uri,
    jwt_bearer_grant_access_token_lifespan,
    logo_uri,
    metadata,
    owner,
    policy_uri,
    post_logout_redirect_uris,
    redirect_uris,
    refresh_token_grant_access_token_lifespan,
    refresh_token_grant_id_token_lifespan,
    refresh_token_grant_refresh_token_lifespan,
    registration_access_token,
    registration_client_uri,
    request_object_signing_alg,
    request_uris,
    response_types,
    scope,
    sector_identifier_uri,
    skip_consent,
    skip_logout_consent,
    subject_type,
    token_endpoint_auth_method,
    token_endpoint_auth_signing_alg,
    tos_uri,
    updated_at,
    userinfo_signed_response_alg,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
