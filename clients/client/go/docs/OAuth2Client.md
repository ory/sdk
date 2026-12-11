# OAuth2Client

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AccessTokenStrategy** | Pointer to **string** | OAuth 2.0 Access Token Strategy  The strategy used to generate access tokens. Valid options are &#x60;jwt&#x60; and &#x60;opaque&#x60;. Ory recommends &#x60;opaque&#x60;, see https://www.ory.com/docs/oauth2-oidc/jwt-access-token. Setting the strategy here overrides the global setting in &#x60;strategies.access_token&#x60;. With &#x60;jwt&#x60;, the &#x60;pairwise&#x60; subject type is not available. Dynamic client registration cannot set this field. | [optional] 
**AllowedCorsOrigins** | Pointer to **[]string** | OAuth 2.0 Client Allowed CORS Origins  One or more origins (scheme://host[:port]) which are allowed to make CORS requests for this client to the public OAuth 2.0 endpoints, such as the token endpoint. These origins are allowed in addition to the server&#39;s CORS origins (&#x60;serve.public.cors.allowed_origins&#x60;). CORS must be enabled on the server (&#x60;serve.public.cors.enabled&#x60;) for this to work. | [optional] 
**Audience** | Pointer to **[]string** | OAuth 2.0 Client Audience  An allow-list defining the audiences this client is allowed to request tokens for. An audience limits the applicability of an OAuth 2.0 Access Token to, for example, certain API endpoints. The value is a list of URLs, which must not contain whitespace.  A requested audience matches an entry if it has the same scheme and host and the same path or a path below it. Other values, such as URNs, must match exactly. With dynamic client registration, an omitted audience is set to the server&#39;s &#x60;oidc.dynamic_client_registration.default_audience&#x60;, and an update that omits it keeps the current value. | [optional] 
**AuthorizationCodeGrantAccessTokenLifespan** | Pointer to **NullableString** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. | [optional] 
**AuthorizationCodeGrantIdTokenLifespan** | Pointer to **NullableString** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. | [optional] 
**AuthorizationCodeGrantRefreshTokenLifespan** | Pointer to **NullableString** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. | [optional] 
**BackchannelLogoutSessionRequired** | Pointer to **bool** | OpenID Connect Back-Channel Logout Session Required  Boolean value specifying whether the RP requires that a sid (session ID) Claim be included in the Logout Token to identify the RP session with the OP when the backchannel_logout_uri is used. If omitted, the default value is false. Ory always includes the &#x60;sid&#x60; claim, so this field has no effect. | [optional] 
**BackchannelLogoutUri** | Pointer to **string** | OpenID Connect Back-Channel Logout URI  RP URL that will cause the RP to log itself out when sent a Logout Token by the OP. | [optional] 
**ClientCredentialsGrantAccessTokenLifespan** | Pointer to **NullableString** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. | [optional] 
**ClientId** | Pointer to **string** | OAuth 2.0 Client ID  The client ID. It is immutable. If you omit it, Ory generates a UUID. Dynamic client registration always generates the ID and ignores a value you send. | [optional] 
**ClientName** | Pointer to **string** | OAuth 2.0 Client Name  The human-readable name of the client to be presented to the end-user during authorization. | [optional] 
**ClientSecret** | Pointer to **string** | OAuth 2.0 Client Secret  The client secret in plain text. Ory stores only a hash of it and returns the secret only in the response to the request that sets it: &#x60;createOAuth2Client&#x60;, &#x60;setOAuth2Client&#x60; and &#x60;patchOAuth2Client&#x60; when they set a new secret, &#x60;rotateOAuth2ClientSecret&#x60;, and &#x60;createOidcDynamicClient&#x60;. If you omit it when you create a client, Ory generates a random secret. The secret must be at least 6 bytes long, and no longer than 72 bytes when the server hashes secrets with bcrypt. Ory does not return the secret of a public client, whose &#x60;token_endpoint_auth_method&#x60; is &#x60;none&#x60;. Dynamic client registration does not accept this field. | [optional] 
**ClientSecretExpiresAt** | Pointer to **int64** | OAuth 2.0 Client Secret Expires At  Client secrets do not expire, so the value is always 0. | [optional] 
**ClientUri** | Pointer to **string** | OAuth 2.0 Client URI  The URL of a web page that provides information about the client. Consent UIs can show it to the end-user as a link. It must use the &#x60;http&#x60; or &#x60;https&#x60; scheme. | [optional] 
**Contacts** | Pointer to **[]string** | OAuth 2.0 Client Contact  An array of strings representing ways to contact people responsible for this client, typically email addresses. | [optional] 
**CreatedAt** | Pointer to **time.Time** | OAuth 2.0 Client Creation Date  The time at which the client was created. | [optional] 
**DeviceAuthorizationGrantAccessTokenLifespan** | Pointer to **NullableString** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. | [optional] 
**DeviceAuthorizationGrantIdTokenLifespan** | Pointer to **NullableString** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. | [optional] 
**DeviceAuthorizationGrantRefreshTokenLifespan** | Pointer to **NullableString** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. | [optional] 
**FrontchannelLogoutSessionRequired** | Pointer to **bool** | OpenID Connect Front-Channel Logout Session Required  Boolean value specifying whether the RP requires that iss (issuer) and sid (session ID) query parameters be included to identify the RP session with the OP when the frontchannel_logout_uri is used. If omitted, the default value is false. Ory always includes both parameters, so this field has no effect. | [optional] 
**FrontchannelLogoutUri** | Pointer to **string** | OpenID Connect Front-Channel Logout URI  RP URL that will cause the RP to log itself out when rendered in an iframe by the OP. An iss (issuer) query parameter and a sid (session ID) query parameter MAY be included by the OP to enable the RP to validate the request and to determine which of the potentially multiple sessions is to be logged out; if either is included, both MUST be. | [optional] 
**GrantTypes** | Pointer to **[]string** | OAuth 2.0 Client Grant Types  An array of OAuth 2.0 grant types the client is allowed to use. Can be one of:  - Client Credentials Grant: &#x60;client_credentials&#x60; - Authorization Code Grant: &#x60;authorization_code&#x60; - OpenID Connect Implicit Grant (deprecated!): &#x60;implicit&#x60; - Refresh Token Grant: &#x60;refresh_token&#x60; - JWT Bearer Grant (RFC 7523): &#x60;urn:ietf:params:oauth:grant-type:jwt-bearer&#x60; - OAuth 2.0 Device Code Grant: &#x60;urn:ietf:params:oauth:grant-type:device_code&#x60; - Resource Owner Password Credentials Grant (deprecated!): &#x60;password&#x60;, if the server supports it  If omitted, the client can only use the Authorization Code Grant. | [optional] 
**ImplicitGrantAccessTokenLifespan** | Pointer to **NullableString** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. | [optional] 
**ImplicitGrantIdTokenLifespan** | Pointer to **NullableString** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. | [optional] 
**Jwks** | Pointer to [**JsonWebKeySet**](JsonWebKeySet.md) |  | [optional] 
**JwksUri** | Pointer to **string** | OAuth 2.0 Client JSON Web Key Set URL  The URL of the client&#39;s JSON Web Key Set. Ory uses its keys to verify the client&#39;s &#x60;private_key_jwt&#x60; client assertions and signed request objects. Set either &#x60;jwks_uri&#x60; or &#x60;jwks&#x60;, not both. Clients that use &#x60;private_key_jwt&#x60; must set one of them. | [optional] 
**JwtBearerGrantAccessTokenLifespan** | Pointer to **NullableString** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. | [optional] 
**LogoUri** | Pointer to **string** | OAuth 2.0 Client Logo URI  The URL of the client&#39;s logo. It must use the &#x60;http&#x60; or &#x60;https&#x60; scheme. | [optional] 
**Metadata** | Pointer to **map[string]interface{}** |  | [optional] 
**Owner** | Pointer to **string** | OAuth 2.0 Client Owner  A free-form string that identifies the owner of the client, for example a team or an organization. | [optional] 
**PolicyUri** | Pointer to **string** | OAuth 2.0 Client Policy URI  The URL of a human-readable privacy policy document that describes how the deployment organization collects, uses, retains, and discloses personal data. It must use the &#x60;http&#x60; or &#x60;https&#x60; scheme. | [optional] 
**PostLogoutRedirectUris** | Pointer to **[]string** | OAuth 2.0 Client Post-Logout Redirect URIs  The URLs to which the client may ask Ory to redirect the end-user&#39;s browser after a logout, using the &#x60;post_logout_redirect_uri&#x60; parameter. Each URL must have the scheme, host, and port of one of the client&#39;s redirect URIs. | [optional] 
**RedirectUris** | Pointer to **[]string** | OAuth 2.0 Client Redirect URIs  The redirect URIs that the client may use in authorization requests. | [optional] 
**RefreshTokenGrantAccessTokenLifespan** | Pointer to **NullableString** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. | [optional] 
**RefreshTokenGrantIdTokenLifespan** | Pointer to **NullableString** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. | [optional] 
**RefreshTokenGrantRefreshTokenLifespan** | Pointer to **NullableString** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. | [optional] 
**RegistrationAccessToken** | Pointer to **string** | OpenID Connect Dynamic Client Registration Access Token  The registration access token for &#x60;getOidcDynamicClient&#x60;, &#x60;setOidcDynamicClient&#x60;, and &#x60;deleteOidcDynamicClient&#x60;. Send it as a bearer token. Ory returns it only when it creates the client, through &#x60;createOidcDynamicClient&#x60; or &#x60;createOAuth2Client&#x60;, and after each &#x60;setOidcDynamicClient&#x60; call, which replaces the previous token. Ory stores only a hash of the token, so you can&#39;t retrieve it later. | [optional] 
**RegistrationClientUri** | Pointer to **string** | OpenID Connect Dynamic Client Registration URL  The URL for getting, updating, or deleting the client with OpenID Connect Dynamic Client Registration. Ory returns it when it creates the client. | [optional] 
**RequestObjectSigningAlg** | Pointer to **string** | OpenID Connect Request Object Signing Algorithm  The algorithm that request objects from this client must be signed with. Ory rejects request objects signed with another algorithm. If empty, Ory accepts any supported algorithm, including &#x60;none&#x60;. | [optional] 
**RequestUris** | Pointer to **[]string** | OpenID Connect Request URIs  The URLs of request objects that the client may pass in the &#x60;request_uri&#x60; authorization parameter. A &#x60;request_uri&#x60; must exactly match one of them. Ory fetches the request object from the URL. | [optional] 
**ResponseTypes** | Pointer to **[]string** | OAuth 2.0 Client Response Types  An array of the OAuth 2.0 response type strings that the client can use at the authorization endpoint. Possible values are:  - &#x60;code&#x60; for Authorization Code Grant. - &#x60;token&#x60; or &#x60;id_token&#x60; or &#x60;token id_token&#x60; for OpenID Connect Implicit Grant (not recommended). - &#x60;code token&#x60; or &#x60;code id_token&#x60; or &#x60;code token id_token&#x60; for OpenID Connect Hybrid Flow (not recommended).  If omitted, the client can only use &#x60;code&#x60;. | [optional] 
**Scope** | Pointer to **string** | OAuth 2.0 Client Scope  A space-separated list of scope values (as described in Section 3.3 of OAuth 2.0 [RFC6749]) that the client can use when requesting access tokens. If omitted, the client gets the scope set in the server&#39;s &#x60;oidc.dynamic_client_registration.default_scope&#x60; configuration, which defaults to &#x60;offline_access offline openid&#x60;. | [optional] 
**SectorIdentifierUri** | Pointer to **string** | OpenID Connect Sector Identifier URI  An HTTPS URL of a JSON file that contains an array of redirect URIs. Ory fetches the file when the client is saved and requires every entry of &#x60;redirect_uris&#x60; to be listed in it. Ory uses the URL to compute pairwise subject identifiers. Pairwise clients with more than one redirect URI must set it. | [optional] 
**SkipConsent** | Pointer to **bool** | Skip Consent  Tells the consent UI to accept consent for this client without asking the end-user. Ory includes the client in the consent request; Ory&#39;s hosted consent UI honors this flag, and a custom consent UI must check &#x60;client.skip_consent&#x60; itself. Only the admin API can set this field. | [optional] 
**SkipLogoutConsent** | Pointer to **bool** | Skip Logout Consent  Tells the logout UI to accept logout requests of this client without asking the end-user. Ory includes the client in the logout request; Ory&#39;s hosted logout UI honors this flag, and a custom logout UI must check &#x60;client.skip_logout_consent&#x60; itself. Only the admin API can set this field. | [optional] 
**SubjectType** | Pointer to **string** | OpenID Connect Subject Type  The subject identifier type of the ID tokens and userinfo responses for this client: &#x60;public&#x60; or &#x60;pairwise&#x60;. The &#x60;subject_types_supported&#x60; Discovery parameter lists the types this server supports. If omitted, &#x60;public&#x60; is used if the server supports it. &#x60;pairwise&#x60; is not available for clients that use JWT access tokens. | [optional] 
**TokenEndpointAuthMethod** | Pointer to **string** | OAuth 2.0 Token Endpoint Authentication Method  Requested Client Authentication method for the Token Endpoint. The options are:  - &#x60;client_secret_basic&#x60;: (default) Send the client ID and secret as HTTP Basic credentials in the &#x60;Authorization&#x60; header, each &#x60;application/x-www-form-urlencoded&#x60; encoded first. - &#x60;client_secret_post&#x60;: Send &#x60;client_id&#x60; and &#x60;client_secret&#x60; as &#x60;application/x-www-form-urlencoded&#x60; parameters in the HTTP body. - &#x60;private_key_jwt&#x60;: Authenticate with a JWT signed with the client&#39;s private key. - &#x60;none&#x60;: Used for public clients (native apps, mobile apps) which cannot keep secrets.  Creating a client with any other method, such as &#x60;client_secret_jwt&#x60;, or changing a client to one fails with &#x60;invalid_client_metadata&#x60;. | [optional] [default to "client_secret_basic"]
**TokenEndpointAuthSigningAlg** | Pointer to **string** | OAuth 2.0 Token Endpoint Signing Algorithm  Requested Client Authentication signing algorithm for the Token Endpoint, used with the &#x60;private_key_jwt&#x60; authentication method. Supported values are &#x60;RS256&#x60;, &#x60;RS384&#x60;, &#x60;RS512&#x60;, &#x60;PS256&#x60;, &#x60;PS384&#x60;, &#x60;PS512&#x60;, &#x60;ES256&#x60;, &#x60;ES384&#x60;, and &#x60;ES512&#x60;. Ory rejects client assertions signed with any other algorithm. If you omit this field, Ory requires &#x60;RS256&#x60;. | [optional] 
**TosUri** | Pointer to **string** | OAuth 2.0 Client Terms of Service URI  The URL of a human-readable terms of service document for the client that describes a contractual relationship between the end-user and the client that the end-user accepts when authorizing the client. It must use the &#x60;http&#x60; or &#x60;https&#x60; scheme. | [optional] 
**UpdatedAt** | Pointer to **time.Time** | OAuth 2.0 Client Last Update Date  The time at which the client was last updated. | [optional] 
**UserinfoSignedResponseAlg** | Pointer to **string** | OpenID Connect Userinfo Signed Response Algorithm  The algorithm for signing userinfo responses. With &#x60;RS256&#x60;, the userinfo endpoint returns a signed JWT. With &#x60;none&#x60;, the default, it returns the claims as a JSON object with the &#x60;application/json&#x60; content type. Supported values are &#x60;none&#x60; and &#x60;RS256&#x60;. | [optional] 

## Methods

### NewOAuth2Client

`func NewOAuth2Client() *OAuth2Client`

NewOAuth2Client instantiates a new OAuth2Client object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOAuth2ClientWithDefaults

`func NewOAuth2ClientWithDefaults() *OAuth2Client`

NewOAuth2ClientWithDefaults instantiates a new OAuth2Client object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAccessTokenStrategy

`func (o *OAuth2Client) GetAccessTokenStrategy() string`

GetAccessTokenStrategy returns the AccessTokenStrategy field if non-nil, zero value otherwise.

### GetAccessTokenStrategyOk

`func (o *OAuth2Client) GetAccessTokenStrategyOk() (*string, bool)`

GetAccessTokenStrategyOk returns a tuple with the AccessTokenStrategy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccessTokenStrategy

`func (o *OAuth2Client) SetAccessTokenStrategy(v string)`

SetAccessTokenStrategy sets AccessTokenStrategy field to given value.

### HasAccessTokenStrategy

`func (o *OAuth2Client) HasAccessTokenStrategy() bool`

HasAccessTokenStrategy returns a boolean if a field has been set.

### GetAllowedCorsOrigins

`func (o *OAuth2Client) GetAllowedCorsOrigins() []string`

GetAllowedCorsOrigins returns the AllowedCorsOrigins field if non-nil, zero value otherwise.

### GetAllowedCorsOriginsOk

`func (o *OAuth2Client) GetAllowedCorsOriginsOk() (*[]string, bool)`

GetAllowedCorsOriginsOk returns a tuple with the AllowedCorsOrigins field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAllowedCorsOrigins

`func (o *OAuth2Client) SetAllowedCorsOrigins(v []string)`

SetAllowedCorsOrigins sets AllowedCorsOrigins field to given value.

### HasAllowedCorsOrigins

`func (o *OAuth2Client) HasAllowedCorsOrigins() bool`

HasAllowedCorsOrigins returns a boolean if a field has been set.

### GetAudience

`func (o *OAuth2Client) GetAudience() []string`

GetAudience returns the Audience field if non-nil, zero value otherwise.

### GetAudienceOk

`func (o *OAuth2Client) GetAudienceOk() (*[]string, bool)`

GetAudienceOk returns a tuple with the Audience field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAudience

`func (o *OAuth2Client) SetAudience(v []string)`

SetAudience sets Audience field to given value.

### HasAudience

`func (o *OAuth2Client) HasAudience() bool`

HasAudience returns a boolean if a field has been set.

### GetAuthorizationCodeGrantAccessTokenLifespan

`func (o *OAuth2Client) GetAuthorizationCodeGrantAccessTokenLifespan() string`

GetAuthorizationCodeGrantAccessTokenLifespan returns the AuthorizationCodeGrantAccessTokenLifespan field if non-nil, zero value otherwise.

### GetAuthorizationCodeGrantAccessTokenLifespanOk

`func (o *OAuth2Client) GetAuthorizationCodeGrantAccessTokenLifespanOk() (*string, bool)`

GetAuthorizationCodeGrantAccessTokenLifespanOk returns a tuple with the AuthorizationCodeGrantAccessTokenLifespan field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthorizationCodeGrantAccessTokenLifespan

`func (o *OAuth2Client) SetAuthorizationCodeGrantAccessTokenLifespan(v string)`

SetAuthorizationCodeGrantAccessTokenLifespan sets AuthorizationCodeGrantAccessTokenLifespan field to given value.

### HasAuthorizationCodeGrantAccessTokenLifespan

`func (o *OAuth2Client) HasAuthorizationCodeGrantAccessTokenLifespan() bool`

HasAuthorizationCodeGrantAccessTokenLifespan returns a boolean if a field has been set.

### SetAuthorizationCodeGrantAccessTokenLifespanNil

`func (o *OAuth2Client) SetAuthorizationCodeGrantAccessTokenLifespanNil(b bool)`

 SetAuthorizationCodeGrantAccessTokenLifespanNil sets the value for AuthorizationCodeGrantAccessTokenLifespan to be an explicit nil

### UnsetAuthorizationCodeGrantAccessTokenLifespan
`func (o *OAuth2Client) UnsetAuthorizationCodeGrantAccessTokenLifespan()`

UnsetAuthorizationCodeGrantAccessTokenLifespan ensures that no value is present for AuthorizationCodeGrantAccessTokenLifespan, not even an explicit nil
### GetAuthorizationCodeGrantIdTokenLifespan

`func (o *OAuth2Client) GetAuthorizationCodeGrantIdTokenLifespan() string`

GetAuthorizationCodeGrantIdTokenLifespan returns the AuthorizationCodeGrantIdTokenLifespan field if non-nil, zero value otherwise.

### GetAuthorizationCodeGrantIdTokenLifespanOk

`func (o *OAuth2Client) GetAuthorizationCodeGrantIdTokenLifespanOk() (*string, bool)`

GetAuthorizationCodeGrantIdTokenLifespanOk returns a tuple with the AuthorizationCodeGrantIdTokenLifespan field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthorizationCodeGrantIdTokenLifespan

`func (o *OAuth2Client) SetAuthorizationCodeGrantIdTokenLifespan(v string)`

SetAuthorizationCodeGrantIdTokenLifespan sets AuthorizationCodeGrantIdTokenLifespan field to given value.

### HasAuthorizationCodeGrantIdTokenLifespan

`func (o *OAuth2Client) HasAuthorizationCodeGrantIdTokenLifespan() bool`

HasAuthorizationCodeGrantIdTokenLifespan returns a boolean if a field has been set.

### SetAuthorizationCodeGrantIdTokenLifespanNil

`func (o *OAuth2Client) SetAuthorizationCodeGrantIdTokenLifespanNil(b bool)`

 SetAuthorizationCodeGrantIdTokenLifespanNil sets the value for AuthorizationCodeGrantIdTokenLifespan to be an explicit nil

### UnsetAuthorizationCodeGrantIdTokenLifespan
`func (o *OAuth2Client) UnsetAuthorizationCodeGrantIdTokenLifespan()`

UnsetAuthorizationCodeGrantIdTokenLifespan ensures that no value is present for AuthorizationCodeGrantIdTokenLifespan, not even an explicit nil
### GetAuthorizationCodeGrantRefreshTokenLifespan

`func (o *OAuth2Client) GetAuthorizationCodeGrantRefreshTokenLifespan() string`

GetAuthorizationCodeGrantRefreshTokenLifespan returns the AuthorizationCodeGrantRefreshTokenLifespan field if non-nil, zero value otherwise.

### GetAuthorizationCodeGrantRefreshTokenLifespanOk

`func (o *OAuth2Client) GetAuthorizationCodeGrantRefreshTokenLifespanOk() (*string, bool)`

GetAuthorizationCodeGrantRefreshTokenLifespanOk returns a tuple with the AuthorizationCodeGrantRefreshTokenLifespan field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthorizationCodeGrantRefreshTokenLifespan

`func (o *OAuth2Client) SetAuthorizationCodeGrantRefreshTokenLifespan(v string)`

SetAuthorizationCodeGrantRefreshTokenLifespan sets AuthorizationCodeGrantRefreshTokenLifespan field to given value.

### HasAuthorizationCodeGrantRefreshTokenLifespan

`func (o *OAuth2Client) HasAuthorizationCodeGrantRefreshTokenLifespan() bool`

HasAuthorizationCodeGrantRefreshTokenLifespan returns a boolean if a field has been set.

### SetAuthorizationCodeGrantRefreshTokenLifespanNil

`func (o *OAuth2Client) SetAuthorizationCodeGrantRefreshTokenLifespanNil(b bool)`

 SetAuthorizationCodeGrantRefreshTokenLifespanNil sets the value for AuthorizationCodeGrantRefreshTokenLifespan to be an explicit nil

### UnsetAuthorizationCodeGrantRefreshTokenLifespan
`func (o *OAuth2Client) UnsetAuthorizationCodeGrantRefreshTokenLifespan()`

UnsetAuthorizationCodeGrantRefreshTokenLifespan ensures that no value is present for AuthorizationCodeGrantRefreshTokenLifespan, not even an explicit nil
### GetBackchannelLogoutSessionRequired

`func (o *OAuth2Client) GetBackchannelLogoutSessionRequired() bool`

GetBackchannelLogoutSessionRequired returns the BackchannelLogoutSessionRequired field if non-nil, zero value otherwise.

### GetBackchannelLogoutSessionRequiredOk

`func (o *OAuth2Client) GetBackchannelLogoutSessionRequiredOk() (*bool, bool)`

GetBackchannelLogoutSessionRequiredOk returns a tuple with the BackchannelLogoutSessionRequired field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackchannelLogoutSessionRequired

`func (o *OAuth2Client) SetBackchannelLogoutSessionRequired(v bool)`

SetBackchannelLogoutSessionRequired sets BackchannelLogoutSessionRequired field to given value.

### HasBackchannelLogoutSessionRequired

`func (o *OAuth2Client) HasBackchannelLogoutSessionRequired() bool`

HasBackchannelLogoutSessionRequired returns a boolean if a field has been set.

### GetBackchannelLogoutUri

`func (o *OAuth2Client) GetBackchannelLogoutUri() string`

GetBackchannelLogoutUri returns the BackchannelLogoutUri field if non-nil, zero value otherwise.

### GetBackchannelLogoutUriOk

`func (o *OAuth2Client) GetBackchannelLogoutUriOk() (*string, bool)`

GetBackchannelLogoutUriOk returns a tuple with the BackchannelLogoutUri field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackchannelLogoutUri

`func (o *OAuth2Client) SetBackchannelLogoutUri(v string)`

SetBackchannelLogoutUri sets BackchannelLogoutUri field to given value.

### HasBackchannelLogoutUri

`func (o *OAuth2Client) HasBackchannelLogoutUri() bool`

HasBackchannelLogoutUri returns a boolean if a field has been set.

### GetClientCredentialsGrantAccessTokenLifespan

`func (o *OAuth2Client) GetClientCredentialsGrantAccessTokenLifespan() string`

GetClientCredentialsGrantAccessTokenLifespan returns the ClientCredentialsGrantAccessTokenLifespan field if non-nil, zero value otherwise.

### GetClientCredentialsGrantAccessTokenLifespanOk

`func (o *OAuth2Client) GetClientCredentialsGrantAccessTokenLifespanOk() (*string, bool)`

GetClientCredentialsGrantAccessTokenLifespanOk returns a tuple with the ClientCredentialsGrantAccessTokenLifespan field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientCredentialsGrantAccessTokenLifespan

`func (o *OAuth2Client) SetClientCredentialsGrantAccessTokenLifespan(v string)`

SetClientCredentialsGrantAccessTokenLifespan sets ClientCredentialsGrantAccessTokenLifespan field to given value.

### HasClientCredentialsGrantAccessTokenLifespan

`func (o *OAuth2Client) HasClientCredentialsGrantAccessTokenLifespan() bool`

HasClientCredentialsGrantAccessTokenLifespan returns a boolean if a field has been set.

### SetClientCredentialsGrantAccessTokenLifespanNil

`func (o *OAuth2Client) SetClientCredentialsGrantAccessTokenLifespanNil(b bool)`

 SetClientCredentialsGrantAccessTokenLifespanNil sets the value for ClientCredentialsGrantAccessTokenLifespan to be an explicit nil

### UnsetClientCredentialsGrantAccessTokenLifespan
`func (o *OAuth2Client) UnsetClientCredentialsGrantAccessTokenLifespan()`

UnsetClientCredentialsGrantAccessTokenLifespan ensures that no value is present for ClientCredentialsGrantAccessTokenLifespan, not even an explicit nil
### GetClientId

`func (o *OAuth2Client) GetClientId() string`

GetClientId returns the ClientId field if non-nil, zero value otherwise.

### GetClientIdOk

`func (o *OAuth2Client) GetClientIdOk() (*string, bool)`

GetClientIdOk returns a tuple with the ClientId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientId

`func (o *OAuth2Client) SetClientId(v string)`

SetClientId sets ClientId field to given value.

### HasClientId

`func (o *OAuth2Client) HasClientId() bool`

HasClientId returns a boolean if a field has been set.

### GetClientName

`func (o *OAuth2Client) GetClientName() string`

GetClientName returns the ClientName field if non-nil, zero value otherwise.

### GetClientNameOk

`func (o *OAuth2Client) GetClientNameOk() (*string, bool)`

GetClientNameOk returns a tuple with the ClientName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientName

`func (o *OAuth2Client) SetClientName(v string)`

SetClientName sets ClientName field to given value.

### HasClientName

`func (o *OAuth2Client) HasClientName() bool`

HasClientName returns a boolean if a field has been set.

### GetClientSecret

`func (o *OAuth2Client) GetClientSecret() string`

GetClientSecret returns the ClientSecret field if non-nil, zero value otherwise.

### GetClientSecretOk

`func (o *OAuth2Client) GetClientSecretOk() (*string, bool)`

GetClientSecretOk returns a tuple with the ClientSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientSecret

`func (o *OAuth2Client) SetClientSecret(v string)`

SetClientSecret sets ClientSecret field to given value.

### HasClientSecret

`func (o *OAuth2Client) HasClientSecret() bool`

HasClientSecret returns a boolean if a field has been set.

### GetClientSecretExpiresAt

`func (o *OAuth2Client) GetClientSecretExpiresAt() int64`

GetClientSecretExpiresAt returns the ClientSecretExpiresAt field if non-nil, zero value otherwise.

### GetClientSecretExpiresAtOk

`func (o *OAuth2Client) GetClientSecretExpiresAtOk() (*int64, bool)`

GetClientSecretExpiresAtOk returns a tuple with the ClientSecretExpiresAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientSecretExpiresAt

`func (o *OAuth2Client) SetClientSecretExpiresAt(v int64)`

SetClientSecretExpiresAt sets ClientSecretExpiresAt field to given value.

### HasClientSecretExpiresAt

`func (o *OAuth2Client) HasClientSecretExpiresAt() bool`

HasClientSecretExpiresAt returns a boolean if a field has been set.

### GetClientUri

`func (o *OAuth2Client) GetClientUri() string`

GetClientUri returns the ClientUri field if non-nil, zero value otherwise.

### GetClientUriOk

`func (o *OAuth2Client) GetClientUriOk() (*string, bool)`

GetClientUriOk returns a tuple with the ClientUri field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientUri

`func (o *OAuth2Client) SetClientUri(v string)`

SetClientUri sets ClientUri field to given value.

### HasClientUri

`func (o *OAuth2Client) HasClientUri() bool`

HasClientUri returns a boolean if a field has been set.

### GetContacts

`func (o *OAuth2Client) GetContacts() []string`

GetContacts returns the Contacts field if non-nil, zero value otherwise.

### GetContactsOk

`func (o *OAuth2Client) GetContactsOk() (*[]string, bool)`

GetContactsOk returns a tuple with the Contacts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContacts

`func (o *OAuth2Client) SetContacts(v []string)`

SetContacts sets Contacts field to given value.

### HasContacts

`func (o *OAuth2Client) HasContacts() bool`

HasContacts returns a boolean if a field has been set.

### GetCreatedAt

`func (o *OAuth2Client) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *OAuth2Client) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *OAuth2Client) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *OAuth2Client) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetDeviceAuthorizationGrantAccessTokenLifespan

`func (o *OAuth2Client) GetDeviceAuthorizationGrantAccessTokenLifespan() string`

GetDeviceAuthorizationGrantAccessTokenLifespan returns the DeviceAuthorizationGrantAccessTokenLifespan field if non-nil, zero value otherwise.

### GetDeviceAuthorizationGrantAccessTokenLifespanOk

`func (o *OAuth2Client) GetDeviceAuthorizationGrantAccessTokenLifespanOk() (*string, bool)`

GetDeviceAuthorizationGrantAccessTokenLifespanOk returns a tuple with the DeviceAuthorizationGrantAccessTokenLifespan field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeviceAuthorizationGrantAccessTokenLifespan

`func (o *OAuth2Client) SetDeviceAuthorizationGrantAccessTokenLifespan(v string)`

SetDeviceAuthorizationGrantAccessTokenLifespan sets DeviceAuthorizationGrantAccessTokenLifespan field to given value.

### HasDeviceAuthorizationGrantAccessTokenLifespan

`func (o *OAuth2Client) HasDeviceAuthorizationGrantAccessTokenLifespan() bool`

HasDeviceAuthorizationGrantAccessTokenLifespan returns a boolean if a field has been set.

### SetDeviceAuthorizationGrantAccessTokenLifespanNil

`func (o *OAuth2Client) SetDeviceAuthorizationGrantAccessTokenLifespanNil(b bool)`

 SetDeviceAuthorizationGrantAccessTokenLifespanNil sets the value for DeviceAuthorizationGrantAccessTokenLifespan to be an explicit nil

### UnsetDeviceAuthorizationGrantAccessTokenLifespan
`func (o *OAuth2Client) UnsetDeviceAuthorizationGrantAccessTokenLifespan()`

UnsetDeviceAuthorizationGrantAccessTokenLifespan ensures that no value is present for DeviceAuthorizationGrantAccessTokenLifespan, not even an explicit nil
### GetDeviceAuthorizationGrantIdTokenLifespan

`func (o *OAuth2Client) GetDeviceAuthorizationGrantIdTokenLifespan() string`

GetDeviceAuthorizationGrantIdTokenLifespan returns the DeviceAuthorizationGrantIdTokenLifespan field if non-nil, zero value otherwise.

### GetDeviceAuthorizationGrantIdTokenLifespanOk

`func (o *OAuth2Client) GetDeviceAuthorizationGrantIdTokenLifespanOk() (*string, bool)`

GetDeviceAuthorizationGrantIdTokenLifespanOk returns a tuple with the DeviceAuthorizationGrantIdTokenLifespan field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeviceAuthorizationGrantIdTokenLifespan

`func (o *OAuth2Client) SetDeviceAuthorizationGrantIdTokenLifespan(v string)`

SetDeviceAuthorizationGrantIdTokenLifespan sets DeviceAuthorizationGrantIdTokenLifespan field to given value.

### HasDeviceAuthorizationGrantIdTokenLifespan

`func (o *OAuth2Client) HasDeviceAuthorizationGrantIdTokenLifespan() bool`

HasDeviceAuthorizationGrantIdTokenLifespan returns a boolean if a field has been set.

### SetDeviceAuthorizationGrantIdTokenLifespanNil

`func (o *OAuth2Client) SetDeviceAuthorizationGrantIdTokenLifespanNil(b bool)`

 SetDeviceAuthorizationGrantIdTokenLifespanNil sets the value for DeviceAuthorizationGrantIdTokenLifespan to be an explicit nil

### UnsetDeviceAuthorizationGrantIdTokenLifespan
`func (o *OAuth2Client) UnsetDeviceAuthorizationGrantIdTokenLifespan()`

UnsetDeviceAuthorizationGrantIdTokenLifespan ensures that no value is present for DeviceAuthorizationGrantIdTokenLifespan, not even an explicit nil
### GetDeviceAuthorizationGrantRefreshTokenLifespan

`func (o *OAuth2Client) GetDeviceAuthorizationGrantRefreshTokenLifespan() string`

GetDeviceAuthorizationGrantRefreshTokenLifespan returns the DeviceAuthorizationGrantRefreshTokenLifespan field if non-nil, zero value otherwise.

### GetDeviceAuthorizationGrantRefreshTokenLifespanOk

`func (o *OAuth2Client) GetDeviceAuthorizationGrantRefreshTokenLifespanOk() (*string, bool)`

GetDeviceAuthorizationGrantRefreshTokenLifespanOk returns a tuple with the DeviceAuthorizationGrantRefreshTokenLifespan field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeviceAuthorizationGrantRefreshTokenLifespan

`func (o *OAuth2Client) SetDeviceAuthorizationGrantRefreshTokenLifespan(v string)`

SetDeviceAuthorizationGrantRefreshTokenLifespan sets DeviceAuthorizationGrantRefreshTokenLifespan field to given value.

### HasDeviceAuthorizationGrantRefreshTokenLifespan

`func (o *OAuth2Client) HasDeviceAuthorizationGrantRefreshTokenLifespan() bool`

HasDeviceAuthorizationGrantRefreshTokenLifespan returns a boolean if a field has been set.

### SetDeviceAuthorizationGrantRefreshTokenLifespanNil

`func (o *OAuth2Client) SetDeviceAuthorizationGrantRefreshTokenLifespanNil(b bool)`

 SetDeviceAuthorizationGrantRefreshTokenLifespanNil sets the value for DeviceAuthorizationGrantRefreshTokenLifespan to be an explicit nil

### UnsetDeviceAuthorizationGrantRefreshTokenLifespan
`func (o *OAuth2Client) UnsetDeviceAuthorizationGrantRefreshTokenLifespan()`

UnsetDeviceAuthorizationGrantRefreshTokenLifespan ensures that no value is present for DeviceAuthorizationGrantRefreshTokenLifespan, not even an explicit nil
### GetFrontchannelLogoutSessionRequired

`func (o *OAuth2Client) GetFrontchannelLogoutSessionRequired() bool`

GetFrontchannelLogoutSessionRequired returns the FrontchannelLogoutSessionRequired field if non-nil, zero value otherwise.

### GetFrontchannelLogoutSessionRequiredOk

`func (o *OAuth2Client) GetFrontchannelLogoutSessionRequiredOk() (*bool, bool)`

GetFrontchannelLogoutSessionRequiredOk returns a tuple with the FrontchannelLogoutSessionRequired field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFrontchannelLogoutSessionRequired

`func (o *OAuth2Client) SetFrontchannelLogoutSessionRequired(v bool)`

SetFrontchannelLogoutSessionRequired sets FrontchannelLogoutSessionRequired field to given value.

### HasFrontchannelLogoutSessionRequired

`func (o *OAuth2Client) HasFrontchannelLogoutSessionRequired() bool`

HasFrontchannelLogoutSessionRequired returns a boolean if a field has been set.

### GetFrontchannelLogoutUri

`func (o *OAuth2Client) GetFrontchannelLogoutUri() string`

GetFrontchannelLogoutUri returns the FrontchannelLogoutUri field if non-nil, zero value otherwise.

### GetFrontchannelLogoutUriOk

`func (o *OAuth2Client) GetFrontchannelLogoutUriOk() (*string, bool)`

GetFrontchannelLogoutUriOk returns a tuple with the FrontchannelLogoutUri field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFrontchannelLogoutUri

`func (o *OAuth2Client) SetFrontchannelLogoutUri(v string)`

SetFrontchannelLogoutUri sets FrontchannelLogoutUri field to given value.

### HasFrontchannelLogoutUri

`func (o *OAuth2Client) HasFrontchannelLogoutUri() bool`

HasFrontchannelLogoutUri returns a boolean if a field has been set.

### GetGrantTypes

`func (o *OAuth2Client) GetGrantTypes() []string`

GetGrantTypes returns the GrantTypes field if non-nil, zero value otherwise.

### GetGrantTypesOk

`func (o *OAuth2Client) GetGrantTypesOk() (*[]string, bool)`

GetGrantTypesOk returns a tuple with the GrantTypes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGrantTypes

`func (o *OAuth2Client) SetGrantTypes(v []string)`

SetGrantTypes sets GrantTypes field to given value.

### HasGrantTypes

`func (o *OAuth2Client) HasGrantTypes() bool`

HasGrantTypes returns a boolean if a field has been set.

### GetImplicitGrantAccessTokenLifespan

`func (o *OAuth2Client) GetImplicitGrantAccessTokenLifespan() string`

GetImplicitGrantAccessTokenLifespan returns the ImplicitGrantAccessTokenLifespan field if non-nil, zero value otherwise.

### GetImplicitGrantAccessTokenLifespanOk

`func (o *OAuth2Client) GetImplicitGrantAccessTokenLifespanOk() (*string, bool)`

GetImplicitGrantAccessTokenLifespanOk returns a tuple with the ImplicitGrantAccessTokenLifespan field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImplicitGrantAccessTokenLifespan

`func (o *OAuth2Client) SetImplicitGrantAccessTokenLifespan(v string)`

SetImplicitGrantAccessTokenLifespan sets ImplicitGrantAccessTokenLifespan field to given value.

### HasImplicitGrantAccessTokenLifespan

`func (o *OAuth2Client) HasImplicitGrantAccessTokenLifespan() bool`

HasImplicitGrantAccessTokenLifespan returns a boolean if a field has been set.

### SetImplicitGrantAccessTokenLifespanNil

`func (o *OAuth2Client) SetImplicitGrantAccessTokenLifespanNil(b bool)`

 SetImplicitGrantAccessTokenLifespanNil sets the value for ImplicitGrantAccessTokenLifespan to be an explicit nil

### UnsetImplicitGrantAccessTokenLifespan
`func (o *OAuth2Client) UnsetImplicitGrantAccessTokenLifespan()`

UnsetImplicitGrantAccessTokenLifespan ensures that no value is present for ImplicitGrantAccessTokenLifespan, not even an explicit nil
### GetImplicitGrantIdTokenLifespan

`func (o *OAuth2Client) GetImplicitGrantIdTokenLifespan() string`

GetImplicitGrantIdTokenLifespan returns the ImplicitGrantIdTokenLifespan field if non-nil, zero value otherwise.

### GetImplicitGrantIdTokenLifespanOk

`func (o *OAuth2Client) GetImplicitGrantIdTokenLifespanOk() (*string, bool)`

GetImplicitGrantIdTokenLifespanOk returns a tuple with the ImplicitGrantIdTokenLifespan field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImplicitGrantIdTokenLifespan

`func (o *OAuth2Client) SetImplicitGrantIdTokenLifespan(v string)`

SetImplicitGrantIdTokenLifespan sets ImplicitGrantIdTokenLifespan field to given value.

### HasImplicitGrantIdTokenLifespan

`func (o *OAuth2Client) HasImplicitGrantIdTokenLifespan() bool`

HasImplicitGrantIdTokenLifespan returns a boolean if a field has been set.

### SetImplicitGrantIdTokenLifespanNil

`func (o *OAuth2Client) SetImplicitGrantIdTokenLifespanNil(b bool)`

 SetImplicitGrantIdTokenLifespanNil sets the value for ImplicitGrantIdTokenLifespan to be an explicit nil

### UnsetImplicitGrantIdTokenLifespan
`func (o *OAuth2Client) UnsetImplicitGrantIdTokenLifespan()`

UnsetImplicitGrantIdTokenLifespan ensures that no value is present for ImplicitGrantIdTokenLifespan, not even an explicit nil
### GetJwks

`func (o *OAuth2Client) GetJwks() JsonWebKeySet`

GetJwks returns the Jwks field if non-nil, zero value otherwise.

### GetJwksOk

`func (o *OAuth2Client) GetJwksOk() (*JsonWebKeySet, bool)`

GetJwksOk returns a tuple with the Jwks field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetJwks

`func (o *OAuth2Client) SetJwks(v JsonWebKeySet)`

SetJwks sets Jwks field to given value.

### HasJwks

`func (o *OAuth2Client) HasJwks() bool`

HasJwks returns a boolean if a field has been set.

### GetJwksUri

`func (o *OAuth2Client) GetJwksUri() string`

GetJwksUri returns the JwksUri field if non-nil, zero value otherwise.

### GetJwksUriOk

`func (o *OAuth2Client) GetJwksUriOk() (*string, bool)`

GetJwksUriOk returns a tuple with the JwksUri field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetJwksUri

`func (o *OAuth2Client) SetJwksUri(v string)`

SetJwksUri sets JwksUri field to given value.

### HasJwksUri

`func (o *OAuth2Client) HasJwksUri() bool`

HasJwksUri returns a boolean if a field has been set.

### GetJwtBearerGrantAccessTokenLifespan

`func (o *OAuth2Client) GetJwtBearerGrantAccessTokenLifespan() string`

GetJwtBearerGrantAccessTokenLifespan returns the JwtBearerGrantAccessTokenLifespan field if non-nil, zero value otherwise.

### GetJwtBearerGrantAccessTokenLifespanOk

`func (o *OAuth2Client) GetJwtBearerGrantAccessTokenLifespanOk() (*string, bool)`

GetJwtBearerGrantAccessTokenLifespanOk returns a tuple with the JwtBearerGrantAccessTokenLifespan field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetJwtBearerGrantAccessTokenLifespan

`func (o *OAuth2Client) SetJwtBearerGrantAccessTokenLifespan(v string)`

SetJwtBearerGrantAccessTokenLifespan sets JwtBearerGrantAccessTokenLifespan field to given value.

### HasJwtBearerGrantAccessTokenLifespan

`func (o *OAuth2Client) HasJwtBearerGrantAccessTokenLifespan() bool`

HasJwtBearerGrantAccessTokenLifespan returns a boolean if a field has been set.

### SetJwtBearerGrantAccessTokenLifespanNil

`func (o *OAuth2Client) SetJwtBearerGrantAccessTokenLifespanNil(b bool)`

 SetJwtBearerGrantAccessTokenLifespanNil sets the value for JwtBearerGrantAccessTokenLifespan to be an explicit nil

### UnsetJwtBearerGrantAccessTokenLifespan
`func (o *OAuth2Client) UnsetJwtBearerGrantAccessTokenLifespan()`

UnsetJwtBearerGrantAccessTokenLifespan ensures that no value is present for JwtBearerGrantAccessTokenLifespan, not even an explicit nil
### GetLogoUri

`func (o *OAuth2Client) GetLogoUri() string`

GetLogoUri returns the LogoUri field if non-nil, zero value otherwise.

### GetLogoUriOk

`func (o *OAuth2Client) GetLogoUriOk() (*string, bool)`

GetLogoUriOk returns a tuple with the LogoUri field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLogoUri

`func (o *OAuth2Client) SetLogoUri(v string)`

SetLogoUri sets LogoUri field to given value.

### HasLogoUri

`func (o *OAuth2Client) HasLogoUri() bool`

HasLogoUri returns a boolean if a field has been set.

### GetMetadata

`func (o *OAuth2Client) GetMetadata() map[string]interface{}`

GetMetadata returns the Metadata field if non-nil, zero value otherwise.

### GetMetadataOk

`func (o *OAuth2Client) GetMetadataOk() (*map[string]interface{}, bool)`

GetMetadataOk returns a tuple with the Metadata field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMetadata

`func (o *OAuth2Client) SetMetadata(v map[string]interface{})`

SetMetadata sets Metadata field to given value.

### HasMetadata

`func (o *OAuth2Client) HasMetadata() bool`

HasMetadata returns a boolean if a field has been set.

### GetOwner

`func (o *OAuth2Client) GetOwner() string`

GetOwner returns the Owner field if non-nil, zero value otherwise.

### GetOwnerOk

`func (o *OAuth2Client) GetOwnerOk() (*string, bool)`

GetOwnerOk returns a tuple with the Owner field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOwner

`func (o *OAuth2Client) SetOwner(v string)`

SetOwner sets Owner field to given value.

### HasOwner

`func (o *OAuth2Client) HasOwner() bool`

HasOwner returns a boolean if a field has been set.

### GetPolicyUri

`func (o *OAuth2Client) GetPolicyUri() string`

GetPolicyUri returns the PolicyUri field if non-nil, zero value otherwise.

### GetPolicyUriOk

`func (o *OAuth2Client) GetPolicyUriOk() (*string, bool)`

GetPolicyUriOk returns a tuple with the PolicyUri field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPolicyUri

`func (o *OAuth2Client) SetPolicyUri(v string)`

SetPolicyUri sets PolicyUri field to given value.

### HasPolicyUri

`func (o *OAuth2Client) HasPolicyUri() bool`

HasPolicyUri returns a boolean if a field has been set.

### GetPostLogoutRedirectUris

`func (o *OAuth2Client) GetPostLogoutRedirectUris() []string`

GetPostLogoutRedirectUris returns the PostLogoutRedirectUris field if non-nil, zero value otherwise.

### GetPostLogoutRedirectUrisOk

`func (o *OAuth2Client) GetPostLogoutRedirectUrisOk() (*[]string, bool)`

GetPostLogoutRedirectUrisOk returns a tuple with the PostLogoutRedirectUris field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPostLogoutRedirectUris

`func (o *OAuth2Client) SetPostLogoutRedirectUris(v []string)`

SetPostLogoutRedirectUris sets PostLogoutRedirectUris field to given value.

### HasPostLogoutRedirectUris

`func (o *OAuth2Client) HasPostLogoutRedirectUris() bool`

HasPostLogoutRedirectUris returns a boolean if a field has been set.

### GetRedirectUris

`func (o *OAuth2Client) GetRedirectUris() []string`

GetRedirectUris returns the RedirectUris field if non-nil, zero value otherwise.

### GetRedirectUrisOk

`func (o *OAuth2Client) GetRedirectUrisOk() (*[]string, bool)`

GetRedirectUrisOk returns a tuple with the RedirectUris field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRedirectUris

`func (o *OAuth2Client) SetRedirectUris(v []string)`

SetRedirectUris sets RedirectUris field to given value.

### HasRedirectUris

`func (o *OAuth2Client) HasRedirectUris() bool`

HasRedirectUris returns a boolean if a field has been set.

### GetRefreshTokenGrantAccessTokenLifespan

`func (o *OAuth2Client) GetRefreshTokenGrantAccessTokenLifespan() string`

GetRefreshTokenGrantAccessTokenLifespan returns the RefreshTokenGrantAccessTokenLifespan field if non-nil, zero value otherwise.

### GetRefreshTokenGrantAccessTokenLifespanOk

`func (o *OAuth2Client) GetRefreshTokenGrantAccessTokenLifespanOk() (*string, bool)`

GetRefreshTokenGrantAccessTokenLifespanOk returns a tuple with the RefreshTokenGrantAccessTokenLifespan field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRefreshTokenGrantAccessTokenLifespan

`func (o *OAuth2Client) SetRefreshTokenGrantAccessTokenLifespan(v string)`

SetRefreshTokenGrantAccessTokenLifespan sets RefreshTokenGrantAccessTokenLifespan field to given value.

### HasRefreshTokenGrantAccessTokenLifespan

`func (o *OAuth2Client) HasRefreshTokenGrantAccessTokenLifespan() bool`

HasRefreshTokenGrantAccessTokenLifespan returns a boolean if a field has been set.

### SetRefreshTokenGrantAccessTokenLifespanNil

`func (o *OAuth2Client) SetRefreshTokenGrantAccessTokenLifespanNil(b bool)`

 SetRefreshTokenGrantAccessTokenLifespanNil sets the value for RefreshTokenGrantAccessTokenLifespan to be an explicit nil

### UnsetRefreshTokenGrantAccessTokenLifespan
`func (o *OAuth2Client) UnsetRefreshTokenGrantAccessTokenLifespan()`

UnsetRefreshTokenGrantAccessTokenLifespan ensures that no value is present for RefreshTokenGrantAccessTokenLifespan, not even an explicit nil
### GetRefreshTokenGrantIdTokenLifespan

`func (o *OAuth2Client) GetRefreshTokenGrantIdTokenLifespan() string`

GetRefreshTokenGrantIdTokenLifespan returns the RefreshTokenGrantIdTokenLifespan field if non-nil, zero value otherwise.

### GetRefreshTokenGrantIdTokenLifespanOk

`func (o *OAuth2Client) GetRefreshTokenGrantIdTokenLifespanOk() (*string, bool)`

GetRefreshTokenGrantIdTokenLifespanOk returns a tuple with the RefreshTokenGrantIdTokenLifespan field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRefreshTokenGrantIdTokenLifespan

`func (o *OAuth2Client) SetRefreshTokenGrantIdTokenLifespan(v string)`

SetRefreshTokenGrantIdTokenLifespan sets RefreshTokenGrantIdTokenLifespan field to given value.

### HasRefreshTokenGrantIdTokenLifespan

`func (o *OAuth2Client) HasRefreshTokenGrantIdTokenLifespan() bool`

HasRefreshTokenGrantIdTokenLifespan returns a boolean if a field has been set.

### SetRefreshTokenGrantIdTokenLifespanNil

`func (o *OAuth2Client) SetRefreshTokenGrantIdTokenLifespanNil(b bool)`

 SetRefreshTokenGrantIdTokenLifespanNil sets the value for RefreshTokenGrantIdTokenLifespan to be an explicit nil

### UnsetRefreshTokenGrantIdTokenLifespan
`func (o *OAuth2Client) UnsetRefreshTokenGrantIdTokenLifespan()`

UnsetRefreshTokenGrantIdTokenLifespan ensures that no value is present for RefreshTokenGrantIdTokenLifespan, not even an explicit nil
### GetRefreshTokenGrantRefreshTokenLifespan

`func (o *OAuth2Client) GetRefreshTokenGrantRefreshTokenLifespan() string`

GetRefreshTokenGrantRefreshTokenLifespan returns the RefreshTokenGrantRefreshTokenLifespan field if non-nil, zero value otherwise.

### GetRefreshTokenGrantRefreshTokenLifespanOk

`func (o *OAuth2Client) GetRefreshTokenGrantRefreshTokenLifespanOk() (*string, bool)`

GetRefreshTokenGrantRefreshTokenLifespanOk returns a tuple with the RefreshTokenGrantRefreshTokenLifespan field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRefreshTokenGrantRefreshTokenLifespan

`func (o *OAuth2Client) SetRefreshTokenGrantRefreshTokenLifespan(v string)`

SetRefreshTokenGrantRefreshTokenLifespan sets RefreshTokenGrantRefreshTokenLifespan field to given value.

### HasRefreshTokenGrantRefreshTokenLifespan

`func (o *OAuth2Client) HasRefreshTokenGrantRefreshTokenLifespan() bool`

HasRefreshTokenGrantRefreshTokenLifespan returns a boolean if a field has been set.

### SetRefreshTokenGrantRefreshTokenLifespanNil

`func (o *OAuth2Client) SetRefreshTokenGrantRefreshTokenLifespanNil(b bool)`

 SetRefreshTokenGrantRefreshTokenLifespanNil sets the value for RefreshTokenGrantRefreshTokenLifespan to be an explicit nil

### UnsetRefreshTokenGrantRefreshTokenLifespan
`func (o *OAuth2Client) UnsetRefreshTokenGrantRefreshTokenLifespan()`

UnsetRefreshTokenGrantRefreshTokenLifespan ensures that no value is present for RefreshTokenGrantRefreshTokenLifespan, not even an explicit nil
### GetRegistrationAccessToken

`func (o *OAuth2Client) GetRegistrationAccessToken() string`

GetRegistrationAccessToken returns the RegistrationAccessToken field if non-nil, zero value otherwise.

### GetRegistrationAccessTokenOk

`func (o *OAuth2Client) GetRegistrationAccessTokenOk() (*string, bool)`

GetRegistrationAccessTokenOk returns a tuple with the RegistrationAccessToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegistrationAccessToken

`func (o *OAuth2Client) SetRegistrationAccessToken(v string)`

SetRegistrationAccessToken sets RegistrationAccessToken field to given value.

### HasRegistrationAccessToken

`func (o *OAuth2Client) HasRegistrationAccessToken() bool`

HasRegistrationAccessToken returns a boolean if a field has been set.

### GetRegistrationClientUri

`func (o *OAuth2Client) GetRegistrationClientUri() string`

GetRegistrationClientUri returns the RegistrationClientUri field if non-nil, zero value otherwise.

### GetRegistrationClientUriOk

`func (o *OAuth2Client) GetRegistrationClientUriOk() (*string, bool)`

GetRegistrationClientUriOk returns a tuple with the RegistrationClientUri field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegistrationClientUri

`func (o *OAuth2Client) SetRegistrationClientUri(v string)`

SetRegistrationClientUri sets RegistrationClientUri field to given value.

### HasRegistrationClientUri

`func (o *OAuth2Client) HasRegistrationClientUri() bool`

HasRegistrationClientUri returns a boolean if a field has been set.

### GetRequestObjectSigningAlg

`func (o *OAuth2Client) GetRequestObjectSigningAlg() string`

GetRequestObjectSigningAlg returns the RequestObjectSigningAlg field if non-nil, zero value otherwise.

### GetRequestObjectSigningAlgOk

`func (o *OAuth2Client) GetRequestObjectSigningAlgOk() (*string, bool)`

GetRequestObjectSigningAlgOk returns a tuple with the RequestObjectSigningAlg field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestObjectSigningAlg

`func (o *OAuth2Client) SetRequestObjectSigningAlg(v string)`

SetRequestObjectSigningAlg sets RequestObjectSigningAlg field to given value.

### HasRequestObjectSigningAlg

`func (o *OAuth2Client) HasRequestObjectSigningAlg() bool`

HasRequestObjectSigningAlg returns a boolean if a field has been set.

### GetRequestUris

`func (o *OAuth2Client) GetRequestUris() []string`

GetRequestUris returns the RequestUris field if non-nil, zero value otherwise.

### GetRequestUrisOk

`func (o *OAuth2Client) GetRequestUrisOk() (*[]string, bool)`

GetRequestUrisOk returns a tuple with the RequestUris field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestUris

`func (o *OAuth2Client) SetRequestUris(v []string)`

SetRequestUris sets RequestUris field to given value.

### HasRequestUris

`func (o *OAuth2Client) HasRequestUris() bool`

HasRequestUris returns a boolean if a field has been set.

### GetResponseTypes

`func (o *OAuth2Client) GetResponseTypes() []string`

GetResponseTypes returns the ResponseTypes field if non-nil, zero value otherwise.

### GetResponseTypesOk

`func (o *OAuth2Client) GetResponseTypesOk() (*[]string, bool)`

GetResponseTypesOk returns a tuple with the ResponseTypes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResponseTypes

`func (o *OAuth2Client) SetResponseTypes(v []string)`

SetResponseTypes sets ResponseTypes field to given value.

### HasResponseTypes

`func (o *OAuth2Client) HasResponseTypes() bool`

HasResponseTypes returns a boolean if a field has been set.

### GetScope

`func (o *OAuth2Client) GetScope() string`

GetScope returns the Scope field if non-nil, zero value otherwise.

### GetScopeOk

`func (o *OAuth2Client) GetScopeOk() (*string, bool)`

GetScopeOk returns a tuple with the Scope field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScope

`func (o *OAuth2Client) SetScope(v string)`

SetScope sets Scope field to given value.

### HasScope

`func (o *OAuth2Client) HasScope() bool`

HasScope returns a boolean if a field has been set.

### GetSectorIdentifierUri

`func (o *OAuth2Client) GetSectorIdentifierUri() string`

GetSectorIdentifierUri returns the SectorIdentifierUri field if non-nil, zero value otherwise.

### GetSectorIdentifierUriOk

`func (o *OAuth2Client) GetSectorIdentifierUriOk() (*string, bool)`

GetSectorIdentifierUriOk returns a tuple with the SectorIdentifierUri field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSectorIdentifierUri

`func (o *OAuth2Client) SetSectorIdentifierUri(v string)`

SetSectorIdentifierUri sets SectorIdentifierUri field to given value.

### HasSectorIdentifierUri

`func (o *OAuth2Client) HasSectorIdentifierUri() bool`

HasSectorIdentifierUri returns a boolean if a field has been set.

### GetSkipConsent

`func (o *OAuth2Client) GetSkipConsent() bool`

GetSkipConsent returns the SkipConsent field if non-nil, zero value otherwise.

### GetSkipConsentOk

`func (o *OAuth2Client) GetSkipConsentOk() (*bool, bool)`

GetSkipConsentOk returns a tuple with the SkipConsent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSkipConsent

`func (o *OAuth2Client) SetSkipConsent(v bool)`

SetSkipConsent sets SkipConsent field to given value.

### HasSkipConsent

`func (o *OAuth2Client) HasSkipConsent() bool`

HasSkipConsent returns a boolean if a field has been set.

### GetSkipLogoutConsent

`func (o *OAuth2Client) GetSkipLogoutConsent() bool`

GetSkipLogoutConsent returns the SkipLogoutConsent field if non-nil, zero value otherwise.

### GetSkipLogoutConsentOk

`func (o *OAuth2Client) GetSkipLogoutConsentOk() (*bool, bool)`

GetSkipLogoutConsentOk returns a tuple with the SkipLogoutConsent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSkipLogoutConsent

`func (o *OAuth2Client) SetSkipLogoutConsent(v bool)`

SetSkipLogoutConsent sets SkipLogoutConsent field to given value.

### HasSkipLogoutConsent

`func (o *OAuth2Client) HasSkipLogoutConsent() bool`

HasSkipLogoutConsent returns a boolean if a field has been set.

### GetSubjectType

`func (o *OAuth2Client) GetSubjectType() string`

GetSubjectType returns the SubjectType field if non-nil, zero value otherwise.

### GetSubjectTypeOk

`func (o *OAuth2Client) GetSubjectTypeOk() (*string, bool)`

GetSubjectTypeOk returns a tuple with the SubjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubjectType

`func (o *OAuth2Client) SetSubjectType(v string)`

SetSubjectType sets SubjectType field to given value.

### HasSubjectType

`func (o *OAuth2Client) HasSubjectType() bool`

HasSubjectType returns a boolean if a field has been set.

### GetTokenEndpointAuthMethod

`func (o *OAuth2Client) GetTokenEndpointAuthMethod() string`

GetTokenEndpointAuthMethod returns the TokenEndpointAuthMethod field if non-nil, zero value otherwise.

### GetTokenEndpointAuthMethodOk

`func (o *OAuth2Client) GetTokenEndpointAuthMethodOk() (*string, bool)`

GetTokenEndpointAuthMethodOk returns a tuple with the TokenEndpointAuthMethod field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTokenEndpointAuthMethod

`func (o *OAuth2Client) SetTokenEndpointAuthMethod(v string)`

SetTokenEndpointAuthMethod sets TokenEndpointAuthMethod field to given value.

### HasTokenEndpointAuthMethod

`func (o *OAuth2Client) HasTokenEndpointAuthMethod() bool`

HasTokenEndpointAuthMethod returns a boolean if a field has been set.

### GetTokenEndpointAuthSigningAlg

`func (o *OAuth2Client) GetTokenEndpointAuthSigningAlg() string`

GetTokenEndpointAuthSigningAlg returns the TokenEndpointAuthSigningAlg field if non-nil, zero value otherwise.

### GetTokenEndpointAuthSigningAlgOk

`func (o *OAuth2Client) GetTokenEndpointAuthSigningAlgOk() (*string, bool)`

GetTokenEndpointAuthSigningAlgOk returns a tuple with the TokenEndpointAuthSigningAlg field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTokenEndpointAuthSigningAlg

`func (o *OAuth2Client) SetTokenEndpointAuthSigningAlg(v string)`

SetTokenEndpointAuthSigningAlg sets TokenEndpointAuthSigningAlg field to given value.

### HasTokenEndpointAuthSigningAlg

`func (o *OAuth2Client) HasTokenEndpointAuthSigningAlg() bool`

HasTokenEndpointAuthSigningAlg returns a boolean if a field has been set.

### GetTosUri

`func (o *OAuth2Client) GetTosUri() string`

GetTosUri returns the TosUri field if non-nil, zero value otherwise.

### GetTosUriOk

`func (o *OAuth2Client) GetTosUriOk() (*string, bool)`

GetTosUriOk returns a tuple with the TosUri field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTosUri

`func (o *OAuth2Client) SetTosUri(v string)`

SetTosUri sets TosUri field to given value.

### HasTosUri

`func (o *OAuth2Client) HasTosUri() bool`

HasTosUri returns a boolean if a field has been set.

### GetUpdatedAt

`func (o *OAuth2Client) GetUpdatedAt() time.Time`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *OAuth2Client) GetUpdatedAtOk() (*time.Time, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *OAuth2Client) SetUpdatedAt(v time.Time)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *OAuth2Client) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.

### GetUserinfoSignedResponseAlg

`func (o *OAuth2Client) GetUserinfoSignedResponseAlg() string`

GetUserinfoSignedResponseAlg returns the UserinfoSignedResponseAlg field if non-nil, zero value otherwise.

### GetUserinfoSignedResponseAlgOk

`func (o *OAuth2Client) GetUserinfoSignedResponseAlgOk() (*string, bool)`

GetUserinfoSignedResponseAlgOk returns a tuple with the UserinfoSignedResponseAlg field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserinfoSignedResponseAlg

`func (o *OAuth2Client) SetUserinfoSignedResponseAlg(v string)`

SetUserinfoSignedResponseAlg sets UserinfoSignedResponseAlg field to given value.

### HasUserinfoSignedResponseAlg

`func (o *OAuth2Client) HasUserinfoSignedResponseAlg() bool`

HasUserinfoSignedResponseAlg returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


