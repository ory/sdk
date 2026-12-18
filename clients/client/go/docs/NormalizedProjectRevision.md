# NormalizedProjectRevision

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AccountExperienceContactUrl** | Pointer to **string** | Holds the URL to the account experience&#39;s Contact page. This governs the \&quot;contact_url\&quot; setting. | [optional] 
**AccountExperienceCustomTranslations** | Pointer to [**[]RevisionAccountExperienceCustomTranslation**](RevisionAccountExperienceCustomTranslation.md) | The Account Experience&#39;s Custom Translations  Contains all Custom Translations for this project. | [optional] 
**AccountExperienceDefaultLocale** | Pointer to **string** | Holds the default locale for the account experience. This governs the \&quot;default_locale\&quot; setting. | [optional] 
**AccountExperienceEnabledLocales** | Pointer to **[]string** | The Account Experience&#39;s Enabled Locales  This governs the locales that are available in the account experience. This governs the \&quot;enabled_locales\&quot; setting. | [optional] 
**AccountExperienceFaviconDark** | Pointer to **string** | Holds the URL to the account experience&#39;s dark theme favicon (currently unused). This governs the \&quot;favicon_dark\&quot; setting. | [optional] 
**AccountExperienceFaviconLight** | Pointer to **string** | Holds the URL to the account experience&#39;s favicon. This governs the \&quot;favicon_light\&quot; setting. | [optional] 
**AccountExperienceHideOryBranding** | Pointer to **bool** | Whether to hide the Ory branding badge on the account experience. This governs the \&quot;hide_ory_branding\&quot; setting. | [optional] 
**AccountExperienceHideRegistrationLink** | Pointer to **bool** | Whether to hide the registration link on the account experience login card. This governs the \&quot;hide_registration_link\&quot; setting. | [optional] 
**AccountExperienceIndexRouteMode** | Pointer to **string** | Controls what the project&#39;s domains serve at their index route \&quot;/\&quot;.  Leave empty to answer \&quot;/\&quot; with a 404 error. Set to \&quot;default_browser_return_url\&quot; to redirect to &#x60;kratos_selfservice_default_browser_return_url&#x60;, or to \&quot;redirect\&quot; to redirect to &#x60;account_experience_index_route_redirect_url&#x60;. This governs the \&quot;index_route.mode\&quot; setting. | [optional] 
**AccountExperienceIndexRouteRedirectUrl** | Pointer to **string** | The target of the index route redirect.  An absolute http(s) URL, or a path on the project&#39;s domain such as &#x60;/ui/login&#x60;. Used when &#x60;account_experience_index_route_mode&#x60; is \&quot;redirect\&quot;. This governs the \&quot;index_route.redirect_url\&quot; setting. | [optional] 
**AccountExperienceLocaleBehavior** | Pointer to **string** | Holds the URL to the account experience&#39;s language behavior.  Can be one of: - &#x60;respect_accept_language&#x60;: Respect the &#x60;Accept-Language&#x60; header. - &#x60;force_default&#x60;: Force the default language. This governs the \&quot;locale_behavior\&quot; setting. | [optional] 
**AccountExperienceLogoDark** | Pointer to **string** | Holds the URL to the account experience&#39;s dark theme logo (currently unused). This governs the \&quot;logo_dark\&quot; setting. | [optional] 
**AccountExperienceLogoLight** | Pointer to **string** | Holds the URL to the account experience&#39;s logo. This governs the \&quot;logo_light\&quot; setting. | [optional] 
**AccountExperiencePrivacyPolicyUrl** | Pointer to **string** | Holds the URL to the account experience&#39;s Privacy Policy page. This governs the \&quot;privacy_policy_url\&quot; setting. | [optional] 
**AccountExperienceShowLastUsedMethod** | Pointer to **bool** | Whether to show a \&quot;Last used\&quot; badge on the social sign-in or SSO button a user chose last time on this device. This governs the \&quot;show_last_used_method\&quot; setting. | [optional] 
**AccountExperienceTermsOfServiceUrl** | Pointer to **string** | Holds the URL to the account experience&#39;s Terms of Service page. This governs the \&quot;terms_of_service_url\&quot; setting. | [optional] 
**AccountExperienceThemeVariablesDark** | Pointer to **string** | Holds the URL to the account experience&#39;s dark theme variables. This governs the \&quot;theme_variables_dark\&quot; setting. | [optional] 
**AccountExperienceThemeVariablesLight** | Pointer to **string** | Holds the URL to the account experience&#39;s light theme variables. This governs the \&quot;theme_variables_light\&quot; setting. | [optional] 
**CreatedAt** | Pointer to **time.Time** | The Project&#39;s Revision Creation Date | [optional] [readonly] 
**DisableAccountExperienceWelcomeScreen** | Pointer to **bool** | Whether to disable the account experience welcome screen, which is hosted under &#x60;/ui/welcome&#x60;. This governs the \&quot;disable_welcome_screen\&quot; setting. | [optional] 
**EnableAxV2** | Pointer to **bool** | Whether the new account experience is enabled and reachable. This governs the \&quot;enable_ax_v2\&quot; setting. | [optional] 
**FeatureFlags** | Pointer to **map[string]bool** | The project&#39;s feature flags. Keys are catalog flag keys such as &#x60;kratos.choose_recovery_address&#x60;. Responses contain every flag with its effective value; requests may set any subset. | [optional] 
**HydraOauth2AllowedTopLevelClaims** | Pointer to **[]string** | A list of custom claims which are allowed to be added top level to the Access Token. They cannot override reserved claims.  This governs the \&quot;oauth2.allowed_top_level_claims\&quot; setting. | [optional] 
**HydraOauth2ClientCredentialsDefaultGrantAllowedScope** | Pointer to **bool** | Automatically grant authorized OAuth2 Scope in OAuth2 Client Credentials Flow.  Each OAuth2 Client is allowed to request a predefined OAuth2 Scope (for example &#x60;read write&#x60;). If this option is enabled, the full scope is automatically granted when performing the OAuth2 Client Credentials flow.  If disabled, the OAuth2 Client has to request the scope in the OAuth2 request by providing the &#x60;scope&#x60; query parameter.  Setting this option to true is common if you need compatibility with MITREid.  This governs the \&quot;oauth2.client_credentials.default_grant_allowed_scope\&quot; setting. | [optional] 
**HydraOauth2ClientIdMetadataDocumentAllowedUrlPatterns** | Pointer to **[]string** | Configures the client ID metadata document URLs Ory Hydra accepts, for example \&quot;https://app.example.com/oauth/client.json\&quot;. The host and the path match exactly, except that the last path segment may be \&quot;*\&quot; for one segment or \&quot;**\&quot; for one or more.  This governs the \&quot;oauth2.client_id_metadata_document.allowed_url_patterns\&quot; setting. | [optional] 
**HydraOauth2ClientIdMetadataDocumentAudience** | Pointer to **[]string** | Configures the audiences an OAuth2 client resolved from a client ID metadata document may request, for example the URL of an MCP server.  This governs the \&quot;oauth2.client_id_metadata_document.audience\&quot; setting. | [optional] 
**HydraOauth2ClientIdMetadataDocumentMode** | Pointer to **string** | Configures which client ID metadata document URLs Ory Hydra accepts as OAuth2 client IDs. \&quot;allowlist\&quot; accepts the URLs matching the allowed URL patterns, and \&quot;open\&quot; accepts any valid URL. Leave empty or \&quot;disabled\&quot; to accept none.  This governs the \&quot;oauth2.client_id_metadata_document.mode\&quot; setting. | [optional] 
**HydraOauth2ClientIdMetadataDocumentScope** | Pointer to **[]string** | Configures the scopes an OAuth2 client resolved from a client ID metadata document may request. Leave empty to keep Ory Hydra&#39;s default, \&quot;openid\&quot; and \&quot;offline_access\&quot;.  This governs the \&quot;oauth2.client_id_metadata_document.scope\&quot; setting. | [optional] 
**HydraOauth2DeviceAuthorizationTokenPollingInterval** | Pointer to **string** | Configures how often a non-interactive device should poll the OAuth 2.0 Device Authorization Grant token endpoint. Purely informational — the value is reported to the device in the \&quot;interval\&quot; response field of the device authorization response. Hydra defaults to 5s when this is left empty.  This is an Enterprise feature.  This governs the \&quot;oauth2.device_authorization.token_polling_interval\&quot; setting. | [optional] 
**HydraOauth2DeviceAuthorizationUserCodeEntropyPreset** | Pointer to **string** | Picks a preset for the OAuth 2.0 Device Authorization Grant user_code length and character set. \&quot;high\&quot; produces the longest codes (most resistant to brute force); \&quot;low\&quot; the shortest (easiest for the end user to read and enter). Leave empty to keep Hydra&#39;s default preset.  This is an Enterprise feature.  This governs the \&quot;oauth2.device_authorization.user_code.entropy_preset\&quot; setting. | [optional] 
**HydraOauth2ExcludeNotBeforeClaim** | Pointer to **bool** | Set to true if you want to omit the &#x60;nbf&#x60; (not valid before) claim in the access token.  This governs the \&quot;oauth2.exclude_not_before_claim\&quot; setting. | [optional] 
**HydraOauth2GrantJwtIatOptional** | Pointer to **bool** | Configures if the issued at (&#x60;iat&#x60;) claim is required in the JSON Web Token (JWT) Profile for OAuth 2.0 Client Authentication and Authorization Grants (RFC7523).  If set to &#x60;false&#x60;, the &#x60;iat&#x60; claim is required. Set this value to &#x60;true&#x60; only after careful consideration.  This governs the \&quot;oauth2.grant.jwt.iat_optional\&quot; setting. | [optional] 
**HydraOauth2GrantJwtJtiOptional** | Pointer to **bool** | Configures if the JSON Web Token ID (&#x60;jti&#x60;) claim is required in the JSON Web Token (JWT) Profile for OAuth 2.0 Client Authentication and Authorization Grants (RFC7523).  If set to &#x60;false&#x60;, the &#x60;jti&#x60; claim is required. Set this value to &#x60;true&#x60; only after careful consideration.  This governs the \&quot;oauth2.grant.jwt.jti_optional\&quot; setting. | [optional] 
**HydraOauth2GrantJwtMaxTtl** | Pointer to **string** | Configures what the maximum age of a JWT assertion used in the JSON Web Token (JWT) Profile for OAuth 2.0 Client Authentication and Authorization Grants (RFC7523) can be.  This feature uses the &#x60;exp&#x60; claim and &#x60;iat&#x60; claim to calculate assertion age. Assertions exceeding the max age will be denied.  Useful as a safety measure and recommended to keep below 720h.  This governs the \&quot;oauth2.grant.jwt.max_ttl\&quot; setting. | [optional] [default to "720h"]
**HydraOauth2GrantJwtOmitAssertionAudience** | Pointer to **bool** | Configures whether the audience (&#x60;aud&#x60;) claim from the assertion JSON Web Token (JWT) in the JWT Profile for OAuth 2.0 Client Authentication and Authorization Grants (RFC7523) is omitted from the resulting access token.  When set to &#x60;true&#x60; (the default for new projects), the audience values from the inbound assertion JWT are not granted in the access token. Set to &#x60;false&#x60; to copy the assertion audience into the access token (the legacy behavior).  This governs the \&quot;oauth2.grant.jwt.omit_assertion_audience\&quot; setting. | [optional] 
**HydraOauth2GrantRefreshTokenRotationGracePeriod** | Pointer to **string** | Configures the OAuth2 Grant Refresh Token Rotation Grace Period  If set to &#x60;null&#x60; or &#x60;\&quot;0s\&quot;&#x60;, the graceful refresh token rotation is disabled.  This governs the \&quot;oauth2.grant.refresh_token.rotation_grace_period\&quot; setting. | [optional] 
**HydraOauth2GrantRefreshTokenRotationGraceReuseCount** | Pointer to **int64** | Configures the OAuth2 Grant Refresh Token Rotation Grace Reuse Count.  The maximum number of times a refresh token can be reused within the grace period. If set to &#x60;null&#x60; or &#x60;0&#x60;, the limit is disabled.  This governs the \&quot;oauth2.grant.refresh_token.rotation_grace_reuse_count\&quot; setting. | [optional] 
**HydraOauth2MirrorTopLevelClaims** | Pointer to **bool** | Set to false if you don&#39;t want to mirror custom claims under &#39;ext&#39;.  This governs the \&quot;oauth2.mirror_top_level_claims\&quot; setting. | [optional] 
**HydraOauth2PkceEnforced** | Pointer to **bool** | Configures whether PKCE should be enforced for all OAuth2 Clients.  This governs the \&quot;oauth2.pkce.enforced\&quot; setting. | [optional] 
**HydraOauth2PkceEnforcedForPublicClients** | Pointer to **bool** | Configures whether PKCE should be enforced for OAuth2 Clients without a client secret (public clients).  This governs the \&quot;oauth2.pkce.enforced_for_public_clients\&quot; setting. | [optional] 
**HydraOauth2PreserveExtClaims** | Pointer to **bool** | Set to true to keep custom claims that are not promoted to the top level in the &#39;ext&#39; claim. Only applies when mirror_top_level_claims is false.  This governs the \&quot;oauth2.preserve_ext_claims\&quot; setting. | [optional] 
**HydraOauth2RefreshTokenHook** | Pointer to **string** | Sets the Refresh Token Hook Endpoint. If set this endpoint will be called during the OAuth2 Token Refresh grant update the OAuth2 Access Token claims.  This governs the \&quot;oauth2.refresh_token_hook\&quot; setting. | [optional] 
**HydraOauth2TokenHook** | Pointer to **string** | Sets the token hook endpoint for all grant types. If set it will be called while providing token to customize claims.  This governs the \&quot;oauth2.token_hook.url\&quot; setting. | [optional] 
**HydraOauth2TokenPrefix** | Pointer to **string** | Sets a per-project Access Token, Refresh Token, and Authorization Code prefix. The literal \&quot;%s\&quot; is replaced at issuance time with the token kind: \&quot;at\&quot; (access token), \&quot;rt\&quot; (refresh token), or \&quot;ac\&quot; (authorization code). For example, \&quot;acme_%s_\&quot; yields \&quot;acme_at_…\&quot;, \&quot;acme_rt_…\&quot;, and \&quot;acme_ac_…\&quot;.  Must be a fmt.Sprintf template with exactly one \&quot;%s\&quot; substitution. The rendered prefix may contain only ASCII letters, digits, and underscores — no other \&quot;%\&quot; directives (\&quot;%d\&quot;, \&quot;%%\&quot;, positional or width-flagged verbs), no hyphens, dots, slashes, whitespace, quotes, or non-ASCII characters. Leave empty to keep the default \&quot;ory_%s_\&quot; prefix.  This is an Enterprise feature.  This governs the \&quot;oauth2.token_prefix\&quot; setting. | [optional] 
**HydraOidcDynamicClientRegistrationDefaultAudience** | Pointer to **[]string** | The audience allow list assigned during OpenID Connect Dynamic Client Registration when audience is omitted or null. An explicit audience, including an empty list, takes precedence. Defaults apply only during registration.  This governs the \&quot;oidc.dynamic_client_registration.default_audience\&quot; setting. | [optional] 
**HydraOidcDynamicClientRegistrationDefaultScope** | Pointer to **[]string** | The OpenID Connect Dynamic Client Registration specification has no concept of whitelisting OAuth 2.0 Scope. If you want to expose Dynamic Client Registration, you should set the default scope enabled for newly registered clients. Keep in mind that users can overwrite this default by setting the \&quot;scope\&quot; key in the registration payload, effectively disabling the concept of whitelisted scopes.  This governs the \&quot;oidc.dynamic_client_registration.default_scope\&quot; setting. | [optional] 
**HydraOidcDynamicClientRegistrationEnabled** | Pointer to **bool** | Configures OpenID Connect Dynamic Client Registration.  This governs the \&quot;oidc.dynamic_client_registration.enabled\&quot; setting. | [optional] 
**HydraOidcSubjectIdentifiersPairwiseSalt** | Pointer to **string** | Configures OpenID Connect Discovery and overwrites the pairwise algorithm  This governs the \&quot;oidc.subject_identifiers.pairwise_salt\&quot; setting. | [optional] 
**HydraOidcSubjectIdentifiersSupportedTypes** | Pointer to **[]string** | Configures OpenID Connect Discovery and overwrites the list of Subject Identifier Algorithms to enable.  This governs the \&quot;oidc.subject_identifiers.supported_types\&quot; setting. | [optional] 
**HydraSecretsCookie** | Pointer to **[]string** | Configures the Ory Hydra Cookie Secret  This governs the \&quot;secrets.cookie\&quot; setting. | [optional] 
**HydraSecretsPagination** | Pointer to **[]string** | Configures the Ory Hydra Pagination Secret  This governs the \&quot;secrets.pagination\&quot; setting. | [optional] 
**HydraSecretsSystem** | Pointer to **[]string** | Configures the Ory Hydra System Secret  This governs the \&quot;secrets.system\&quot; setting. | [optional] 
**HydraServeCookiesSameSiteLegacyWorkaround** | Pointer to **bool** | Configures the Ory Hydra Cookie Same Site Legacy Workaround  This governs the \&quot;serve.cookies.same_site_legacy_workaround\&quot; setting. | [optional] 
**HydraServeCookiesSameSiteMode** | Pointer to **string** | Configures the Ory Hydra Cookie Same Site Mode  This governs the \&quot;serve.cookies.same_site_mode\&quot; setting. | [optional] 
**HydraStrategiesAccessToken** | Pointer to **string** | Defines access token type  This governs the \&quot;strategies.access_token\&quot; setting. opaque Oauth2AccessTokenStrategyOpaque jwt Oauth2AccessTokenStrategyJwt | [optional] [default to "opaque"]
**HydraStrategiesJwtScopeClaim** | Pointer to **string** | Define the claim to use as the scope in the access token.  This governs the \&quot;strategies.jwt.scope_claim\&quot; setting.  - list: The scope claim is an array of strings named &#x60;scope&#x60;: &#x60;{ \&quot;scope\&quot;: [\&quot;read\&quot;, \&quot;write\&quot;] }&#x60; - string: The scope claim is a space delimited list of strings named &#x60;scp&#x60;: &#x60;{ \&quot;scp\&quot;: \&quot;read write\&quot; }&#x60; - both: The scope claim is both a space delimited list and an array of strings named &#x60;scope&#x60; and &#x60;scp&#x60;: &#x60;{ \&quot;scope\&quot;: [\&quot;read\&quot;, \&quot;write\&quot;], \&quot;scp\&quot;: \&quot;read write\&quot; }&#x60; list OAuth2JWTScopeClaimList string OAuth2JWTScopeClaimString both OAuth2JWTScopeClaimBoth | [optional] [default to "list"]
**HydraStrategiesScope** | Pointer to **string** | Defines how scopes are matched. For more details have a look at https://github.com/ory/fosite#scopes  This governs the \&quot;strategies.scope\&quot; setting. exact Oauth2ScopeStrategyExact wildcard Oauth2ScopeStrategyWildcard | [optional] [default to "wildcard"]
**HydraTtlAccessToken** | Pointer to **string** | This governs the \&quot;ttl.access_token\&quot; setting. | [optional] [default to "30m"]
**HydraTtlAuthCode** | Pointer to **string** | Configures how long refresh tokens are valid.  Set to -1 for refresh tokens to never expire. This is not recommended!  This governs the \&quot;ttl.auth_code\&quot; setting. | [optional] [default to "720h"]
**HydraTtlDeviceUserCode** | Pointer to **string** | Configures how long the device_code and user_code in the OAuth 2.0 Device Authorization Grant remain valid. Larger values mean more database storage; shorter values mean users have less time to complete the second-device verification. Hydra defaults to 10m when this is left empty.  This is an Enterprise feature.  This governs the \&quot;ttl.device_user_code\&quot; setting. | [optional] 
**HydraTtlIdToken** | Pointer to **string** | This governs the \&quot;ttl.id_token\&quot; setting. | [optional] [default to "30m"]
**HydraTtlLoginConsentRequest** | Pointer to **string** | Configures how long a user login and consent flow may take.  This governs the \&quot;ttl.login_consent_request\&quot; setting. | [optional] [default to "30m"]
**HydraTtlRefreshToken** | Pointer to **string** | Configures how long refresh tokens are valid.  Set to -1 for refresh tokens to never expire. This is not recommended!  This governs the \&quot;ttl.refresh_token\&quot; setting. | [optional] [default to "720h"]
**HydraUrlsConsent** | Pointer to **string** | Sets the OAuth2 Consent Endpoint URL of the OAuth2 User Login &amp; Consent flow.  Defaults to the Ory Account Experience if left empty.  This governs the \&quot;urls.consent\&quot; setting. | [optional] 
**HydraUrlsDeviceSuccess** | Pointer to **string** | Sets the URL the user is redirected to after successfully completing the OAuth 2.0 Device Authorization Grant user verification step. Defaults to the Ory Account Experience fallback page if left empty.  This is an Enterprise feature.  This governs the \&quot;urls.device.success\&quot; setting. | [optional] 
**HydraUrlsDeviceVerification** | Pointer to **string** | Sets the URL of the user verification page for the OAuth 2.0 Device Authorization Grant (RFC 8628). End users are redirected to this URL to enter the user_code shown on their device. Defaults to the Ory Account Experience fallback page if left empty.  This is an Enterprise feature.  This governs the \&quot;urls.device.verification\&quot; setting. | [optional] 
**HydraUrlsError** | Pointer to **string** | Sets the OAuth2 Error URL of the OAuth2 User Login &amp; Consent flow.  Defaults to the Ory Account Experience if left empty.  This governs the \&quot;urls.error\&quot; setting. | [optional] 
**HydraUrlsLogin** | Pointer to **string** | Sets the OAuth2 Login Endpoint URL of the OAuth2 User Login &amp; Consent flow.  Defaults to the Ory Account Experience if left empty.  This governs the \&quot;urls.login\&quot; setting. | [optional] 
**HydraUrlsLogout** | Pointer to **string** | Sets the logout endpoint.  Defaults to the Ory Account Experience if left empty.  This governs the \&quot;urls.logout\&quot; setting. | [optional] 
**HydraUrlsPostLogoutRedirect** | Pointer to **string** | When an OAuth2-related user agent requests to log out, they will be redirected to this url afterwards per default.  Defaults to the Ory Account Experience in development and your application in production mode when a custom domain is connected.  This governs the \&quot;urls.post_logout_redirect\&quot; setting. | [optional] 
**HydraUrlsRegistration** | Pointer to **string** | Sets the OAuth2 Registration Endpoint URL of the OAuth2 User Login &amp; Consent flow.  Defaults to the Ory Account Experience if left empty.  This governs the \&quot;urls.registration\&quot; setting. | [optional] 
**HydraUrlsSelfIssuer** | Pointer to **string** | This value will be used as the issuer in access and ID tokens. It must be specified and using HTTPS protocol, unless the development mode is enabled.  On the Ory Network it will be very rare that you want to modify this value. If left empty, it will default to the correct value for the Ory Network.  This governs the \&quot;urls.self.issuer\&quot; setting. | [optional] 
**HydraWebfingerJwksBroadcastKeys** | Pointer to **[]string** | A list of JSON Web Keys that should be exposed at that endpoint. This is usually the public key for verifying OpenID Connect ID Tokens. However, you might want to add additional keys here as well.  This governs the \&quot;webfinger.jwks.broadcast_keys\&quot; setting. | [optional] 
**HydraWebfingerOidcDiscoveryAuthUrl** | Pointer to **string** | Configures OpenID Connect Discovery and overwrites the OAuth2 Authorization URL.  This governs the \&quot;webfinger.oidc_discovery.auth_url\&quot; setting. | [optional] 
**HydraWebfingerOidcDiscoveryClientRegistrationUrl** | Pointer to **string** | Configures OpenID Connect Discovery and overwrites the OpenID Connect Dynamic Client Registration Endpoint.  This governs the \&quot;webfinger.oidc_discovery.client_registration_url\&quot; setting. | [optional] 
**HydraWebfingerOidcDiscoveryDeviceAuthorizationUrl** | Pointer to **string** | Override the OAuth 2.0 Device Authorization Endpoint URL that is advertised in the OpenID Connect discovery document (/.well-known/openid-configuration). Defaults to the project&#39;s public base URL + /oauth2/device/auth.  This is an Enterprise feature.  This governs the \&quot;webfinger.oidc_discovery.device_authorization_url\&quot; setting. | [optional] 
**HydraWebfingerOidcDiscoveryJwksUrl** | Pointer to **string** | Configures OpenID Connect Discovery and overwrites the JWKS URL.  This governs the \&quot;webfinger.oidc_discovery.jwks_url\&quot; setting. | [optional] 
**HydraWebfingerOidcDiscoverySupportedClaims** | Pointer to **[]string** | Configures OpenID Connect Discovery and overwrites a list of supported claims to be broadcasted. Claim \&quot;sub\&quot; is always included.  This governs the \&quot;webfinger.oidc_discovery.supported_claims\&quot; setting. | [optional] 
**HydraWebfingerOidcDiscoverySupportedScope** | Pointer to **[]string** | Configures OpenID Connect Discovery and overwrites the scope OAuth 2.0 Clients may request. Scope &#x60;offline&#x60;, &#x60;offline_access&#x60;, and &#x60;openid&#x60; are always included.  This governs the \&quot;webfinger.oidc_discovery.supported_scope\&quot; setting. | [optional] 
**HydraWebfingerOidcDiscoveryTokenUrl** | Pointer to **string** | Configures OpenID Connect Discovery and overwrites the OAuth2 Token URL.  This governs the \&quot;webfinger.oidc_discovery.token_url\&quot; setting. | [optional] 
**HydraWebfingerOidcDiscoveryUserinfoUrl** | Pointer to **string** | Configures OpenID Connect Discovery and overwrites userinfo endpoint to be advertised at the OpenID Connect Discovery endpoint /.well-known/openid-configuration. Defaults to Ory Hydra&#39;s userinfo endpoint at /userinfo. Set this value if you want to handle this endpoint yourself.  This governs the \&quot;webfinger.oidc_discovery.userinfo_url\&quot; setting. | [optional] 
**Id** | Pointer to **string** | The revision ID. | [optional] [readonly] 
**KetoFeatureFlagsStrictMode** | Pointer to **bool** | Configures Keto&#39;s strict mode.  This governs the \&quot;feature_flags.strict_mode\&quot; setting. | [optional] 
**KetoNamespaceConfiguration** | Pointer to **string** | The Revisions&#39; Keto Namespace Configuration  The string is a URL pointing to an OPL file with the configuration.  This governs the \&quot;namespaces.location\&quot; setting. | [optional] 
**KetoNamespaces** | Pointer to [**[]KetoNamespace**](KetoNamespace.md) |  | [optional] 
**KetoSecretsPagination** | Pointer to **[]string** | Configures Keto&#39;s pagination secrets.  This governs the \&quot;secrets.pagination\&quot; setting. | [optional] 
**KetoStrictModeReadonly** | Pointer to **bool** | When true, strict mode is locked: changes to it are rejected from any client (API, Console, config import), and the Console hides the toggle. NULL and false mean strict mode can be changed (existing projects during migration). New projects are created with this set to true, permanently enabling strict mode. This flag is backoffice metadata and is not part of the rendered Keto configuration. | [optional] 
**KratosCookiesSameSite** | Pointer to **string** | Configures the Ory Kratos Cookie SameSite Attribute  This governs the \&quot;cookies.same_site\&quot; setting. | [optional] 
**KratosCourierChannels** | Pointer to [**[]NormalizedProjectRevisionCourierChannel**](NormalizedProjectRevisionCourierChannel.md) |  | [optional] 
**KratosCourierDeliveryStrategy** | Pointer to **string** | The delivery strategy to use when sending emails  This governs the \&quot;courier.delivery_strategy\&quot; setting.  - &#x60;smtp&#x60;: Use SMTP server - &#x60;http&#x60;: Use the built in HTTP client to send the email to some remote service | [optional] [default to "smtp"]
**KratosCourierHttpRequestConfigAuthApiKeyIn** | Pointer to **string** | The location of the API key to use in the HTTP email sending service&#39;s authentication  - &#x60;header&#x60;: Send the key value pair as a header - &#x60;cookie&#x60;: Send the key value pair as a cookie This governs the \&quot;courier.http.request_config.auth.config.in\&quot; setting. | [optional] 
**KratosCourierHttpRequestConfigAuthApiKeyName** | Pointer to **string** | The name of the API key to use in the HTTP email sending service&#39;s authentication  This governs the \&quot;courier.http.request_config.auth.config.name\&quot; setting. | [optional] 
**KratosCourierHttpRequestConfigAuthApiKeyValue** | Pointer to **string** | The value of the API key to use in the HTTP email sending service&#39;s authentication  This governs the \&quot;courier.http.request_config.auth.config.value\&quot; setting. | [optional] 
**KratosCourierHttpRequestConfigAuthBasicAuthPassword** | Pointer to **string** | The password to use for basic auth in the HTTP email sending service&#39;s authentication  This governs the \&quot;courier.http.request_config.auth.config.password\&quot; setting. | [optional] 
**KratosCourierHttpRequestConfigAuthBasicAuthUser** | Pointer to **string** | The user to use for basic auth in the HTTP email sending service&#39;s authentication  This governs the \&quot;courier.http.request_config.auth.config.user\&quot; setting. | [optional] 
**KratosCourierHttpRequestConfigAuthType** | Pointer to **string** | The authentication type to use while contacting the remote HTTP email sending service  This governs the \&quot;courier.http.request_config.auth.type\&quot; setting.  - &#x60;basic_auth&#x60;: Use Basic Authentication - &#x60;api_key&#x60;: Use API Key Authentication in a header or cookie | [optional] [default to "empty (no authentication)"]
**KratosCourierHttpRequestConfigBody** | Pointer to **string** | The Jsonnet template to generate the body to send to the remote HTTP email sending service  Should be valid Jsonnet and base64 encoded  This governs the \&quot;courier.http.request_config.body\&quot; setting. | [optional] 
**KratosCourierHttpRequestConfigHeaders** | Pointer to **map[string]interface{}** | Any additional headers to send to the remote HTTP email sending service  This governs the \&quot;courier.http.request_config.headers\&quot; setting. | [optional] 
**KratosCourierHttpRequestConfigMethod** | Pointer to **string** | The http METHOD to use when calling the remote HTTP email sending service  This governs the \&quot;courier.http.request_config.method\&quot; setting. | [optional] [default to "POST"]
**KratosCourierHttpRequestConfigUrl** | Pointer to **string** | The URL of the remote HTTP email sending service  This governs the \&quot;courier.http.request_config.url\&quot; setting. | [optional] 
**KratosCourierSmtpConnectionUri** | Pointer to **string** | Configures the Ory Kratos SMTP Connection URI  This governs the \&quot;courier.smtp.connection_uri\&quot; setting. | [optional] 
**KratosCourierSmtpFromAddress** | Pointer to **string** | Configures the Ory Kratos SMTP From Address  This governs the \&quot;courier.smtp.from_address\&quot; setting. | [optional] 
**KratosCourierSmtpFromName** | Pointer to **string** | Configures the Ory Kratos SMTP From Name  This governs the \&quot;courier.smtp.from_name\&quot; setting. | [optional] 
**KratosCourierSmtpHeaders** | Pointer to **map[string]interface{}** | Configures the Ory Kratos SMTP Connection Headers  This governs the \&quot;courier.smtp.headers\&quot; setting. | [optional] 
**KratosCourierSmtpLocalName** | Pointer to **string** | Configures the local_name to use in SMTP connections  This governs the \&quot;courier.smtp.local_name\&quot; setting. | [optional] 
**KratosCourierTemplatesLoginCodeValidEmailBodyHtml** | Pointer to **string** | Configures the Ory Kratos Valid Login via Code Email Body HTML Template  This governs the \&quot;courier.templates.login_code.valid.email.body.html\&quot; setting. | [optional] 
**KratosCourierTemplatesLoginCodeValidEmailBodyPlaintext** | Pointer to **string** | Configures the Ory Kratos Valid Login via Code Email Body Plaintext Template  This governs the \&quot;courier.templates.login_code.valid.email.body.plaintext\&quot; setting. | [optional] 
**KratosCourierTemplatesLoginCodeValidEmailSubject** | Pointer to **string** | Configures the Ory Kratos Valid Login via Code Email Subject Template  This governs the \&quot;courier.templates.login_code.valid.email.subject\&quot; setting. | [optional] 
**KratosCourierTemplatesLoginCodeValidSmsBodyPlaintext** | Pointer to **string** | Configures the Ory Kratos Valid Login via Code SMS plain text body  This governs the \&quot;courier.templates.login_code.valid.sms.body.plaintext\&quot; setting. | [optional] 
**KratosCourierTemplatesRecoveryCodeInvalidEmailBodyHtml** | Pointer to **string** | Configures the Ory Kratos Invalid Recovery via Code Email Body HTML Template  This governs the \&quot;courier.templates.recovery_code.invalid.email.body.html\&quot; setting. | [optional] 
**KratosCourierTemplatesRecoveryCodeInvalidEmailBodyPlaintext** | Pointer to **string** | Configures the Ory Kratos Invalid Recovery via Code Email Body Plaintext Template  This governs the \&quot;courier.templates.recovery_code.invalid.email.body.plaintext\&quot; setting. | [optional] 
**KratosCourierTemplatesRecoveryCodeInvalidEmailSubject** | Pointer to **string** | Configures the Ory Kratos Invalid Recovery via Code Email Subject Template  This governs the \&quot;courier.templates.recovery_code.invalid.email.subject\&quot; setting. | [optional] 
**KratosCourierTemplatesRecoveryCodeValidEmailBodyHtml** | Pointer to **string** | Configures the Ory Kratos Valid Recovery via Code Email Body HTML Template  This governs the \&quot;courier.templates.recovery_code.valid.email.body.html\&quot; setting. | [optional] 
**KratosCourierTemplatesRecoveryCodeValidEmailBodyPlaintext** | Pointer to **string** | Configures the Ory Kratos Valid Recovery via Code Email Body Plaintext Template  This governs the \&quot;courier.templates.recovery_code.valid.email.body.plaintext\&quot; setting. | [optional] 
**KratosCourierTemplatesRecoveryCodeValidEmailSubject** | Pointer to **string** | Configures the Ory Kratos Valid Recovery via Code Email Subject Template  This governs the \&quot;courier.templates.recovery_code.valid.email.subject\&quot; setting. | [optional] 
**KratosCourierTemplatesRecoveryInvalidEmailBodyHtml** | Pointer to **string** | Configures the Ory Kratos Invalid Recovery Email Body HTML Template  This governs the \&quot;courier.templates.recovery.invalid.email.body.html\&quot; setting. | [optional] 
**KratosCourierTemplatesRecoveryInvalidEmailBodyPlaintext** | Pointer to **string** | Configures the Ory Kratos Invalid Recovery Email Body Plaintext Template  This governs the \&quot;courier.templates.recovery.invalid.email.body.plaintext\&quot; setting. | [optional] 
**KratosCourierTemplatesRecoveryInvalidEmailSubject** | Pointer to **string** | Configures the Ory Kratos Invalid Recovery Email Subject Template  This governs the \&quot;courier.templates.recovery.invalid.email.subject\&quot; setting. | [optional] 
**KratosCourierTemplatesRecoveryValidEmailBodyHtml** | Pointer to **string** | Configures the Ory Kratos Valid Recovery Email Body HTML Template  This governs the \&quot;courier.templates.recovery.valid.email.body.html\&quot; setting. | [optional] 
**KratosCourierTemplatesRecoveryValidEmailBodyPlaintext** | Pointer to **string** | Configures the Ory Kratos Valid Recovery Email Body Plaintext Template  This governs the \&quot;courier.templates.recovery.valid.email.body.plaintext\&quot; setting. | [optional] 
**KratosCourierTemplatesRecoveryValidEmailSubject** | Pointer to **string** | Configures the Ory Kratos Valid Recovery Email Subject Template  This governs the \&quot;courier.templates.recovery.valid.email.subject\&quot; setting. | [optional] 
**KratosCourierTemplatesRegistrationCodeValidEmailBodyHtml** | Pointer to **string** | Configures the Ory Kratos Valid Registration via Code Email Body HTML Template  This governs the \&quot;courier.templates.registration_code.valid.email.body.html\&quot; setting. | [optional] 
**KratosCourierTemplatesRegistrationCodeValidEmailBodyPlaintext** | Pointer to **string** | Configures the Ory Kratos Valid Registration via Code Email Body Plaintext Template  This governs the \&quot;courier.templates.registration_code.valid.email.body.plaintext\&quot; setting. | [optional] 
**KratosCourierTemplatesRegistrationCodeValidEmailSubject** | Pointer to **string** | Configures the Ory Kratos Valid Registration via Code Email Subject Template  This governs the \&quot;courier.templates.registration_code.valid.email.subject\&quot; setting. | [optional] 
**KratosCourierTemplatesRegistrationCodeValidSmsBodyPlaintext** | Pointer to **string** | Configures the Ory Kratos Valid Registration via Code SMS Body Plaintext Template  This governs the \&quot;courier.templates.registration_code.valid.sms.body.plaintext\&quot; setting. | [optional] 
**KratosCourierTemplatesVerifiableAddressChangedEmailBodyHtml** | Pointer to **string** | Configures the Ory Kratos Verifiable Address Changed Email Body HTML Template  This governs the \&quot;courier.templates.verifiable_address_changed.email.body.html\&quot; setting. | [optional] 
**KratosCourierTemplatesVerifiableAddressChangedEmailBodyPlaintext** | Pointer to **string** | Configures the Ory Kratos Verifiable Address Changed Email Body Plaintext Template  This governs the \&quot;courier.templates.verifiable_address_changed.email.body.plaintext\&quot; setting. | [optional] 
**KratosCourierTemplatesVerifiableAddressChangedEmailSubject** | Pointer to **string** | Configures the Ory Kratos Verifiable Address Changed Email Subject Template  This governs the \&quot;courier.templates.verifiable_address_changed.email.subject\&quot; setting. | [optional] 
**KratosCourierTemplatesVerifiableAddressChangedSmsBodyPlaintext** | Pointer to **string** | Configures the Ory Kratos Verifiable Address Changed SMS Body Plaintext Template  This governs the \&quot;courier.templates.verifiable_address_changed.sms.body.plaintext\&quot; setting. | [optional] 
**KratosCourierTemplatesVerificationCodeInvalidEmailBodyHtml** | Pointer to **string** | Configures the Ory Kratos Invalid Verification via Code Email Body HTML Template  This governs the \&quot;courier.templates.verification_code.invalid.email.body.html\&quot; setting. | [optional] 
**KratosCourierTemplatesVerificationCodeInvalidEmailBodyPlaintext** | Pointer to **string** | Configures the Ory Kratos Invalid Verification via Code Email Body Plaintext Template  This governs the \&quot;courier.templates.verification_code.invalid.email.body.plaintext\&quot; setting. | [optional] 
**KratosCourierTemplatesVerificationCodeInvalidEmailSubject** | Pointer to **string** | Configures the Ory Kratos Invalid Verification via Code Email Subject Template  This governs the \&quot;courier.templates.verification_code.invalid.email.subject\&quot; setting. | [optional] 
**KratosCourierTemplatesVerificationCodeValidEmailBodyHtml** | Pointer to **string** | Configures the Ory Kratos Valid Verification via Code Email Body HTML Template  This governs the \&quot;courier.templates.verification_code.valid.email.body.html\&quot; setting. | [optional] 
**KratosCourierTemplatesVerificationCodeValidEmailBodyPlaintext** | Pointer to **string** | Configures the Ory Kratos Valid Verification via Code Email Body Plaintext Template  This governs the \&quot;courier.templates.verification_code.valid.email.body.plaintext\&quot; setting. | [optional] 
**KratosCourierTemplatesVerificationCodeValidEmailSubject** | Pointer to **string** | Configures the Ory Kratos Valid Verification via Code Email Subject Template  This governs the \&quot;courier.templates.verification_code.valid.email.subject\&quot; setting. | [optional] 
**KratosCourierTemplatesVerificationCodeValidSmsBodyPlaintext** | Pointer to **string** | Configures the Ory Kratos Valid Verification via Code SMS Body Plaintext  This governs the \&quot;courier.templates.verification_code.valid.sms.body.plaintext\&quot; setting. | [optional] 
**KratosCourierTemplatesVerificationInvalidEmailBodyHtml** | Pointer to **string** | Configures the Ory Kratos Invalid Verification Email Body HTML Template  This governs the \&quot;courier.templates.verification.invalid.email.body.html\&quot; setting. | [optional] 
**KratosCourierTemplatesVerificationInvalidEmailBodyPlaintext** | Pointer to **string** | Configures the Ory Kratos Invalid Verification Email Body Plaintext Template  This governs the \&quot;courier.templates.verification.invalid.email.body.plaintext\&quot; setting. | [optional] 
**KratosCourierTemplatesVerificationInvalidEmailSubject** | Pointer to **string** | Configures the Ory Kratos Invalid Verification Email Subject Template  This governs the \&quot;courier.templates.verification.invalid.email.subject\&quot; setting. | [optional] 
**KratosCourierTemplatesVerificationValidEmailBodyHtml** | Pointer to **string** | Configures the Ory Kratos Valid Verification Email Body HTML Template  This governs the \&quot;courier.templates.verification.valid.email.body.html\&quot; setting. | [optional] 
**KratosCourierTemplatesVerificationValidEmailBodyPlaintext** | Pointer to **string** | Configures the Ory Kratos Valid Verification Email Body Plaintext Template  This governs the \&quot;courier.templates.verification.valid.email.body.plaintext\&quot; setting. | [optional] 
**KratosCourierTemplatesVerificationValidEmailSubject** | Pointer to **string** | Configures the Ory Kratos Valid Verification Email Subject Template  This governs the \&quot;courier.templates.verification.valid.email.subject\&quot; setting. | [optional] 
**KratosFeatureFlagsCacheableSessions** | Pointer to **bool** | Configures the Ory Kratos Session caching feature flag  This governs the \&quot;feature_flags.cacheable_sessions\&quot; setting. | [optional] 
**KratosFeatureFlagsCacheableSessionsMaxAge** | Pointer to **string** | Configures the Ory Kratos Session caching max-age feature flag  This governs the \&quot;feature_flags.cacheable_sessions_max_age\&quot; setting. | [optional] 
**KratosFeatureFlagsChooseRecoveryAddress** | Pointer to **bool** | This governs the \&quot;feature_flags.choose_recovery_address\&quot; setting. | [optional] 
**KratosFeatureFlagsFasterSessionExtend** | Pointer to **bool** | Configures the Ory Kratos Faster Session Extend setting  If enabled allows faster session extension by skipping the session lookup and returning 204 instead of 200. Disabling this feature will be deprecated in the future.  This governs the \&quot;feature_flags.faster_session_extend\&quot; setting. | [optional] 
**KratosFeatureFlagsLegacyContinueWithVerificationUi** | Pointer to **bool** | Always include show_verification_ui in continue_with  If true, restores the legacy behavior of always including &#x60;show_verification_ui&#x60; in the registration flow&#39;s &#x60;continue_with&#x60; when verification is enabled. If set to false, &#x60;show_verification_ui&#x60; is only set in &#x60;continue_with&#x60; if the &#x60;show_verification_ui&#x60; hook is used. This flag will be removed in the future.  This governs the \&quot;feature_flags.legacy_continue_with_verification_ui\&quot; setting. | [optional] 
**KratosFeatureFlagsLegacyOidcRegistrationNodeGroup** | Pointer to **bool** | Controls whether the UI nodes in an OIDC registration flow have group \&quot;oidc\&quot; in case required fields are not returned by the OIDC provider.  If set to true, the UI nodes will have group \&quot;oidc\&quot; and the flow will be considered successful if the user completes the flow. This is the legacy behavior.  This governs the \&quot;feature_flags.legacy_oidc_registration_node_group\&quot; setting. | [optional] 
**KratosFeatureFlagsLegacyRequireVerifiedLoginError** | Pointer to **bool** | Return a form error if the login identifier is not verified  If true, the login flow will return a form error if the login identifier is not verified, which restores legacy behavior. If this value is false, the &#x60;continue_with&#x60; array will contain a &#x60;show_verification_ui&#x60; hook instead.  This flag is deprecated and will be removed in the future.  This governs the \&quot;feature_flags.legacy_require_verified_login_error\&quot; setting. | [optional] 
**KratosFeatureFlagsRefreshLoginChooseAddress** | Pointer to **bool** | Render an address picker on the code refresh login screen  If true, a code-strategy refresh (privileged re-authentication) login renders a \&quot;Send code to &lt;address&gt;\&quot; button per available code address instead of re-asking for the identifier. The identity is already fixed by the active session, so re-entering the identifier is unnecessary. It is safe to toggle this back and forth.  This governs the \&quot;feature_flags.refresh_login_choose_address\&quot; setting. | [optional] 
**KratosFeatureFlagsUseContinueWithTransitions** | Pointer to **bool** | Configures the Ory Kratos Session use_continue_with_transitions flag  This governs the \&quot;feature_flags.use_continue_with_transitions\&quot; setting. | [optional] 
**KratosFeatureFlagsWebhookResponseDirectives** | Pointer to **bool** | Honor flow directives in web hook responses  If true, a login &#x60;after&#x60; web hook whose &#x60;response.parse&#x60; is enabled may return &#x60;{\&quot;required_aal\&quot;:\&quot;aal2\&quot;}&#x60; to require step-up for that login. Identities without a second factor are routed to enrollment. Off by default, because a web hook that already returns a &#x60;required_aal&#x60; field has it ignored today and enabling that silently would change how existing logins end.  This governs the \&quot;feature_flags.webhook_response_directives\&quot; setting. | [optional] 
**KratosIdentitySchemas** | Pointer to [**[]NormalizedProjectRevisionIdentitySchema**](NormalizedProjectRevisionIdentitySchema.md) |  | [optional] 
**KratosOauth2ProviderHeaders** | Pointer to **map[string]interface{}** | Configures the OAuth2 Provider Integration HTTP Headers  This governs the \&quot;oauth2_provider.headers\&quot; setting. | [optional] 
**KratosOauth2ProviderOverrideReturnTo** | Pointer to **bool** | Kratos OAuth2 Provider Override Return To  Enabling this allows Kratos to set the return_to parameter automatically to the OAuth2 request URL on the login flow, allowing complex flows such as recovery to continue to the initial OAuth2 flow.  This governs the \&quot;oauth2_provider.override_return_to\&quot; setting. | [optional] 
**KratosOauth2ProviderUrl** | Pointer to **string** | The Revisions&#39; OAuth2 Provider Integration URL  This governs the \&quot;oauth2_provider.url\&quot; setting. | [optional] 
**KratosPreviewDefaultReadConsistencyLevel** | Pointer to **string** | Configures the default read consistency level for identity APIs  The read consistency level determines the consistency guarantee for reads:  - strong (slow): The read is guaranteed to return the most recent data committed at the start of the read. - eventual (very fast): The result will return data that is about 4.8 seconds old.  Setting the default consistency level to &#x60;eventual&#x60; may cause regressions in the future as we add consistency controls to more APIs. Currently, the following APIs will be affected by this setting:  - &#x60;GET /admin/identities&#x60;  Defaults to \&quot;strong\&quot; for new and existing projects. This feature is in preview. Use with caution. This governs the \&quot;preview.default_read_consistency_level\&quot; setting. | [optional] 
**KratosPreviewEnableNativeSamlEngine** | Pointer to **bool** | Configures whether the native Ory Kratos SAML engine is enabled (preview).  This is the preview flag that gates the native SAML engine. While it is false or unset, native SAML providers are inert and the native endpoints respond with 404. In Ory Network, turning it on requires the native_saml_engine feature.  This governs the \&quot;preview.enable_native_saml_engine\&quot; setting. | [optional] 
**KratosSecretsCipher** | Pointer to **[]string** | Configures the Ory Kratos Cipher Secret  This governs the \&quot;secrets.cipher\&quot; setting. | [optional] 
**KratosSecretsCookie** | Pointer to **[]string** | Configures the Ory Kratos Cookie Secret  This governs the \&quot;secrets.cookie\&quot; setting. | [optional] 
**KratosSecretsDefault** | Pointer to **[]string** | Configures the Ory Kratos Default Secret  This governs the \&quot;secrets.default\&quot; setting. | [optional] 
**KratosSecretsPagination** | Pointer to **[]string** | Configures the Ory Kratos Pagination Secret  This governs the \&quot;secrets.pagination\&quot; setting. | [optional] 
**KratosSecurityAccountEnumerationMitigate** | Pointer to **bool** | Configures if account enumeration should be mitigated when using identifier first login.  This governs the \&quot;security.account_enumeration.mitigate\&quot; setting. | [optional] 
**KratosSecurityRestrictedOrigins** | Pointer to **[]string** | Configures the Restricted Origins  Origins that may only check the session, use FedCM, and log out, such as pages that run third-party scripts. Responses to these origins never contain identity data. To let these origins read responses, also add them to the CORS allowed origins.  This governs the \&quot;security.restricted_origins\&quot; setting. | [optional] 
**KratosSelfserviceAllowedReturnUrls** | Pointer to **[]string** | Configures the Ory Kratos Allowed Return URLs  This governs the \&quot;selfservice.allowed_return_urls\&quot; setting. | [optional] 
**KratosSelfserviceDefaultBrowserReturnUrl** | Pointer to **string** | Configures the Ory Kratos Default Return URL  This governs the \&quot;selfservice.default_browser_return_url\&quot; setting. | [optional] 
**KratosSelfserviceFlowsErrorUiUrl** | Pointer to **string** | Configures the Ory Kratos Error UI URL  This governs the \&quot;selfservice.flows.error.ui_url\&quot; setting. | [optional] 
**KratosSelfserviceFlowsLoginAfterCodeDefaultBrowserReturnUrl** | Pointer to **string** | Configures the Ory Kratos Login After Code Default Return URL  This governs the \&quot;selfservice.flows.login.after.code.default_browser_return_url\&quot; setting. | [optional] 
**KratosSelfserviceFlowsLoginAfterDefaultBrowserReturnUrl** | Pointer to **string** | Configures the Ory Kratos Login Default Return URL  This governs the \&quot;selfservice.flows.login.after.default_browser_return_url\&quot; setting. | [optional] 
**KratosSelfserviceFlowsLoginAfterLookupSecretDefaultBrowserReturnUrl** | Pointer to **string** | Configures the Ory Kratos Login After Lookup Secret Default Return URL  This governs the \&quot;selfservice.flows.login.after.lookup_secret.default_browser_return_url\&quot; setting. | [optional] 
**KratosSelfserviceFlowsLoginAfterOidcDefaultBrowserReturnUrl** | Pointer to **string** | Configures the Ory Kratos Login After OIDC Default Return URL  This governs the \&quot;selfservice.flows.login.after.oidc.default_browser_return_url\&quot; setting. | [optional] 
**KratosSelfserviceFlowsLoginAfterPasskeyDefaultBrowserReturnUrl** | Pointer to **string** | Configures the Ory Kratos Login After Passkey Default Return URL  This governs the \&quot;selfservice.flows.login.after.passkey.default_browser_return_url\&quot; setting. | [optional] 
**KratosSelfserviceFlowsLoginAfterPasswordDefaultBrowserReturnUrl** | Pointer to **string** | Configures the Ory Kratos Login After Password Default Return URL  This governs the \&quot;selfservice.flows.login.after.password.default_browser_return_url\&quot; setting. | [optional] 
**KratosSelfserviceFlowsLoginAfterTotpDefaultBrowserReturnUrl** | Pointer to **string** | Configures the Ory Kratos Login After TOTP Default Return URL  This governs the \&quot;selfservice.flows.login.after.totp.default_browser_return_url\&quot; setting. | [optional] 
**KratosSelfserviceFlowsLoginAfterWebauthnDefaultBrowserReturnUrl** | Pointer to **string** | Configures the Ory Kratos Login After WebAuthn Default Return URL  This governs the \&quot;selfservice.flows.login.after.webauthn.default_browser_return_url\&quot; setting. | [optional] 
**KratosSelfserviceFlowsLoginBruteForceProtectionEnabled** | Pointer to **bool** | Configures whether failed sign-ins are throttled with exponential backoff  Turning it off keeps the thresholds, so it can be turned back on without entering them again. Requires an Enterprise plan.  This governs the \&quot;selfservice.flows.login.brute_force_protection.enabled\&quot; setting. | [optional] 
**KratosSelfserviceFlowsLoginBruteForceProtectionIdentifierExponentialBackoffInitial** | Pointer to **string** | Configures the first delay for an identifier once its threshold is exceeded, for example \&quot;1s\&quot;  The delay doubles with every further failure.  This governs the \&quot;selfservice.flows.login.brute_force_protection.identifier.exponential_backoff.initial\&quot; setting. | [optional] 
**KratosSelfserviceFlowsLoginBruteForceProtectionIdentifierExponentialBackoffMax** | Pointer to **string** | Configures the longest delay for an identifier, for example \&quot;15m\&quot;, at most \&quot;8760h\&quot;  This governs the \&quot;selfservice.flows.login.brute_force_protection.identifier.exponential_backoff.max\&quot; setting. | [optional] 
**KratosSelfserviceFlowsLoginBruteForceProtectionIdentifierMaxFailures** | Pointer to **int64** | Configures how many failed sign-ins per identifier the window tolerates before delays start  This governs the \&quot;selfservice.flows.login.brute_force_protection.identifier.max_failures\&quot; setting. | [optional] 
**KratosSelfserviceFlowsLoginBruteForceProtectionIdentifierWindow** | Pointer to **string** | Configures how long the failure count of an identifier lives after its first failure, for example \&quot;5m\&quot;  This governs the \&quot;selfservice.flows.login.brute_force_protection.identifier.window\&quot; setting. | [optional] 
**KratosSelfserviceFlowsLoginBruteForceProtectionIpExponentialBackoffInitial** | Pointer to **string** | Configures the first delay for a client IP once its threshold is exceeded, for example \&quot;1s\&quot;  The delay doubles with every further failure.  This governs the \&quot;selfservice.flows.login.brute_force_protection.ip.exponential_backoff.initial\&quot; setting. | [optional] 
**KratosSelfserviceFlowsLoginBruteForceProtectionIpExponentialBackoffMax** | Pointer to **string** | Configures the longest delay for a client IP, for example \&quot;15m\&quot;, at most \&quot;8760h\&quot;  This governs the \&quot;selfservice.flows.login.brute_force_protection.ip.exponential_backoff.max\&quot; setting. | [optional] 
**KratosSelfserviceFlowsLoginBruteForceProtectionIpMaxFailures** | Pointer to **int64** | Configures how many failed sign-ins per client IP the window tolerates before delays start  This governs the \&quot;selfservice.flows.login.brute_force_protection.ip.max_failures\&quot; setting. | [optional] 
**KratosSelfserviceFlowsLoginBruteForceProtectionIpWindow** | Pointer to **string** | Configures how long the failure count of a client IP lives after its first failure, for example \&quot;1m\&quot;  This governs the \&quot;selfservice.flows.login.brute_force_protection.ip.window\&quot; setting. | [optional] 
**KratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorExponentialBackoffInitial** | Pointer to **string** | Configures the first second-factor delay for an identity once its threshold is exceeded, for example \&quot;1s\&quot;  The delay doubles with every further failure.  This governs the \&quot;selfservice.flows.login.brute_force_protection.second_factor.exponential_backoff.initial\&quot; setting. | [optional] 
**KratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorExponentialBackoffMax** | Pointer to **string** | Configures the longest second-factor delay for an identity, for example \&quot;15m\&quot;, at most \&quot;8760h\&quot;  This governs the \&quot;selfservice.flows.login.brute_force_protection.second_factor.exponential_backoff.max\&quot; setting. | [optional] 
**KratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorMaxFailures** | Pointer to **int64** | Configures how many failed TOTP codes and lookup secrets per identity the window tolerates before delays start  TOTP codes and lookup secrets share one count.  This governs the \&quot;selfservice.flows.login.brute_force_protection.second_factor.max_failures\&quot; setting. | [optional] 
**KratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorWindow** | Pointer to **string** | Configures how long the second-factor failure count of an identity lives after its first failure, for example \&quot;5m\&quot;  This governs the \&quot;selfservice.flows.login.brute_force_protection.second_factor.window\&quot; setting. | [optional] 
**KratosSelfserviceFlowsLoginLifespan** | Pointer to **string** | Configures the Ory Kratos Login Lifespan  This governs the \&quot;selfservice.flows.login.lifespan\&quot; setting. | [optional] 
**KratosSelfserviceFlowsLoginStyle** | Pointer to **string** | Configures the Ory Kratos Login Flow Style  This governs the \&quot;selfservice.flows.login.style\&quot; setting. Possible values are \&quot;unified\&quot; and \&quot;identifier_first\&quot;. | [optional] 
**KratosSelfserviceFlowsLoginUiUrl** | Pointer to **string** | Configures the Ory Kratos Login UI URL  This governs the \&quot;selfservice.flows.login.ui_url\&quot; setting. | [optional] 
**KratosSelfserviceFlowsLogoutAfterDefaultBrowserReturnUrl** | Pointer to **string** | Configures the Ory Kratos Logout Default Return URL  This governs the \&quot;selfservice.flows.logout.after.default_browser_return_url\&quot; setting. | [optional] 
**KratosSelfserviceFlowsRecoveryAfterDefaultBrowserReturnUrl** | Pointer to **string** | Configures the Ory Kratos Recovery Default Return URL  This governs the \&quot;selfservice.flows.recovery.after.default_browser_return_url\&quot; setting. | [optional] 
**KratosSelfserviceFlowsRecoveryEnabled** | Pointer to **bool** | Configures the Ory Kratos Recovery Enabled Setting  This governs the \&quot;selfservice.flows.recovery.enabled\&quot; setting. | [optional] 
**KratosSelfserviceFlowsRecoveryLifespan** | Pointer to **string** | Configures the Ory Kratos Recovery Lifespan  This governs the \&quot;selfservice.flows.recovery.lifespan\&quot; setting. | [optional] 
**KratosSelfserviceFlowsRecoveryNotifyUnknownRecipients** | Pointer to **bool** | Configures whether to notify unknown recipients of a Ory Kratos recovery flow  This governs the \&quot;selfservice.flows.recovery.notify_unknown_recipients\&quot; setting. | [optional] 
**KratosSelfserviceFlowsRecoveryUiUrl** | Pointer to **string** | Configures the Ory Kratos Recovery UI URL  This governs the \&quot;selfservice.flows.recovery.ui_url\&quot; setting. | [optional] 
**KratosSelfserviceFlowsRecoveryUse** | Pointer to **string** | Configures the Ory Kratos Recovery strategy to use (\&quot;link\&quot; or \&quot;code\&quot;)  This governs the \&quot;selfservice.flows.recovery.use\&quot; setting. link SelfServiceMessageVerificationStrategyLink code SelfServiceMessageVerificationStrategyCode | [optional] 
**KratosSelfserviceFlowsRegistrationAfterCodeDefaultBrowserReturnUrl** | Pointer to **string** | Configures the Ory Kratos Registration After Code Default Return URL  This governs the \&quot;selfservice.flows.registration.after.code.default_browser_return_url\&quot; setting. | [optional] 
**KratosSelfserviceFlowsRegistrationAfterDefaultBrowserReturnUrl** | Pointer to **string** | Configures the Ory Kratos Registration Default Return URL  This governs the \&quot;selfservice.flows.registration.after.default_browser_return_url\&quot; setting. | [optional] 
**KratosSelfserviceFlowsRegistrationAfterOidcDefaultBrowserReturnUrl** | Pointer to **string** | Configures the Ory Kratos Registration After OIDC Default Return URL  This governs the \&quot;selfservice.flows.registration.after.oidc.default_browser_return_url\&quot; setting. | [optional] 
**KratosSelfserviceFlowsRegistrationAfterPasskeyDefaultBrowserReturnUrl** | Pointer to **string** | Configures the Ory Kratos Registration After Passkey Default Return URL  This governs the \&quot;selfservice.flows.registration.after.passkey.default_browser_return_url\&quot; setting. | [optional] 
**KratosSelfserviceFlowsRegistrationAfterPasswordDefaultBrowserReturnUrl** | Pointer to **string** | Configures the Ory Kratos Registration After Password Default Return URL  This governs the \&quot;selfservice.flows.registration.after.password.default_browser_return_url\&quot; setting. | [optional] 
**KratosSelfserviceFlowsRegistrationAfterWebauthnDefaultBrowserReturnUrl** | Pointer to **string** | Configures the Ory Kratos Registration After Webauthn Default Return URL  This governs the \&quot;selfservice.flows.registration.after.webauthn.default_browser_return_url\&quot; setting. | [optional] 
**KratosSelfserviceFlowsRegistrationEnableLegacyOneStep** | Pointer to **bool** | Disable two-step registration  Two-step registration is a significantly improved sign up flow and recommended when using more than one sign up methods. To revert to one-step registration, set this to &#x60;true&#x60;.  This governs the \&quot;selfservice.flows.registration.enable_legacy_one_step\&quot; setting. | [optional] 
**KratosSelfserviceFlowsRegistrationEnabled** | Pointer to **bool** | Configures the Whether Ory Kratos Registration is Enabled  This governs the \&quot;selfservice.flows.registration.enabled\&quot; setting.0 | [optional] 
**KratosSelfserviceFlowsRegistrationLifespan** | Pointer to **string** | Configures the Ory Kratos Registration Lifespan  This governs the \&quot;selfservice.flows.registration.lifespan\&quot; setting. | [optional] 
**KratosSelfserviceFlowsRegistrationLoginHints** | Pointer to **bool** | Configures the Ory Kratos Registration Login Hints  Shows helpful information when a user tries to sign up with a duplicate account.  This governs the \&quot;selfservice.flows.registration.login_hints\&quot; setting. | [optional] 
**KratosSelfserviceFlowsRegistrationUiUrl** | Pointer to **string** | Configures the Ory Kratos Registration UI URL  This governs the \&quot;selfservice.flows.registration.ui_url\&quot; setting. | [optional] 
**KratosSelfserviceFlowsSettingsAfterDefaultBrowserReturnUrl** | Pointer to **string** | Configures the Ory Kratos Settings Default Return URL  This governs the \&quot;selfservice.flows.settings.after.default_browser_return_url\&quot; setting. | [optional] 
**KratosSelfserviceFlowsSettingsAfterLookupSecretDefaultBrowserReturnUrl** | Pointer to **string** | Configures the Ory Kratos Settings Default Return URL After Updating Lookup Secrets  This governs the \&quot;selfservice.flows.settings.after.lookup_secret.default_browser_return_url\&quot; setting. | [optional] 
**KratosSelfserviceFlowsSettingsAfterOidcDefaultBrowserReturnUrl** | Pointer to **string** | Configures the Ory Kratos Settings Default Return URL After Updating Social Sign In  This governs the \&quot;selfservice.flows.settings.after.oidc.default_browser_return_url\&quot; setting. | [optional] 
**KratosSelfserviceFlowsSettingsAfterPasskeyDefaultBrowserReturnUrl** | Pointer to **string** | Configures the Ory Kratos Settings Default Return URL After Updating Passkey  This governs the \&quot;selfservice.flows.settings.after.passkey.default_browser_return_url\&quot; setting. | [optional] 
**KratosSelfserviceFlowsSettingsAfterPasswordDefaultBrowserReturnUrl** | Pointer to **string** | Configures the Ory Kratos Settings Default Return URL After Updating Passwords  This governs the \&quot;selfservice.flows.settings.after.password.default_browser_return_url\&quot; setting. | [optional] 
**KratosSelfserviceFlowsSettingsAfterProfileDefaultBrowserReturnUrl** | Pointer to **string** | Configures the Ory Kratos Settings Default Return URL After Updating Profiles  This governs the \&quot;selfservice.flows.settings.after.profile.default_browser_return_url\&quot; setting. | [optional] 
**KratosSelfserviceFlowsSettingsAfterTotpDefaultBrowserReturnUrl** | Pointer to **string** | Configures the Ory Kratos Settings Default Return URL After Updating TOTP  This governs the \&quot;selfservice.flows.settings.after.totp.default_browser_return_url\&quot; setting. | [optional] 
**KratosSelfserviceFlowsSettingsAfterWebauthnDefaultBrowserReturnUrl** | Pointer to **string** | Configures the Ory Kratos Settings Default Return URL After Updating WebAuthn  This governs the \&quot;selfservice.flows.settings.after.webauthn.default_browser_return_url\&quot; setting. | [optional] 
**KratosSelfserviceFlowsSettingsLifespan** | Pointer to **string** | Configures the Ory Kratos Settings Lifespan  This governs the \&quot;selfservice.flows.settings.lifespan\&quot; setting. | [optional] 
**KratosSelfserviceFlowsSettingsPrivilegedSessionMaxAge** | Pointer to **string** | Configures the Ory Kratos Settings Privileged Session Max Age  This governs the \&quot;selfservice.flows.settings.privileged_session_max_age\&quot; setting. | [optional] 
**KratosSelfserviceFlowsSettingsRequiredAal** | Pointer to **string** | Configures the Ory Kratos Settings Required AAL  This governs the \&quot;selfservice.flows.settings.required_aal\&quot; setting. | [optional] 
**KratosSelfserviceFlowsSettingsUiUrl** | Pointer to **string** | Configures the Ory Kratos Settings UI URL  This governs the \&quot;selfservice.flows.settings.ui_url\&quot; setting. | [optional] 
**KratosSelfserviceFlowsVerificationAfterDefaultBrowserReturnUrl** | Pointer to **string** | Configures the Ory Kratos Verification Default Return URL  This governs the \&quot;selfservice.flows.verification.after.default_browser_return_url\&quot; setting. | [optional] 
**KratosSelfserviceFlowsVerificationEnabled** | Pointer to **bool** | Configures the Ory Kratos Verification Enabled Setting  This governs the \&quot;selfservice.flows.verification.enabled\&quot; setting. | [optional] 
**KratosSelfserviceFlowsVerificationLifespan** | Pointer to **string** | Configures the Ory Kratos Verification Lifespan  This governs the \&quot;selfservice.flows.verification.lifespan\&quot; setting. | [optional] 
**KratosSelfserviceFlowsVerificationNotifyUnknownRecipients** | Pointer to **bool** | Configures whether to notify unknown recipients of a Ory Kratos verification flow  This governs the \&quot;selfservice.flows.verification.notify_unknown_recipients\&quot; setting. | [optional] 
**KratosSelfserviceFlowsVerificationUiUrl** | Pointer to **string** | Configures the Ory Kratos Verification UI URL  This governs the \&quot;selfservice.flows.verification.ui_url\&quot; setting. | [optional] 
**KratosSelfserviceFlowsVerificationUse** | Pointer to **string** | Configures the Ory Kratos Strategy to use for Verification  This governs the \&quot;selfservice.flows.verification.use\&quot; setting. link SelfServiceMessageVerificationStrategyLink code SelfServiceMessageVerificationStrategyCode | [optional] 
**KratosSelfserviceMethodsCaptchaConfigAllowedDomains** | Pointer to **[]string** | Configures the CAPTCHA allowed domains list  This governs the \&quot;selfservice.methods.captcha.config.allowed_domains\&quot; setting. | [optional] 
**KratosSelfserviceMethodsCaptchaConfigByo** | Pointer to **bool** | Configures whether to use BYO or managed widget  Reach out to your account manager to enable this feature.  This governs the \&quot;selfservice.methods.captcha.config.byo\&quot; setting. | [optional] 
**KratosSelfserviceMethodsCaptchaConfigCfTurnstileByoSecret** | Pointer to **string** | Configures the Cloudflare Turnstile site secret for Ory BYO CAPTCHA protection  The site secret is private and will be never be shared with the client. This key is write only and the value will not be returned in response to a read request.  Reach out to your account manager to enable this feature.  This governs the \&quot;selfservice.methods.captcha.config.cf_turnstile.secret\&quot; setting. | [optional] 
**KratosSelfserviceMethodsCaptchaConfigCfTurnstileByoSitekey** | Pointer to **string** | Configures the Cloudflare Turnstile site key for Ory BYO CAPTCHA protection  The site key is public and will be shared with the client.  Reach out to your account manager to enable this feature.  This governs the \&quot;selfservice.methods.captcha.config.cf_turnstile.sitekey\&quot; setting. | [optional] 
**KratosSelfserviceMethodsCaptchaConfigCfTurnstileSecret** | Pointer to **string** | Configures the Cloudflare Turnstile site secret for managed CAPTCHA protection  The site secret is private and will be never be shared with the client. This key is write only and the value will not be returned in response to a read request.  Reach out to your account manager to enable this feature.  This governs the \&quot;selfservice.methods.captcha.config.cf_turnstile.secret\&quot; setting. | [optional] 
**KratosSelfserviceMethodsCaptchaConfigCfTurnstileSitekey** | Pointer to **string** | Configures the Cloudflare Turnstile site key for managed CAPTCHA protection  The site key is public and will be shared with the client.  Reach out to your account manager to enable this feature.  This governs the \&quot;selfservice.methods.captcha.config.cf_turnstile.sitekey\&quot; setting. | [optional] 
**KratosSelfserviceMethodsCaptchaConfigLegacyInjectNode** | Pointer to **bool** | Configures legacy CAPTCHA node injection behavior  Reach out to your account manager to enable this feature.  This governs the \&quot;selfservice.methods.captcha.config.legacy_inject_node\&quot; setting. | [optional] 
**KratosSelfserviceMethodsCaptchaEnabled** | Pointer to **bool** | Configures the Ory Kratos Self-Service Methods&#39; Captcha Enabled Setting  Reach out to your account manager to enable this feature.  This governs the \&quot;selfservice.methods.captcha.enabled\&quot; setting. | [optional] 
**KratosSelfserviceMethodsCodeConfigAlphabet** | Pointer to **string** | Configures the characters that one-time codes sent by the code method are made of.  This governs the \&quot;selfservice.methods.code.config.alphabet\&quot; setting. | [optional] 
**KratosSelfserviceMethodsCodeConfigLength** | Pointer to **int64** | Configures the number of characters in one-time codes sent by the code method.  This governs the \&quot;selfservice.methods.code.config.length\&quot; setting. | [optional] 
**KratosSelfserviceMethodsCodeConfigLifespan** | Pointer to **string** | Configures the Ory Kratos Code Method&#39;s lifespan  This governs the \&quot;selfservice.methods.code.config.lifespan\&quot; setting. | [optional] 
**KratosSelfserviceMethodsCodeConfigMaxSubmissions** | Pointer to **int64** | Configures the maximum number of attempts to submit a one-time code in kratos.  This governs the \&quot;selfservice.methods.code.max_submissions\&quot; setting. | [optional] 
**KratosSelfserviceMethodsCodeConfigMissingCredentialFallbackEnabled** | Pointer to **bool** | Enables a fallback method required in certain legacy use cases.  This governs the \&quot;selfservice.methods.code.config.missing_credential_fallback_enabled\&quot; setting. | [optional] 
**KratosSelfserviceMethodsCodeEnabled** | Pointer to **bool** | Configures whether Ory Kratos Code Method is enabled  This governs the \&quot;selfservice.methods.code.enabled\&quot; setting. | [optional] 
**KratosSelfserviceMethodsCodeMfaEnabled** | Pointer to **bool** | Configures whether the code method can be used to fulfil MFA flows  This governs the \&quot;selfservice.methods.code.mfa_enabled\&quot; setting. | [optional] 
**KratosSelfserviceMethodsCodeMfaVia** | Pointer to **string** | Configures which addresses can receive one-time codes for MFA: \&quot;any\&quot;, \&quot;email\&quot;, or \&quot;sms\&quot;.  Leave empty to allow all addresses. To enable passwordless login and MFA with the code method together, set this field to \&quot;sms\&quot; and kratos_selfservice_methods_code_passwordless_via to \&quot;email\&quot;, or the other way around.  This governs the \&quot;selfservice.methods.code.mfa_via\&quot; setting. | [optional] 
**KratosSelfserviceMethodsCodePasswordlessEnabled** | Pointer to **bool** | Configures whether Ory Kratos Passwordless should use the Code Method  This governs the \&quot;selfservice.methods.code.passwordless_enabled\&quot; setting. | [optional] 
**KratosSelfserviceMethodsCodePasswordlessLoginFallbackEnabled** | Pointer to **bool** | This setting allows the code method to always login a user with code if they have registered with another authentication method such as password or social sign in.  This governs the \&quot;selfservice.methods.code.passwordless_login_fallback_enabled\&quot; setting. | [optional] 
**KratosSelfserviceMethodsCodePasswordlessVia** | Pointer to **string** | Configures which addresses can receive one-time codes for passwordless login and registration: \&quot;any\&quot;, \&quot;email\&quot;, or \&quot;sms\&quot;.  Leave empty to allow all addresses. To enable passwordless login and MFA with the code method together, set this field to \&quot;email\&quot; and kratos_selfservice_methods_code_mfa_via to \&quot;sms\&quot;, or the other way around.  This governs the \&quot;selfservice.methods.code.passwordless_via\&quot; setting. | [optional] 
**KratosSelfserviceMethodsDeviceauthnConfigAndroidAllowExpiredFactoryCertificates** | Pointer to **bool** | Configures whether Ory Kratos Device authentication accepts expired certificates in Android factory attestation chains  When enabled, Android enrollment accepts expired CA certificates in factory-provisioned attestation chains that lead to a pinned Google root key. Devices launched before 2021 ship factory keyboxes whose certificates have expired but that Google documents as still trustworthy unless revoked. Revocation, signature, and leaf-validity checks still apply, and keys enrolled this way are first-class hardware-attested keys. Defaults to false.  This governs the \&quot;selfservice.methods.deviceauthn.config.android_allow_expired_factory_certificates\&quot; setting. | [optional] 
**KratosSelfserviceMethodsDeviceauthnConfigAndroidAppIds** | Pointer to **[]string** | Configures the allow-list of Android app signing-certificate digests that a device key may be bound to.  This governs the \&quot;selfservice.methods.deviceauthn.config.android_app_ids\&quot; setting. | [optional] 
**KratosSelfserviceMethodsDeviceauthnConfigFirstFactor** | Pointer to **bool** | Configures whether device authentication may be used as the sole first factor.  When enabled, a confirmed device key with PIN or platform user verification can complete an AAL2 login in a single submission, without a password or code. Defaults to false, which keeps device keys usable only as a second factor (step-up).  This governs the \&quot;selfservice.methods.deviceauthn.config.first_factor\&quot; setting. | [optional] 
**KratosSelfserviceMethodsDeviceauthnConfigInsecureAllowRelaxedAttestation** | Pointer to **bool** | Configures whether Ory Kratos Device authentication accepts relaxed attestations for testing  Only allowed on development projects and forced off otherwise. Keys enrolled under relaxation are short-lived and refused once this is turned off.  This governs the \&quot;selfservice.methods.deviceauthn.config.insecure_allow_relaxed_attestation\&quot; setting. | [optional] 
**KratosSelfserviceMethodsDeviceauthnConfigIosAppIds** | Pointer to **[]string** | Configures the allow-list of Apple App IDs that a device key may be bound to.  This governs the \&quot;selfservice.methods.deviceauthn.config.ios_app_ids\&quot; setting. | [optional] 
**KratosSelfserviceMethodsDeviceauthnConfigIosBiometricFirstFactor** | Pointer to **bool** | Configures whether an iOS biometric device key may be used as the sole first factor.  Apple App Attest cannot prove biometric gating, so iOS keys with \&quot;platform\&quot; user verification count as a first factor only with this explicit opt-in. Android keys are unaffected, as their user verification is attestation-verified. Defaults to false.  This governs the \&quot;selfservice.methods.deviceauthn.config.ios_biometric_first_factor\&quot; setting. | [optional] 
**KratosSelfserviceMethodsDeviceauthnConfigPinMaxAttempts** | Pointer to **int64** | Configures the number of consecutive wrong-PIN attempts before a device key is locked.  Defaults to 5; must be between 1 and 10. Once locked, the key&#39;s pin_secret is invalidated and the key can no longer be used to log in until the user rotates its secret through the fallback login.  This governs the \&quot;selfservice.methods.deviceauthn.config.pin_max_attempts\&quot; setting. | [optional] 
**KratosSelfserviceMethodsDeviceauthnEnabled** | Pointer to **bool** | Configures whether Ory Kratos Device authentication is enabled  This governs the \&quot;selfservice.methods.deviceauthn.enabled\&quot; setting. | [optional] 
**KratosSelfserviceMethodsLinkConfigBaseUrl** | Pointer to **string** | Configures the Base URL which Recovery, Verification, and Login Links Point to  It is recommended to leave this value empty. It will be appropriately configured to the best matching domain (e.g. when using custom domains) automatically.  This governs the \&quot;selfservice.methods.link.config.base_url\&quot; setting. | [optional] 
**KratosSelfserviceMethodsLinkConfigLifespan** | Pointer to **string** | Configures the Ory Kratos Link Method&#39;s lifespan  This governs the \&quot;selfservice.methods.link.config.lifespan\&quot; setting. | [optional] 
**KratosSelfserviceMethodsLinkEnabled** | Pointer to **bool** | Configures whether Ory Kratos Link Method is enabled  This governs the \&quot;selfservice.methods.link.enabled\&quot; setting. | [optional] 
**KratosSelfserviceMethodsLookupSecretEnabled** | Pointer to **bool** | Configures whether Ory Kratos TOTP Lookup Secret is enabled  This governs the \&quot;selfservice.methods.lookup_secret.enabled\&quot; setting. | [optional] 
**KratosSelfserviceMethodsOidcConfigBaseRedirectUri** | Pointer to **string** | Configures the Ory Kratos Third Party / OpenID Connect base redirect URI  This governs the \&quot;selfservice.methods.oidc.config.base_redirect_uri\&quot; setting. | [optional] 
**KratosSelfserviceMethodsOidcConfigProviders** | Pointer to [**[]NormalizedProjectRevisionThirdPartyProvider**](NormalizedProjectRevisionThirdPartyProvider.md) |  | [optional] 
**KratosSelfserviceMethodsOidcEnableAutoLinkPolicy** | Pointer to **bool** | Configures whether Ory Kratos allows auto-linking of OIDC credentials without a subject  This governs the \&quot;selfservice.methods.oidc.enable_auto_link_policy\&quot; setting. | [optional] 
**KratosSelfserviceMethodsOidcEnabled** | Pointer to **bool** | Configures whether Ory Kratos Third Party / OpenID Connect Login is enabled  This governs the \&quot;selfservice.methods.oidc.enabled\&quot; setting. | [optional] 
**KratosSelfserviceMethodsPasskeyConfigAal2** | Pointer to **string** | Configures when a passkey satisfies AAL2: never or if_user_verified.  This governs the \&quot;selfservice.methods.passkey.config.aal2\&quot; setting. | [optional] 
**KratosSelfserviceMethodsPasskeyConfigAttestationPreference** | Pointer to **string** | Configures the attestation conveyance preference for passkey registration.  This governs the \&quot;selfservice.methods.passkey.config.attestation.preference\&quot; setting. | [optional] 
**KratosSelfserviceMethodsPasskeyConfigAuthenticatorSelectionAttachment** | Pointer to **string** | Configures which authenticator attachment modality is eligible for passkey registration.  This governs the \&quot;selfservice.methods.passkey.config.authenticator_selection.attachment\&quot; setting. | [optional] 
**KratosSelfserviceMethodsPasskeyConfigAuthenticatorSelectionResidentKey** | Pointer to **string** | Configures whether the authenticator must create a client-side discoverable passkey.  This governs the \&quot;selfservice.methods.passkey.config.authenticator_selection.resident_key\&quot; setting. | [optional] 
**KratosSelfserviceMethodsPasskeyConfigAuthenticatorSelectionUserVerification** | Pointer to **string** | Configures whether passkey ceremonies require user verification such as biometrics or a PIN.  This governs the \&quot;selfservice.methods.passkey.config.authenticator_selection.user_verification\&quot; setting. | [optional] 
**KratosSelfserviceMethodsPasskeyConfigRpDisplayName** | Pointer to **string** | Configures the Ory Kratos Passkey RP Display Name  This governs the \&quot;selfservice.methods.passkey.config.rp.display_name\&quot; setting. | [optional] 
**KratosSelfserviceMethodsPasskeyConfigRpId** | Pointer to **string** | Configures the Ory Kratos Passkey RP ID  This governs the \&quot;selfservice.methods.passkey.config.rp.id\&quot; setting. | [optional] 
**KratosSelfserviceMethodsPasskeyConfigRpOrigins** | Pointer to **[]string** | Configures the Ory Kratos Passkey RP Origins  This governs the \&quot;selfservice.methods.passkey.config.rp.origins\&quot; setting. | [optional] 
**KratosSelfserviceMethodsPasskeyConfigTimeoutsLogin** | Pointer to **string** | Configures the passkey login ceremony timeout.  This governs the \&quot;selfservice.methods.passkey.config.timeouts.login\&quot; setting. | [optional] 
**KratosSelfserviceMethodsPasskeyConfigTimeoutsRegistration** | Pointer to **string** | Configures the passkey registration ceremony timeout.  This governs the \&quot;selfservice.methods.passkey.config.timeouts.registration\&quot; setting. | [optional] 
**KratosSelfserviceMethodsPasskeyEnabled** | Pointer to **bool** | Configures whether Ory Kratos Passkey authentication is enabled  This governs the \&quot;selfservice.methods.passkey.enabled\&quot; setting. | [optional] 
**KratosSelfserviceMethodsPasswordConfigHaveibeenpwnedEnabled** | Pointer to **bool** | Configures whether Ory Kratos Password HIBP Checks is enabled  This governs the \&quot;selfservice.methods.password.config.haveibeenpwned_enabled\&quot; setting. | [optional] 
**KratosSelfserviceMethodsPasswordConfigHaveibeenpwnedOnLogin** | Pointer to **bool** | Configures whether Ory Kratos looks up passwords in Have I Been Pwned at login  This governs the \&quot;selfservice.methods.password.config.haveibeenpwned_on_login\&quot; setting. | [optional] 
**KratosSelfserviceMethodsPasswordConfigIdentifierSimilarityCheckEnabled** | Pointer to **bool** | Configures whether Ory Kratos Password should disable the similarity policy.  This governs the \&quot;selfservice.methods.password.config.identifier_similarity_check_enabled\&quot; setting. | [optional] 
**KratosSelfserviceMethodsPasswordConfigIgnoreNetworkErrors** | Pointer to **bool** | Configures whether Ory Kratos Password Should ignore HIBPWND Network Errors  This governs the \&quot;selfservice.methods.password.config.ignore_network_errors\&quot; setting. | [optional] 
**KratosSelfserviceMethodsPasswordConfigMaxBreaches** | Pointer to **int64** | Configures Ory Kratos Password Max Breaches Detection  This governs the \&quot;selfservice.methods.password.config.max_breaches\&quot; setting. | [optional] 
**KratosSelfserviceMethodsPasswordConfigMinPasswordLength** | Pointer to **int64** | Configures the minimum length of passwords.  This governs the \&quot;selfservice.methods.password.config.min_password_length\&quot; setting. | [optional] 
**KratosSelfserviceMethodsPasswordEnabled** | Pointer to **bool** | Configures whether Ory Kratos Password Method is enabled  This governs the \&quot;selfservice.methods.password.enabled\&quot; setting. | [optional] 
**KratosSelfserviceMethodsProfileEnabled** | Pointer to **bool** | Configures whether Ory Kratos Profile Method is enabled  This governs the \&quot;selfservice.methods.profile.enabled\&quot; setting. | [optional] 
**KratosSelfserviceMethodsSamlConfigProviders** | Pointer to [**[]NormalizedProjectRevisionSAMLProvider**](NormalizedProjectRevisionSAMLProvider.md) |  | [optional] 
**KratosSelfserviceMethodsSamlEnabled** | Pointer to **bool** | Configures whether Ory Kratos SAML Login is enabled  This governs the \&quot;selfservice.methods.saml.enabled\&quot; setting. | [optional] 
**KratosSelfserviceMethodsTotpConfigIssuer** | Pointer to **string** | Configures Ory Kratos TOTP Issuer  This governs the \&quot;selfservice.methods.totp.config.issuer\&quot; setting. | [optional] 
**KratosSelfserviceMethodsTotpEnabled** | Pointer to **bool** | Configures whether Ory Kratos TOTP Method is enabled  This governs the \&quot;selfservice.methods.totp.enabled\&quot; setting. | [optional] 
**KratosSelfserviceMethodsWebauthnConfigPasswordless** | Pointer to **bool** | Configures whether Ory Kratos Webauthn is used for passwordless flows  This governs the \&quot;selfservice.methods.webauthn.config.passwordless\&quot; setting. | [optional] 
**KratosSelfserviceMethodsWebauthnConfigRpDisplayName** | Pointer to **string** | Configures the Ory Kratos Webauthn RP Display Name  This governs the \&quot;selfservice.methods.webauthn.config.rp.display_name\&quot; setting. | [optional] 
**KratosSelfserviceMethodsWebauthnConfigRpIcon** | Pointer to **string** | Configures the Ory Kratos Webauthn RP Icon  This governs the \&quot;selfservice.methods.webauthn.config.rp.icon\&quot; setting. Deprecated: This value will be ignored due to security considerations. | [optional] 
**KratosSelfserviceMethodsWebauthnConfigRpId** | Pointer to **string** | Configures the Ory Kratos Webauthn RP ID  This governs the \&quot;selfservice.methods.webauthn.config.rp.id\&quot; setting. | [optional] 
**KratosSelfserviceMethodsWebauthnConfigRpOrigins** | Pointer to **[]string** | Configures the Ory Kratos Webauthn RP Origins  This governs the \&quot;selfservice.methods.webauthn.config.rp.origins\&quot; setting. | [optional] 
**KratosSelfserviceMethodsWebauthnEnabled** | Pointer to **bool** | Configures whether Ory Kratos Webauthn is enabled  This governs the \&quot;selfservice.methods.webauthn.enabled\&quot; setting. | [optional] 
**KratosSessionCookiePersistent** | Pointer to **bool** | Configures the Ory Kratos Session Cookie Persistent Attribute  This governs the \&quot;session.cookie.persistent\&quot; setting. | [optional] 
**KratosSessionCookieSameSite** | Pointer to **string** | Configures the Ory Kratos Session Cookie SameSite Attribute  This governs the \&quot;session.cookie.same_site\&quot; setting. | [optional] 
**KratosSessionLifespan** | Pointer to **string** | Configures the Ory Kratos Session Lifespan  This governs the \&quot;session.lifespan\&quot; setting. | [optional] 
**KratosSessionWhoamiRequiredAal** | Pointer to **string** | Configures the Ory Kratos Session Whoami AAL requirement  This governs the \&quot;session.whoami.required_aal\&quot; setting. | [optional] 
**KratosSessionWhoamiRules** | Pointer to [**[]NormalizedProjectRevisionSessionRiskRule**](NormalizedProjectRevisionSessionRiskRule.md) | Rules evaluated on every session check. When several rules match, the strongest action wins. | [optional] 
**KratosSessionWhoamiTokenizerTemplates** | Pointer to [**[]NormalizedProjectRevisionTokenizerTemplate**](NormalizedProjectRevisionTokenizerTemplate.md) |  | [optional] 
**Name** | **string** | The project&#39;s name. | 
**Organizations** | Pointer to [**[]Organization**](Organization.md) |  | [optional] 
**ProjectId** | Pointer to **string** | The Revision&#39;s Project ID | [optional] 
**ProjectRevisionHooks** | Pointer to [**[]NormalizedProjectRevisionHook**](NormalizedProjectRevisionHook.md) |  | [optional] 
**ScimClients** | Pointer to [**[]NormalizedProjectRevisionScimClient**](NormalizedProjectRevisionScimClient.md) |  | [optional] 
**ServeAdminCorsAllowedOrigins** | Pointer to **[]string** | Configures the CORS Allowed Origins on admin APIs  This governs the \&quot;serve.admin.cors.allowed_origins\&quot; setting. | [optional] 
**ServeAdminCorsEnabled** | Pointer to **bool** | Enable CORS headers on all admin APIs  This governs the \&quot;serve.admin.cors.enabled\&quot; setting. | [optional] 
**ServePublicCorsAllowedOrigins** | Pointer to **[]string** | Configures the CORS Allowed Origins on public APIs  This governs the \&quot;serve.public.cors.allowed_origins\&quot; setting. | [optional] 
**ServePublicCorsEnabled** | Pointer to **bool** | Enable CORS headers on all public APIs  This governs the \&quot;serve.public.cors.enabled\&quot; setting. | [optional] 
**StrictSecurity** | Pointer to **bool** | Whether the project should employ strict security measures. Setting this to true is recommended for going into production. | [optional] 
**TalosCacheEnabled** | Pointer to **bool** | Talos cache enabled.  When true, API key verification results are cached. Revoked keys may be accepted until the cached entry expires. When false, every verification reads the database and revocations take effect immediately. | [optional] 
**TalosCacheTtl** | Pointer to **string** | Talos cache TTL controls how long API key verification results are cached. | [optional] 
**TalosCredentialsApiKeysDefaultTtl** | Pointer to **string** | Talos API keys default TTL. | [optional] 
**TalosCredentialsApiKeysMaxTtl** | Pointer to **string** | Talos API keys max TTL. | [optional] 
**TalosCredentialsApiKeysPrefixCurrent** | Pointer to **string** | Talos API keys prefix (current). | [optional] 
**TalosCredentialsApiKeysPrefixPublicCurrent** | Pointer to **string** | Talos API keys public prefix (current). | [optional] 
**TalosCredentialsApiKeysPrefixPublicRetired** | Pointer to **[]string** | Talos API keys public prefix (retired).  Previously active public API key prefixes kept for verification of outstanding tokens. The first element of this list was the most recently retired active prefix. | [optional] 
**TalosCredentialsApiKeysPrefixRetired** | Pointer to **[]string** | Talos API keys prefix (retired).  Previously active API key prefixes kept for verification of outstanding tokens. The first element of this list was the most recently retired active prefix. | [optional] 
**TalosCredentialsDerivedTokensDefaultTtl** | Pointer to **string** | Talos derived tokens default TTL (applies to both JWT and macaroon tokens). | [optional] 
**TalosCredentialsDerivedTokensJwtSigningKeyId** | Pointer to **string** | Talos derived tokens JWT signing key ID (kid). | [optional] 
**TalosCredentialsDerivedTokensJwtSigningKeysUrls** | Pointer to **[]string** | Talos derived tokens JWT signing key URLs. | [optional] 
**TalosCredentialsDerivedTokensMacaroonPrefixCurrent** | Pointer to **string** | Talos derived tokens macaroon prefix (current). | [optional] 
**TalosCredentialsDerivedTokensMacaroonPrefixRetired** | Pointer to **[]string** | Talos derived tokens macaroon prefix (retired).  Previously active macaroon prefixes kept for verification of outstanding tokens. The first element of this list was the most recently retired active prefix. | [optional] 
**TalosCredentialsIssuer** | Pointer to **string** | Talos credentials issuer URL. | [optional] 
**TalosCredentialsIssuerRetired** | Pointer to **[]string** | Talos credentials retired issuer URLs (deprecated).  Deprecated: values-only view of talos_credentials_issuer_retired_entries, kept so already-released SDKs that decode this field as an array of strings keep working. Reads are derived from the entries field. A full-body create or update that omits talos_credentials_issuer_retired_entries or sends null copies this list into it; otherwise writes to this field are ignored. Use talos_credentials_issuer_retired_entries instead. | [optional] [readonly] 
**TalosCredentialsIssuerRetiredEntries** | Pointer to [**[]TalosRetiredValue**](TalosRetiredValue.md) | TalosRetiredValues is the list of retired values — retired HMAC secrets or retired issuer URLs — for a Talos project. A retired value stays valid for verification until its optional expiry passes, so operators can bound how long an old credential keeps working after a rotation instead of keeping it forever. Legacy bare-string entries are accepted on write and normalized to the object form. | [optional] 
**TalosRateLimitEnabled** | Pointer to **bool** | Talos rate limit enabled.  When true, server-side rate limiting is enforced for API key verifications. | [optional] 
**TalosSecretsHmacCurrent** | Pointer to **string** | TalosSecretsHMACCurrent stores the current HMAC symmetric key as a plain secret string. | [optional] 
**TalosSecretsHmacRetired** | Pointer to **[]string** | TalosSecretsHMACRetired stores previously active HMAC symmetric keys as an array of strings (deprecated).  Deprecated: values-only view of talos_secrets_hmac_retired_entries, kept so already-released SDKs that decode this field as an array of strings keep working. It is output only and writes to it are ignored. HMAC secrets are server-managed and redacted on output, so this field is always empty on the wire. Use talos_secrets_hmac_retired_entries instead. | [optional] [readonly] 
**TalosSecretsHmacRetiredEntries** | Pointer to [**[]TalosRetiredValue**](TalosRetiredValue.md) | TalosRetiredValues is the list of retired values — retired HMAC secrets or retired issuer URLs — for a Talos project. A retired value stays valid for verification until its optional expiry passes, so operators can bound how long an old credential keeps working after a rotation instead of keeping it forever. Legacy bare-string entries are accepted on write and normalized to the object form. | [optional] 
**UpdatedAt** | Pointer to **time.Time** | Last Time Project&#39;s Revision was Updated | [optional] [readonly] 

## Methods

### NewNormalizedProjectRevision

`func NewNormalizedProjectRevision(name string, ) *NormalizedProjectRevision`

NewNormalizedProjectRevision instantiates a new NormalizedProjectRevision object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNormalizedProjectRevisionWithDefaults

`func NewNormalizedProjectRevisionWithDefaults() *NormalizedProjectRevision`

NewNormalizedProjectRevisionWithDefaults instantiates a new NormalizedProjectRevision object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAccountExperienceContactUrl

`func (o *NormalizedProjectRevision) GetAccountExperienceContactUrl() string`

GetAccountExperienceContactUrl returns the AccountExperienceContactUrl field if non-nil, zero value otherwise.

### GetAccountExperienceContactUrlOk

`func (o *NormalizedProjectRevision) GetAccountExperienceContactUrlOk() (*string, bool)`

GetAccountExperienceContactUrlOk returns a tuple with the AccountExperienceContactUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountExperienceContactUrl

`func (o *NormalizedProjectRevision) SetAccountExperienceContactUrl(v string)`

SetAccountExperienceContactUrl sets AccountExperienceContactUrl field to given value.

### HasAccountExperienceContactUrl

`func (o *NormalizedProjectRevision) HasAccountExperienceContactUrl() bool`

HasAccountExperienceContactUrl returns a boolean if a field has been set.

### GetAccountExperienceCustomTranslations

`func (o *NormalizedProjectRevision) GetAccountExperienceCustomTranslations() []RevisionAccountExperienceCustomTranslation`

GetAccountExperienceCustomTranslations returns the AccountExperienceCustomTranslations field if non-nil, zero value otherwise.

### GetAccountExperienceCustomTranslationsOk

`func (o *NormalizedProjectRevision) GetAccountExperienceCustomTranslationsOk() (*[]RevisionAccountExperienceCustomTranslation, bool)`

GetAccountExperienceCustomTranslationsOk returns a tuple with the AccountExperienceCustomTranslations field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountExperienceCustomTranslations

`func (o *NormalizedProjectRevision) SetAccountExperienceCustomTranslations(v []RevisionAccountExperienceCustomTranslation)`

SetAccountExperienceCustomTranslations sets AccountExperienceCustomTranslations field to given value.

### HasAccountExperienceCustomTranslations

`func (o *NormalizedProjectRevision) HasAccountExperienceCustomTranslations() bool`

HasAccountExperienceCustomTranslations returns a boolean if a field has been set.

### GetAccountExperienceDefaultLocale

`func (o *NormalizedProjectRevision) GetAccountExperienceDefaultLocale() string`

GetAccountExperienceDefaultLocale returns the AccountExperienceDefaultLocale field if non-nil, zero value otherwise.

### GetAccountExperienceDefaultLocaleOk

`func (o *NormalizedProjectRevision) GetAccountExperienceDefaultLocaleOk() (*string, bool)`

GetAccountExperienceDefaultLocaleOk returns a tuple with the AccountExperienceDefaultLocale field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountExperienceDefaultLocale

`func (o *NormalizedProjectRevision) SetAccountExperienceDefaultLocale(v string)`

SetAccountExperienceDefaultLocale sets AccountExperienceDefaultLocale field to given value.

### HasAccountExperienceDefaultLocale

`func (o *NormalizedProjectRevision) HasAccountExperienceDefaultLocale() bool`

HasAccountExperienceDefaultLocale returns a boolean if a field has been set.

### GetAccountExperienceEnabledLocales

`func (o *NormalizedProjectRevision) GetAccountExperienceEnabledLocales() []string`

GetAccountExperienceEnabledLocales returns the AccountExperienceEnabledLocales field if non-nil, zero value otherwise.

### GetAccountExperienceEnabledLocalesOk

`func (o *NormalizedProjectRevision) GetAccountExperienceEnabledLocalesOk() (*[]string, bool)`

GetAccountExperienceEnabledLocalesOk returns a tuple with the AccountExperienceEnabledLocales field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountExperienceEnabledLocales

`func (o *NormalizedProjectRevision) SetAccountExperienceEnabledLocales(v []string)`

SetAccountExperienceEnabledLocales sets AccountExperienceEnabledLocales field to given value.

### HasAccountExperienceEnabledLocales

`func (o *NormalizedProjectRevision) HasAccountExperienceEnabledLocales() bool`

HasAccountExperienceEnabledLocales returns a boolean if a field has been set.

### GetAccountExperienceFaviconDark

`func (o *NormalizedProjectRevision) GetAccountExperienceFaviconDark() string`

GetAccountExperienceFaviconDark returns the AccountExperienceFaviconDark field if non-nil, zero value otherwise.

### GetAccountExperienceFaviconDarkOk

`func (o *NormalizedProjectRevision) GetAccountExperienceFaviconDarkOk() (*string, bool)`

GetAccountExperienceFaviconDarkOk returns a tuple with the AccountExperienceFaviconDark field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountExperienceFaviconDark

`func (o *NormalizedProjectRevision) SetAccountExperienceFaviconDark(v string)`

SetAccountExperienceFaviconDark sets AccountExperienceFaviconDark field to given value.

### HasAccountExperienceFaviconDark

`func (o *NormalizedProjectRevision) HasAccountExperienceFaviconDark() bool`

HasAccountExperienceFaviconDark returns a boolean if a field has been set.

### GetAccountExperienceFaviconLight

`func (o *NormalizedProjectRevision) GetAccountExperienceFaviconLight() string`

GetAccountExperienceFaviconLight returns the AccountExperienceFaviconLight field if non-nil, zero value otherwise.

### GetAccountExperienceFaviconLightOk

`func (o *NormalizedProjectRevision) GetAccountExperienceFaviconLightOk() (*string, bool)`

GetAccountExperienceFaviconLightOk returns a tuple with the AccountExperienceFaviconLight field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountExperienceFaviconLight

`func (o *NormalizedProjectRevision) SetAccountExperienceFaviconLight(v string)`

SetAccountExperienceFaviconLight sets AccountExperienceFaviconLight field to given value.

### HasAccountExperienceFaviconLight

`func (o *NormalizedProjectRevision) HasAccountExperienceFaviconLight() bool`

HasAccountExperienceFaviconLight returns a boolean if a field has been set.

### GetAccountExperienceHideOryBranding

`func (o *NormalizedProjectRevision) GetAccountExperienceHideOryBranding() bool`

GetAccountExperienceHideOryBranding returns the AccountExperienceHideOryBranding field if non-nil, zero value otherwise.

### GetAccountExperienceHideOryBrandingOk

`func (o *NormalizedProjectRevision) GetAccountExperienceHideOryBrandingOk() (*bool, bool)`

GetAccountExperienceHideOryBrandingOk returns a tuple with the AccountExperienceHideOryBranding field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountExperienceHideOryBranding

`func (o *NormalizedProjectRevision) SetAccountExperienceHideOryBranding(v bool)`

SetAccountExperienceHideOryBranding sets AccountExperienceHideOryBranding field to given value.

### HasAccountExperienceHideOryBranding

`func (o *NormalizedProjectRevision) HasAccountExperienceHideOryBranding() bool`

HasAccountExperienceHideOryBranding returns a boolean if a field has been set.

### GetAccountExperienceHideRegistrationLink

`func (o *NormalizedProjectRevision) GetAccountExperienceHideRegistrationLink() bool`

GetAccountExperienceHideRegistrationLink returns the AccountExperienceHideRegistrationLink field if non-nil, zero value otherwise.

### GetAccountExperienceHideRegistrationLinkOk

`func (o *NormalizedProjectRevision) GetAccountExperienceHideRegistrationLinkOk() (*bool, bool)`

GetAccountExperienceHideRegistrationLinkOk returns a tuple with the AccountExperienceHideRegistrationLink field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountExperienceHideRegistrationLink

`func (o *NormalizedProjectRevision) SetAccountExperienceHideRegistrationLink(v bool)`

SetAccountExperienceHideRegistrationLink sets AccountExperienceHideRegistrationLink field to given value.

### HasAccountExperienceHideRegistrationLink

`func (o *NormalizedProjectRevision) HasAccountExperienceHideRegistrationLink() bool`

HasAccountExperienceHideRegistrationLink returns a boolean if a field has been set.

### GetAccountExperienceIndexRouteMode

`func (o *NormalizedProjectRevision) GetAccountExperienceIndexRouteMode() string`

GetAccountExperienceIndexRouteMode returns the AccountExperienceIndexRouteMode field if non-nil, zero value otherwise.

### GetAccountExperienceIndexRouteModeOk

`func (o *NormalizedProjectRevision) GetAccountExperienceIndexRouteModeOk() (*string, bool)`

GetAccountExperienceIndexRouteModeOk returns a tuple with the AccountExperienceIndexRouteMode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountExperienceIndexRouteMode

`func (o *NormalizedProjectRevision) SetAccountExperienceIndexRouteMode(v string)`

SetAccountExperienceIndexRouteMode sets AccountExperienceIndexRouteMode field to given value.

### HasAccountExperienceIndexRouteMode

`func (o *NormalizedProjectRevision) HasAccountExperienceIndexRouteMode() bool`

HasAccountExperienceIndexRouteMode returns a boolean if a field has been set.

### GetAccountExperienceIndexRouteRedirectUrl

`func (o *NormalizedProjectRevision) GetAccountExperienceIndexRouteRedirectUrl() string`

GetAccountExperienceIndexRouteRedirectUrl returns the AccountExperienceIndexRouteRedirectUrl field if non-nil, zero value otherwise.

### GetAccountExperienceIndexRouteRedirectUrlOk

`func (o *NormalizedProjectRevision) GetAccountExperienceIndexRouteRedirectUrlOk() (*string, bool)`

GetAccountExperienceIndexRouteRedirectUrlOk returns a tuple with the AccountExperienceIndexRouteRedirectUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountExperienceIndexRouteRedirectUrl

`func (o *NormalizedProjectRevision) SetAccountExperienceIndexRouteRedirectUrl(v string)`

SetAccountExperienceIndexRouteRedirectUrl sets AccountExperienceIndexRouteRedirectUrl field to given value.

### HasAccountExperienceIndexRouteRedirectUrl

`func (o *NormalizedProjectRevision) HasAccountExperienceIndexRouteRedirectUrl() bool`

HasAccountExperienceIndexRouteRedirectUrl returns a boolean if a field has been set.

### GetAccountExperienceLocaleBehavior

`func (o *NormalizedProjectRevision) GetAccountExperienceLocaleBehavior() string`

GetAccountExperienceLocaleBehavior returns the AccountExperienceLocaleBehavior field if non-nil, zero value otherwise.

### GetAccountExperienceLocaleBehaviorOk

`func (o *NormalizedProjectRevision) GetAccountExperienceLocaleBehaviorOk() (*string, bool)`

GetAccountExperienceLocaleBehaviorOk returns a tuple with the AccountExperienceLocaleBehavior field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountExperienceLocaleBehavior

`func (o *NormalizedProjectRevision) SetAccountExperienceLocaleBehavior(v string)`

SetAccountExperienceLocaleBehavior sets AccountExperienceLocaleBehavior field to given value.

### HasAccountExperienceLocaleBehavior

`func (o *NormalizedProjectRevision) HasAccountExperienceLocaleBehavior() bool`

HasAccountExperienceLocaleBehavior returns a boolean if a field has been set.

### GetAccountExperienceLogoDark

`func (o *NormalizedProjectRevision) GetAccountExperienceLogoDark() string`

GetAccountExperienceLogoDark returns the AccountExperienceLogoDark field if non-nil, zero value otherwise.

### GetAccountExperienceLogoDarkOk

`func (o *NormalizedProjectRevision) GetAccountExperienceLogoDarkOk() (*string, bool)`

GetAccountExperienceLogoDarkOk returns a tuple with the AccountExperienceLogoDark field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountExperienceLogoDark

`func (o *NormalizedProjectRevision) SetAccountExperienceLogoDark(v string)`

SetAccountExperienceLogoDark sets AccountExperienceLogoDark field to given value.

### HasAccountExperienceLogoDark

`func (o *NormalizedProjectRevision) HasAccountExperienceLogoDark() bool`

HasAccountExperienceLogoDark returns a boolean if a field has been set.

### GetAccountExperienceLogoLight

`func (o *NormalizedProjectRevision) GetAccountExperienceLogoLight() string`

GetAccountExperienceLogoLight returns the AccountExperienceLogoLight field if non-nil, zero value otherwise.

### GetAccountExperienceLogoLightOk

`func (o *NormalizedProjectRevision) GetAccountExperienceLogoLightOk() (*string, bool)`

GetAccountExperienceLogoLightOk returns a tuple with the AccountExperienceLogoLight field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountExperienceLogoLight

`func (o *NormalizedProjectRevision) SetAccountExperienceLogoLight(v string)`

SetAccountExperienceLogoLight sets AccountExperienceLogoLight field to given value.

### HasAccountExperienceLogoLight

`func (o *NormalizedProjectRevision) HasAccountExperienceLogoLight() bool`

HasAccountExperienceLogoLight returns a boolean if a field has been set.

### GetAccountExperiencePrivacyPolicyUrl

`func (o *NormalizedProjectRevision) GetAccountExperiencePrivacyPolicyUrl() string`

GetAccountExperiencePrivacyPolicyUrl returns the AccountExperiencePrivacyPolicyUrl field if non-nil, zero value otherwise.

### GetAccountExperiencePrivacyPolicyUrlOk

`func (o *NormalizedProjectRevision) GetAccountExperiencePrivacyPolicyUrlOk() (*string, bool)`

GetAccountExperiencePrivacyPolicyUrlOk returns a tuple with the AccountExperiencePrivacyPolicyUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountExperiencePrivacyPolicyUrl

`func (o *NormalizedProjectRevision) SetAccountExperiencePrivacyPolicyUrl(v string)`

SetAccountExperiencePrivacyPolicyUrl sets AccountExperiencePrivacyPolicyUrl field to given value.

### HasAccountExperiencePrivacyPolicyUrl

`func (o *NormalizedProjectRevision) HasAccountExperiencePrivacyPolicyUrl() bool`

HasAccountExperiencePrivacyPolicyUrl returns a boolean if a field has been set.

### GetAccountExperienceShowLastUsedMethod

`func (o *NormalizedProjectRevision) GetAccountExperienceShowLastUsedMethod() bool`

GetAccountExperienceShowLastUsedMethod returns the AccountExperienceShowLastUsedMethod field if non-nil, zero value otherwise.

### GetAccountExperienceShowLastUsedMethodOk

`func (o *NormalizedProjectRevision) GetAccountExperienceShowLastUsedMethodOk() (*bool, bool)`

GetAccountExperienceShowLastUsedMethodOk returns a tuple with the AccountExperienceShowLastUsedMethod field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountExperienceShowLastUsedMethod

`func (o *NormalizedProjectRevision) SetAccountExperienceShowLastUsedMethod(v bool)`

SetAccountExperienceShowLastUsedMethod sets AccountExperienceShowLastUsedMethod field to given value.

### HasAccountExperienceShowLastUsedMethod

`func (o *NormalizedProjectRevision) HasAccountExperienceShowLastUsedMethod() bool`

HasAccountExperienceShowLastUsedMethod returns a boolean if a field has been set.

### GetAccountExperienceTermsOfServiceUrl

`func (o *NormalizedProjectRevision) GetAccountExperienceTermsOfServiceUrl() string`

GetAccountExperienceTermsOfServiceUrl returns the AccountExperienceTermsOfServiceUrl field if non-nil, zero value otherwise.

### GetAccountExperienceTermsOfServiceUrlOk

`func (o *NormalizedProjectRevision) GetAccountExperienceTermsOfServiceUrlOk() (*string, bool)`

GetAccountExperienceTermsOfServiceUrlOk returns a tuple with the AccountExperienceTermsOfServiceUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountExperienceTermsOfServiceUrl

`func (o *NormalizedProjectRevision) SetAccountExperienceTermsOfServiceUrl(v string)`

SetAccountExperienceTermsOfServiceUrl sets AccountExperienceTermsOfServiceUrl field to given value.

### HasAccountExperienceTermsOfServiceUrl

`func (o *NormalizedProjectRevision) HasAccountExperienceTermsOfServiceUrl() bool`

HasAccountExperienceTermsOfServiceUrl returns a boolean if a field has been set.

### GetAccountExperienceThemeVariablesDark

`func (o *NormalizedProjectRevision) GetAccountExperienceThemeVariablesDark() string`

GetAccountExperienceThemeVariablesDark returns the AccountExperienceThemeVariablesDark field if non-nil, zero value otherwise.

### GetAccountExperienceThemeVariablesDarkOk

`func (o *NormalizedProjectRevision) GetAccountExperienceThemeVariablesDarkOk() (*string, bool)`

GetAccountExperienceThemeVariablesDarkOk returns a tuple with the AccountExperienceThemeVariablesDark field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountExperienceThemeVariablesDark

`func (o *NormalizedProjectRevision) SetAccountExperienceThemeVariablesDark(v string)`

SetAccountExperienceThemeVariablesDark sets AccountExperienceThemeVariablesDark field to given value.

### HasAccountExperienceThemeVariablesDark

`func (o *NormalizedProjectRevision) HasAccountExperienceThemeVariablesDark() bool`

HasAccountExperienceThemeVariablesDark returns a boolean if a field has been set.

### GetAccountExperienceThemeVariablesLight

`func (o *NormalizedProjectRevision) GetAccountExperienceThemeVariablesLight() string`

GetAccountExperienceThemeVariablesLight returns the AccountExperienceThemeVariablesLight field if non-nil, zero value otherwise.

### GetAccountExperienceThemeVariablesLightOk

`func (o *NormalizedProjectRevision) GetAccountExperienceThemeVariablesLightOk() (*string, bool)`

GetAccountExperienceThemeVariablesLightOk returns a tuple with the AccountExperienceThemeVariablesLight field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountExperienceThemeVariablesLight

`func (o *NormalizedProjectRevision) SetAccountExperienceThemeVariablesLight(v string)`

SetAccountExperienceThemeVariablesLight sets AccountExperienceThemeVariablesLight field to given value.

### HasAccountExperienceThemeVariablesLight

`func (o *NormalizedProjectRevision) HasAccountExperienceThemeVariablesLight() bool`

HasAccountExperienceThemeVariablesLight returns a boolean if a field has been set.

### GetCreatedAt

`func (o *NormalizedProjectRevision) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *NormalizedProjectRevision) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *NormalizedProjectRevision) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *NormalizedProjectRevision) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetDisableAccountExperienceWelcomeScreen

`func (o *NormalizedProjectRevision) GetDisableAccountExperienceWelcomeScreen() bool`

GetDisableAccountExperienceWelcomeScreen returns the DisableAccountExperienceWelcomeScreen field if non-nil, zero value otherwise.

### GetDisableAccountExperienceWelcomeScreenOk

`func (o *NormalizedProjectRevision) GetDisableAccountExperienceWelcomeScreenOk() (*bool, bool)`

GetDisableAccountExperienceWelcomeScreenOk returns a tuple with the DisableAccountExperienceWelcomeScreen field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisableAccountExperienceWelcomeScreen

`func (o *NormalizedProjectRevision) SetDisableAccountExperienceWelcomeScreen(v bool)`

SetDisableAccountExperienceWelcomeScreen sets DisableAccountExperienceWelcomeScreen field to given value.

### HasDisableAccountExperienceWelcomeScreen

`func (o *NormalizedProjectRevision) HasDisableAccountExperienceWelcomeScreen() bool`

HasDisableAccountExperienceWelcomeScreen returns a boolean if a field has been set.

### GetEnableAxV2

`func (o *NormalizedProjectRevision) GetEnableAxV2() bool`

GetEnableAxV2 returns the EnableAxV2 field if non-nil, zero value otherwise.

### GetEnableAxV2Ok

`func (o *NormalizedProjectRevision) GetEnableAxV2Ok() (*bool, bool)`

GetEnableAxV2Ok returns a tuple with the EnableAxV2 field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnableAxV2

`func (o *NormalizedProjectRevision) SetEnableAxV2(v bool)`

SetEnableAxV2 sets EnableAxV2 field to given value.

### HasEnableAxV2

`func (o *NormalizedProjectRevision) HasEnableAxV2() bool`

HasEnableAxV2 returns a boolean if a field has been set.

### GetFeatureFlags

`func (o *NormalizedProjectRevision) GetFeatureFlags() map[string]bool`

GetFeatureFlags returns the FeatureFlags field if non-nil, zero value otherwise.

### GetFeatureFlagsOk

`func (o *NormalizedProjectRevision) GetFeatureFlagsOk() (*map[string]bool, bool)`

GetFeatureFlagsOk returns a tuple with the FeatureFlags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFeatureFlags

`func (o *NormalizedProjectRevision) SetFeatureFlags(v map[string]bool)`

SetFeatureFlags sets FeatureFlags field to given value.

### HasFeatureFlags

`func (o *NormalizedProjectRevision) HasFeatureFlags() bool`

HasFeatureFlags returns a boolean if a field has been set.

### GetHydraOauth2AllowedTopLevelClaims

`func (o *NormalizedProjectRevision) GetHydraOauth2AllowedTopLevelClaims() []string`

GetHydraOauth2AllowedTopLevelClaims returns the HydraOauth2AllowedTopLevelClaims field if non-nil, zero value otherwise.

### GetHydraOauth2AllowedTopLevelClaimsOk

`func (o *NormalizedProjectRevision) GetHydraOauth2AllowedTopLevelClaimsOk() (*[]string, bool)`

GetHydraOauth2AllowedTopLevelClaimsOk returns a tuple with the HydraOauth2AllowedTopLevelClaims field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraOauth2AllowedTopLevelClaims

`func (o *NormalizedProjectRevision) SetHydraOauth2AllowedTopLevelClaims(v []string)`

SetHydraOauth2AllowedTopLevelClaims sets HydraOauth2AllowedTopLevelClaims field to given value.

### HasHydraOauth2AllowedTopLevelClaims

`func (o *NormalizedProjectRevision) HasHydraOauth2AllowedTopLevelClaims() bool`

HasHydraOauth2AllowedTopLevelClaims returns a boolean if a field has been set.

### GetHydraOauth2ClientCredentialsDefaultGrantAllowedScope

`func (o *NormalizedProjectRevision) GetHydraOauth2ClientCredentialsDefaultGrantAllowedScope() bool`

GetHydraOauth2ClientCredentialsDefaultGrantAllowedScope returns the HydraOauth2ClientCredentialsDefaultGrantAllowedScope field if non-nil, zero value otherwise.

### GetHydraOauth2ClientCredentialsDefaultGrantAllowedScopeOk

`func (o *NormalizedProjectRevision) GetHydraOauth2ClientCredentialsDefaultGrantAllowedScopeOk() (*bool, bool)`

GetHydraOauth2ClientCredentialsDefaultGrantAllowedScopeOk returns a tuple with the HydraOauth2ClientCredentialsDefaultGrantAllowedScope field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraOauth2ClientCredentialsDefaultGrantAllowedScope

`func (o *NormalizedProjectRevision) SetHydraOauth2ClientCredentialsDefaultGrantAllowedScope(v bool)`

SetHydraOauth2ClientCredentialsDefaultGrantAllowedScope sets HydraOauth2ClientCredentialsDefaultGrantAllowedScope field to given value.

### HasHydraOauth2ClientCredentialsDefaultGrantAllowedScope

`func (o *NormalizedProjectRevision) HasHydraOauth2ClientCredentialsDefaultGrantAllowedScope() bool`

HasHydraOauth2ClientCredentialsDefaultGrantAllowedScope returns a boolean if a field has been set.

### GetHydraOauth2ClientIdMetadataDocumentAllowedUrlPatterns

`func (o *NormalizedProjectRevision) GetHydraOauth2ClientIdMetadataDocumentAllowedUrlPatterns() []string`

GetHydraOauth2ClientIdMetadataDocumentAllowedUrlPatterns returns the HydraOauth2ClientIdMetadataDocumentAllowedUrlPatterns field if non-nil, zero value otherwise.

### GetHydraOauth2ClientIdMetadataDocumentAllowedUrlPatternsOk

`func (o *NormalizedProjectRevision) GetHydraOauth2ClientIdMetadataDocumentAllowedUrlPatternsOk() (*[]string, bool)`

GetHydraOauth2ClientIdMetadataDocumentAllowedUrlPatternsOk returns a tuple with the HydraOauth2ClientIdMetadataDocumentAllowedUrlPatterns field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraOauth2ClientIdMetadataDocumentAllowedUrlPatterns

`func (o *NormalizedProjectRevision) SetHydraOauth2ClientIdMetadataDocumentAllowedUrlPatterns(v []string)`

SetHydraOauth2ClientIdMetadataDocumentAllowedUrlPatterns sets HydraOauth2ClientIdMetadataDocumentAllowedUrlPatterns field to given value.

### HasHydraOauth2ClientIdMetadataDocumentAllowedUrlPatterns

`func (o *NormalizedProjectRevision) HasHydraOauth2ClientIdMetadataDocumentAllowedUrlPatterns() bool`

HasHydraOauth2ClientIdMetadataDocumentAllowedUrlPatterns returns a boolean if a field has been set.

### GetHydraOauth2ClientIdMetadataDocumentAudience

`func (o *NormalizedProjectRevision) GetHydraOauth2ClientIdMetadataDocumentAudience() []string`

GetHydraOauth2ClientIdMetadataDocumentAudience returns the HydraOauth2ClientIdMetadataDocumentAudience field if non-nil, zero value otherwise.

### GetHydraOauth2ClientIdMetadataDocumentAudienceOk

`func (o *NormalizedProjectRevision) GetHydraOauth2ClientIdMetadataDocumentAudienceOk() (*[]string, bool)`

GetHydraOauth2ClientIdMetadataDocumentAudienceOk returns a tuple with the HydraOauth2ClientIdMetadataDocumentAudience field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraOauth2ClientIdMetadataDocumentAudience

`func (o *NormalizedProjectRevision) SetHydraOauth2ClientIdMetadataDocumentAudience(v []string)`

SetHydraOauth2ClientIdMetadataDocumentAudience sets HydraOauth2ClientIdMetadataDocumentAudience field to given value.

### HasHydraOauth2ClientIdMetadataDocumentAudience

`func (o *NormalizedProjectRevision) HasHydraOauth2ClientIdMetadataDocumentAudience() bool`

HasHydraOauth2ClientIdMetadataDocumentAudience returns a boolean if a field has been set.

### GetHydraOauth2ClientIdMetadataDocumentMode

`func (o *NormalizedProjectRevision) GetHydraOauth2ClientIdMetadataDocumentMode() string`

GetHydraOauth2ClientIdMetadataDocumentMode returns the HydraOauth2ClientIdMetadataDocumentMode field if non-nil, zero value otherwise.

### GetHydraOauth2ClientIdMetadataDocumentModeOk

`func (o *NormalizedProjectRevision) GetHydraOauth2ClientIdMetadataDocumentModeOk() (*string, bool)`

GetHydraOauth2ClientIdMetadataDocumentModeOk returns a tuple with the HydraOauth2ClientIdMetadataDocumentMode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraOauth2ClientIdMetadataDocumentMode

`func (o *NormalizedProjectRevision) SetHydraOauth2ClientIdMetadataDocumentMode(v string)`

SetHydraOauth2ClientIdMetadataDocumentMode sets HydraOauth2ClientIdMetadataDocumentMode field to given value.

### HasHydraOauth2ClientIdMetadataDocumentMode

`func (o *NormalizedProjectRevision) HasHydraOauth2ClientIdMetadataDocumentMode() bool`

HasHydraOauth2ClientIdMetadataDocumentMode returns a boolean if a field has been set.

### GetHydraOauth2ClientIdMetadataDocumentScope

`func (o *NormalizedProjectRevision) GetHydraOauth2ClientIdMetadataDocumentScope() []string`

GetHydraOauth2ClientIdMetadataDocumentScope returns the HydraOauth2ClientIdMetadataDocumentScope field if non-nil, zero value otherwise.

### GetHydraOauth2ClientIdMetadataDocumentScopeOk

`func (o *NormalizedProjectRevision) GetHydraOauth2ClientIdMetadataDocumentScopeOk() (*[]string, bool)`

GetHydraOauth2ClientIdMetadataDocumentScopeOk returns a tuple with the HydraOauth2ClientIdMetadataDocumentScope field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraOauth2ClientIdMetadataDocumentScope

`func (o *NormalizedProjectRevision) SetHydraOauth2ClientIdMetadataDocumentScope(v []string)`

SetHydraOauth2ClientIdMetadataDocumentScope sets HydraOauth2ClientIdMetadataDocumentScope field to given value.

### HasHydraOauth2ClientIdMetadataDocumentScope

`func (o *NormalizedProjectRevision) HasHydraOauth2ClientIdMetadataDocumentScope() bool`

HasHydraOauth2ClientIdMetadataDocumentScope returns a boolean if a field has been set.

### GetHydraOauth2DeviceAuthorizationTokenPollingInterval

`func (o *NormalizedProjectRevision) GetHydraOauth2DeviceAuthorizationTokenPollingInterval() string`

GetHydraOauth2DeviceAuthorizationTokenPollingInterval returns the HydraOauth2DeviceAuthorizationTokenPollingInterval field if non-nil, zero value otherwise.

### GetHydraOauth2DeviceAuthorizationTokenPollingIntervalOk

`func (o *NormalizedProjectRevision) GetHydraOauth2DeviceAuthorizationTokenPollingIntervalOk() (*string, bool)`

GetHydraOauth2DeviceAuthorizationTokenPollingIntervalOk returns a tuple with the HydraOauth2DeviceAuthorizationTokenPollingInterval field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraOauth2DeviceAuthorizationTokenPollingInterval

`func (o *NormalizedProjectRevision) SetHydraOauth2DeviceAuthorizationTokenPollingInterval(v string)`

SetHydraOauth2DeviceAuthorizationTokenPollingInterval sets HydraOauth2DeviceAuthorizationTokenPollingInterval field to given value.

### HasHydraOauth2DeviceAuthorizationTokenPollingInterval

`func (o *NormalizedProjectRevision) HasHydraOauth2DeviceAuthorizationTokenPollingInterval() bool`

HasHydraOauth2DeviceAuthorizationTokenPollingInterval returns a boolean if a field has been set.

### GetHydraOauth2DeviceAuthorizationUserCodeEntropyPreset

`func (o *NormalizedProjectRevision) GetHydraOauth2DeviceAuthorizationUserCodeEntropyPreset() string`

GetHydraOauth2DeviceAuthorizationUserCodeEntropyPreset returns the HydraOauth2DeviceAuthorizationUserCodeEntropyPreset field if non-nil, zero value otherwise.

### GetHydraOauth2DeviceAuthorizationUserCodeEntropyPresetOk

`func (o *NormalizedProjectRevision) GetHydraOauth2DeviceAuthorizationUserCodeEntropyPresetOk() (*string, bool)`

GetHydraOauth2DeviceAuthorizationUserCodeEntropyPresetOk returns a tuple with the HydraOauth2DeviceAuthorizationUserCodeEntropyPreset field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraOauth2DeviceAuthorizationUserCodeEntropyPreset

`func (o *NormalizedProjectRevision) SetHydraOauth2DeviceAuthorizationUserCodeEntropyPreset(v string)`

SetHydraOauth2DeviceAuthorizationUserCodeEntropyPreset sets HydraOauth2DeviceAuthorizationUserCodeEntropyPreset field to given value.

### HasHydraOauth2DeviceAuthorizationUserCodeEntropyPreset

`func (o *NormalizedProjectRevision) HasHydraOauth2DeviceAuthorizationUserCodeEntropyPreset() bool`

HasHydraOauth2DeviceAuthorizationUserCodeEntropyPreset returns a boolean if a field has been set.

### GetHydraOauth2ExcludeNotBeforeClaim

`func (o *NormalizedProjectRevision) GetHydraOauth2ExcludeNotBeforeClaim() bool`

GetHydraOauth2ExcludeNotBeforeClaim returns the HydraOauth2ExcludeNotBeforeClaim field if non-nil, zero value otherwise.

### GetHydraOauth2ExcludeNotBeforeClaimOk

`func (o *NormalizedProjectRevision) GetHydraOauth2ExcludeNotBeforeClaimOk() (*bool, bool)`

GetHydraOauth2ExcludeNotBeforeClaimOk returns a tuple with the HydraOauth2ExcludeNotBeforeClaim field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraOauth2ExcludeNotBeforeClaim

`func (o *NormalizedProjectRevision) SetHydraOauth2ExcludeNotBeforeClaim(v bool)`

SetHydraOauth2ExcludeNotBeforeClaim sets HydraOauth2ExcludeNotBeforeClaim field to given value.

### HasHydraOauth2ExcludeNotBeforeClaim

`func (o *NormalizedProjectRevision) HasHydraOauth2ExcludeNotBeforeClaim() bool`

HasHydraOauth2ExcludeNotBeforeClaim returns a boolean if a field has been set.

### GetHydraOauth2GrantJwtIatOptional

`func (o *NormalizedProjectRevision) GetHydraOauth2GrantJwtIatOptional() bool`

GetHydraOauth2GrantJwtIatOptional returns the HydraOauth2GrantJwtIatOptional field if non-nil, zero value otherwise.

### GetHydraOauth2GrantJwtIatOptionalOk

`func (o *NormalizedProjectRevision) GetHydraOauth2GrantJwtIatOptionalOk() (*bool, bool)`

GetHydraOauth2GrantJwtIatOptionalOk returns a tuple with the HydraOauth2GrantJwtIatOptional field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraOauth2GrantJwtIatOptional

`func (o *NormalizedProjectRevision) SetHydraOauth2GrantJwtIatOptional(v bool)`

SetHydraOauth2GrantJwtIatOptional sets HydraOauth2GrantJwtIatOptional field to given value.

### HasHydraOauth2GrantJwtIatOptional

`func (o *NormalizedProjectRevision) HasHydraOauth2GrantJwtIatOptional() bool`

HasHydraOauth2GrantJwtIatOptional returns a boolean if a field has been set.

### GetHydraOauth2GrantJwtJtiOptional

`func (o *NormalizedProjectRevision) GetHydraOauth2GrantJwtJtiOptional() bool`

GetHydraOauth2GrantJwtJtiOptional returns the HydraOauth2GrantJwtJtiOptional field if non-nil, zero value otherwise.

### GetHydraOauth2GrantJwtJtiOptionalOk

`func (o *NormalizedProjectRevision) GetHydraOauth2GrantJwtJtiOptionalOk() (*bool, bool)`

GetHydraOauth2GrantJwtJtiOptionalOk returns a tuple with the HydraOauth2GrantJwtJtiOptional field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraOauth2GrantJwtJtiOptional

`func (o *NormalizedProjectRevision) SetHydraOauth2GrantJwtJtiOptional(v bool)`

SetHydraOauth2GrantJwtJtiOptional sets HydraOauth2GrantJwtJtiOptional field to given value.

### HasHydraOauth2GrantJwtJtiOptional

`func (o *NormalizedProjectRevision) HasHydraOauth2GrantJwtJtiOptional() bool`

HasHydraOauth2GrantJwtJtiOptional returns a boolean if a field has been set.

### GetHydraOauth2GrantJwtMaxTtl

`func (o *NormalizedProjectRevision) GetHydraOauth2GrantJwtMaxTtl() string`

GetHydraOauth2GrantJwtMaxTtl returns the HydraOauth2GrantJwtMaxTtl field if non-nil, zero value otherwise.

### GetHydraOauth2GrantJwtMaxTtlOk

`func (o *NormalizedProjectRevision) GetHydraOauth2GrantJwtMaxTtlOk() (*string, bool)`

GetHydraOauth2GrantJwtMaxTtlOk returns a tuple with the HydraOauth2GrantJwtMaxTtl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraOauth2GrantJwtMaxTtl

`func (o *NormalizedProjectRevision) SetHydraOauth2GrantJwtMaxTtl(v string)`

SetHydraOauth2GrantJwtMaxTtl sets HydraOauth2GrantJwtMaxTtl field to given value.

### HasHydraOauth2GrantJwtMaxTtl

`func (o *NormalizedProjectRevision) HasHydraOauth2GrantJwtMaxTtl() bool`

HasHydraOauth2GrantJwtMaxTtl returns a boolean if a field has been set.

### GetHydraOauth2GrantJwtOmitAssertionAudience

`func (o *NormalizedProjectRevision) GetHydraOauth2GrantJwtOmitAssertionAudience() bool`

GetHydraOauth2GrantJwtOmitAssertionAudience returns the HydraOauth2GrantJwtOmitAssertionAudience field if non-nil, zero value otherwise.

### GetHydraOauth2GrantJwtOmitAssertionAudienceOk

`func (o *NormalizedProjectRevision) GetHydraOauth2GrantJwtOmitAssertionAudienceOk() (*bool, bool)`

GetHydraOauth2GrantJwtOmitAssertionAudienceOk returns a tuple with the HydraOauth2GrantJwtOmitAssertionAudience field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraOauth2GrantJwtOmitAssertionAudience

`func (o *NormalizedProjectRevision) SetHydraOauth2GrantJwtOmitAssertionAudience(v bool)`

SetHydraOauth2GrantJwtOmitAssertionAudience sets HydraOauth2GrantJwtOmitAssertionAudience field to given value.

### HasHydraOauth2GrantJwtOmitAssertionAudience

`func (o *NormalizedProjectRevision) HasHydraOauth2GrantJwtOmitAssertionAudience() bool`

HasHydraOauth2GrantJwtOmitAssertionAudience returns a boolean if a field has been set.

### GetHydraOauth2GrantRefreshTokenRotationGracePeriod

`func (o *NormalizedProjectRevision) GetHydraOauth2GrantRefreshTokenRotationGracePeriod() string`

GetHydraOauth2GrantRefreshTokenRotationGracePeriod returns the HydraOauth2GrantRefreshTokenRotationGracePeriod field if non-nil, zero value otherwise.

### GetHydraOauth2GrantRefreshTokenRotationGracePeriodOk

`func (o *NormalizedProjectRevision) GetHydraOauth2GrantRefreshTokenRotationGracePeriodOk() (*string, bool)`

GetHydraOauth2GrantRefreshTokenRotationGracePeriodOk returns a tuple with the HydraOauth2GrantRefreshTokenRotationGracePeriod field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraOauth2GrantRefreshTokenRotationGracePeriod

`func (o *NormalizedProjectRevision) SetHydraOauth2GrantRefreshTokenRotationGracePeriod(v string)`

SetHydraOauth2GrantRefreshTokenRotationGracePeriod sets HydraOauth2GrantRefreshTokenRotationGracePeriod field to given value.

### HasHydraOauth2GrantRefreshTokenRotationGracePeriod

`func (o *NormalizedProjectRevision) HasHydraOauth2GrantRefreshTokenRotationGracePeriod() bool`

HasHydraOauth2GrantRefreshTokenRotationGracePeriod returns a boolean if a field has been set.

### GetHydraOauth2GrantRefreshTokenRotationGraceReuseCount

`func (o *NormalizedProjectRevision) GetHydraOauth2GrantRefreshTokenRotationGraceReuseCount() int64`

GetHydraOauth2GrantRefreshTokenRotationGraceReuseCount returns the HydraOauth2GrantRefreshTokenRotationGraceReuseCount field if non-nil, zero value otherwise.

### GetHydraOauth2GrantRefreshTokenRotationGraceReuseCountOk

`func (o *NormalizedProjectRevision) GetHydraOauth2GrantRefreshTokenRotationGraceReuseCountOk() (*int64, bool)`

GetHydraOauth2GrantRefreshTokenRotationGraceReuseCountOk returns a tuple with the HydraOauth2GrantRefreshTokenRotationGraceReuseCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraOauth2GrantRefreshTokenRotationGraceReuseCount

`func (o *NormalizedProjectRevision) SetHydraOauth2GrantRefreshTokenRotationGraceReuseCount(v int64)`

SetHydraOauth2GrantRefreshTokenRotationGraceReuseCount sets HydraOauth2GrantRefreshTokenRotationGraceReuseCount field to given value.

### HasHydraOauth2GrantRefreshTokenRotationGraceReuseCount

`func (o *NormalizedProjectRevision) HasHydraOauth2GrantRefreshTokenRotationGraceReuseCount() bool`

HasHydraOauth2GrantRefreshTokenRotationGraceReuseCount returns a boolean if a field has been set.

### GetHydraOauth2MirrorTopLevelClaims

`func (o *NormalizedProjectRevision) GetHydraOauth2MirrorTopLevelClaims() bool`

GetHydraOauth2MirrorTopLevelClaims returns the HydraOauth2MirrorTopLevelClaims field if non-nil, zero value otherwise.

### GetHydraOauth2MirrorTopLevelClaimsOk

`func (o *NormalizedProjectRevision) GetHydraOauth2MirrorTopLevelClaimsOk() (*bool, bool)`

GetHydraOauth2MirrorTopLevelClaimsOk returns a tuple with the HydraOauth2MirrorTopLevelClaims field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraOauth2MirrorTopLevelClaims

`func (o *NormalizedProjectRevision) SetHydraOauth2MirrorTopLevelClaims(v bool)`

SetHydraOauth2MirrorTopLevelClaims sets HydraOauth2MirrorTopLevelClaims field to given value.

### HasHydraOauth2MirrorTopLevelClaims

`func (o *NormalizedProjectRevision) HasHydraOauth2MirrorTopLevelClaims() bool`

HasHydraOauth2MirrorTopLevelClaims returns a boolean if a field has been set.

### GetHydraOauth2PkceEnforced

`func (o *NormalizedProjectRevision) GetHydraOauth2PkceEnforced() bool`

GetHydraOauth2PkceEnforced returns the HydraOauth2PkceEnforced field if non-nil, zero value otherwise.

### GetHydraOauth2PkceEnforcedOk

`func (o *NormalizedProjectRevision) GetHydraOauth2PkceEnforcedOk() (*bool, bool)`

GetHydraOauth2PkceEnforcedOk returns a tuple with the HydraOauth2PkceEnforced field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraOauth2PkceEnforced

`func (o *NormalizedProjectRevision) SetHydraOauth2PkceEnforced(v bool)`

SetHydraOauth2PkceEnforced sets HydraOauth2PkceEnforced field to given value.

### HasHydraOauth2PkceEnforced

`func (o *NormalizedProjectRevision) HasHydraOauth2PkceEnforced() bool`

HasHydraOauth2PkceEnforced returns a boolean if a field has been set.

### GetHydraOauth2PkceEnforcedForPublicClients

`func (o *NormalizedProjectRevision) GetHydraOauth2PkceEnforcedForPublicClients() bool`

GetHydraOauth2PkceEnforcedForPublicClients returns the HydraOauth2PkceEnforcedForPublicClients field if non-nil, zero value otherwise.

### GetHydraOauth2PkceEnforcedForPublicClientsOk

`func (o *NormalizedProjectRevision) GetHydraOauth2PkceEnforcedForPublicClientsOk() (*bool, bool)`

GetHydraOauth2PkceEnforcedForPublicClientsOk returns a tuple with the HydraOauth2PkceEnforcedForPublicClients field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraOauth2PkceEnforcedForPublicClients

`func (o *NormalizedProjectRevision) SetHydraOauth2PkceEnforcedForPublicClients(v bool)`

SetHydraOauth2PkceEnforcedForPublicClients sets HydraOauth2PkceEnforcedForPublicClients field to given value.

### HasHydraOauth2PkceEnforcedForPublicClients

`func (o *NormalizedProjectRevision) HasHydraOauth2PkceEnforcedForPublicClients() bool`

HasHydraOauth2PkceEnforcedForPublicClients returns a boolean if a field has been set.

### GetHydraOauth2PreserveExtClaims

`func (o *NormalizedProjectRevision) GetHydraOauth2PreserveExtClaims() bool`

GetHydraOauth2PreserveExtClaims returns the HydraOauth2PreserveExtClaims field if non-nil, zero value otherwise.

### GetHydraOauth2PreserveExtClaimsOk

`func (o *NormalizedProjectRevision) GetHydraOauth2PreserveExtClaimsOk() (*bool, bool)`

GetHydraOauth2PreserveExtClaimsOk returns a tuple with the HydraOauth2PreserveExtClaims field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraOauth2PreserveExtClaims

`func (o *NormalizedProjectRevision) SetHydraOauth2PreserveExtClaims(v bool)`

SetHydraOauth2PreserveExtClaims sets HydraOauth2PreserveExtClaims field to given value.

### HasHydraOauth2PreserveExtClaims

`func (o *NormalizedProjectRevision) HasHydraOauth2PreserveExtClaims() bool`

HasHydraOauth2PreserveExtClaims returns a boolean if a field has been set.

### GetHydraOauth2RefreshTokenHook

`func (o *NormalizedProjectRevision) GetHydraOauth2RefreshTokenHook() string`

GetHydraOauth2RefreshTokenHook returns the HydraOauth2RefreshTokenHook field if non-nil, zero value otherwise.

### GetHydraOauth2RefreshTokenHookOk

`func (o *NormalizedProjectRevision) GetHydraOauth2RefreshTokenHookOk() (*string, bool)`

GetHydraOauth2RefreshTokenHookOk returns a tuple with the HydraOauth2RefreshTokenHook field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraOauth2RefreshTokenHook

`func (o *NormalizedProjectRevision) SetHydraOauth2RefreshTokenHook(v string)`

SetHydraOauth2RefreshTokenHook sets HydraOauth2RefreshTokenHook field to given value.

### HasHydraOauth2RefreshTokenHook

`func (o *NormalizedProjectRevision) HasHydraOauth2RefreshTokenHook() bool`

HasHydraOauth2RefreshTokenHook returns a boolean if a field has been set.

### GetHydraOauth2TokenHook

`func (o *NormalizedProjectRevision) GetHydraOauth2TokenHook() string`

GetHydraOauth2TokenHook returns the HydraOauth2TokenHook field if non-nil, zero value otherwise.

### GetHydraOauth2TokenHookOk

`func (o *NormalizedProjectRevision) GetHydraOauth2TokenHookOk() (*string, bool)`

GetHydraOauth2TokenHookOk returns a tuple with the HydraOauth2TokenHook field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraOauth2TokenHook

`func (o *NormalizedProjectRevision) SetHydraOauth2TokenHook(v string)`

SetHydraOauth2TokenHook sets HydraOauth2TokenHook field to given value.

### HasHydraOauth2TokenHook

`func (o *NormalizedProjectRevision) HasHydraOauth2TokenHook() bool`

HasHydraOauth2TokenHook returns a boolean if a field has been set.

### GetHydraOauth2TokenPrefix

`func (o *NormalizedProjectRevision) GetHydraOauth2TokenPrefix() string`

GetHydraOauth2TokenPrefix returns the HydraOauth2TokenPrefix field if non-nil, zero value otherwise.

### GetHydraOauth2TokenPrefixOk

`func (o *NormalizedProjectRevision) GetHydraOauth2TokenPrefixOk() (*string, bool)`

GetHydraOauth2TokenPrefixOk returns a tuple with the HydraOauth2TokenPrefix field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraOauth2TokenPrefix

`func (o *NormalizedProjectRevision) SetHydraOauth2TokenPrefix(v string)`

SetHydraOauth2TokenPrefix sets HydraOauth2TokenPrefix field to given value.

### HasHydraOauth2TokenPrefix

`func (o *NormalizedProjectRevision) HasHydraOauth2TokenPrefix() bool`

HasHydraOauth2TokenPrefix returns a boolean if a field has been set.

### GetHydraOidcDynamicClientRegistrationDefaultAudience

`func (o *NormalizedProjectRevision) GetHydraOidcDynamicClientRegistrationDefaultAudience() []string`

GetHydraOidcDynamicClientRegistrationDefaultAudience returns the HydraOidcDynamicClientRegistrationDefaultAudience field if non-nil, zero value otherwise.

### GetHydraOidcDynamicClientRegistrationDefaultAudienceOk

`func (o *NormalizedProjectRevision) GetHydraOidcDynamicClientRegistrationDefaultAudienceOk() (*[]string, bool)`

GetHydraOidcDynamicClientRegistrationDefaultAudienceOk returns a tuple with the HydraOidcDynamicClientRegistrationDefaultAudience field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraOidcDynamicClientRegistrationDefaultAudience

`func (o *NormalizedProjectRevision) SetHydraOidcDynamicClientRegistrationDefaultAudience(v []string)`

SetHydraOidcDynamicClientRegistrationDefaultAudience sets HydraOidcDynamicClientRegistrationDefaultAudience field to given value.

### HasHydraOidcDynamicClientRegistrationDefaultAudience

`func (o *NormalizedProjectRevision) HasHydraOidcDynamicClientRegistrationDefaultAudience() bool`

HasHydraOidcDynamicClientRegistrationDefaultAudience returns a boolean if a field has been set.

### GetHydraOidcDynamicClientRegistrationDefaultScope

`func (o *NormalizedProjectRevision) GetHydraOidcDynamicClientRegistrationDefaultScope() []string`

GetHydraOidcDynamicClientRegistrationDefaultScope returns the HydraOidcDynamicClientRegistrationDefaultScope field if non-nil, zero value otherwise.

### GetHydraOidcDynamicClientRegistrationDefaultScopeOk

`func (o *NormalizedProjectRevision) GetHydraOidcDynamicClientRegistrationDefaultScopeOk() (*[]string, bool)`

GetHydraOidcDynamicClientRegistrationDefaultScopeOk returns a tuple with the HydraOidcDynamicClientRegistrationDefaultScope field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraOidcDynamicClientRegistrationDefaultScope

`func (o *NormalizedProjectRevision) SetHydraOidcDynamicClientRegistrationDefaultScope(v []string)`

SetHydraOidcDynamicClientRegistrationDefaultScope sets HydraOidcDynamicClientRegistrationDefaultScope field to given value.

### HasHydraOidcDynamicClientRegistrationDefaultScope

`func (o *NormalizedProjectRevision) HasHydraOidcDynamicClientRegistrationDefaultScope() bool`

HasHydraOidcDynamicClientRegistrationDefaultScope returns a boolean if a field has been set.

### GetHydraOidcDynamicClientRegistrationEnabled

`func (o *NormalizedProjectRevision) GetHydraOidcDynamicClientRegistrationEnabled() bool`

GetHydraOidcDynamicClientRegistrationEnabled returns the HydraOidcDynamicClientRegistrationEnabled field if non-nil, zero value otherwise.

### GetHydraOidcDynamicClientRegistrationEnabledOk

`func (o *NormalizedProjectRevision) GetHydraOidcDynamicClientRegistrationEnabledOk() (*bool, bool)`

GetHydraOidcDynamicClientRegistrationEnabledOk returns a tuple with the HydraOidcDynamicClientRegistrationEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraOidcDynamicClientRegistrationEnabled

`func (o *NormalizedProjectRevision) SetHydraOidcDynamicClientRegistrationEnabled(v bool)`

SetHydraOidcDynamicClientRegistrationEnabled sets HydraOidcDynamicClientRegistrationEnabled field to given value.

### HasHydraOidcDynamicClientRegistrationEnabled

`func (o *NormalizedProjectRevision) HasHydraOidcDynamicClientRegistrationEnabled() bool`

HasHydraOidcDynamicClientRegistrationEnabled returns a boolean if a field has been set.

### GetHydraOidcSubjectIdentifiersPairwiseSalt

`func (o *NormalizedProjectRevision) GetHydraOidcSubjectIdentifiersPairwiseSalt() string`

GetHydraOidcSubjectIdentifiersPairwiseSalt returns the HydraOidcSubjectIdentifiersPairwiseSalt field if non-nil, zero value otherwise.

### GetHydraOidcSubjectIdentifiersPairwiseSaltOk

`func (o *NormalizedProjectRevision) GetHydraOidcSubjectIdentifiersPairwiseSaltOk() (*string, bool)`

GetHydraOidcSubjectIdentifiersPairwiseSaltOk returns a tuple with the HydraOidcSubjectIdentifiersPairwiseSalt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraOidcSubjectIdentifiersPairwiseSalt

`func (o *NormalizedProjectRevision) SetHydraOidcSubjectIdentifiersPairwiseSalt(v string)`

SetHydraOidcSubjectIdentifiersPairwiseSalt sets HydraOidcSubjectIdentifiersPairwiseSalt field to given value.

### HasHydraOidcSubjectIdentifiersPairwiseSalt

`func (o *NormalizedProjectRevision) HasHydraOidcSubjectIdentifiersPairwiseSalt() bool`

HasHydraOidcSubjectIdentifiersPairwiseSalt returns a boolean if a field has been set.

### GetHydraOidcSubjectIdentifiersSupportedTypes

`func (o *NormalizedProjectRevision) GetHydraOidcSubjectIdentifiersSupportedTypes() []string`

GetHydraOidcSubjectIdentifiersSupportedTypes returns the HydraOidcSubjectIdentifiersSupportedTypes field if non-nil, zero value otherwise.

### GetHydraOidcSubjectIdentifiersSupportedTypesOk

`func (o *NormalizedProjectRevision) GetHydraOidcSubjectIdentifiersSupportedTypesOk() (*[]string, bool)`

GetHydraOidcSubjectIdentifiersSupportedTypesOk returns a tuple with the HydraOidcSubjectIdentifiersSupportedTypes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraOidcSubjectIdentifiersSupportedTypes

`func (o *NormalizedProjectRevision) SetHydraOidcSubjectIdentifiersSupportedTypes(v []string)`

SetHydraOidcSubjectIdentifiersSupportedTypes sets HydraOidcSubjectIdentifiersSupportedTypes field to given value.

### HasHydraOidcSubjectIdentifiersSupportedTypes

`func (o *NormalizedProjectRevision) HasHydraOidcSubjectIdentifiersSupportedTypes() bool`

HasHydraOidcSubjectIdentifiersSupportedTypes returns a boolean if a field has been set.

### GetHydraSecretsCookie

`func (o *NormalizedProjectRevision) GetHydraSecretsCookie() []string`

GetHydraSecretsCookie returns the HydraSecretsCookie field if non-nil, zero value otherwise.

### GetHydraSecretsCookieOk

`func (o *NormalizedProjectRevision) GetHydraSecretsCookieOk() (*[]string, bool)`

GetHydraSecretsCookieOk returns a tuple with the HydraSecretsCookie field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraSecretsCookie

`func (o *NormalizedProjectRevision) SetHydraSecretsCookie(v []string)`

SetHydraSecretsCookie sets HydraSecretsCookie field to given value.

### HasHydraSecretsCookie

`func (o *NormalizedProjectRevision) HasHydraSecretsCookie() bool`

HasHydraSecretsCookie returns a boolean if a field has been set.

### GetHydraSecretsPagination

`func (o *NormalizedProjectRevision) GetHydraSecretsPagination() []string`

GetHydraSecretsPagination returns the HydraSecretsPagination field if non-nil, zero value otherwise.

### GetHydraSecretsPaginationOk

`func (o *NormalizedProjectRevision) GetHydraSecretsPaginationOk() (*[]string, bool)`

GetHydraSecretsPaginationOk returns a tuple with the HydraSecretsPagination field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraSecretsPagination

`func (o *NormalizedProjectRevision) SetHydraSecretsPagination(v []string)`

SetHydraSecretsPagination sets HydraSecretsPagination field to given value.

### HasHydraSecretsPagination

`func (o *NormalizedProjectRevision) HasHydraSecretsPagination() bool`

HasHydraSecretsPagination returns a boolean if a field has been set.

### GetHydraSecretsSystem

`func (o *NormalizedProjectRevision) GetHydraSecretsSystem() []string`

GetHydraSecretsSystem returns the HydraSecretsSystem field if non-nil, zero value otherwise.

### GetHydraSecretsSystemOk

`func (o *NormalizedProjectRevision) GetHydraSecretsSystemOk() (*[]string, bool)`

GetHydraSecretsSystemOk returns a tuple with the HydraSecretsSystem field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraSecretsSystem

`func (o *NormalizedProjectRevision) SetHydraSecretsSystem(v []string)`

SetHydraSecretsSystem sets HydraSecretsSystem field to given value.

### HasHydraSecretsSystem

`func (o *NormalizedProjectRevision) HasHydraSecretsSystem() bool`

HasHydraSecretsSystem returns a boolean if a field has been set.

### GetHydraServeCookiesSameSiteLegacyWorkaround

`func (o *NormalizedProjectRevision) GetHydraServeCookiesSameSiteLegacyWorkaround() bool`

GetHydraServeCookiesSameSiteLegacyWorkaround returns the HydraServeCookiesSameSiteLegacyWorkaround field if non-nil, zero value otherwise.

### GetHydraServeCookiesSameSiteLegacyWorkaroundOk

`func (o *NormalizedProjectRevision) GetHydraServeCookiesSameSiteLegacyWorkaroundOk() (*bool, bool)`

GetHydraServeCookiesSameSiteLegacyWorkaroundOk returns a tuple with the HydraServeCookiesSameSiteLegacyWorkaround field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraServeCookiesSameSiteLegacyWorkaround

`func (o *NormalizedProjectRevision) SetHydraServeCookiesSameSiteLegacyWorkaround(v bool)`

SetHydraServeCookiesSameSiteLegacyWorkaround sets HydraServeCookiesSameSiteLegacyWorkaround field to given value.

### HasHydraServeCookiesSameSiteLegacyWorkaround

`func (o *NormalizedProjectRevision) HasHydraServeCookiesSameSiteLegacyWorkaround() bool`

HasHydraServeCookiesSameSiteLegacyWorkaround returns a boolean if a field has been set.

### GetHydraServeCookiesSameSiteMode

`func (o *NormalizedProjectRevision) GetHydraServeCookiesSameSiteMode() string`

GetHydraServeCookiesSameSiteMode returns the HydraServeCookiesSameSiteMode field if non-nil, zero value otherwise.

### GetHydraServeCookiesSameSiteModeOk

`func (o *NormalizedProjectRevision) GetHydraServeCookiesSameSiteModeOk() (*string, bool)`

GetHydraServeCookiesSameSiteModeOk returns a tuple with the HydraServeCookiesSameSiteMode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraServeCookiesSameSiteMode

`func (o *NormalizedProjectRevision) SetHydraServeCookiesSameSiteMode(v string)`

SetHydraServeCookiesSameSiteMode sets HydraServeCookiesSameSiteMode field to given value.

### HasHydraServeCookiesSameSiteMode

`func (o *NormalizedProjectRevision) HasHydraServeCookiesSameSiteMode() bool`

HasHydraServeCookiesSameSiteMode returns a boolean if a field has been set.

### GetHydraStrategiesAccessToken

`func (o *NormalizedProjectRevision) GetHydraStrategiesAccessToken() string`

GetHydraStrategiesAccessToken returns the HydraStrategiesAccessToken field if non-nil, zero value otherwise.

### GetHydraStrategiesAccessTokenOk

`func (o *NormalizedProjectRevision) GetHydraStrategiesAccessTokenOk() (*string, bool)`

GetHydraStrategiesAccessTokenOk returns a tuple with the HydraStrategiesAccessToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraStrategiesAccessToken

`func (o *NormalizedProjectRevision) SetHydraStrategiesAccessToken(v string)`

SetHydraStrategiesAccessToken sets HydraStrategiesAccessToken field to given value.

### HasHydraStrategiesAccessToken

`func (o *NormalizedProjectRevision) HasHydraStrategiesAccessToken() bool`

HasHydraStrategiesAccessToken returns a boolean if a field has been set.

### GetHydraStrategiesJwtScopeClaim

`func (o *NormalizedProjectRevision) GetHydraStrategiesJwtScopeClaim() string`

GetHydraStrategiesJwtScopeClaim returns the HydraStrategiesJwtScopeClaim field if non-nil, zero value otherwise.

### GetHydraStrategiesJwtScopeClaimOk

`func (o *NormalizedProjectRevision) GetHydraStrategiesJwtScopeClaimOk() (*string, bool)`

GetHydraStrategiesJwtScopeClaimOk returns a tuple with the HydraStrategiesJwtScopeClaim field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraStrategiesJwtScopeClaim

`func (o *NormalizedProjectRevision) SetHydraStrategiesJwtScopeClaim(v string)`

SetHydraStrategiesJwtScopeClaim sets HydraStrategiesJwtScopeClaim field to given value.

### HasHydraStrategiesJwtScopeClaim

`func (o *NormalizedProjectRevision) HasHydraStrategiesJwtScopeClaim() bool`

HasHydraStrategiesJwtScopeClaim returns a boolean if a field has been set.

### GetHydraStrategiesScope

`func (o *NormalizedProjectRevision) GetHydraStrategiesScope() string`

GetHydraStrategiesScope returns the HydraStrategiesScope field if non-nil, zero value otherwise.

### GetHydraStrategiesScopeOk

`func (o *NormalizedProjectRevision) GetHydraStrategiesScopeOk() (*string, bool)`

GetHydraStrategiesScopeOk returns a tuple with the HydraStrategiesScope field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraStrategiesScope

`func (o *NormalizedProjectRevision) SetHydraStrategiesScope(v string)`

SetHydraStrategiesScope sets HydraStrategiesScope field to given value.

### HasHydraStrategiesScope

`func (o *NormalizedProjectRevision) HasHydraStrategiesScope() bool`

HasHydraStrategiesScope returns a boolean if a field has been set.

### GetHydraTtlAccessToken

`func (o *NormalizedProjectRevision) GetHydraTtlAccessToken() string`

GetHydraTtlAccessToken returns the HydraTtlAccessToken field if non-nil, zero value otherwise.

### GetHydraTtlAccessTokenOk

`func (o *NormalizedProjectRevision) GetHydraTtlAccessTokenOk() (*string, bool)`

GetHydraTtlAccessTokenOk returns a tuple with the HydraTtlAccessToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraTtlAccessToken

`func (o *NormalizedProjectRevision) SetHydraTtlAccessToken(v string)`

SetHydraTtlAccessToken sets HydraTtlAccessToken field to given value.

### HasHydraTtlAccessToken

`func (o *NormalizedProjectRevision) HasHydraTtlAccessToken() bool`

HasHydraTtlAccessToken returns a boolean if a field has been set.

### GetHydraTtlAuthCode

`func (o *NormalizedProjectRevision) GetHydraTtlAuthCode() string`

GetHydraTtlAuthCode returns the HydraTtlAuthCode field if non-nil, zero value otherwise.

### GetHydraTtlAuthCodeOk

`func (o *NormalizedProjectRevision) GetHydraTtlAuthCodeOk() (*string, bool)`

GetHydraTtlAuthCodeOk returns a tuple with the HydraTtlAuthCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraTtlAuthCode

`func (o *NormalizedProjectRevision) SetHydraTtlAuthCode(v string)`

SetHydraTtlAuthCode sets HydraTtlAuthCode field to given value.

### HasHydraTtlAuthCode

`func (o *NormalizedProjectRevision) HasHydraTtlAuthCode() bool`

HasHydraTtlAuthCode returns a boolean if a field has been set.

### GetHydraTtlDeviceUserCode

`func (o *NormalizedProjectRevision) GetHydraTtlDeviceUserCode() string`

GetHydraTtlDeviceUserCode returns the HydraTtlDeviceUserCode field if non-nil, zero value otherwise.

### GetHydraTtlDeviceUserCodeOk

`func (o *NormalizedProjectRevision) GetHydraTtlDeviceUserCodeOk() (*string, bool)`

GetHydraTtlDeviceUserCodeOk returns a tuple with the HydraTtlDeviceUserCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraTtlDeviceUserCode

`func (o *NormalizedProjectRevision) SetHydraTtlDeviceUserCode(v string)`

SetHydraTtlDeviceUserCode sets HydraTtlDeviceUserCode field to given value.

### HasHydraTtlDeviceUserCode

`func (o *NormalizedProjectRevision) HasHydraTtlDeviceUserCode() bool`

HasHydraTtlDeviceUserCode returns a boolean if a field has been set.

### GetHydraTtlIdToken

`func (o *NormalizedProjectRevision) GetHydraTtlIdToken() string`

GetHydraTtlIdToken returns the HydraTtlIdToken field if non-nil, zero value otherwise.

### GetHydraTtlIdTokenOk

`func (o *NormalizedProjectRevision) GetHydraTtlIdTokenOk() (*string, bool)`

GetHydraTtlIdTokenOk returns a tuple with the HydraTtlIdToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraTtlIdToken

`func (o *NormalizedProjectRevision) SetHydraTtlIdToken(v string)`

SetHydraTtlIdToken sets HydraTtlIdToken field to given value.

### HasHydraTtlIdToken

`func (o *NormalizedProjectRevision) HasHydraTtlIdToken() bool`

HasHydraTtlIdToken returns a boolean if a field has been set.

### GetHydraTtlLoginConsentRequest

`func (o *NormalizedProjectRevision) GetHydraTtlLoginConsentRequest() string`

GetHydraTtlLoginConsentRequest returns the HydraTtlLoginConsentRequest field if non-nil, zero value otherwise.

### GetHydraTtlLoginConsentRequestOk

`func (o *NormalizedProjectRevision) GetHydraTtlLoginConsentRequestOk() (*string, bool)`

GetHydraTtlLoginConsentRequestOk returns a tuple with the HydraTtlLoginConsentRequest field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraTtlLoginConsentRequest

`func (o *NormalizedProjectRevision) SetHydraTtlLoginConsentRequest(v string)`

SetHydraTtlLoginConsentRequest sets HydraTtlLoginConsentRequest field to given value.

### HasHydraTtlLoginConsentRequest

`func (o *NormalizedProjectRevision) HasHydraTtlLoginConsentRequest() bool`

HasHydraTtlLoginConsentRequest returns a boolean if a field has been set.

### GetHydraTtlRefreshToken

`func (o *NormalizedProjectRevision) GetHydraTtlRefreshToken() string`

GetHydraTtlRefreshToken returns the HydraTtlRefreshToken field if non-nil, zero value otherwise.

### GetHydraTtlRefreshTokenOk

`func (o *NormalizedProjectRevision) GetHydraTtlRefreshTokenOk() (*string, bool)`

GetHydraTtlRefreshTokenOk returns a tuple with the HydraTtlRefreshToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraTtlRefreshToken

`func (o *NormalizedProjectRevision) SetHydraTtlRefreshToken(v string)`

SetHydraTtlRefreshToken sets HydraTtlRefreshToken field to given value.

### HasHydraTtlRefreshToken

`func (o *NormalizedProjectRevision) HasHydraTtlRefreshToken() bool`

HasHydraTtlRefreshToken returns a boolean if a field has been set.

### GetHydraUrlsConsent

`func (o *NormalizedProjectRevision) GetHydraUrlsConsent() string`

GetHydraUrlsConsent returns the HydraUrlsConsent field if non-nil, zero value otherwise.

### GetHydraUrlsConsentOk

`func (o *NormalizedProjectRevision) GetHydraUrlsConsentOk() (*string, bool)`

GetHydraUrlsConsentOk returns a tuple with the HydraUrlsConsent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraUrlsConsent

`func (o *NormalizedProjectRevision) SetHydraUrlsConsent(v string)`

SetHydraUrlsConsent sets HydraUrlsConsent field to given value.

### HasHydraUrlsConsent

`func (o *NormalizedProjectRevision) HasHydraUrlsConsent() bool`

HasHydraUrlsConsent returns a boolean if a field has been set.

### GetHydraUrlsDeviceSuccess

`func (o *NormalizedProjectRevision) GetHydraUrlsDeviceSuccess() string`

GetHydraUrlsDeviceSuccess returns the HydraUrlsDeviceSuccess field if non-nil, zero value otherwise.

### GetHydraUrlsDeviceSuccessOk

`func (o *NormalizedProjectRevision) GetHydraUrlsDeviceSuccessOk() (*string, bool)`

GetHydraUrlsDeviceSuccessOk returns a tuple with the HydraUrlsDeviceSuccess field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraUrlsDeviceSuccess

`func (o *NormalizedProjectRevision) SetHydraUrlsDeviceSuccess(v string)`

SetHydraUrlsDeviceSuccess sets HydraUrlsDeviceSuccess field to given value.

### HasHydraUrlsDeviceSuccess

`func (o *NormalizedProjectRevision) HasHydraUrlsDeviceSuccess() bool`

HasHydraUrlsDeviceSuccess returns a boolean if a field has been set.

### GetHydraUrlsDeviceVerification

`func (o *NormalizedProjectRevision) GetHydraUrlsDeviceVerification() string`

GetHydraUrlsDeviceVerification returns the HydraUrlsDeviceVerification field if non-nil, zero value otherwise.

### GetHydraUrlsDeviceVerificationOk

`func (o *NormalizedProjectRevision) GetHydraUrlsDeviceVerificationOk() (*string, bool)`

GetHydraUrlsDeviceVerificationOk returns a tuple with the HydraUrlsDeviceVerification field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraUrlsDeviceVerification

`func (o *NormalizedProjectRevision) SetHydraUrlsDeviceVerification(v string)`

SetHydraUrlsDeviceVerification sets HydraUrlsDeviceVerification field to given value.

### HasHydraUrlsDeviceVerification

`func (o *NormalizedProjectRevision) HasHydraUrlsDeviceVerification() bool`

HasHydraUrlsDeviceVerification returns a boolean if a field has been set.

### GetHydraUrlsError

`func (o *NormalizedProjectRevision) GetHydraUrlsError() string`

GetHydraUrlsError returns the HydraUrlsError field if non-nil, zero value otherwise.

### GetHydraUrlsErrorOk

`func (o *NormalizedProjectRevision) GetHydraUrlsErrorOk() (*string, bool)`

GetHydraUrlsErrorOk returns a tuple with the HydraUrlsError field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraUrlsError

`func (o *NormalizedProjectRevision) SetHydraUrlsError(v string)`

SetHydraUrlsError sets HydraUrlsError field to given value.

### HasHydraUrlsError

`func (o *NormalizedProjectRevision) HasHydraUrlsError() bool`

HasHydraUrlsError returns a boolean if a field has been set.

### GetHydraUrlsLogin

`func (o *NormalizedProjectRevision) GetHydraUrlsLogin() string`

GetHydraUrlsLogin returns the HydraUrlsLogin field if non-nil, zero value otherwise.

### GetHydraUrlsLoginOk

`func (o *NormalizedProjectRevision) GetHydraUrlsLoginOk() (*string, bool)`

GetHydraUrlsLoginOk returns a tuple with the HydraUrlsLogin field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraUrlsLogin

`func (o *NormalizedProjectRevision) SetHydraUrlsLogin(v string)`

SetHydraUrlsLogin sets HydraUrlsLogin field to given value.

### HasHydraUrlsLogin

`func (o *NormalizedProjectRevision) HasHydraUrlsLogin() bool`

HasHydraUrlsLogin returns a boolean if a field has been set.

### GetHydraUrlsLogout

`func (o *NormalizedProjectRevision) GetHydraUrlsLogout() string`

GetHydraUrlsLogout returns the HydraUrlsLogout field if non-nil, zero value otherwise.

### GetHydraUrlsLogoutOk

`func (o *NormalizedProjectRevision) GetHydraUrlsLogoutOk() (*string, bool)`

GetHydraUrlsLogoutOk returns a tuple with the HydraUrlsLogout field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraUrlsLogout

`func (o *NormalizedProjectRevision) SetHydraUrlsLogout(v string)`

SetHydraUrlsLogout sets HydraUrlsLogout field to given value.

### HasHydraUrlsLogout

`func (o *NormalizedProjectRevision) HasHydraUrlsLogout() bool`

HasHydraUrlsLogout returns a boolean if a field has been set.

### GetHydraUrlsPostLogoutRedirect

`func (o *NormalizedProjectRevision) GetHydraUrlsPostLogoutRedirect() string`

GetHydraUrlsPostLogoutRedirect returns the HydraUrlsPostLogoutRedirect field if non-nil, zero value otherwise.

### GetHydraUrlsPostLogoutRedirectOk

`func (o *NormalizedProjectRevision) GetHydraUrlsPostLogoutRedirectOk() (*string, bool)`

GetHydraUrlsPostLogoutRedirectOk returns a tuple with the HydraUrlsPostLogoutRedirect field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraUrlsPostLogoutRedirect

`func (o *NormalizedProjectRevision) SetHydraUrlsPostLogoutRedirect(v string)`

SetHydraUrlsPostLogoutRedirect sets HydraUrlsPostLogoutRedirect field to given value.

### HasHydraUrlsPostLogoutRedirect

`func (o *NormalizedProjectRevision) HasHydraUrlsPostLogoutRedirect() bool`

HasHydraUrlsPostLogoutRedirect returns a boolean if a field has been set.

### GetHydraUrlsRegistration

`func (o *NormalizedProjectRevision) GetHydraUrlsRegistration() string`

GetHydraUrlsRegistration returns the HydraUrlsRegistration field if non-nil, zero value otherwise.

### GetHydraUrlsRegistrationOk

`func (o *NormalizedProjectRevision) GetHydraUrlsRegistrationOk() (*string, bool)`

GetHydraUrlsRegistrationOk returns a tuple with the HydraUrlsRegistration field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraUrlsRegistration

`func (o *NormalizedProjectRevision) SetHydraUrlsRegistration(v string)`

SetHydraUrlsRegistration sets HydraUrlsRegistration field to given value.

### HasHydraUrlsRegistration

`func (o *NormalizedProjectRevision) HasHydraUrlsRegistration() bool`

HasHydraUrlsRegistration returns a boolean if a field has been set.

### GetHydraUrlsSelfIssuer

`func (o *NormalizedProjectRevision) GetHydraUrlsSelfIssuer() string`

GetHydraUrlsSelfIssuer returns the HydraUrlsSelfIssuer field if non-nil, zero value otherwise.

### GetHydraUrlsSelfIssuerOk

`func (o *NormalizedProjectRevision) GetHydraUrlsSelfIssuerOk() (*string, bool)`

GetHydraUrlsSelfIssuerOk returns a tuple with the HydraUrlsSelfIssuer field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraUrlsSelfIssuer

`func (o *NormalizedProjectRevision) SetHydraUrlsSelfIssuer(v string)`

SetHydraUrlsSelfIssuer sets HydraUrlsSelfIssuer field to given value.

### HasHydraUrlsSelfIssuer

`func (o *NormalizedProjectRevision) HasHydraUrlsSelfIssuer() bool`

HasHydraUrlsSelfIssuer returns a boolean if a field has been set.

### GetHydraWebfingerJwksBroadcastKeys

`func (o *NormalizedProjectRevision) GetHydraWebfingerJwksBroadcastKeys() []string`

GetHydraWebfingerJwksBroadcastKeys returns the HydraWebfingerJwksBroadcastKeys field if non-nil, zero value otherwise.

### GetHydraWebfingerJwksBroadcastKeysOk

`func (o *NormalizedProjectRevision) GetHydraWebfingerJwksBroadcastKeysOk() (*[]string, bool)`

GetHydraWebfingerJwksBroadcastKeysOk returns a tuple with the HydraWebfingerJwksBroadcastKeys field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraWebfingerJwksBroadcastKeys

`func (o *NormalizedProjectRevision) SetHydraWebfingerJwksBroadcastKeys(v []string)`

SetHydraWebfingerJwksBroadcastKeys sets HydraWebfingerJwksBroadcastKeys field to given value.

### HasHydraWebfingerJwksBroadcastKeys

`func (o *NormalizedProjectRevision) HasHydraWebfingerJwksBroadcastKeys() bool`

HasHydraWebfingerJwksBroadcastKeys returns a boolean if a field has been set.

### GetHydraWebfingerOidcDiscoveryAuthUrl

`func (o *NormalizedProjectRevision) GetHydraWebfingerOidcDiscoveryAuthUrl() string`

GetHydraWebfingerOidcDiscoveryAuthUrl returns the HydraWebfingerOidcDiscoveryAuthUrl field if non-nil, zero value otherwise.

### GetHydraWebfingerOidcDiscoveryAuthUrlOk

`func (o *NormalizedProjectRevision) GetHydraWebfingerOidcDiscoveryAuthUrlOk() (*string, bool)`

GetHydraWebfingerOidcDiscoveryAuthUrlOk returns a tuple with the HydraWebfingerOidcDiscoveryAuthUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraWebfingerOidcDiscoveryAuthUrl

`func (o *NormalizedProjectRevision) SetHydraWebfingerOidcDiscoveryAuthUrl(v string)`

SetHydraWebfingerOidcDiscoveryAuthUrl sets HydraWebfingerOidcDiscoveryAuthUrl field to given value.

### HasHydraWebfingerOidcDiscoveryAuthUrl

`func (o *NormalizedProjectRevision) HasHydraWebfingerOidcDiscoveryAuthUrl() bool`

HasHydraWebfingerOidcDiscoveryAuthUrl returns a boolean if a field has been set.

### GetHydraWebfingerOidcDiscoveryClientRegistrationUrl

`func (o *NormalizedProjectRevision) GetHydraWebfingerOidcDiscoveryClientRegistrationUrl() string`

GetHydraWebfingerOidcDiscoveryClientRegistrationUrl returns the HydraWebfingerOidcDiscoveryClientRegistrationUrl field if non-nil, zero value otherwise.

### GetHydraWebfingerOidcDiscoveryClientRegistrationUrlOk

`func (o *NormalizedProjectRevision) GetHydraWebfingerOidcDiscoveryClientRegistrationUrlOk() (*string, bool)`

GetHydraWebfingerOidcDiscoveryClientRegistrationUrlOk returns a tuple with the HydraWebfingerOidcDiscoveryClientRegistrationUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraWebfingerOidcDiscoveryClientRegistrationUrl

`func (o *NormalizedProjectRevision) SetHydraWebfingerOidcDiscoveryClientRegistrationUrl(v string)`

SetHydraWebfingerOidcDiscoveryClientRegistrationUrl sets HydraWebfingerOidcDiscoveryClientRegistrationUrl field to given value.

### HasHydraWebfingerOidcDiscoveryClientRegistrationUrl

`func (o *NormalizedProjectRevision) HasHydraWebfingerOidcDiscoveryClientRegistrationUrl() bool`

HasHydraWebfingerOidcDiscoveryClientRegistrationUrl returns a boolean if a field has been set.

### GetHydraWebfingerOidcDiscoveryDeviceAuthorizationUrl

`func (o *NormalizedProjectRevision) GetHydraWebfingerOidcDiscoveryDeviceAuthorizationUrl() string`

GetHydraWebfingerOidcDiscoveryDeviceAuthorizationUrl returns the HydraWebfingerOidcDiscoveryDeviceAuthorizationUrl field if non-nil, zero value otherwise.

### GetHydraWebfingerOidcDiscoveryDeviceAuthorizationUrlOk

`func (o *NormalizedProjectRevision) GetHydraWebfingerOidcDiscoveryDeviceAuthorizationUrlOk() (*string, bool)`

GetHydraWebfingerOidcDiscoveryDeviceAuthorizationUrlOk returns a tuple with the HydraWebfingerOidcDiscoveryDeviceAuthorizationUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraWebfingerOidcDiscoveryDeviceAuthorizationUrl

`func (o *NormalizedProjectRevision) SetHydraWebfingerOidcDiscoveryDeviceAuthorizationUrl(v string)`

SetHydraWebfingerOidcDiscoveryDeviceAuthorizationUrl sets HydraWebfingerOidcDiscoveryDeviceAuthorizationUrl field to given value.

### HasHydraWebfingerOidcDiscoveryDeviceAuthorizationUrl

`func (o *NormalizedProjectRevision) HasHydraWebfingerOidcDiscoveryDeviceAuthorizationUrl() bool`

HasHydraWebfingerOidcDiscoveryDeviceAuthorizationUrl returns a boolean if a field has been set.

### GetHydraWebfingerOidcDiscoveryJwksUrl

`func (o *NormalizedProjectRevision) GetHydraWebfingerOidcDiscoveryJwksUrl() string`

GetHydraWebfingerOidcDiscoveryJwksUrl returns the HydraWebfingerOidcDiscoveryJwksUrl field if non-nil, zero value otherwise.

### GetHydraWebfingerOidcDiscoveryJwksUrlOk

`func (o *NormalizedProjectRevision) GetHydraWebfingerOidcDiscoveryJwksUrlOk() (*string, bool)`

GetHydraWebfingerOidcDiscoveryJwksUrlOk returns a tuple with the HydraWebfingerOidcDiscoveryJwksUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraWebfingerOidcDiscoveryJwksUrl

`func (o *NormalizedProjectRevision) SetHydraWebfingerOidcDiscoveryJwksUrl(v string)`

SetHydraWebfingerOidcDiscoveryJwksUrl sets HydraWebfingerOidcDiscoveryJwksUrl field to given value.

### HasHydraWebfingerOidcDiscoveryJwksUrl

`func (o *NormalizedProjectRevision) HasHydraWebfingerOidcDiscoveryJwksUrl() bool`

HasHydraWebfingerOidcDiscoveryJwksUrl returns a boolean if a field has been set.

### GetHydraWebfingerOidcDiscoverySupportedClaims

`func (o *NormalizedProjectRevision) GetHydraWebfingerOidcDiscoverySupportedClaims() []string`

GetHydraWebfingerOidcDiscoverySupportedClaims returns the HydraWebfingerOidcDiscoverySupportedClaims field if non-nil, zero value otherwise.

### GetHydraWebfingerOidcDiscoverySupportedClaimsOk

`func (o *NormalizedProjectRevision) GetHydraWebfingerOidcDiscoverySupportedClaimsOk() (*[]string, bool)`

GetHydraWebfingerOidcDiscoverySupportedClaimsOk returns a tuple with the HydraWebfingerOidcDiscoverySupportedClaims field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraWebfingerOidcDiscoverySupportedClaims

`func (o *NormalizedProjectRevision) SetHydraWebfingerOidcDiscoverySupportedClaims(v []string)`

SetHydraWebfingerOidcDiscoverySupportedClaims sets HydraWebfingerOidcDiscoverySupportedClaims field to given value.

### HasHydraWebfingerOidcDiscoverySupportedClaims

`func (o *NormalizedProjectRevision) HasHydraWebfingerOidcDiscoverySupportedClaims() bool`

HasHydraWebfingerOidcDiscoverySupportedClaims returns a boolean if a field has been set.

### GetHydraWebfingerOidcDiscoverySupportedScope

`func (o *NormalizedProjectRevision) GetHydraWebfingerOidcDiscoverySupportedScope() []string`

GetHydraWebfingerOidcDiscoverySupportedScope returns the HydraWebfingerOidcDiscoverySupportedScope field if non-nil, zero value otherwise.

### GetHydraWebfingerOidcDiscoverySupportedScopeOk

`func (o *NormalizedProjectRevision) GetHydraWebfingerOidcDiscoverySupportedScopeOk() (*[]string, bool)`

GetHydraWebfingerOidcDiscoverySupportedScopeOk returns a tuple with the HydraWebfingerOidcDiscoverySupportedScope field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraWebfingerOidcDiscoverySupportedScope

`func (o *NormalizedProjectRevision) SetHydraWebfingerOidcDiscoverySupportedScope(v []string)`

SetHydraWebfingerOidcDiscoverySupportedScope sets HydraWebfingerOidcDiscoverySupportedScope field to given value.

### HasHydraWebfingerOidcDiscoverySupportedScope

`func (o *NormalizedProjectRevision) HasHydraWebfingerOidcDiscoverySupportedScope() bool`

HasHydraWebfingerOidcDiscoverySupportedScope returns a boolean if a field has been set.

### GetHydraWebfingerOidcDiscoveryTokenUrl

`func (o *NormalizedProjectRevision) GetHydraWebfingerOidcDiscoveryTokenUrl() string`

GetHydraWebfingerOidcDiscoveryTokenUrl returns the HydraWebfingerOidcDiscoveryTokenUrl field if non-nil, zero value otherwise.

### GetHydraWebfingerOidcDiscoveryTokenUrlOk

`func (o *NormalizedProjectRevision) GetHydraWebfingerOidcDiscoveryTokenUrlOk() (*string, bool)`

GetHydraWebfingerOidcDiscoveryTokenUrlOk returns a tuple with the HydraWebfingerOidcDiscoveryTokenUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraWebfingerOidcDiscoveryTokenUrl

`func (o *NormalizedProjectRevision) SetHydraWebfingerOidcDiscoveryTokenUrl(v string)`

SetHydraWebfingerOidcDiscoveryTokenUrl sets HydraWebfingerOidcDiscoveryTokenUrl field to given value.

### HasHydraWebfingerOidcDiscoveryTokenUrl

`func (o *NormalizedProjectRevision) HasHydraWebfingerOidcDiscoveryTokenUrl() bool`

HasHydraWebfingerOidcDiscoveryTokenUrl returns a boolean if a field has been set.

### GetHydraWebfingerOidcDiscoveryUserinfoUrl

`func (o *NormalizedProjectRevision) GetHydraWebfingerOidcDiscoveryUserinfoUrl() string`

GetHydraWebfingerOidcDiscoveryUserinfoUrl returns the HydraWebfingerOidcDiscoveryUserinfoUrl field if non-nil, zero value otherwise.

### GetHydraWebfingerOidcDiscoveryUserinfoUrlOk

`func (o *NormalizedProjectRevision) GetHydraWebfingerOidcDiscoveryUserinfoUrlOk() (*string, bool)`

GetHydraWebfingerOidcDiscoveryUserinfoUrlOk returns a tuple with the HydraWebfingerOidcDiscoveryUserinfoUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHydraWebfingerOidcDiscoveryUserinfoUrl

`func (o *NormalizedProjectRevision) SetHydraWebfingerOidcDiscoveryUserinfoUrl(v string)`

SetHydraWebfingerOidcDiscoveryUserinfoUrl sets HydraWebfingerOidcDiscoveryUserinfoUrl field to given value.

### HasHydraWebfingerOidcDiscoveryUserinfoUrl

`func (o *NormalizedProjectRevision) HasHydraWebfingerOidcDiscoveryUserinfoUrl() bool`

HasHydraWebfingerOidcDiscoveryUserinfoUrl returns a boolean if a field has been set.

### GetId

`func (o *NormalizedProjectRevision) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *NormalizedProjectRevision) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *NormalizedProjectRevision) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *NormalizedProjectRevision) HasId() bool`

HasId returns a boolean if a field has been set.

### GetKetoFeatureFlagsStrictMode

`func (o *NormalizedProjectRevision) GetKetoFeatureFlagsStrictMode() bool`

GetKetoFeatureFlagsStrictMode returns the KetoFeatureFlagsStrictMode field if non-nil, zero value otherwise.

### GetKetoFeatureFlagsStrictModeOk

`func (o *NormalizedProjectRevision) GetKetoFeatureFlagsStrictModeOk() (*bool, bool)`

GetKetoFeatureFlagsStrictModeOk returns a tuple with the KetoFeatureFlagsStrictMode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKetoFeatureFlagsStrictMode

`func (o *NormalizedProjectRevision) SetKetoFeatureFlagsStrictMode(v bool)`

SetKetoFeatureFlagsStrictMode sets KetoFeatureFlagsStrictMode field to given value.

### HasKetoFeatureFlagsStrictMode

`func (o *NormalizedProjectRevision) HasKetoFeatureFlagsStrictMode() bool`

HasKetoFeatureFlagsStrictMode returns a boolean if a field has been set.

### GetKetoNamespaceConfiguration

`func (o *NormalizedProjectRevision) GetKetoNamespaceConfiguration() string`

GetKetoNamespaceConfiguration returns the KetoNamespaceConfiguration field if non-nil, zero value otherwise.

### GetKetoNamespaceConfigurationOk

`func (o *NormalizedProjectRevision) GetKetoNamespaceConfigurationOk() (*string, bool)`

GetKetoNamespaceConfigurationOk returns a tuple with the KetoNamespaceConfiguration field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKetoNamespaceConfiguration

`func (o *NormalizedProjectRevision) SetKetoNamespaceConfiguration(v string)`

SetKetoNamespaceConfiguration sets KetoNamespaceConfiguration field to given value.

### HasKetoNamespaceConfiguration

`func (o *NormalizedProjectRevision) HasKetoNamespaceConfiguration() bool`

HasKetoNamespaceConfiguration returns a boolean if a field has been set.

### GetKetoNamespaces

`func (o *NormalizedProjectRevision) GetKetoNamespaces() []KetoNamespace`

GetKetoNamespaces returns the KetoNamespaces field if non-nil, zero value otherwise.

### GetKetoNamespacesOk

`func (o *NormalizedProjectRevision) GetKetoNamespacesOk() (*[]KetoNamespace, bool)`

GetKetoNamespacesOk returns a tuple with the KetoNamespaces field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKetoNamespaces

`func (o *NormalizedProjectRevision) SetKetoNamespaces(v []KetoNamespace)`

SetKetoNamespaces sets KetoNamespaces field to given value.

### HasKetoNamespaces

`func (o *NormalizedProjectRevision) HasKetoNamespaces() bool`

HasKetoNamespaces returns a boolean if a field has been set.

### GetKetoSecretsPagination

`func (o *NormalizedProjectRevision) GetKetoSecretsPagination() []string`

GetKetoSecretsPagination returns the KetoSecretsPagination field if non-nil, zero value otherwise.

### GetKetoSecretsPaginationOk

`func (o *NormalizedProjectRevision) GetKetoSecretsPaginationOk() (*[]string, bool)`

GetKetoSecretsPaginationOk returns a tuple with the KetoSecretsPagination field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKetoSecretsPagination

`func (o *NormalizedProjectRevision) SetKetoSecretsPagination(v []string)`

SetKetoSecretsPagination sets KetoSecretsPagination field to given value.

### HasKetoSecretsPagination

`func (o *NormalizedProjectRevision) HasKetoSecretsPagination() bool`

HasKetoSecretsPagination returns a boolean if a field has been set.

### GetKetoStrictModeReadonly

`func (o *NormalizedProjectRevision) GetKetoStrictModeReadonly() bool`

GetKetoStrictModeReadonly returns the KetoStrictModeReadonly field if non-nil, zero value otherwise.

### GetKetoStrictModeReadonlyOk

`func (o *NormalizedProjectRevision) GetKetoStrictModeReadonlyOk() (*bool, bool)`

GetKetoStrictModeReadonlyOk returns a tuple with the KetoStrictModeReadonly field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKetoStrictModeReadonly

`func (o *NormalizedProjectRevision) SetKetoStrictModeReadonly(v bool)`

SetKetoStrictModeReadonly sets KetoStrictModeReadonly field to given value.

### HasKetoStrictModeReadonly

`func (o *NormalizedProjectRevision) HasKetoStrictModeReadonly() bool`

HasKetoStrictModeReadonly returns a boolean if a field has been set.

### GetKratosCookiesSameSite

`func (o *NormalizedProjectRevision) GetKratosCookiesSameSite() string`

GetKratosCookiesSameSite returns the KratosCookiesSameSite field if non-nil, zero value otherwise.

### GetKratosCookiesSameSiteOk

`func (o *NormalizedProjectRevision) GetKratosCookiesSameSiteOk() (*string, bool)`

GetKratosCookiesSameSiteOk returns a tuple with the KratosCookiesSameSite field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCookiesSameSite

`func (o *NormalizedProjectRevision) SetKratosCookiesSameSite(v string)`

SetKratosCookiesSameSite sets KratosCookiesSameSite field to given value.

### HasKratosCookiesSameSite

`func (o *NormalizedProjectRevision) HasKratosCookiesSameSite() bool`

HasKratosCookiesSameSite returns a boolean if a field has been set.

### GetKratosCourierChannels

`func (o *NormalizedProjectRevision) GetKratosCourierChannels() []NormalizedProjectRevisionCourierChannel`

GetKratosCourierChannels returns the KratosCourierChannels field if non-nil, zero value otherwise.

### GetKratosCourierChannelsOk

`func (o *NormalizedProjectRevision) GetKratosCourierChannelsOk() (*[]NormalizedProjectRevisionCourierChannel, bool)`

GetKratosCourierChannelsOk returns a tuple with the KratosCourierChannels field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierChannels

`func (o *NormalizedProjectRevision) SetKratosCourierChannels(v []NormalizedProjectRevisionCourierChannel)`

SetKratosCourierChannels sets KratosCourierChannels field to given value.

### HasKratosCourierChannels

`func (o *NormalizedProjectRevision) HasKratosCourierChannels() bool`

HasKratosCourierChannels returns a boolean if a field has been set.

### GetKratosCourierDeliveryStrategy

`func (o *NormalizedProjectRevision) GetKratosCourierDeliveryStrategy() string`

GetKratosCourierDeliveryStrategy returns the KratosCourierDeliveryStrategy field if non-nil, zero value otherwise.

### GetKratosCourierDeliveryStrategyOk

`func (o *NormalizedProjectRevision) GetKratosCourierDeliveryStrategyOk() (*string, bool)`

GetKratosCourierDeliveryStrategyOk returns a tuple with the KratosCourierDeliveryStrategy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierDeliveryStrategy

`func (o *NormalizedProjectRevision) SetKratosCourierDeliveryStrategy(v string)`

SetKratosCourierDeliveryStrategy sets KratosCourierDeliveryStrategy field to given value.

### HasKratosCourierDeliveryStrategy

`func (o *NormalizedProjectRevision) HasKratosCourierDeliveryStrategy() bool`

HasKratosCourierDeliveryStrategy returns a boolean if a field has been set.

### GetKratosCourierHttpRequestConfigAuthApiKeyIn

`func (o *NormalizedProjectRevision) GetKratosCourierHttpRequestConfigAuthApiKeyIn() string`

GetKratosCourierHttpRequestConfigAuthApiKeyIn returns the KratosCourierHttpRequestConfigAuthApiKeyIn field if non-nil, zero value otherwise.

### GetKratosCourierHttpRequestConfigAuthApiKeyInOk

`func (o *NormalizedProjectRevision) GetKratosCourierHttpRequestConfigAuthApiKeyInOk() (*string, bool)`

GetKratosCourierHttpRequestConfigAuthApiKeyInOk returns a tuple with the KratosCourierHttpRequestConfigAuthApiKeyIn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierHttpRequestConfigAuthApiKeyIn

`func (o *NormalizedProjectRevision) SetKratosCourierHttpRequestConfigAuthApiKeyIn(v string)`

SetKratosCourierHttpRequestConfigAuthApiKeyIn sets KratosCourierHttpRequestConfigAuthApiKeyIn field to given value.

### HasKratosCourierHttpRequestConfigAuthApiKeyIn

`func (o *NormalizedProjectRevision) HasKratosCourierHttpRequestConfigAuthApiKeyIn() bool`

HasKratosCourierHttpRequestConfigAuthApiKeyIn returns a boolean if a field has been set.

### GetKratosCourierHttpRequestConfigAuthApiKeyName

`func (o *NormalizedProjectRevision) GetKratosCourierHttpRequestConfigAuthApiKeyName() string`

GetKratosCourierHttpRequestConfigAuthApiKeyName returns the KratosCourierHttpRequestConfigAuthApiKeyName field if non-nil, zero value otherwise.

### GetKratosCourierHttpRequestConfigAuthApiKeyNameOk

`func (o *NormalizedProjectRevision) GetKratosCourierHttpRequestConfigAuthApiKeyNameOk() (*string, bool)`

GetKratosCourierHttpRequestConfigAuthApiKeyNameOk returns a tuple with the KratosCourierHttpRequestConfigAuthApiKeyName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierHttpRequestConfigAuthApiKeyName

`func (o *NormalizedProjectRevision) SetKratosCourierHttpRequestConfigAuthApiKeyName(v string)`

SetKratosCourierHttpRequestConfigAuthApiKeyName sets KratosCourierHttpRequestConfigAuthApiKeyName field to given value.

### HasKratosCourierHttpRequestConfigAuthApiKeyName

`func (o *NormalizedProjectRevision) HasKratosCourierHttpRequestConfigAuthApiKeyName() bool`

HasKratosCourierHttpRequestConfigAuthApiKeyName returns a boolean if a field has been set.

### GetKratosCourierHttpRequestConfigAuthApiKeyValue

`func (o *NormalizedProjectRevision) GetKratosCourierHttpRequestConfigAuthApiKeyValue() string`

GetKratosCourierHttpRequestConfigAuthApiKeyValue returns the KratosCourierHttpRequestConfigAuthApiKeyValue field if non-nil, zero value otherwise.

### GetKratosCourierHttpRequestConfigAuthApiKeyValueOk

`func (o *NormalizedProjectRevision) GetKratosCourierHttpRequestConfigAuthApiKeyValueOk() (*string, bool)`

GetKratosCourierHttpRequestConfigAuthApiKeyValueOk returns a tuple with the KratosCourierHttpRequestConfigAuthApiKeyValue field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierHttpRequestConfigAuthApiKeyValue

`func (o *NormalizedProjectRevision) SetKratosCourierHttpRequestConfigAuthApiKeyValue(v string)`

SetKratosCourierHttpRequestConfigAuthApiKeyValue sets KratosCourierHttpRequestConfigAuthApiKeyValue field to given value.

### HasKratosCourierHttpRequestConfigAuthApiKeyValue

`func (o *NormalizedProjectRevision) HasKratosCourierHttpRequestConfigAuthApiKeyValue() bool`

HasKratosCourierHttpRequestConfigAuthApiKeyValue returns a boolean if a field has been set.

### GetKratosCourierHttpRequestConfigAuthBasicAuthPassword

`func (o *NormalizedProjectRevision) GetKratosCourierHttpRequestConfigAuthBasicAuthPassword() string`

GetKratosCourierHttpRequestConfigAuthBasicAuthPassword returns the KratosCourierHttpRequestConfigAuthBasicAuthPassword field if non-nil, zero value otherwise.

### GetKratosCourierHttpRequestConfigAuthBasicAuthPasswordOk

`func (o *NormalizedProjectRevision) GetKratosCourierHttpRequestConfigAuthBasicAuthPasswordOk() (*string, bool)`

GetKratosCourierHttpRequestConfigAuthBasicAuthPasswordOk returns a tuple with the KratosCourierHttpRequestConfigAuthBasicAuthPassword field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierHttpRequestConfigAuthBasicAuthPassword

`func (o *NormalizedProjectRevision) SetKratosCourierHttpRequestConfigAuthBasicAuthPassword(v string)`

SetKratosCourierHttpRequestConfigAuthBasicAuthPassword sets KratosCourierHttpRequestConfigAuthBasicAuthPassword field to given value.

### HasKratosCourierHttpRequestConfigAuthBasicAuthPassword

`func (o *NormalizedProjectRevision) HasKratosCourierHttpRequestConfigAuthBasicAuthPassword() bool`

HasKratosCourierHttpRequestConfigAuthBasicAuthPassword returns a boolean if a field has been set.

### GetKratosCourierHttpRequestConfigAuthBasicAuthUser

`func (o *NormalizedProjectRevision) GetKratosCourierHttpRequestConfigAuthBasicAuthUser() string`

GetKratosCourierHttpRequestConfigAuthBasicAuthUser returns the KratosCourierHttpRequestConfigAuthBasicAuthUser field if non-nil, zero value otherwise.

### GetKratosCourierHttpRequestConfigAuthBasicAuthUserOk

`func (o *NormalizedProjectRevision) GetKratosCourierHttpRequestConfigAuthBasicAuthUserOk() (*string, bool)`

GetKratosCourierHttpRequestConfigAuthBasicAuthUserOk returns a tuple with the KratosCourierHttpRequestConfigAuthBasicAuthUser field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierHttpRequestConfigAuthBasicAuthUser

`func (o *NormalizedProjectRevision) SetKratosCourierHttpRequestConfigAuthBasicAuthUser(v string)`

SetKratosCourierHttpRequestConfigAuthBasicAuthUser sets KratosCourierHttpRequestConfigAuthBasicAuthUser field to given value.

### HasKratosCourierHttpRequestConfigAuthBasicAuthUser

`func (o *NormalizedProjectRevision) HasKratosCourierHttpRequestConfigAuthBasicAuthUser() bool`

HasKratosCourierHttpRequestConfigAuthBasicAuthUser returns a boolean if a field has been set.

### GetKratosCourierHttpRequestConfigAuthType

`func (o *NormalizedProjectRevision) GetKratosCourierHttpRequestConfigAuthType() string`

GetKratosCourierHttpRequestConfigAuthType returns the KratosCourierHttpRequestConfigAuthType field if non-nil, zero value otherwise.

### GetKratosCourierHttpRequestConfigAuthTypeOk

`func (o *NormalizedProjectRevision) GetKratosCourierHttpRequestConfigAuthTypeOk() (*string, bool)`

GetKratosCourierHttpRequestConfigAuthTypeOk returns a tuple with the KratosCourierHttpRequestConfigAuthType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierHttpRequestConfigAuthType

`func (o *NormalizedProjectRevision) SetKratosCourierHttpRequestConfigAuthType(v string)`

SetKratosCourierHttpRequestConfigAuthType sets KratosCourierHttpRequestConfigAuthType field to given value.

### HasKratosCourierHttpRequestConfigAuthType

`func (o *NormalizedProjectRevision) HasKratosCourierHttpRequestConfigAuthType() bool`

HasKratosCourierHttpRequestConfigAuthType returns a boolean if a field has been set.

### GetKratosCourierHttpRequestConfigBody

`func (o *NormalizedProjectRevision) GetKratosCourierHttpRequestConfigBody() string`

GetKratosCourierHttpRequestConfigBody returns the KratosCourierHttpRequestConfigBody field if non-nil, zero value otherwise.

### GetKratosCourierHttpRequestConfigBodyOk

`func (o *NormalizedProjectRevision) GetKratosCourierHttpRequestConfigBodyOk() (*string, bool)`

GetKratosCourierHttpRequestConfigBodyOk returns a tuple with the KratosCourierHttpRequestConfigBody field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierHttpRequestConfigBody

`func (o *NormalizedProjectRevision) SetKratosCourierHttpRequestConfigBody(v string)`

SetKratosCourierHttpRequestConfigBody sets KratosCourierHttpRequestConfigBody field to given value.

### HasKratosCourierHttpRequestConfigBody

`func (o *NormalizedProjectRevision) HasKratosCourierHttpRequestConfigBody() bool`

HasKratosCourierHttpRequestConfigBody returns a boolean if a field has been set.

### GetKratosCourierHttpRequestConfigHeaders

`func (o *NormalizedProjectRevision) GetKratosCourierHttpRequestConfigHeaders() map[string]interface{}`

GetKratosCourierHttpRequestConfigHeaders returns the KratosCourierHttpRequestConfigHeaders field if non-nil, zero value otherwise.

### GetKratosCourierHttpRequestConfigHeadersOk

`func (o *NormalizedProjectRevision) GetKratosCourierHttpRequestConfigHeadersOk() (*map[string]interface{}, bool)`

GetKratosCourierHttpRequestConfigHeadersOk returns a tuple with the KratosCourierHttpRequestConfigHeaders field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierHttpRequestConfigHeaders

`func (o *NormalizedProjectRevision) SetKratosCourierHttpRequestConfigHeaders(v map[string]interface{})`

SetKratosCourierHttpRequestConfigHeaders sets KratosCourierHttpRequestConfigHeaders field to given value.

### HasKratosCourierHttpRequestConfigHeaders

`func (o *NormalizedProjectRevision) HasKratosCourierHttpRequestConfigHeaders() bool`

HasKratosCourierHttpRequestConfigHeaders returns a boolean if a field has been set.

### GetKratosCourierHttpRequestConfigMethod

`func (o *NormalizedProjectRevision) GetKratosCourierHttpRequestConfigMethod() string`

GetKratosCourierHttpRequestConfigMethod returns the KratosCourierHttpRequestConfigMethod field if non-nil, zero value otherwise.

### GetKratosCourierHttpRequestConfigMethodOk

`func (o *NormalizedProjectRevision) GetKratosCourierHttpRequestConfigMethodOk() (*string, bool)`

GetKratosCourierHttpRequestConfigMethodOk returns a tuple with the KratosCourierHttpRequestConfigMethod field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierHttpRequestConfigMethod

`func (o *NormalizedProjectRevision) SetKratosCourierHttpRequestConfigMethod(v string)`

SetKratosCourierHttpRequestConfigMethod sets KratosCourierHttpRequestConfigMethod field to given value.

### HasKratosCourierHttpRequestConfigMethod

`func (o *NormalizedProjectRevision) HasKratosCourierHttpRequestConfigMethod() bool`

HasKratosCourierHttpRequestConfigMethod returns a boolean if a field has been set.

### GetKratosCourierHttpRequestConfigUrl

`func (o *NormalizedProjectRevision) GetKratosCourierHttpRequestConfigUrl() string`

GetKratosCourierHttpRequestConfigUrl returns the KratosCourierHttpRequestConfigUrl field if non-nil, zero value otherwise.

### GetKratosCourierHttpRequestConfigUrlOk

`func (o *NormalizedProjectRevision) GetKratosCourierHttpRequestConfigUrlOk() (*string, bool)`

GetKratosCourierHttpRequestConfigUrlOk returns a tuple with the KratosCourierHttpRequestConfigUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierHttpRequestConfigUrl

`func (o *NormalizedProjectRevision) SetKratosCourierHttpRequestConfigUrl(v string)`

SetKratosCourierHttpRequestConfigUrl sets KratosCourierHttpRequestConfigUrl field to given value.

### HasKratosCourierHttpRequestConfigUrl

`func (o *NormalizedProjectRevision) HasKratosCourierHttpRequestConfigUrl() bool`

HasKratosCourierHttpRequestConfigUrl returns a boolean if a field has been set.

### GetKratosCourierSmtpConnectionUri

`func (o *NormalizedProjectRevision) GetKratosCourierSmtpConnectionUri() string`

GetKratosCourierSmtpConnectionUri returns the KratosCourierSmtpConnectionUri field if non-nil, zero value otherwise.

### GetKratosCourierSmtpConnectionUriOk

`func (o *NormalizedProjectRevision) GetKratosCourierSmtpConnectionUriOk() (*string, bool)`

GetKratosCourierSmtpConnectionUriOk returns a tuple with the KratosCourierSmtpConnectionUri field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierSmtpConnectionUri

`func (o *NormalizedProjectRevision) SetKratosCourierSmtpConnectionUri(v string)`

SetKratosCourierSmtpConnectionUri sets KratosCourierSmtpConnectionUri field to given value.

### HasKratosCourierSmtpConnectionUri

`func (o *NormalizedProjectRevision) HasKratosCourierSmtpConnectionUri() bool`

HasKratosCourierSmtpConnectionUri returns a boolean if a field has been set.

### GetKratosCourierSmtpFromAddress

`func (o *NormalizedProjectRevision) GetKratosCourierSmtpFromAddress() string`

GetKratosCourierSmtpFromAddress returns the KratosCourierSmtpFromAddress field if non-nil, zero value otherwise.

### GetKratosCourierSmtpFromAddressOk

`func (o *NormalizedProjectRevision) GetKratosCourierSmtpFromAddressOk() (*string, bool)`

GetKratosCourierSmtpFromAddressOk returns a tuple with the KratosCourierSmtpFromAddress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierSmtpFromAddress

`func (o *NormalizedProjectRevision) SetKratosCourierSmtpFromAddress(v string)`

SetKratosCourierSmtpFromAddress sets KratosCourierSmtpFromAddress field to given value.

### HasKratosCourierSmtpFromAddress

`func (o *NormalizedProjectRevision) HasKratosCourierSmtpFromAddress() bool`

HasKratosCourierSmtpFromAddress returns a boolean if a field has been set.

### GetKratosCourierSmtpFromName

`func (o *NormalizedProjectRevision) GetKratosCourierSmtpFromName() string`

GetKratosCourierSmtpFromName returns the KratosCourierSmtpFromName field if non-nil, zero value otherwise.

### GetKratosCourierSmtpFromNameOk

`func (o *NormalizedProjectRevision) GetKratosCourierSmtpFromNameOk() (*string, bool)`

GetKratosCourierSmtpFromNameOk returns a tuple with the KratosCourierSmtpFromName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierSmtpFromName

`func (o *NormalizedProjectRevision) SetKratosCourierSmtpFromName(v string)`

SetKratosCourierSmtpFromName sets KratosCourierSmtpFromName field to given value.

### HasKratosCourierSmtpFromName

`func (o *NormalizedProjectRevision) HasKratosCourierSmtpFromName() bool`

HasKratosCourierSmtpFromName returns a boolean if a field has been set.

### GetKratosCourierSmtpHeaders

`func (o *NormalizedProjectRevision) GetKratosCourierSmtpHeaders() map[string]interface{}`

GetKratosCourierSmtpHeaders returns the KratosCourierSmtpHeaders field if non-nil, zero value otherwise.

### GetKratosCourierSmtpHeadersOk

`func (o *NormalizedProjectRevision) GetKratosCourierSmtpHeadersOk() (*map[string]interface{}, bool)`

GetKratosCourierSmtpHeadersOk returns a tuple with the KratosCourierSmtpHeaders field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierSmtpHeaders

`func (o *NormalizedProjectRevision) SetKratosCourierSmtpHeaders(v map[string]interface{})`

SetKratosCourierSmtpHeaders sets KratosCourierSmtpHeaders field to given value.

### HasKratosCourierSmtpHeaders

`func (o *NormalizedProjectRevision) HasKratosCourierSmtpHeaders() bool`

HasKratosCourierSmtpHeaders returns a boolean if a field has been set.

### GetKratosCourierSmtpLocalName

`func (o *NormalizedProjectRevision) GetKratosCourierSmtpLocalName() string`

GetKratosCourierSmtpLocalName returns the KratosCourierSmtpLocalName field if non-nil, zero value otherwise.

### GetKratosCourierSmtpLocalNameOk

`func (o *NormalizedProjectRevision) GetKratosCourierSmtpLocalNameOk() (*string, bool)`

GetKratosCourierSmtpLocalNameOk returns a tuple with the KratosCourierSmtpLocalName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierSmtpLocalName

`func (o *NormalizedProjectRevision) SetKratosCourierSmtpLocalName(v string)`

SetKratosCourierSmtpLocalName sets KratosCourierSmtpLocalName field to given value.

### HasKratosCourierSmtpLocalName

`func (o *NormalizedProjectRevision) HasKratosCourierSmtpLocalName() bool`

HasKratosCourierSmtpLocalName returns a boolean if a field has been set.

### GetKratosCourierTemplatesLoginCodeValidEmailBodyHtml

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesLoginCodeValidEmailBodyHtml() string`

GetKratosCourierTemplatesLoginCodeValidEmailBodyHtml returns the KratosCourierTemplatesLoginCodeValidEmailBodyHtml field if non-nil, zero value otherwise.

### GetKratosCourierTemplatesLoginCodeValidEmailBodyHtmlOk

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesLoginCodeValidEmailBodyHtmlOk() (*string, bool)`

GetKratosCourierTemplatesLoginCodeValidEmailBodyHtmlOk returns a tuple with the KratosCourierTemplatesLoginCodeValidEmailBodyHtml field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierTemplatesLoginCodeValidEmailBodyHtml

`func (o *NormalizedProjectRevision) SetKratosCourierTemplatesLoginCodeValidEmailBodyHtml(v string)`

SetKratosCourierTemplatesLoginCodeValidEmailBodyHtml sets KratosCourierTemplatesLoginCodeValidEmailBodyHtml field to given value.

### HasKratosCourierTemplatesLoginCodeValidEmailBodyHtml

`func (o *NormalizedProjectRevision) HasKratosCourierTemplatesLoginCodeValidEmailBodyHtml() bool`

HasKratosCourierTemplatesLoginCodeValidEmailBodyHtml returns a boolean if a field has been set.

### GetKratosCourierTemplatesLoginCodeValidEmailBodyPlaintext

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesLoginCodeValidEmailBodyPlaintext() string`

GetKratosCourierTemplatesLoginCodeValidEmailBodyPlaintext returns the KratosCourierTemplatesLoginCodeValidEmailBodyPlaintext field if non-nil, zero value otherwise.

### GetKratosCourierTemplatesLoginCodeValidEmailBodyPlaintextOk

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesLoginCodeValidEmailBodyPlaintextOk() (*string, bool)`

GetKratosCourierTemplatesLoginCodeValidEmailBodyPlaintextOk returns a tuple with the KratosCourierTemplatesLoginCodeValidEmailBodyPlaintext field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierTemplatesLoginCodeValidEmailBodyPlaintext

`func (o *NormalizedProjectRevision) SetKratosCourierTemplatesLoginCodeValidEmailBodyPlaintext(v string)`

SetKratosCourierTemplatesLoginCodeValidEmailBodyPlaintext sets KratosCourierTemplatesLoginCodeValidEmailBodyPlaintext field to given value.

### HasKratosCourierTemplatesLoginCodeValidEmailBodyPlaintext

`func (o *NormalizedProjectRevision) HasKratosCourierTemplatesLoginCodeValidEmailBodyPlaintext() bool`

HasKratosCourierTemplatesLoginCodeValidEmailBodyPlaintext returns a boolean if a field has been set.

### GetKratosCourierTemplatesLoginCodeValidEmailSubject

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesLoginCodeValidEmailSubject() string`

GetKratosCourierTemplatesLoginCodeValidEmailSubject returns the KratosCourierTemplatesLoginCodeValidEmailSubject field if non-nil, zero value otherwise.

### GetKratosCourierTemplatesLoginCodeValidEmailSubjectOk

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesLoginCodeValidEmailSubjectOk() (*string, bool)`

GetKratosCourierTemplatesLoginCodeValidEmailSubjectOk returns a tuple with the KratosCourierTemplatesLoginCodeValidEmailSubject field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierTemplatesLoginCodeValidEmailSubject

`func (o *NormalizedProjectRevision) SetKratosCourierTemplatesLoginCodeValidEmailSubject(v string)`

SetKratosCourierTemplatesLoginCodeValidEmailSubject sets KratosCourierTemplatesLoginCodeValidEmailSubject field to given value.

### HasKratosCourierTemplatesLoginCodeValidEmailSubject

`func (o *NormalizedProjectRevision) HasKratosCourierTemplatesLoginCodeValidEmailSubject() bool`

HasKratosCourierTemplatesLoginCodeValidEmailSubject returns a boolean if a field has been set.

### GetKratosCourierTemplatesLoginCodeValidSmsBodyPlaintext

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesLoginCodeValidSmsBodyPlaintext() string`

GetKratosCourierTemplatesLoginCodeValidSmsBodyPlaintext returns the KratosCourierTemplatesLoginCodeValidSmsBodyPlaintext field if non-nil, zero value otherwise.

### GetKratosCourierTemplatesLoginCodeValidSmsBodyPlaintextOk

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesLoginCodeValidSmsBodyPlaintextOk() (*string, bool)`

GetKratosCourierTemplatesLoginCodeValidSmsBodyPlaintextOk returns a tuple with the KratosCourierTemplatesLoginCodeValidSmsBodyPlaintext field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierTemplatesLoginCodeValidSmsBodyPlaintext

`func (o *NormalizedProjectRevision) SetKratosCourierTemplatesLoginCodeValidSmsBodyPlaintext(v string)`

SetKratosCourierTemplatesLoginCodeValidSmsBodyPlaintext sets KratosCourierTemplatesLoginCodeValidSmsBodyPlaintext field to given value.

### HasKratosCourierTemplatesLoginCodeValidSmsBodyPlaintext

`func (o *NormalizedProjectRevision) HasKratosCourierTemplatesLoginCodeValidSmsBodyPlaintext() bool`

HasKratosCourierTemplatesLoginCodeValidSmsBodyPlaintext returns a boolean if a field has been set.

### GetKratosCourierTemplatesRecoveryCodeInvalidEmailBodyHtml

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesRecoveryCodeInvalidEmailBodyHtml() string`

GetKratosCourierTemplatesRecoveryCodeInvalidEmailBodyHtml returns the KratosCourierTemplatesRecoveryCodeInvalidEmailBodyHtml field if non-nil, zero value otherwise.

### GetKratosCourierTemplatesRecoveryCodeInvalidEmailBodyHtmlOk

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesRecoveryCodeInvalidEmailBodyHtmlOk() (*string, bool)`

GetKratosCourierTemplatesRecoveryCodeInvalidEmailBodyHtmlOk returns a tuple with the KratosCourierTemplatesRecoveryCodeInvalidEmailBodyHtml field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierTemplatesRecoveryCodeInvalidEmailBodyHtml

`func (o *NormalizedProjectRevision) SetKratosCourierTemplatesRecoveryCodeInvalidEmailBodyHtml(v string)`

SetKratosCourierTemplatesRecoveryCodeInvalidEmailBodyHtml sets KratosCourierTemplatesRecoveryCodeInvalidEmailBodyHtml field to given value.

### HasKratosCourierTemplatesRecoveryCodeInvalidEmailBodyHtml

`func (o *NormalizedProjectRevision) HasKratosCourierTemplatesRecoveryCodeInvalidEmailBodyHtml() bool`

HasKratosCourierTemplatesRecoveryCodeInvalidEmailBodyHtml returns a boolean if a field has been set.

### GetKratosCourierTemplatesRecoveryCodeInvalidEmailBodyPlaintext

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesRecoveryCodeInvalidEmailBodyPlaintext() string`

GetKratosCourierTemplatesRecoveryCodeInvalidEmailBodyPlaintext returns the KratosCourierTemplatesRecoveryCodeInvalidEmailBodyPlaintext field if non-nil, zero value otherwise.

### GetKratosCourierTemplatesRecoveryCodeInvalidEmailBodyPlaintextOk

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesRecoveryCodeInvalidEmailBodyPlaintextOk() (*string, bool)`

GetKratosCourierTemplatesRecoveryCodeInvalidEmailBodyPlaintextOk returns a tuple with the KratosCourierTemplatesRecoveryCodeInvalidEmailBodyPlaintext field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierTemplatesRecoveryCodeInvalidEmailBodyPlaintext

`func (o *NormalizedProjectRevision) SetKratosCourierTemplatesRecoveryCodeInvalidEmailBodyPlaintext(v string)`

SetKratosCourierTemplatesRecoveryCodeInvalidEmailBodyPlaintext sets KratosCourierTemplatesRecoveryCodeInvalidEmailBodyPlaintext field to given value.

### HasKratosCourierTemplatesRecoveryCodeInvalidEmailBodyPlaintext

`func (o *NormalizedProjectRevision) HasKratosCourierTemplatesRecoveryCodeInvalidEmailBodyPlaintext() bool`

HasKratosCourierTemplatesRecoveryCodeInvalidEmailBodyPlaintext returns a boolean if a field has been set.

### GetKratosCourierTemplatesRecoveryCodeInvalidEmailSubject

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesRecoveryCodeInvalidEmailSubject() string`

GetKratosCourierTemplatesRecoveryCodeInvalidEmailSubject returns the KratosCourierTemplatesRecoveryCodeInvalidEmailSubject field if non-nil, zero value otherwise.

### GetKratosCourierTemplatesRecoveryCodeInvalidEmailSubjectOk

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesRecoveryCodeInvalidEmailSubjectOk() (*string, bool)`

GetKratosCourierTemplatesRecoveryCodeInvalidEmailSubjectOk returns a tuple with the KratosCourierTemplatesRecoveryCodeInvalidEmailSubject field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierTemplatesRecoveryCodeInvalidEmailSubject

`func (o *NormalizedProjectRevision) SetKratosCourierTemplatesRecoveryCodeInvalidEmailSubject(v string)`

SetKratosCourierTemplatesRecoveryCodeInvalidEmailSubject sets KratosCourierTemplatesRecoveryCodeInvalidEmailSubject field to given value.

### HasKratosCourierTemplatesRecoveryCodeInvalidEmailSubject

`func (o *NormalizedProjectRevision) HasKratosCourierTemplatesRecoveryCodeInvalidEmailSubject() bool`

HasKratosCourierTemplatesRecoveryCodeInvalidEmailSubject returns a boolean if a field has been set.

### GetKratosCourierTemplatesRecoveryCodeValidEmailBodyHtml

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesRecoveryCodeValidEmailBodyHtml() string`

GetKratosCourierTemplatesRecoveryCodeValidEmailBodyHtml returns the KratosCourierTemplatesRecoveryCodeValidEmailBodyHtml field if non-nil, zero value otherwise.

### GetKratosCourierTemplatesRecoveryCodeValidEmailBodyHtmlOk

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesRecoveryCodeValidEmailBodyHtmlOk() (*string, bool)`

GetKratosCourierTemplatesRecoveryCodeValidEmailBodyHtmlOk returns a tuple with the KratosCourierTemplatesRecoveryCodeValidEmailBodyHtml field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierTemplatesRecoveryCodeValidEmailBodyHtml

`func (o *NormalizedProjectRevision) SetKratosCourierTemplatesRecoveryCodeValidEmailBodyHtml(v string)`

SetKratosCourierTemplatesRecoveryCodeValidEmailBodyHtml sets KratosCourierTemplatesRecoveryCodeValidEmailBodyHtml field to given value.

### HasKratosCourierTemplatesRecoveryCodeValidEmailBodyHtml

`func (o *NormalizedProjectRevision) HasKratosCourierTemplatesRecoveryCodeValidEmailBodyHtml() bool`

HasKratosCourierTemplatesRecoveryCodeValidEmailBodyHtml returns a boolean if a field has been set.

### GetKratosCourierTemplatesRecoveryCodeValidEmailBodyPlaintext

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesRecoveryCodeValidEmailBodyPlaintext() string`

GetKratosCourierTemplatesRecoveryCodeValidEmailBodyPlaintext returns the KratosCourierTemplatesRecoveryCodeValidEmailBodyPlaintext field if non-nil, zero value otherwise.

### GetKratosCourierTemplatesRecoveryCodeValidEmailBodyPlaintextOk

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesRecoveryCodeValidEmailBodyPlaintextOk() (*string, bool)`

GetKratosCourierTemplatesRecoveryCodeValidEmailBodyPlaintextOk returns a tuple with the KratosCourierTemplatesRecoveryCodeValidEmailBodyPlaintext field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierTemplatesRecoveryCodeValidEmailBodyPlaintext

`func (o *NormalizedProjectRevision) SetKratosCourierTemplatesRecoveryCodeValidEmailBodyPlaintext(v string)`

SetKratosCourierTemplatesRecoveryCodeValidEmailBodyPlaintext sets KratosCourierTemplatesRecoveryCodeValidEmailBodyPlaintext field to given value.

### HasKratosCourierTemplatesRecoveryCodeValidEmailBodyPlaintext

`func (o *NormalizedProjectRevision) HasKratosCourierTemplatesRecoveryCodeValidEmailBodyPlaintext() bool`

HasKratosCourierTemplatesRecoveryCodeValidEmailBodyPlaintext returns a boolean if a field has been set.

### GetKratosCourierTemplatesRecoveryCodeValidEmailSubject

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesRecoveryCodeValidEmailSubject() string`

GetKratosCourierTemplatesRecoveryCodeValidEmailSubject returns the KratosCourierTemplatesRecoveryCodeValidEmailSubject field if non-nil, zero value otherwise.

### GetKratosCourierTemplatesRecoveryCodeValidEmailSubjectOk

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesRecoveryCodeValidEmailSubjectOk() (*string, bool)`

GetKratosCourierTemplatesRecoveryCodeValidEmailSubjectOk returns a tuple with the KratosCourierTemplatesRecoveryCodeValidEmailSubject field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierTemplatesRecoveryCodeValidEmailSubject

`func (o *NormalizedProjectRevision) SetKratosCourierTemplatesRecoveryCodeValidEmailSubject(v string)`

SetKratosCourierTemplatesRecoveryCodeValidEmailSubject sets KratosCourierTemplatesRecoveryCodeValidEmailSubject field to given value.

### HasKratosCourierTemplatesRecoveryCodeValidEmailSubject

`func (o *NormalizedProjectRevision) HasKratosCourierTemplatesRecoveryCodeValidEmailSubject() bool`

HasKratosCourierTemplatesRecoveryCodeValidEmailSubject returns a boolean if a field has been set.

### GetKratosCourierTemplatesRecoveryInvalidEmailBodyHtml

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesRecoveryInvalidEmailBodyHtml() string`

GetKratosCourierTemplatesRecoveryInvalidEmailBodyHtml returns the KratosCourierTemplatesRecoveryInvalidEmailBodyHtml field if non-nil, zero value otherwise.

### GetKratosCourierTemplatesRecoveryInvalidEmailBodyHtmlOk

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesRecoveryInvalidEmailBodyHtmlOk() (*string, bool)`

GetKratosCourierTemplatesRecoveryInvalidEmailBodyHtmlOk returns a tuple with the KratosCourierTemplatesRecoveryInvalidEmailBodyHtml field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierTemplatesRecoveryInvalidEmailBodyHtml

`func (o *NormalizedProjectRevision) SetKratosCourierTemplatesRecoveryInvalidEmailBodyHtml(v string)`

SetKratosCourierTemplatesRecoveryInvalidEmailBodyHtml sets KratosCourierTemplatesRecoveryInvalidEmailBodyHtml field to given value.

### HasKratosCourierTemplatesRecoveryInvalidEmailBodyHtml

`func (o *NormalizedProjectRevision) HasKratosCourierTemplatesRecoveryInvalidEmailBodyHtml() bool`

HasKratosCourierTemplatesRecoveryInvalidEmailBodyHtml returns a boolean if a field has been set.

### GetKratosCourierTemplatesRecoveryInvalidEmailBodyPlaintext

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesRecoveryInvalidEmailBodyPlaintext() string`

GetKratosCourierTemplatesRecoveryInvalidEmailBodyPlaintext returns the KratosCourierTemplatesRecoveryInvalidEmailBodyPlaintext field if non-nil, zero value otherwise.

### GetKratosCourierTemplatesRecoveryInvalidEmailBodyPlaintextOk

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesRecoveryInvalidEmailBodyPlaintextOk() (*string, bool)`

GetKratosCourierTemplatesRecoveryInvalidEmailBodyPlaintextOk returns a tuple with the KratosCourierTemplatesRecoveryInvalidEmailBodyPlaintext field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierTemplatesRecoveryInvalidEmailBodyPlaintext

`func (o *NormalizedProjectRevision) SetKratosCourierTemplatesRecoveryInvalidEmailBodyPlaintext(v string)`

SetKratosCourierTemplatesRecoveryInvalidEmailBodyPlaintext sets KratosCourierTemplatesRecoveryInvalidEmailBodyPlaintext field to given value.

### HasKratosCourierTemplatesRecoveryInvalidEmailBodyPlaintext

`func (o *NormalizedProjectRevision) HasKratosCourierTemplatesRecoveryInvalidEmailBodyPlaintext() bool`

HasKratosCourierTemplatesRecoveryInvalidEmailBodyPlaintext returns a boolean if a field has been set.

### GetKratosCourierTemplatesRecoveryInvalidEmailSubject

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesRecoveryInvalidEmailSubject() string`

GetKratosCourierTemplatesRecoveryInvalidEmailSubject returns the KratosCourierTemplatesRecoveryInvalidEmailSubject field if non-nil, zero value otherwise.

### GetKratosCourierTemplatesRecoveryInvalidEmailSubjectOk

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesRecoveryInvalidEmailSubjectOk() (*string, bool)`

GetKratosCourierTemplatesRecoveryInvalidEmailSubjectOk returns a tuple with the KratosCourierTemplatesRecoveryInvalidEmailSubject field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierTemplatesRecoveryInvalidEmailSubject

`func (o *NormalizedProjectRevision) SetKratosCourierTemplatesRecoveryInvalidEmailSubject(v string)`

SetKratosCourierTemplatesRecoveryInvalidEmailSubject sets KratosCourierTemplatesRecoveryInvalidEmailSubject field to given value.

### HasKratosCourierTemplatesRecoveryInvalidEmailSubject

`func (o *NormalizedProjectRevision) HasKratosCourierTemplatesRecoveryInvalidEmailSubject() bool`

HasKratosCourierTemplatesRecoveryInvalidEmailSubject returns a boolean if a field has been set.

### GetKratosCourierTemplatesRecoveryValidEmailBodyHtml

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesRecoveryValidEmailBodyHtml() string`

GetKratosCourierTemplatesRecoveryValidEmailBodyHtml returns the KratosCourierTemplatesRecoveryValidEmailBodyHtml field if non-nil, zero value otherwise.

### GetKratosCourierTemplatesRecoveryValidEmailBodyHtmlOk

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesRecoveryValidEmailBodyHtmlOk() (*string, bool)`

GetKratosCourierTemplatesRecoveryValidEmailBodyHtmlOk returns a tuple with the KratosCourierTemplatesRecoveryValidEmailBodyHtml field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierTemplatesRecoveryValidEmailBodyHtml

`func (o *NormalizedProjectRevision) SetKratosCourierTemplatesRecoveryValidEmailBodyHtml(v string)`

SetKratosCourierTemplatesRecoveryValidEmailBodyHtml sets KratosCourierTemplatesRecoveryValidEmailBodyHtml field to given value.

### HasKratosCourierTemplatesRecoveryValidEmailBodyHtml

`func (o *NormalizedProjectRevision) HasKratosCourierTemplatesRecoveryValidEmailBodyHtml() bool`

HasKratosCourierTemplatesRecoveryValidEmailBodyHtml returns a boolean if a field has been set.

### GetKratosCourierTemplatesRecoveryValidEmailBodyPlaintext

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesRecoveryValidEmailBodyPlaintext() string`

GetKratosCourierTemplatesRecoveryValidEmailBodyPlaintext returns the KratosCourierTemplatesRecoveryValidEmailBodyPlaintext field if non-nil, zero value otherwise.

### GetKratosCourierTemplatesRecoveryValidEmailBodyPlaintextOk

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesRecoveryValidEmailBodyPlaintextOk() (*string, bool)`

GetKratosCourierTemplatesRecoveryValidEmailBodyPlaintextOk returns a tuple with the KratosCourierTemplatesRecoveryValidEmailBodyPlaintext field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierTemplatesRecoveryValidEmailBodyPlaintext

`func (o *NormalizedProjectRevision) SetKratosCourierTemplatesRecoveryValidEmailBodyPlaintext(v string)`

SetKratosCourierTemplatesRecoveryValidEmailBodyPlaintext sets KratosCourierTemplatesRecoveryValidEmailBodyPlaintext field to given value.

### HasKratosCourierTemplatesRecoveryValidEmailBodyPlaintext

`func (o *NormalizedProjectRevision) HasKratosCourierTemplatesRecoveryValidEmailBodyPlaintext() bool`

HasKratosCourierTemplatesRecoveryValidEmailBodyPlaintext returns a boolean if a field has been set.

### GetKratosCourierTemplatesRecoveryValidEmailSubject

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesRecoveryValidEmailSubject() string`

GetKratosCourierTemplatesRecoveryValidEmailSubject returns the KratosCourierTemplatesRecoveryValidEmailSubject field if non-nil, zero value otherwise.

### GetKratosCourierTemplatesRecoveryValidEmailSubjectOk

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesRecoveryValidEmailSubjectOk() (*string, bool)`

GetKratosCourierTemplatesRecoveryValidEmailSubjectOk returns a tuple with the KratosCourierTemplatesRecoveryValidEmailSubject field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierTemplatesRecoveryValidEmailSubject

`func (o *NormalizedProjectRevision) SetKratosCourierTemplatesRecoveryValidEmailSubject(v string)`

SetKratosCourierTemplatesRecoveryValidEmailSubject sets KratosCourierTemplatesRecoveryValidEmailSubject field to given value.

### HasKratosCourierTemplatesRecoveryValidEmailSubject

`func (o *NormalizedProjectRevision) HasKratosCourierTemplatesRecoveryValidEmailSubject() bool`

HasKratosCourierTemplatesRecoveryValidEmailSubject returns a boolean if a field has been set.

### GetKratosCourierTemplatesRegistrationCodeValidEmailBodyHtml

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesRegistrationCodeValidEmailBodyHtml() string`

GetKratosCourierTemplatesRegistrationCodeValidEmailBodyHtml returns the KratosCourierTemplatesRegistrationCodeValidEmailBodyHtml field if non-nil, zero value otherwise.

### GetKratosCourierTemplatesRegistrationCodeValidEmailBodyHtmlOk

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesRegistrationCodeValidEmailBodyHtmlOk() (*string, bool)`

GetKratosCourierTemplatesRegistrationCodeValidEmailBodyHtmlOk returns a tuple with the KratosCourierTemplatesRegistrationCodeValidEmailBodyHtml field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierTemplatesRegistrationCodeValidEmailBodyHtml

`func (o *NormalizedProjectRevision) SetKratosCourierTemplatesRegistrationCodeValidEmailBodyHtml(v string)`

SetKratosCourierTemplatesRegistrationCodeValidEmailBodyHtml sets KratosCourierTemplatesRegistrationCodeValidEmailBodyHtml field to given value.

### HasKratosCourierTemplatesRegistrationCodeValidEmailBodyHtml

`func (o *NormalizedProjectRevision) HasKratosCourierTemplatesRegistrationCodeValidEmailBodyHtml() bool`

HasKratosCourierTemplatesRegistrationCodeValidEmailBodyHtml returns a boolean if a field has been set.

### GetKratosCourierTemplatesRegistrationCodeValidEmailBodyPlaintext

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesRegistrationCodeValidEmailBodyPlaintext() string`

GetKratosCourierTemplatesRegistrationCodeValidEmailBodyPlaintext returns the KratosCourierTemplatesRegistrationCodeValidEmailBodyPlaintext field if non-nil, zero value otherwise.

### GetKratosCourierTemplatesRegistrationCodeValidEmailBodyPlaintextOk

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesRegistrationCodeValidEmailBodyPlaintextOk() (*string, bool)`

GetKratosCourierTemplatesRegistrationCodeValidEmailBodyPlaintextOk returns a tuple with the KratosCourierTemplatesRegistrationCodeValidEmailBodyPlaintext field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierTemplatesRegistrationCodeValidEmailBodyPlaintext

`func (o *NormalizedProjectRevision) SetKratosCourierTemplatesRegistrationCodeValidEmailBodyPlaintext(v string)`

SetKratosCourierTemplatesRegistrationCodeValidEmailBodyPlaintext sets KratosCourierTemplatesRegistrationCodeValidEmailBodyPlaintext field to given value.

### HasKratosCourierTemplatesRegistrationCodeValidEmailBodyPlaintext

`func (o *NormalizedProjectRevision) HasKratosCourierTemplatesRegistrationCodeValidEmailBodyPlaintext() bool`

HasKratosCourierTemplatesRegistrationCodeValidEmailBodyPlaintext returns a boolean if a field has been set.

### GetKratosCourierTemplatesRegistrationCodeValidEmailSubject

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesRegistrationCodeValidEmailSubject() string`

GetKratosCourierTemplatesRegistrationCodeValidEmailSubject returns the KratosCourierTemplatesRegistrationCodeValidEmailSubject field if non-nil, zero value otherwise.

### GetKratosCourierTemplatesRegistrationCodeValidEmailSubjectOk

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesRegistrationCodeValidEmailSubjectOk() (*string, bool)`

GetKratosCourierTemplatesRegistrationCodeValidEmailSubjectOk returns a tuple with the KratosCourierTemplatesRegistrationCodeValidEmailSubject field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierTemplatesRegistrationCodeValidEmailSubject

`func (o *NormalizedProjectRevision) SetKratosCourierTemplatesRegistrationCodeValidEmailSubject(v string)`

SetKratosCourierTemplatesRegistrationCodeValidEmailSubject sets KratosCourierTemplatesRegistrationCodeValidEmailSubject field to given value.

### HasKratosCourierTemplatesRegistrationCodeValidEmailSubject

`func (o *NormalizedProjectRevision) HasKratosCourierTemplatesRegistrationCodeValidEmailSubject() bool`

HasKratosCourierTemplatesRegistrationCodeValidEmailSubject returns a boolean if a field has been set.

### GetKratosCourierTemplatesRegistrationCodeValidSmsBodyPlaintext

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesRegistrationCodeValidSmsBodyPlaintext() string`

GetKratosCourierTemplatesRegistrationCodeValidSmsBodyPlaintext returns the KratosCourierTemplatesRegistrationCodeValidSmsBodyPlaintext field if non-nil, zero value otherwise.

### GetKratosCourierTemplatesRegistrationCodeValidSmsBodyPlaintextOk

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesRegistrationCodeValidSmsBodyPlaintextOk() (*string, bool)`

GetKratosCourierTemplatesRegistrationCodeValidSmsBodyPlaintextOk returns a tuple with the KratosCourierTemplatesRegistrationCodeValidSmsBodyPlaintext field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierTemplatesRegistrationCodeValidSmsBodyPlaintext

`func (o *NormalizedProjectRevision) SetKratosCourierTemplatesRegistrationCodeValidSmsBodyPlaintext(v string)`

SetKratosCourierTemplatesRegistrationCodeValidSmsBodyPlaintext sets KratosCourierTemplatesRegistrationCodeValidSmsBodyPlaintext field to given value.

### HasKratosCourierTemplatesRegistrationCodeValidSmsBodyPlaintext

`func (o *NormalizedProjectRevision) HasKratosCourierTemplatesRegistrationCodeValidSmsBodyPlaintext() bool`

HasKratosCourierTemplatesRegistrationCodeValidSmsBodyPlaintext returns a boolean if a field has been set.

### GetKratosCourierTemplatesVerifiableAddressChangedEmailBodyHtml

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesVerifiableAddressChangedEmailBodyHtml() string`

GetKratosCourierTemplatesVerifiableAddressChangedEmailBodyHtml returns the KratosCourierTemplatesVerifiableAddressChangedEmailBodyHtml field if non-nil, zero value otherwise.

### GetKratosCourierTemplatesVerifiableAddressChangedEmailBodyHtmlOk

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesVerifiableAddressChangedEmailBodyHtmlOk() (*string, bool)`

GetKratosCourierTemplatesVerifiableAddressChangedEmailBodyHtmlOk returns a tuple with the KratosCourierTemplatesVerifiableAddressChangedEmailBodyHtml field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierTemplatesVerifiableAddressChangedEmailBodyHtml

`func (o *NormalizedProjectRevision) SetKratosCourierTemplatesVerifiableAddressChangedEmailBodyHtml(v string)`

SetKratosCourierTemplatesVerifiableAddressChangedEmailBodyHtml sets KratosCourierTemplatesVerifiableAddressChangedEmailBodyHtml field to given value.

### HasKratosCourierTemplatesVerifiableAddressChangedEmailBodyHtml

`func (o *NormalizedProjectRevision) HasKratosCourierTemplatesVerifiableAddressChangedEmailBodyHtml() bool`

HasKratosCourierTemplatesVerifiableAddressChangedEmailBodyHtml returns a boolean if a field has been set.

### GetKratosCourierTemplatesVerifiableAddressChangedEmailBodyPlaintext

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesVerifiableAddressChangedEmailBodyPlaintext() string`

GetKratosCourierTemplatesVerifiableAddressChangedEmailBodyPlaintext returns the KratosCourierTemplatesVerifiableAddressChangedEmailBodyPlaintext field if non-nil, zero value otherwise.

### GetKratosCourierTemplatesVerifiableAddressChangedEmailBodyPlaintextOk

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesVerifiableAddressChangedEmailBodyPlaintextOk() (*string, bool)`

GetKratosCourierTemplatesVerifiableAddressChangedEmailBodyPlaintextOk returns a tuple with the KratosCourierTemplatesVerifiableAddressChangedEmailBodyPlaintext field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierTemplatesVerifiableAddressChangedEmailBodyPlaintext

`func (o *NormalizedProjectRevision) SetKratosCourierTemplatesVerifiableAddressChangedEmailBodyPlaintext(v string)`

SetKratosCourierTemplatesVerifiableAddressChangedEmailBodyPlaintext sets KratosCourierTemplatesVerifiableAddressChangedEmailBodyPlaintext field to given value.

### HasKratosCourierTemplatesVerifiableAddressChangedEmailBodyPlaintext

`func (o *NormalizedProjectRevision) HasKratosCourierTemplatesVerifiableAddressChangedEmailBodyPlaintext() bool`

HasKratosCourierTemplatesVerifiableAddressChangedEmailBodyPlaintext returns a boolean if a field has been set.

### GetKratosCourierTemplatesVerifiableAddressChangedEmailSubject

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesVerifiableAddressChangedEmailSubject() string`

GetKratosCourierTemplatesVerifiableAddressChangedEmailSubject returns the KratosCourierTemplatesVerifiableAddressChangedEmailSubject field if non-nil, zero value otherwise.

### GetKratosCourierTemplatesVerifiableAddressChangedEmailSubjectOk

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesVerifiableAddressChangedEmailSubjectOk() (*string, bool)`

GetKratosCourierTemplatesVerifiableAddressChangedEmailSubjectOk returns a tuple with the KratosCourierTemplatesVerifiableAddressChangedEmailSubject field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierTemplatesVerifiableAddressChangedEmailSubject

`func (o *NormalizedProjectRevision) SetKratosCourierTemplatesVerifiableAddressChangedEmailSubject(v string)`

SetKratosCourierTemplatesVerifiableAddressChangedEmailSubject sets KratosCourierTemplatesVerifiableAddressChangedEmailSubject field to given value.

### HasKratosCourierTemplatesVerifiableAddressChangedEmailSubject

`func (o *NormalizedProjectRevision) HasKratosCourierTemplatesVerifiableAddressChangedEmailSubject() bool`

HasKratosCourierTemplatesVerifiableAddressChangedEmailSubject returns a boolean if a field has been set.

### GetKratosCourierTemplatesVerifiableAddressChangedSmsBodyPlaintext

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesVerifiableAddressChangedSmsBodyPlaintext() string`

GetKratosCourierTemplatesVerifiableAddressChangedSmsBodyPlaintext returns the KratosCourierTemplatesVerifiableAddressChangedSmsBodyPlaintext field if non-nil, zero value otherwise.

### GetKratosCourierTemplatesVerifiableAddressChangedSmsBodyPlaintextOk

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesVerifiableAddressChangedSmsBodyPlaintextOk() (*string, bool)`

GetKratosCourierTemplatesVerifiableAddressChangedSmsBodyPlaintextOk returns a tuple with the KratosCourierTemplatesVerifiableAddressChangedSmsBodyPlaintext field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierTemplatesVerifiableAddressChangedSmsBodyPlaintext

`func (o *NormalizedProjectRevision) SetKratosCourierTemplatesVerifiableAddressChangedSmsBodyPlaintext(v string)`

SetKratosCourierTemplatesVerifiableAddressChangedSmsBodyPlaintext sets KratosCourierTemplatesVerifiableAddressChangedSmsBodyPlaintext field to given value.

### HasKratosCourierTemplatesVerifiableAddressChangedSmsBodyPlaintext

`func (o *NormalizedProjectRevision) HasKratosCourierTemplatesVerifiableAddressChangedSmsBodyPlaintext() bool`

HasKratosCourierTemplatesVerifiableAddressChangedSmsBodyPlaintext returns a boolean if a field has been set.

### GetKratosCourierTemplatesVerificationCodeInvalidEmailBodyHtml

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesVerificationCodeInvalidEmailBodyHtml() string`

GetKratosCourierTemplatesVerificationCodeInvalidEmailBodyHtml returns the KratosCourierTemplatesVerificationCodeInvalidEmailBodyHtml field if non-nil, zero value otherwise.

### GetKratosCourierTemplatesVerificationCodeInvalidEmailBodyHtmlOk

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesVerificationCodeInvalidEmailBodyHtmlOk() (*string, bool)`

GetKratosCourierTemplatesVerificationCodeInvalidEmailBodyHtmlOk returns a tuple with the KratosCourierTemplatesVerificationCodeInvalidEmailBodyHtml field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierTemplatesVerificationCodeInvalidEmailBodyHtml

`func (o *NormalizedProjectRevision) SetKratosCourierTemplatesVerificationCodeInvalidEmailBodyHtml(v string)`

SetKratosCourierTemplatesVerificationCodeInvalidEmailBodyHtml sets KratosCourierTemplatesVerificationCodeInvalidEmailBodyHtml field to given value.

### HasKratosCourierTemplatesVerificationCodeInvalidEmailBodyHtml

`func (o *NormalizedProjectRevision) HasKratosCourierTemplatesVerificationCodeInvalidEmailBodyHtml() bool`

HasKratosCourierTemplatesVerificationCodeInvalidEmailBodyHtml returns a boolean if a field has been set.

### GetKratosCourierTemplatesVerificationCodeInvalidEmailBodyPlaintext

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesVerificationCodeInvalidEmailBodyPlaintext() string`

GetKratosCourierTemplatesVerificationCodeInvalidEmailBodyPlaintext returns the KratosCourierTemplatesVerificationCodeInvalidEmailBodyPlaintext field if non-nil, zero value otherwise.

### GetKratosCourierTemplatesVerificationCodeInvalidEmailBodyPlaintextOk

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesVerificationCodeInvalidEmailBodyPlaintextOk() (*string, bool)`

GetKratosCourierTemplatesVerificationCodeInvalidEmailBodyPlaintextOk returns a tuple with the KratosCourierTemplatesVerificationCodeInvalidEmailBodyPlaintext field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierTemplatesVerificationCodeInvalidEmailBodyPlaintext

`func (o *NormalizedProjectRevision) SetKratosCourierTemplatesVerificationCodeInvalidEmailBodyPlaintext(v string)`

SetKratosCourierTemplatesVerificationCodeInvalidEmailBodyPlaintext sets KratosCourierTemplatesVerificationCodeInvalidEmailBodyPlaintext field to given value.

### HasKratosCourierTemplatesVerificationCodeInvalidEmailBodyPlaintext

`func (o *NormalizedProjectRevision) HasKratosCourierTemplatesVerificationCodeInvalidEmailBodyPlaintext() bool`

HasKratosCourierTemplatesVerificationCodeInvalidEmailBodyPlaintext returns a boolean if a field has been set.

### GetKratosCourierTemplatesVerificationCodeInvalidEmailSubject

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesVerificationCodeInvalidEmailSubject() string`

GetKratosCourierTemplatesVerificationCodeInvalidEmailSubject returns the KratosCourierTemplatesVerificationCodeInvalidEmailSubject field if non-nil, zero value otherwise.

### GetKratosCourierTemplatesVerificationCodeInvalidEmailSubjectOk

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesVerificationCodeInvalidEmailSubjectOk() (*string, bool)`

GetKratosCourierTemplatesVerificationCodeInvalidEmailSubjectOk returns a tuple with the KratosCourierTemplatesVerificationCodeInvalidEmailSubject field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierTemplatesVerificationCodeInvalidEmailSubject

`func (o *NormalizedProjectRevision) SetKratosCourierTemplatesVerificationCodeInvalidEmailSubject(v string)`

SetKratosCourierTemplatesVerificationCodeInvalidEmailSubject sets KratosCourierTemplatesVerificationCodeInvalidEmailSubject field to given value.

### HasKratosCourierTemplatesVerificationCodeInvalidEmailSubject

`func (o *NormalizedProjectRevision) HasKratosCourierTemplatesVerificationCodeInvalidEmailSubject() bool`

HasKratosCourierTemplatesVerificationCodeInvalidEmailSubject returns a boolean if a field has been set.

### GetKratosCourierTemplatesVerificationCodeValidEmailBodyHtml

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesVerificationCodeValidEmailBodyHtml() string`

GetKratosCourierTemplatesVerificationCodeValidEmailBodyHtml returns the KratosCourierTemplatesVerificationCodeValidEmailBodyHtml field if non-nil, zero value otherwise.

### GetKratosCourierTemplatesVerificationCodeValidEmailBodyHtmlOk

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesVerificationCodeValidEmailBodyHtmlOk() (*string, bool)`

GetKratosCourierTemplatesVerificationCodeValidEmailBodyHtmlOk returns a tuple with the KratosCourierTemplatesVerificationCodeValidEmailBodyHtml field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierTemplatesVerificationCodeValidEmailBodyHtml

`func (o *NormalizedProjectRevision) SetKratosCourierTemplatesVerificationCodeValidEmailBodyHtml(v string)`

SetKratosCourierTemplatesVerificationCodeValidEmailBodyHtml sets KratosCourierTemplatesVerificationCodeValidEmailBodyHtml field to given value.

### HasKratosCourierTemplatesVerificationCodeValidEmailBodyHtml

`func (o *NormalizedProjectRevision) HasKratosCourierTemplatesVerificationCodeValidEmailBodyHtml() bool`

HasKratosCourierTemplatesVerificationCodeValidEmailBodyHtml returns a boolean if a field has been set.

### GetKratosCourierTemplatesVerificationCodeValidEmailBodyPlaintext

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesVerificationCodeValidEmailBodyPlaintext() string`

GetKratosCourierTemplatesVerificationCodeValidEmailBodyPlaintext returns the KratosCourierTemplatesVerificationCodeValidEmailBodyPlaintext field if non-nil, zero value otherwise.

### GetKratosCourierTemplatesVerificationCodeValidEmailBodyPlaintextOk

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesVerificationCodeValidEmailBodyPlaintextOk() (*string, bool)`

GetKratosCourierTemplatesVerificationCodeValidEmailBodyPlaintextOk returns a tuple with the KratosCourierTemplatesVerificationCodeValidEmailBodyPlaintext field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierTemplatesVerificationCodeValidEmailBodyPlaintext

`func (o *NormalizedProjectRevision) SetKratosCourierTemplatesVerificationCodeValidEmailBodyPlaintext(v string)`

SetKratosCourierTemplatesVerificationCodeValidEmailBodyPlaintext sets KratosCourierTemplatesVerificationCodeValidEmailBodyPlaintext field to given value.

### HasKratosCourierTemplatesVerificationCodeValidEmailBodyPlaintext

`func (o *NormalizedProjectRevision) HasKratosCourierTemplatesVerificationCodeValidEmailBodyPlaintext() bool`

HasKratosCourierTemplatesVerificationCodeValidEmailBodyPlaintext returns a boolean if a field has been set.

### GetKratosCourierTemplatesVerificationCodeValidEmailSubject

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesVerificationCodeValidEmailSubject() string`

GetKratosCourierTemplatesVerificationCodeValidEmailSubject returns the KratosCourierTemplatesVerificationCodeValidEmailSubject field if non-nil, zero value otherwise.

### GetKratosCourierTemplatesVerificationCodeValidEmailSubjectOk

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesVerificationCodeValidEmailSubjectOk() (*string, bool)`

GetKratosCourierTemplatesVerificationCodeValidEmailSubjectOk returns a tuple with the KratosCourierTemplatesVerificationCodeValidEmailSubject field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierTemplatesVerificationCodeValidEmailSubject

`func (o *NormalizedProjectRevision) SetKratosCourierTemplatesVerificationCodeValidEmailSubject(v string)`

SetKratosCourierTemplatesVerificationCodeValidEmailSubject sets KratosCourierTemplatesVerificationCodeValidEmailSubject field to given value.

### HasKratosCourierTemplatesVerificationCodeValidEmailSubject

`func (o *NormalizedProjectRevision) HasKratosCourierTemplatesVerificationCodeValidEmailSubject() bool`

HasKratosCourierTemplatesVerificationCodeValidEmailSubject returns a boolean if a field has been set.

### GetKratosCourierTemplatesVerificationCodeValidSmsBodyPlaintext

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesVerificationCodeValidSmsBodyPlaintext() string`

GetKratosCourierTemplatesVerificationCodeValidSmsBodyPlaintext returns the KratosCourierTemplatesVerificationCodeValidSmsBodyPlaintext field if non-nil, zero value otherwise.

### GetKratosCourierTemplatesVerificationCodeValidSmsBodyPlaintextOk

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesVerificationCodeValidSmsBodyPlaintextOk() (*string, bool)`

GetKratosCourierTemplatesVerificationCodeValidSmsBodyPlaintextOk returns a tuple with the KratosCourierTemplatesVerificationCodeValidSmsBodyPlaintext field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierTemplatesVerificationCodeValidSmsBodyPlaintext

`func (o *NormalizedProjectRevision) SetKratosCourierTemplatesVerificationCodeValidSmsBodyPlaintext(v string)`

SetKratosCourierTemplatesVerificationCodeValidSmsBodyPlaintext sets KratosCourierTemplatesVerificationCodeValidSmsBodyPlaintext field to given value.

### HasKratosCourierTemplatesVerificationCodeValidSmsBodyPlaintext

`func (o *NormalizedProjectRevision) HasKratosCourierTemplatesVerificationCodeValidSmsBodyPlaintext() bool`

HasKratosCourierTemplatesVerificationCodeValidSmsBodyPlaintext returns a boolean if a field has been set.

### GetKratosCourierTemplatesVerificationInvalidEmailBodyHtml

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesVerificationInvalidEmailBodyHtml() string`

GetKratosCourierTemplatesVerificationInvalidEmailBodyHtml returns the KratosCourierTemplatesVerificationInvalidEmailBodyHtml field if non-nil, zero value otherwise.

### GetKratosCourierTemplatesVerificationInvalidEmailBodyHtmlOk

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesVerificationInvalidEmailBodyHtmlOk() (*string, bool)`

GetKratosCourierTemplatesVerificationInvalidEmailBodyHtmlOk returns a tuple with the KratosCourierTemplatesVerificationInvalidEmailBodyHtml field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierTemplatesVerificationInvalidEmailBodyHtml

`func (o *NormalizedProjectRevision) SetKratosCourierTemplatesVerificationInvalidEmailBodyHtml(v string)`

SetKratosCourierTemplatesVerificationInvalidEmailBodyHtml sets KratosCourierTemplatesVerificationInvalidEmailBodyHtml field to given value.

### HasKratosCourierTemplatesVerificationInvalidEmailBodyHtml

`func (o *NormalizedProjectRevision) HasKratosCourierTemplatesVerificationInvalidEmailBodyHtml() bool`

HasKratosCourierTemplatesVerificationInvalidEmailBodyHtml returns a boolean if a field has been set.

### GetKratosCourierTemplatesVerificationInvalidEmailBodyPlaintext

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesVerificationInvalidEmailBodyPlaintext() string`

GetKratosCourierTemplatesVerificationInvalidEmailBodyPlaintext returns the KratosCourierTemplatesVerificationInvalidEmailBodyPlaintext field if non-nil, zero value otherwise.

### GetKratosCourierTemplatesVerificationInvalidEmailBodyPlaintextOk

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesVerificationInvalidEmailBodyPlaintextOk() (*string, bool)`

GetKratosCourierTemplatesVerificationInvalidEmailBodyPlaintextOk returns a tuple with the KratosCourierTemplatesVerificationInvalidEmailBodyPlaintext field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierTemplatesVerificationInvalidEmailBodyPlaintext

`func (o *NormalizedProjectRevision) SetKratosCourierTemplatesVerificationInvalidEmailBodyPlaintext(v string)`

SetKratosCourierTemplatesVerificationInvalidEmailBodyPlaintext sets KratosCourierTemplatesVerificationInvalidEmailBodyPlaintext field to given value.

### HasKratosCourierTemplatesVerificationInvalidEmailBodyPlaintext

`func (o *NormalizedProjectRevision) HasKratosCourierTemplatesVerificationInvalidEmailBodyPlaintext() bool`

HasKratosCourierTemplatesVerificationInvalidEmailBodyPlaintext returns a boolean if a field has been set.

### GetKratosCourierTemplatesVerificationInvalidEmailSubject

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesVerificationInvalidEmailSubject() string`

GetKratosCourierTemplatesVerificationInvalidEmailSubject returns the KratosCourierTemplatesVerificationInvalidEmailSubject field if non-nil, zero value otherwise.

### GetKratosCourierTemplatesVerificationInvalidEmailSubjectOk

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesVerificationInvalidEmailSubjectOk() (*string, bool)`

GetKratosCourierTemplatesVerificationInvalidEmailSubjectOk returns a tuple with the KratosCourierTemplatesVerificationInvalidEmailSubject field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierTemplatesVerificationInvalidEmailSubject

`func (o *NormalizedProjectRevision) SetKratosCourierTemplatesVerificationInvalidEmailSubject(v string)`

SetKratosCourierTemplatesVerificationInvalidEmailSubject sets KratosCourierTemplatesVerificationInvalidEmailSubject field to given value.

### HasKratosCourierTemplatesVerificationInvalidEmailSubject

`func (o *NormalizedProjectRevision) HasKratosCourierTemplatesVerificationInvalidEmailSubject() bool`

HasKratosCourierTemplatesVerificationInvalidEmailSubject returns a boolean if a field has been set.

### GetKratosCourierTemplatesVerificationValidEmailBodyHtml

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesVerificationValidEmailBodyHtml() string`

GetKratosCourierTemplatesVerificationValidEmailBodyHtml returns the KratosCourierTemplatesVerificationValidEmailBodyHtml field if non-nil, zero value otherwise.

### GetKratosCourierTemplatesVerificationValidEmailBodyHtmlOk

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesVerificationValidEmailBodyHtmlOk() (*string, bool)`

GetKratosCourierTemplatesVerificationValidEmailBodyHtmlOk returns a tuple with the KratosCourierTemplatesVerificationValidEmailBodyHtml field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierTemplatesVerificationValidEmailBodyHtml

`func (o *NormalizedProjectRevision) SetKratosCourierTemplatesVerificationValidEmailBodyHtml(v string)`

SetKratosCourierTemplatesVerificationValidEmailBodyHtml sets KratosCourierTemplatesVerificationValidEmailBodyHtml field to given value.

### HasKratosCourierTemplatesVerificationValidEmailBodyHtml

`func (o *NormalizedProjectRevision) HasKratosCourierTemplatesVerificationValidEmailBodyHtml() bool`

HasKratosCourierTemplatesVerificationValidEmailBodyHtml returns a boolean if a field has been set.

### GetKratosCourierTemplatesVerificationValidEmailBodyPlaintext

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesVerificationValidEmailBodyPlaintext() string`

GetKratosCourierTemplatesVerificationValidEmailBodyPlaintext returns the KratosCourierTemplatesVerificationValidEmailBodyPlaintext field if non-nil, zero value otherwise.

### GetKratosCourierTemplatesVerificationValidEmailBodyPlaintextOk

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesVerificationValidEmailBodyPlaintextOk() (*string, bool)`

GetKratosCourierTemplatesVerificationValidEmailBodyPlaintextOk returns a tuple with the KratosCourierTemplatesVerificationValidEmailBodyPlaintext field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierTemplatesVerificationValidEmailBodyPlaintext

`func (o *NormalizedProjectRevision) SetKratosCourierTemplatesVerificationValidEmailBodyPlaintext(v string)`

SetKratosCourierTemplatesVerificationValidEmailBodyPlaintext sets KratosCourierTemplatesVerificationValidEmailBodyPlaintext field to given value.

### HasKratosCourierTemplatesVerificationValidEmailBodyPlaintext

`func (o *NormalizedProjectRevision) HasKratosCourierTemplatesVerificationValidEmailBodyPlaintext() bool`

HasKratosCourierTemplatesVerificationValidEmailBodyPlaintext returns a boolean if a field has been set.

### GetKratosCourierTemplatesVerificationValidEmailSubject

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesVerificationValidEmailSubject() string`

GetKratosCourierTemplatesVerificationValidEmailSubject returns the KratosCourierTemplatesVerificationValidEmailSubject field if non-nil, zero value otherwise.

### GetKratosCourierTemplatesVerificationValidEmailSubjectOk

`func (o *NormalizedProjectRevision) GetKratosCourierTemplatesVerificationValidEmailSubjectOk() (*string, bool)`

GetKratosCourierTemplatesVerificationValidEmailSubjectOk returns a tuple with the KratosCourierTemplatesVerificationValidEmailSubject field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosCourierTemplatesVerificationValidEmailSubject

`func (o *NormalizedProjectRevision) SetKratosCourierTemplatesVerificationValidEmailSubject(v string)`

SetKratosCourierTemplatesVerificationValidEmailSubject sets KratosCourierTemplatesVerificationValidEmailSubject field to given value.

### HasKratosCourierTemplatesVerificationValidEmailSubject

`func (o *NormalizedProjectRevision) HasKratosCourierTemplatesVerificationValidEmailSubject() bool`

HasKratosCourierTemplatesVerificationValidEmailSubject returns a boolean if a field has been set.

### GetKratosFeatureFlagsCacheableSessions

`func (o *NormalizedProjectRevision) GetKratosFeatureFlagsCacheableSessions() bool`

GetKratosFeatureFlagsCacheableSessions returns the KratosFeatureFlagsCacheableSessions field if non-nil, zero value otherwise.

### GetKratosFeatureFlagsCacheableSessionsOk

`func (o *NormalizedProjectRevision) GetKratosFeatureFlagsCacheableSessionsOk() (*bool, bool)`

GetKratosFeatureFlagsCacheableSessionsOk returns a tuple with the KratosFeatureFlagsCacheableSessions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosFeatureFlagsCacheableSessions

`func (o *NormalizedProjectRevision) SetKratosFeatureFlagsCacheableSessions(v bool)`

SetKratosFeatureFlagsCacheableSessions sets KratosFeatureFlagsCacheableSessions field to given value.

### HasKratosFeatureFlagsCacheableSessions

`func (o *NormalizedProjectRevision) HasKratosFeatureFlagsCacheableSessions() bool`

HasKratosFeatureFlagsCacheableSessions returns a boolean if a field has been set.

### GetKratosFeatureFlagsCacheableSessionsMaxAge

`func (o *NormalizedProjectRevision) GetKratosFeatureFlagsCacheableSessionsMaxAge() string`

GetKratosFeatureFlagsCacheableSessionsMaxAge returns the KratosFeatureFlagsCacheableSessionsMaxAge field if non-nil, zero value otherwise.

### GetKratosFeatureFlagsCacheableSessionsMaxAgeOk

`func (o *NormalizedProjectRevision) GetKratosFeatureFlagsCacheableSessionsMaxAgeOk() (*string, bool)`

GetKratosFeatureFlagsCacheableSessionsMaxAgeOk returns a tuple with the KratosFeatureFlagsCacheableSessionsMaxAge field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosFeatureFlagsCacheableSessionsMaxAge

`func (o *NormalizedProjectRevision) SetKratosFeatureFlagsCacheableSessionsMaxAge(v string)`

SetKratosFeatureFlagsCacheableSessionsMaxAge sets KratosFeatureFlagsCacheableSessionsMaxAge field to given value.

### HasKratosFeatureFlagsCacheableSessionsMaxAge

`func (o *NormalizedProjectRevision) HasKratosFeatureFlagsCacheableSessionsMaxAge() bool`

HasKratosFeatureFlagsCacheableSessionsMaxAge returns a boolean if a field has been set.

### GetKratosFeatureFlagsChooseRecoveryAddress

`func (o *NormalizedProjectRevision) GetKratosFeatureFlagsChooseRecoveryAddress() bool`

GetKratosFeatureFlagsChooseRecoveryAddress returns the KratosFeatureFlagsChooseRecoveryAddress field if non-nil, zero value otherwise.

### GetKratosFeatureFlagsChooseRecoveryAddressOk

`func (o *NormalizedProjectRevision) GetKratosFeatureFlagsChooseRecoveryAddressOk() (*bool, bool)`

GetKratosFeatureFlagsChooseRecoveryAddressOk returns a tuple with the KratosFeatureFlagsChooseRecoveryAddress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosFeatureFlagsChooseRecoveryAddress

`func (o *NormalizedProjectRevision) SetKratosFeatureFlagsChooseRecoveryAddress(v bool)`

SetKratosFeatureFlagsChooseRecoveryAddress sets KratosFeatureFlagsChooseRecoveryAddress field to given value.

### HasKratosFeatureFlagsChooseRecoveryAddress

`func (o *NormalizedProjectRevision) HasKratosFeatureFlagsChooseRecoveryAddress() bool`

HasKratosFeatureFlagsChooseRecoveryAddress returns a boolean if a field has been set.

### GetKratosFeatureFlagsFasterSessionExtend

`func (o *NormalizedProjectRevision) GetKratosFeatureFlagsFasterSessionExtend() bool`

GetKratosFeatureFlagsFasterSessionExtend returns the KratosFeatureFlagsFasterSessionExtend field if non-nil, zero value otherwise.

### GetKratosFeatureFlagsFasterSessionExtendOk

`func (o *NormalizedProjectRevision) GetKratosFeatureFlagsFasterSessionExtendOk() (*bool, bool)`

GetKratosFeatureFlagsFasterSessionExtendOk returns a tuple with the KratosFeatureFlagsFasterSessionExtend field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosFeatureFlagsFasterSessionExtend

`func (o *NormalizedProjectRevision) SetKratosFeatureFlagsFasterSessionExtend(v bool)`

SetKratosFeatureFlagsFasterSessionExtend sets KratosFeatureFlagsFasterSessionExtend field to given value.

### HasKratosFeatureFlagsFasterSessionExtend

`func (o *NormalizedProjectRevision) HasKratosFeatureFlagsFasterSessionExtend() bool`

HasKratosFeatureFlagsFasterSessionExtend returns a boolean if a field has been set.

### GetKratosFeatureFlagsLegacyContinueWithVerificationUi

`func (o *NormalizedProjectRevision) GetKratosFeatureFlagsLegacyContinueWithVerificationUi() bool`

GetKratosFeatureFlagsLegacyContinueWithVerificationUi returns the KratosFeatureFlagsLegacyContinueWithVerificationUi field if non-nil, zero value otherwise.

### GetKratosFeatureFlagsLegacyContinueWithVerificationUiOk

`func (o *NormalizedProjectRevision) GetKratosFeatureFlagsLegacyContinueWithVerificationUiOk() (*bool, bool)`

GetKratosFeatureFlagsLegacyContinueWithVerificationUiOk returns a tuple with the KratosFeatureFlagsLegacyContinueWithVerificationUi field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosFeatureFlagsLegacyContinueWithVerificationUi

`func (o *NormalizedProjectRevision) SetKratosFeatureFlagsLegacyContinueWithVerificationUi(v bool)`

SetKratosFeatureFlagsLegacyContinueWithVerificationUi sets KratosFeatureFlagsLegacyContinueWithVerificationUi field to given value.

### HasKratosFeatureFlagsLegacyContinueWithVerificationUi

`func (o *NormalizedProjectRevision) HasKratosFeatureFlagsLegacyContinueWithVerificationUi() bool`

HasKratosFeatureFlagsLegacyContinueWithVerificationUi returns a boolean if a field has been set.

### GetKratosFeatureFlagsLegacyOidcRegistrationNodeGroup

`func (o *NormalizedProjectRevision) GetKratosFeatureFlagsLegacyOidcRegistrationNodeGroup() bool`

GetKratosFeatureFlagsLegacyOidcRegistrationNodeGroup returns the KratosFeatureFlagsLegacyOidcRegistrationNodeGroup field if non-nil, zero value otherwise.

### GetKratosFeatureFlagsLegacyOidcRegistrationNodeGroupOk

`func (o *NormalizedProjectRevision) GetKratosFeatureFlagsLegacyOidcRegistrationNodeGroupOk() (*bool, bool)`

GetKratosFeatureFlagsLegacyOidcRegistrationNodeGroupOk returns a tuple with the KratosFeatureFlagsLegacyOidcRegistrationNodeGroup field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosFeatureFlagsLegacyOidcRegistrationNodeGroup

`func (o *NormalizedProjectRevision) SetKratosFeatureFlagsLegacyOidcRegistrationNodeGroup(v bool)`

SetKratosFeatureFlagsLegacyOidcRegistrationNodeGroup sets KratosFeatureFlagsLegacyOidcRegistrationNodeGroup field to given value.

### HasKratosFeatureFlagsLegacyOidcRegistrationNodeGroup

`func (o *NormalizedProjectRevision) HasKratosFeatureFlagsLegacyOidcRegistrationNodeGroup() bool`

HasKratosFeatureFlagsLegacyOidcRegistrationNodeGroup returns a boolean if a field has been set.

### GetKratosFeatureFlagsLegacyRequireVerifiedLoginError

`func (o *NormalizedProjectRevision) GetKratosFeatureFlagsLegacyRequireVerifiedLoginError() bool`

GetKratosFeatureFlagsLegacyRequireVerifiedLoginError returns the KratosFeatureFlagsLegacyRequireVerifiedLoginError field if non-nil, zero value otherwise.

### GetKratosFeatureFlagsLegacyRequireVerifiedLoginErrorOk

`func (o *NormalizedProjectRevision) GetKratosFeatureFlagsLegacyRequireVerifiedLoginErrorOk() (*bool, bool)`

GetKratosFeatureFlagsLegacyRequireVerifiedLoginErrorOk returns a tuple with the KratosFeatureFlagsLegacyRequireVerifiedLoginError field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosFeatureFlagsLegacyRequireVerifiedLoginError

`func (o *NormalizedProjectRevision) SetKratosFeatureFlagsLegacyRequireVerifiedLoginError(v bool)`

SetKratosFeatureFlagsLegacyRequireVerifiedLoginError sets KratosFeatureFlagsLegacyRequireVerifiedLoginError field to given value.

### HasKratosFeatureFlagsLegacyRequireVerifiedLoginError

`func (o *NormalizedProjectRevision) HasKratosFeatureFlagsLegacyRequireVerifiedLoginError() bool`

HasKratosFeatureFlagsLegacyRequireVerifiedLoginError returns a boolean if a field has been set.

### GetKratosFeatureFlagsRefreshLoginChooseAddress

`func (o *NormalizedProjectRevision) GetKratosFeatureFlagsRefreshLoginChooseAddress() bool`

GetKratosFeatureFlagsRefreshLoginChooseAddress returns the KratosFeatureFlagsRefreshLoginChooseAddress field if non-nil, zero value otherwise.

### GetKratosFeatureFlagsRefreshLoginChooseAddressOk

`func (o *NormalizedProjectRevision) GetKratosFeatureFlagsRefreshLoginChooseAddressOk() (*bool, bool)`

GetKratosFeatureFlagsRefreshLoginChooseAddressOk returns a tuple with the KratosFeatureFlagsRefreshLoginChooseAddress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosFeatureFlagsRefreshLoginChooseAddress

`func (o *NormalizedProjectRevision) SetKratosFeatureFlagsRefreshLoginChooseAddress(v bool)`

SetKratosFeatureFlagsRefreshLoginChooseAddress sets KratosFeatureFlagsRefreshLoginChooseAddress field to given value.

### HasKratosFeatureFlagsRefreshLoginChooseAddress

`func (o *NormalizedProjectRevision) HasKratosFeatureFlagsRefreshLoginChooseAddress() bool`

HasKratosFeatureFlagsRefreshLoginChooseAddress returns a boolean if a field has been set.

### GetKratosFeatureFlagsUseContinueWithTransitions

`func (o *NormalizedProjectRevision) GetKratosFeatureFlagsUseContinueWithTransitions() bool`

GetKratosFeatureFlagsUseContinueWithTransitions returns the KratosFeatureFlagsUseContinueWithTransitions field if non-nil, zero value otherwise.

### GetKratosFeatureFlagsUseContinueWithTransitionsOk

`func (o *NormalizedProjectRevision) GetKratosFeatureFlagsUseContinueWithTransitionsOk() (*bool, bool)`

GetKratosFeatureFlagsUseContinueWithTransitionsOk returns a tuple with the KratosFeatureFlagsUseContinueWithTransitions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosFeatureFlagsUseContinueWithTransitions

`func (o *NormalizedProjectRevision) SetKratosFeatureFlagsUseContinueWithTransitions(v bool)`

SetKratosFeatureFlagsUseContinueWithTransitions sets KratosFeatureFlagsUseContinueWithTransitions field to given value.

### HasKratosFeatureFlagsUseContinueWithTransitions

`func (o *NormalizedProjectRevision) HasKratosFeatureFlagsUseContinueWithTransitions() bool`

HasKratosFeatureFlagsUseContinueWithTransitions returns a boolean if a field has been set.

### GetKratosFeatureFlagsWebhookResponseDirectives

`func (o *NormalizedProjectRevision) GetKratosFeatureFlagsWebhookResponseDirectives() bool`

GetKratosFeatureFlagsWebhookResponseDirectives returns the KratosFeatureFlagsWebhookResponseDirectives field if non-nil, zero value otherwise.

### GetKratosFeatureFlagsWebhookResponseDirectivesOk

`func (o *NormalizedProjectRevision) GetKratosFeatureFlagsWebhookResponseDirectivesOk() (*bool, bool)`

GetKratosFeatureFlagsWebhookResponseDirectivesOk returns a tuple with the KratosFeatureFlagsWebhookResponseDirectives field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosFeatureFlagsWebhookResponseDirectives

`func (o *NormalizedProjectRevision) SetKratosFeatureFlagsWebhookResponseDirectives(v bool)`

SetKratosFeatureFlagsWebhookResponseDirectives sets KratosFeatureFlagsWebhookResponseDirectives field to given value.

### HasKratosFeatureFlagsWebhookResponseDirectives

`func (o *NormalizedProjectRevision) HasKratosFeatureFlagsWebhookResponseDirectives() bool`

HasKratosFeatureFlagsWebhookResponseDirectives returns a boolean if a field has been set.

### GetKratosIdentitySchemas

`func (o *NormalizedProjectRevision) GetKratosIdentitySchemas() []NormalizedProjectRevisionIdentitySchema`

GetKratosIdentitySchemas returns the KratosIdentitySchemas field if non-nil, zero value otherwise.

### GetKratosIdentitySchemasOk

`func (o *NormalizedProjectRevision) GetKratosIdentitySchemasOk() (*[]NormalizedProjectRevisionIdentitySchema, bool)`

GetKratosIdentitySchemasOk returns a tuple with the KratosIdentitySchemas field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosIdentitySchemas

`func (o *NormalizedProjectRevision) SetKratosIdentitySchemas(v []NormalizedProjectRevisionIdentitySchema)`

SetKratosIdentitySchemas sets KratosIdentitySchemas field to given value.

### HasKratosIdentitySchemas

`func (o *NormalizedProjectRevision) HasKratosIdentitySchemas() bool`

HasKratosIdentitySchemas returns a boolean if a field has been set.

### GetKratosOauth2ProviderHeaders

`func (o *NormalizedProjectRevision) GetKratosOauth2ProviderHeaders() map[string]interface{}`

GetKratosOauth2ProviderHeaders returns the KratosOauth2ProviderHeaders field if non-nil, zero value otherwise.

### GetKratosOauth2ProviderHeadersOk

`func (o *NormalizedProjectRevision) GetKratosOauth2ProviderHeadersOk() (*map[string]interface{}, bool)`

GetKratosOauth2ProviderHeadersOk returns a tuple with the KratosOauth2ProviderHeaders field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosOauth2ProviderHeaders

`func (o *NormalizedProjectRevision) SetKratosOauth2ProviderHeaders(v map[string]interface{})`

SetKratosOauth2ProviderHeaders sets KratosOauth2ProviderHeaders field to given value.

### HasKratosOauth2ProviderHeaders

`func (o *NormalizedProjectRevision) HasKratosOauth2ProviderHeaders() bool`

HasKratosOauth2ProviderHeaders returns a boolean if a field has been set.

### GetKratosOauth2ProviderOverrideReturnTo

`func (o *NormalizedProjectRevision) GetKratosOauth2ProviderOverrideReturnTo() bool`

GetKratosOauth2ProviderOverrideReturnTo returns the KratosOauth2ProviderOverrideReturnTo field if non-nil, zero value otherwise.

### GetKratosOauth2ProviderOverrideReturnToOk

`func (o *NormalizedProjectRevision) GetKratosOauth2ProviderOverrideReturnToOk() (*bool, bool)`

GetKratosOauth2ProviderOverrideReturnToOk returns a tuple with the KratosOauth2ProviderOverrideReturnTo field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosOauth2ProviderOverrideReturnTo

`func (o *NormalizedProjectRevision) SetKratosOauth2ProviderOverrideReturnTo(v bool)`

SetKratosOauth2ProviderOverrideReturnTo sets KratosOauth2ProviderOverrideReturnTo field to given value.

### HasKratosOauth2ProviderOverrideReturnTo

`func (o *NormalizedProjectRevision) HasKratosOauth2ProviderOverrideReturnTo() bool`

HasKratosOauth2ProviderOverrideReturnTo returns a boolean if a field has been set.

### GetKratosOauth2ProviderUrl

`func (o *NormalizedProjectRevision) GetKratosOauth2ProviderUrl() string`

GetKratosOauth2ProviderUrl returns the KratosOauth2ProviderUrl field if non-nil, zero value otherwise.

### GetKratosOauth2ProviderUrlOk

`func (o *NormalizedProjectRevision) GetKratosOauth2ProviderUrlOk() (*string, bool)`

GetKratosOauth2ProviderUrlOk returns a tuple with the KratosOauth2ProviderUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosOauth2ProviderUrl

`func (o *NormalizedProjectRevision) SetKratosOauth2ProviderUrl(v string)`

SetKratosOauth2ProviderUrl sets KratosOauth2ProviderUrl field to given value.

### HasKratosOauth2ProviderUrl

`func (o *NormalizedProjectRevision) HasKratosOauth2ProviderUrl() bool`

HasKratosOauth2ProviderUrl returns a boolean if a field has been set.

### GetKratosPreviewDefaultReadConsistencyLevel

`func (o *NormalizedProjectRevision) GetKratosPreviewDefaultReadConsistencyLevel() string`

GetKratosPreviewDefaultReadConsistencyLevel returns the KratosPreviewDefaultReadConsistencyLevel field if non-nil, zero value otherwise.

### GetKratosPreviewDefaultReadConsistencyLevelOk

`func (o *NormalizedProjectRevision) GetKratosPreviewDefaultReadConsistencyLevelOk() (*string, bool)`

GetKratosPreviewDefaultReadConsistencyLevelOk returns a tuple with the KratosPreviewDefaultReadConsistencyLevel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosPreviewDefaultReadConsistencyLevel

`func (o *NormalizedProjectRevision) SetKratosPreviewDefaultReadConsistencyLevel(v string)`

SetKratosPreviewDefaultReadConsistencyLevel sets KratosPreviewDefaultReadConsistencyLevel field to given value.

### HasKratosPreviewDefaultReadConsistencyLevel

`func (o *NormalizedProjectRevision) HasKratosPreviewDefaultReadConsistencyLevel() bool`

HasKratosPreviewDefaultReadConsistencyLevel returns a boolean if a field has been set.

### GetKratosPreviewEnableNativeSamlEngine

`func (o *NormalizedProjectRevision) GetKratosPreviewEnableNativeSamlEngine() bool`

GetKratosPreviewEnableNativeSamlEngine returns the KratosPreviewEnableNativeSamlEngine field if non-nil, zero value otherwise.

### GetKratosPreviewEnableNativeSamlEngineOk

`func (o *NormalizedProjectRevision) GetKratosPreviewEnableNativeSamlEngineOk() (*bool, bool)`

GetKratosPreviewEnableNativeSamlEngineOk returns a tuple with the KratosPreviewEnableNativeSamlEngine field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosPreviewEnableNativeSamlEngine

`func (o *NormalizedProjectRevision) SetKratosPreviewEnableNativeSamlEngine(v bool)`

SetKratosPreviewEnableNativeSamlEngine sets KratosPreviewEnableNativeSamlEngine field to given value.

### HasKratosPreviewEnableNativeSamlEngine

`func (o *NormalizedProjectRevision) HasKratosPreviewEnableNativeSamlEngine() bool`

HasKratosPreviewEnableNativeSamlEngine returns a boolean if a field has been set.

### GetKratosSecretsCipher

`func (o *NormalizedProjectRevision) GetKratosSecretsCipher() []string`

GetKratosSecretsCipher returns the KratosSecretsCipher field if non-nil, zero value otherwise.

### GetKratosSecretsCipherOk

`func (o *NormalizedProjectRevision) GetKratosSecretsCipherOk() (*[]string, bool)`

GetKratosSecretsCipherOk returns a tuple with the KratosSecretsCipher field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSecretsCipher

`func (o *NormalizedProjectRevision) SetKratosSecretsCipher(v []string)`

SetKratosSecretsCipher sets KratosSecretsCipher field to given value.

### HasKratosSecretsCipher

`func (o *NormalizedProjectRevision) HasKratosSecretsCipher() bool`

HasKratosSecretsCipher returns a boolean if a field has been set.

### GetKratosSecretsCookie

`func (o *NormalizedProjectRevision) GetKratosSecretsCookie() []string`

GetKratosSecretsCookie returns the KratosSecretsCookie field if non-nil, zero value otherwise.

### GetKratosSecretsCookieOk

`func (o *NormalizedProjectRevision) GetKratosSecretsCookieOk() (*[]string, bool)`

GetKratosSecretsCookieOk returns a tuple with the KratosSecretsCookie field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSecretsCookie

`func (o *NormalizedProjectRevision) SetKratosSecretsCookie(v []string)`

SetKratosSecretsCookie sets KratosSecretsCookie field to given value.

### HasKratosSecretsCookie

`func (o *NormalizedProjectRevision) HasKratosSecretsCookie() bool`

HasKratosSecretsCookie returns a boolean if a field has been set.

### GetKratosSecretsDefault

`func (o *NormalizedProjectRevision) GetKratosSecretsDefault() []string`

GetKratosSecretsDefault returns the KratosSecretsDefault field if non-nil, zero value otherwise.

### GetKratosSecretsDefaultOk

`func (o *NormalizedProjectRevision) GetKratosSecretsDefaultOk() (*[]string, bool)`

GetKratosSecretsDefaultOk returns a tuple with the KratosSecretsDefault field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSecretsDefault

`func (o *NormalizedProjectRevision) SetKratosSecretsDefault(v []string)`

SetKratosSecretsDefault sets KratosSecretsDefault field to given value.

### HasKratosSecretsDefault

`func (o *NormalizedProjectRevision) HasKratosSecretsDefault() bool`

HasKratosSecretsDefault returns a boolean if a field has been set.

### GetKratosSecretsPagination

`func (o *NormalizedProjectRevision) GetKratosSecretsPagination() []string`

GetKratosSecretsPagination returns the KratosSecretsPagination field if non-nil, zero value otherwise.

### GetKratosSecretsPaginationOk

`func (o *NormalizedProjectRevision) GetKratosSecretsPaginationOk() (*[]string, bool)`

GetKratosSecretsPaginationOk returns a tuple with the KratosSecretsPagination field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSecretsPagination

`func (o *NormalizedProjectRevision) SetKratosSecretsPagination(v []string)`

SetKratosSecretsPagination sets KratosSecretsPagination field to given value.

### HasKratosSecretsPagination

`func (o *NormalizedProjectRevision) HasKratosSecretsPagination() bool`

HasKratosSecretsPagination returns a boolean if a field has been set.

### GetKratosSecurityAccountEnumerationMitigate

`func (o *NormalizedProjectRevision) GetKratosSecurityAccountEnumerationMitigate() bool`

GetKratosSecurityAccountEnumerationMitigate returns the KratosSecurityAccountEnumerationMitigate field if non-nil, zero value otherwise.

### GetKratosSecurityAccountEnumerationMitigateOk

`func (o *NormalizedProjectRevision) GetKratosSecurityAccountEnumerationMitigateOk() (*bool, bool)`

GetKratosSecurityAccountEnumerationMitigateOk returns a tuple with the KratosSecurityAccountEnumerationMitigate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSecurityAccountEnumerationMitigate

`func (o *NormalizedProjectRevision) SetKratosSecurityAccountEnumerationMitigate(v bool)`

SetKratosSecurityAccountEnumerationMitigate sets KratosSecurityAccountEnumerationMitigate field to given value.

### HasKratosSecurityAccountEnumerationMitigate

`func (o *NormalizedProjectRevision) HasKratosSecurityAccountEnumerationMitigate() bool`

HasKratosSecurityAccountEnumerationMitigate returns a boolean if a field has been set.

### GetKratosSecurityRestrictedOrigins

`func (o *NormalizedProjectRevision) GetKratosSecurityRestrictedOrigins() []string`

GetKratosSecurityRestrictedOrigins returns the KratosSecurityRestrictedOrigins field if non-nil, zero value otherwise.

### GetKratosSecurityRestrictedOriginsOk

`func (o *NormalizedProjectRevision) GetKratosSecurityRestrictedOriginsOk() (*[]string, bool)`

GetKratosSecurityRestrictedOriginsOk returns a tuple with the KratosSecurityRestrictedOrigins field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSecurityRestrictedOrigins

`func (o *NormalizedProjectRevision) SetKratosSecurityRestrictedOrigins(v []string)`

SetKratosSecurityRestrictedOrigins sets KratosSecurityRestrictedOrigins field to given value.

### HasKratosSecurityRestrictedOrigins

`func (o *NormalizedProjectRevision) HasKratosSecurityRestrictedOrigins() bool`

HasKratosSecurityRestrictedOrigins returns a boolean if a field has been set.

### GetKratosSelfserviceAllowedReturnUrls

`func (o *NormalizedProjectRevision) GetKratosSelfserviceAllowedReturnUrls() []string`

GetKratosSelfserviceAllowedReturnUrls returns the KratosSelfserviceAllowedReturnUrls field if non-nil, zero value otherwise.

### GetKratosSelfserviceAllowedReturnUrlsOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceAllowedReturnUrlsOk() (*[]string, bool)`

GetKratosSelfserviceAllowedReturnUrlsOk returns a tuple with the KratosSelfserviceAllowedReturnUrls field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceAllowedReturnUrls

`func (o *NormalizedProjectRevision) SetKratosSelfserviceAllowedReturnUrls(v []string)`

SetKratosSelfserviceAllowedReturnUrls sets KratosSelfserviceAllowedReturnUrls field to given value.

### HasKratosSelfserviceAllowedReturnUrls

`func (o *NormalizedProjectRevision) HasKratosSelfserviceAllowedReturnUrls() bool`

HasKratosSelfserviceAllowedReturnUrls returns a boolean if a field has been set.

### GetKratosSelfserviceDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) GetKratosSelfserviceDefaultBrowserReturnUrl() string`

GetKratosSelfserviceDefaultBrowserReturnUrl returns the KratosSelfserviceDefaultBrowserReturnUrl field if non-nil, zero value otherwise.

### GetKratosSelfserviceDefaultBrowserReturnUrlOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceDefaultBrowserReturnUrlOk() (*string, bool)`

GetKratosSelfserviceDefaultBrowserReturnUrlOk returns a tuple with the KratosSelfserviceDefaultBrowserReturnUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) SetKratosSelfserviceDefaultBrowserReturnUrl(v string)`

SetKratosSelfserviceDefaultBrowserReturnUrl sets KratosSelfserviceDefaultBrowserReturnUrl field to given value.

### HasKratosSelfserviceDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) HasKratosSelfserviceDefaultBrowserReturnUrl() bool`

HasKratosSelfserviceDefaultBrowserReturnUrl returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsErrorUiUrl

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsErrorUiUrl() string`

GetKratosSelfserviceFlowsErrorUiUrl returns the KratosSelfserviceFlowsErrorUiUrl field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsErrorUiUrlOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsErrorUiUrlOk() (*string, bool)`

GetKratosSelfserviceFlowsErrorUiUrlOk returns a tuple with the KratosSelfserviceFlowsErrorUiUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsErrorUiUrl

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsErrorUiUrl(v string)`

SetKratosSelfserviceFlowsErrorUiUrl sets KratosSelfserviceFlowsErrorUiUrl field to given value.

### HasKratosSelfserviceFlowsErrorUiUrl

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsErrorUiUrl() bool`

HasKratosSelfserviceFlowsErrorUiUrl returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsLoginAfterCodeDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLoginAfterCodeDefaultBrowserReturnUrl() string`

GetKratosSelfserviceFlowsLoginAfterCodeDefaultBrowserReturnUrl returns the KratosSelfserviceFlowsLoginAfterCodeDefaultBrowserReturnUrl field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsLoginAfterCodeDefaultBrowserReturnUrlOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLoginAfterCodeDefaultBrowserReturnUrlOk() (*string, bool)`

GetKratosSelfserviceFlowsLoginAfterCodeDefaultBrowserReturnUrlOk returns a tuple with the KratosSelfserviceFlowsLoginAfterCodeDefaultBrowserReturnUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsLoginAfterCodeDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsLoginAfterCodeDefaultBrowserReturnUrl(v string)`

SetKratosSelfserviceFlowsLoginAfterCodeDefaultBrowserReturnUrl sets KratosSelfserviceFlowsLoginAfterCodeDefaultBrowserReturnUrl field to given value.

### HasKratosSelfserviceFlowsLoginAfterCodeDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsLoginAfterCodeDefaultBrowserReturnUrl() bool`

HasKratosSelfserviceFlowsLoginAfterCodeDefaultBrowserReturnUrl returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsLoginAfterDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLoginAfterDefaultBrowserReturnUrl() string`

GetKratosSelfserviceFlowsLoginAfterDefaultBrowserReturnUrl returns the KratosSelfserviceFlowsLoginAfterDefaultBrowserReturnUrl field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsLoginAfterDefaultBrowserReturnUrlOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLoginAfterDefaultBrowserReturnUrlOk() (*string, bool)`

GetKratosSelfserviceFlowsLoginAfterDefaultBrowserReturnUrlOk returns a tuple with the KratosSelfserviceFlowsLoginAfterDefaultBrowserReturnUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsLoginAfterDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsLoginAfterDefaultBrowserReturnUrl(v string)`

SetKratosSelfserviceFlowsLoginAfterDefaultBrowserReturnUrl sets KratosSelfserviceFlowsLoginAfterDefaultBrowserReturnUrl field to given value.

### HasKratosSelfserviceFlowsLoginAfterDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsLoginAfterDefaultBrowserReturnUrl() bool`

HasKratosSelfserviceFlowsLoginAfterDefaultBrowserReturnUrl returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsLoginAfterLookupSecretDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLoginAfterLookupSecretDefaultBrowserReturnUrl() string`

GetKratosSelfserviceFlowsLoginAfterLookupSecretDefaultBrowserReturnUrl returns the KratosSelfserviceFlowsLoginAfterLookupSecretDefaultBrowserReturnUrl field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsLoginAfterLookupSecretDefaultBrowserReturnUrlOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLoginAfterLookupSecretDefaultBrowserReturnUrlOk() (*string, bool)`

GetKratosSelfserviceFlowsLoginAfterLookupSecretDefaultBrowserReturnUrlOk returns a tuple with the KratosSelfserviceFlowsLoginAfterLookupSecretDefaultBrowserReturnUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsLoginAfterLookupSecretDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsLoginAfterLookupSecretDefaultBrowserReturnUrl(v string)`

SetKratosSelfserviceFlowsLoginAfterLookupSecretDefaultBrowserReturnUrl sets KratosSelfserviceFlowsLoginAfterLookupSecretDefaultBrowserReturnUrl field to given value.

### HasKratosSelfserviceFlowsLoginAfterLookupSecretDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsLoginAfterLookupSecretDefaultBrowserReturnUrl() bool`

HasKratosSelfserviceFlowsLoginAfterLookupSecretDefaultBrowserReturnUrl returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsLoginAfterOidcDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLoginAfterOidcDefaultBrowserReturnUrl() string`

GetKratosSelfserviceFlowsLoginAfterOidcDefaultBrowserReturnUrl returns the KratosSelfserviceFlowsLoginAfterOidcDefaultBrowserReturnUrl field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsLoginAfterOidcDefaultBrowserReturnUrlOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLoginAfterOidcDefaultBrowserReturnUrlOk() (*string, bool)`

GetKratosSelfserviceFlowsLoginAfterOidcDefaultBrowserReturnUrlOk returns a tuple with the KratosSelfserviceFlowsLoginAfterOidcDefaultBrowserReturnUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsLoginAfterOidcDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsLoginAfterOidcDefaultBrowserReturnUrl(v string)`

SetKratosSelfserviceFlowsLoginAfterOidcDefaultBrowserReturnUrl sets KratosSelfserviceFlowsLoginAfterOidcDefaultBrowserReturnUrl field to given value.

### HasKratosSelfserviceFlowsLoginAfterOidcDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsLoginAfterOidcDefaultBrowserReturnUrl() bool`

HasKratosSelfserviceFlowsLoginAfterOidcDefaultBrowserReturnUrl returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsLoginAfterPasskeyDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLoginAfterPasskeyDefaultBrowserReturnUrl() string`

GetKratosSelfserviceFlowsLoginAfterPasskeyDefaultBrowserReturnUrl returns the KratosSelfserviceFlowsLoginAfterPasskeyDefaultBrowserReturnUrl field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsLoginAfterPasskeyDefaultBrowserReturnUrlOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLoginAfterPasskeyDefaultBrowserReturnUrlOk() (*string, bool)`

GetKratosSelfserviceFlowsLoginAfterPasskeyDefaultBrowserReturnUrlOk returns a tuple with the KratosSelfserviceFlowsLoginAfterPasskeyDefaultBrowserReturnUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsLoginAfterPasskeyDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsLoginAfterPasskeyDefaultBrowserReturnUrl(v string)`

SetKratosSelfserviceFlowsLoginAfterPasskeyDefaultBrowserReturnUrl sets KratosSelfserviceFlowsLoginAfterPasskeyDefaultBrowserReturnUrl field to given value.

### HasKratosSelfserviceFlowsLoginAfterPasskeyDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsLoginAfterPasskeyDefaultBrowserReturnUrl() bool`

HasKratosSelfserviceFlowsLoginAfterPasskeyDefaultBrowserReturnUrl returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsLoginAfterPasswordDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLoginAfterPasswordDefaultBrowserReturnUrl() string`

GetKratosSelfserviceFlowsLoginAfterPasswordDefaultBrowserReturnUrl returns the KratosSelfserviceFlowsLoginAfterPasswordDefaultBrowserReturnUrl field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsLoginAfterPasswordDefaultBrowserReturnUrlOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLoginAfterPasswordDefaultBrowserReturnUrlOk() (*string, bool)`

GetKratosSelfserviceFlowsLoginAfterPasswordDefaultBrowserReturnUrlOk returns a tuple with the KratosSelfserviceFlowsLoginAfterPasswordDefaultBrowserReturnUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsLoginAfterPasswordDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsLoginAfterPasswordDefaultBrowserReturnUrl(v string)`

SetKratosSelfserviceFlowsLoginAfterPasswordDefaultBrowserReturnUrl sets KratosSelfserviceFlowsLoginAfterPasswordDefaultBrowserReturnUrl field to given value.

### HasKratosSelfserviceFlowsLoginAfterPasswordDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsLoginAfterPasswordDefaultBrowserReturnUrl() bool`

HasKratosSelfserviceFlowsLoginAfterPasswordDefaultBrowserReturnUrl returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsLoginAfterTotpDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLoginAfterTotpDefaultBrowserReturnUrl() string`

GetKratosSelfserviceFlowsLoginAfterTotpDefaultBrowserReturnUrl returns the KratosSelfserviceFlowsLoginAfterTotpDefaultBrowserReturnUrl field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsLoginAfterTotpDefaultBrowserReturnUrlOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLoginAfterTotpDefaultBrowserReturnUrlOk() (*string, bool)`

GetKratosSelfserviceFlowsLoginAfterTotpDefaultBrowserReturnUrlOk returns a tuple with the KratosSelfserviceFlowsLoginAfterTotpDefaultBrowserReturnUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsLoginAfterTotpDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsLoginAfterTotpDefaultBrowserReturnUrl(v string)`

SetKratosSelfserviceFlowsLoginAfterTotpDefaultBrowserReturnUrl sets KratosSelfserviceFlowsLoginAfterTotpDefaultBrowserReturnUrl field to given value.

### HasKratosSelfserviceFlowsLoginAfterTotpDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsLoginAfterTotpDefaultBrowserReturnUrl() bool`

HasKratosSelfserviceFlowsLoginAfterTotpDefaultBrowserReturnUrl returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsLoginAfterWebauthnDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLoginAfterWebauthnDefaultBrowserReturnUrl() string`

GetKratosSelfserviceFlowsLoginAfterWebauthnDefaultBrowserReturnUrl returns the KratosSelfserviceFlowsLoginAfterWebauthnDefaultBrowserReturnUrl field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsLoginAfterWebauthnDefaultBrowserReturnUrlOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLoginAfterWebauthnDefaultBrowserReturnUrlOk() (*string, bool)`

GetKratosSelfserviceFlowsLoginAfterWebauthnDefaultBrowserReturnUrlOk returns a tuple with the KratosSelfserviceFlowsLoginAfterWebauthnDefaultBrowserReturnUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsLoginAfterWebauthnDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsLoginAfterWebauthnDefaultBrowserReturnUrl(v string)`

SetKratosSelfserviceFlowsLoginAfterWebauthnDefaultBrowserReturnUrl sets KratosSelfserviceFlowsLoginAfterWebauthnDefaultBrowserReturnUrl field to given value.

### HasKratosSelfserviceFlowsLoginAfterWebauthnDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsLoginAfterWebauthnDefaultBrowserReturnUrl() bool`

HasKratosSelfserviceFlowsLoginAfterWebauthnDefaultBrowserReturnUrl returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsLoginBruteForceProtectionEnabled

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLoginBruteForceProtectionEnabled() bool`

GetKratosSelfserviceFlowsLoginBruteForceProtectionEnabled returns the KratosSelfserviceFlowsLoginBruteForceProtectionEnabled field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsLoginBruteForceProtectionEnabledOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLoginBruteForceProtectionEnabledOk() (*bool, bool)`

GetKratosSelfserviceFlowsLoginBruteForceProtectionEnabledOk returns a tuple with the KratosSelfserviceFlowsLoginBruteForceProtectionEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsLoginBruteForceProtectionEnabled

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsLoginBruteForceProtectionEnabled(v bool)`

SetKratosSelfserviceFlowsLoginBruteForceProtectionEnabled sets KratosSelfserviceFlowsLoginBruteForceProtectionEnabled field to given value.

### HasKratosSelfserviceFlowsLoginBruteForceProtectionEnabled

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsLoginBruteForceProtectionEnabled() bool`

HasKratosSelfserviceFlowsLoginBruteForceProtectionEnabled returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsLoginBruteForceProtectionIdentifierExponentialBackoffInitial

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLoginBruteForceProtectionIdentifierExponentialBackoffInitial() string`

GetKratosSelfserviceFlowsLoginBruteForceProtectionIdentifierExponentialBackoffInitial returns the KratosSelfserviceFlowsLoginBruteForceProtectionIdentifierExponentialBackoffInitial field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsLoginBruteForceProtectionIdentifierExponentialBackoffInitialOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLoginBruteForceProtectionIdentifierExponentialBackoffInitialOk() (*string, bool)`

GetKratosSelfserviceFlowsLoginBruteForceProtectionIdentifierExponentialBackoffInitialOk returns a tuple with the KratosSelfserviceFlowsLoginBruteForceProtectionIdentifierExponentialBackoffInitial field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsLoginBruteForceProtectionIdentifierExponentialBackoffInitial

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsLoginBruteForceProtectionIdentifierExponentialBackoffInitial(v string)`

SetKratosSelfserviceFlowsLoginBruteForceProtectionIdentifierExponentialBackoffInitial sets KratosSelfserviceFlowsLoginBruteForceProtectionIdentifierExponentialBackoffInitial field to given value.

### HasKratosSelfserviceFlowsLoginBruteForceProtectionIdentifierExponentialBackoffInitial

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsLoginBruteForceProtectionIdentifierExponentialBackoffInitial() bool`

HasKratosSelfserviceFlowsLoginBruteForceProtectionIdentifierExponentialBackoffInitial returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsLoginBruteForceProtectionIdentifierExponentialBackoffMax

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLoginBruteForceProtectionIdentifierExponentialBackoffMax() string`

GetKratosSelfserviceFlowsLoginBruteForceProtectionIdentifierExponentialBackoffMax returns the KratosSelfserviceFlowsLoginBruteForceProtectionIdentifierExponentialBackoffMax field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsLoginBruteForceProtectionIdentifierExponentialBackoffMaxOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLoginBruteForceProtectionIdentifierExponentialBackoffMaxOk() (*string, bool)`

GetKratosSelfserviceFlowsLoginBruteForceProtectionIdentifierExponentialBackoffMaxOk returns a tuple with the KratosSelfserviceFlowsLoginBruteForceProtectionIdentifierExponentialBackoffMax field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsLoginBruteForceProtectionIdentifierExponentialBackoffMax

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsLoginBruteForceProtectionIdentifierExponentialBackoffMax(v string)`

SetKratosSelfserviceFlowsLoginBruteForceProtectionIdentifierExponentialBackoffMax sets KratosSelfserviceFlowsLoginBruteForceProtectionIdentifierExponentialBackoffMax field to given value.

### HasKratosSelfserviceFlowsLoginBruteForceProtectionIdentifierExponentialBackoffMax

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsLoginBruteForceProtectionIdentifierExponentialBackoffMax() bool`

HasKratosSelfserviceFlowsLoginBruteForceProtectionIdentifierExponentialBackoffMax returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsLoginBruteForceProtectionIdentifierMaxFailures

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLoginBruteForceProtectionIdentifierMaxFailures() int64`

GetKratosSelfserviceFlowsLoginBruteForceProtectionIdentifierMaxFailures returns the KratosSelfserviceFlowsLoginBruteForceProtectionIdentifierMaxFailures field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsLoginBruteForceProtectionIdentifierMaxFailuresOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLoginBruteForceProtectionIdentifierMaxFailuresOk() (*int64, bool)`

GetKratosSelfserviceFlowsLoginBruteForceProtectionIdentifierMaxFailuresOk returns a tuple with the KratosSelfserviceFlowsLoginBruteForceProtectionIdentifierMaxFailures field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsLoginBruteForceProtectionIdentifierMaxFailures

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsLoginBruteForceProtectionIdentifierMaxFailures(v int64)`

SetKratosSelfserviceFlowsLoginBruteForceProtectionIdentifierMaxFailures sets KratosSelfserviceFlowsLoginBruteForceProtectionIdentifierMaxFailures field to given value.

### HasKratosSelfserviceFlowsLoginBruteForceProtectionIdentifierMaxFailures

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsLoginBruteForceProtectionIdentifierMaxFailures() bool`

HasKratosSelfserviceFlowsLoginBruteForceProtectionIdentifierMaxFailures returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsLoginBruteForceProtectionIdentifierWindow

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLoginBruteForceProtectionIdentifierWindow() string`

GetKratosSelfserviceFlowsLoginBruteForceProtectionIdentifierWindow returns the KratosSelfserviceFlowsLoginBruteForceProtectionIdentifierWindow field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsLoginBruteForceProtectionIdentifierWindowOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLoginBruteForceProtectionIdentifierWindowOk() (*string, bool)`

GetKratosSelfserviceFlowsLoginBruteForceProtectionIdentifierWindowOk returns a tuple with the KratosSelfserviceFlowsLoginBruteForceProtectionIdentifierWindow field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsLoginBruteForceProtectionIdentifierWindow

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsLoginBruteForceProtectionIdentifierWindow(v string)`

SetKratosSelfserviceFlowsLoginBruteForceProtectionIdentifierWindow sets KratosSelfserviceFlowsLoginBruteForceProtectionIdentifierWindow field to given value.

### HasKratosSelfserviceFlowsLoginBruteForceProtectionIdentifierWindow

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsLoginBruteForceProtectionIdentifierWindow() bool`

HasKratosSelfserviceFlowsLoginBruteForceProtectionIdentifierWindow returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsLoginBruteForceProtectionIpExponentialBackoffInitial

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLoginBruteForceProtectionIpExponentialBackoffInitial() string`

GetKratosSelfserviceFlowsLoginBruteForceProtectionIpExponentialBackoffInitial returns the KratosSelfserviceFlowsLoginBruteForceProtectionIpExponentialBackoffInitial field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsLoginBruteForceProtectionIpExponentialBackoffInitialOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLoginBruteForceProtectionIpExponentialBackoffInitialOk() (*string, bool)`

GetKratosSelfserviceFlowsLoginBruteForceProtectionIpExponentialBackoffInitialOk returns a tuple with the KratosSelfserviceFlowsLoginBruteForceProtectionIpExponentialBackoffInitial field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsLoginBruteForceProtectionIpExponentialBackoffInitial

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsLoginBruteForceProtectionIpExponentialBackoffInitial(v string)`

SetKratosSelfserviceFlowsLoginBruteForceProtectionIpExponentialBackoffInitial sets KratosSelfserviceFlowsLoginBruteForceProtectionIpExponentialBackoffInitial field to given value.

### HasKratosSelfserviceFlowsLoginBruteForceProtectionIpExponentialBackoffInitial

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsLoginBruteForceProtectionIpExponentialBackoffInitial() bool`

HasKratosSelfserviceFlowsLoginBruteForceProtectionIpExponentialBackoffInitial returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsLoginBruteForceProtectionIpExponentialBackoffMax

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLoginBruteForceProtectionIpExponentialBackoffMax() string`

GetKratosSelfserviceFlowsLoginBruteForceProtectionIpExponentialBackoffMax returns the KratosSelfserviceFlowsLoginBruteForceProtectionIpExponentialBackoffMax field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsLoginBruteForceProtectionIpExponentialBackoffMaxOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLoginBruteForceProtectionIpExponentialBackoffMaxOk() (*string, bool)`

GetKratosSelfserviceFlowsLoginBruteForceProtectionIpExponentialBackoffMaxOk returns a tuple with the KratosSelfserviceFlowsLoginBruteForceProtectionIpExponentialBackoffMax field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsLoginBruteForceProtectionIpExponentialBackoffMax

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsLoginBruteForceProtectionIpExponentialBackoffMax(v string)`

SetKratosSelfserviceFlowsLoginBruteForceProtectionIpExponentialBackoffMax sets KratosSelfserviceFlowsLoginBruteForceProtectionIpExponentialBackoffMax field to given value.

### HasKratosSelfserviceFlowsLoginBruteForceProtectionIpExponentialBackoffMax

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsLoginBruteForceProtectionIpExponentialBackoffMax() bool`

HasKratosSelfserviceFlowsLoginBruteForceProtectionIpExponentialBackoffMax returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsLoginBruteForceProtectionIpMaxFailures

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLoginBruteForceProtectionIpMaxFailures() int64`

GetKratosSelfserviceFlowsLoginBruteForceProtectionIpMaxFailures returns the KratosSelfserviceFlowsLoginBruteForceProtectionIpMaxFailures field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsLoginBruteForceProtectionIpMaxFailuresOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLoginBruteForceProtectionIpMaxFailuresOk() (*int64, bool)`

GetKratosSelfserviceFlowsLoginBruteForceProtectionIpMaxFailuresOk returns a tuple with the KratosSelfserviceFlowsLoginBruteForceProtectionIpMaxFailures field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsLoginBruteForceProtectionIpMaxFailures

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsLoginBruteForceProtectionIpMaxFailures(v int64)`

SetKratosSelfserviceFlowsLoginBruteForceProtectionIpMaxFailures sets KratosSelfserviceFlowsLoginBruteForceProtectionIpMaxFailures field to given value.

### HasKratosSelfserviceFlowsLoginBruteForceProtectionIpMaxFailures

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsLoginBruteForceProtectionIpMaxFailures() bool`

HasKratosSelfserviceFlowsLoginBruteForceProtectionIpMaxFailures returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsLoginBruteForceProtectionIpWindow

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLoginBruteForceProtectionIpWindow() string`

GetKratosSelfserviceFlowsLoginBruteForceProtectionIpWindow returns the KratosSelfserviceFlowsLoginBruteForceProtectionIpWindow field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsLoginBruteForceProtectionIpWindowOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLoginBruteForceProtectionIpWindowOk() (*string, bool)`

GetKratosSelfserviceFlowsLoginBruteForceProtectionIpWindowOk returns a tuple with the KratosSelfserviceFlowsLoginBruteForceProtectionIpWindow field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsLoginBruteForceProtectionIpWindow

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsLoginBruteForceProtectionIpWindow(v string)`

SetKratosSelfserviceFlowsLoginBruteForceProtectionIpWindow sets KratosSelfserviceFlowsLoginBruteForceProtectionIpWindow field to given value.

### HasKratosSelfserviceFlowsLoginBruteForceProtectionIpWindow

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsLoginBruteForceProtectionIpWindow() bool`

HasKratosSelfserviceFlowsLoginBruteForceProtectionIpWindow returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorExponentialBackoffInitial

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorExponentialBackoffInitial() string`

GetKratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorExponentialBackoffInitial returns the KratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorExponentialBackoffInitial field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorExponentialBackoffInitialOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorExponentialBackoffInitialOk() (*string, bool)`

GetKratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorExponentialBackoffInitialOk returns a tuple with the KratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorExponentialBackoffInitial field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorExponentialBackoffInitial

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorExponentialBackoffInitial(v string)`

SetKratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorExponentialBackoffInitial sets KratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorExponentialBackoffInitial field to given value.

### HasKratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorExponentialBackoffInitial

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorExponentialBackoffInitial() bool`

HasKratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorExponentialBackoffInitial returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorExponentialBackoffMax

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorExponentialBackoffMax() string`

GetKratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorExponentialBackoffMax returns the KratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorExponentialBackoffMax field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorExponentialBackoffMaxOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorExponentialBackoffMaxOk() (*string, bool)`

GetKratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorExponentialBackoffMaxOk returns a tuple with the KratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorExponentialBackoffMax field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorExponentialBackoffMax

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorExponentialBackoffMax(v string)`

SetKratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorExponentialBackoffMax sets KratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorExponentialBackoffMax field to given value.

### HasKratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorExponentialBackoffMax

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorExponentialBackoffMax() bool`

HasKratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorExponentialBackoffMax returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorMaxFailures

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorMaxFailures() int64`

GetKratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorMaxFailures returns the KratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorMaxFailures field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorMaxFailuresOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorMaxFailuresOk() (*int64, bool)`

GetKratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorMaxFailuresOk returns a tuple with the KratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorMaxFailures field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorMaxFailures

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorMaxFailures(v int64)`

SetKratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorMaxFailures sets KratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorMaxFailures field to given value.

### HasKratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorMaxFailures

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorMaxFailures() bool`

HasKratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorMaxFailures returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorWindow

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorWindow() string`

GetKratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorWindow returns the KratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorWindow field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorWindowOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorWindowOk() (*string, bool)`

GetKratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorWindowOk returns a tuple with the KratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorWindow field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorWindow

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorWindow(v string)`

SetKratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorWindow sets KratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorWindow field to given value.

### HasKratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorWindow

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorWindow() bool`

HasKratosSelfserviceFlowsLoginBruteForceProtectionSecondFactorWindow returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsLoginLifespan

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLoginLifespan() string`

GetKratosSelfserviceFlowsLoginLifespan returns the KratosSelfserviceFlowsLoginLifespan field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsLoginLifespanOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLoginLifespanOk() (*string, bool)`

GetKratosSelfserviceFlowsLoginLifespanOk returns a tuple with the KratosSelfserviceFlowsLoginLifespan field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsLoginLifespan

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsLoginLifespan(v string)`

SetKratosSelfserviceFlowsLoginLifespan sets KratosSelfserviceFlowsLoginLifespan field to given value.

### HasKratosSelfserviceFlowsLoginLifespan

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsLoginLifespan() bool`

HasKratosSelfserviceFlowsLoginLifespan returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsLoginStyle

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLoginStyle() string`

GetKratosSelfserviceFlowsLoginStyle returns the KratosSelfserviceFlowsLoginStyle field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsLoginStyleOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLoginStyleOk() (*string, bool)`

GetKratosSelfserviceFlowsLoginStyleOk returns a tuple with the KratosSelfserviceFlowsLoginStyle field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsLoginStyle

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsLoginStyle(v string)`

SetKratosSelfserviceFlowsLoginStyle sets KratosSelfserviceFlowsLoginStyle field to given value.

### HasKratosSelfserviceFlowsLoginStyle

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsLoginStyle() bool`

HasKratosSelfserviceFlowsLoginStyle returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsLoginUiUrl

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLoginUiUrl() string`

GetKratosSelfserviceFlowsLoginUiUrl returns the KratosSelfserviceFlowsLoginUiUrl field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsLoginUiUrlOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLoginUiUrlOk() (*string, bool)`

GetKratosSelfserviceFlowsLoginUiUrlOk returns a tuple with the KratosSelfserviceFlowsLoginUiUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsLoginUiUrl

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsLoginUiUrl(v string)`

SetKratosSelfserviceFlowsLoginUiUrl sets KratosSelfserviceFlowsLoginUiUrl field to given value.

### HasKratosSelfserviceFlowsLoginUiUrl

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsLoginUiUrl() bool`

HasKratosSelfserviceFlowsLoginUiUrl returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsLogoutAfterDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLogoutAfterDefaultBrowserReturnUrl() string`

GetKratosSelfserviceFlowsLogoutAfterDefaultBrowserReturnUrl returns the KratosSelfserviceFlowsLogoutAfterDefaultBrowserReturnUrl field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsLogoutAfterDefaultBrowserReturnUrlOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsLogoutAfterDefaultBrowserReturnUrlOk() (*string, bool)`

GetKratosSelfserviceFlowsLogoutAfterDefaultBrowserReturnUrlOk returns a tuple with the KratosSelfserviceFlowsLogoutAfterDefaultBrowserReturnUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsLogoutAfterDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsLogoutAfterDefaultBrowserReturnUrl(v string)`

SetKratosSelfserviceFlowsLogoutAfterDefaultBrowserReturnUrl sets KratosSelfserviceFlowsLogoutAfterDefaultBrowserReturnUrl field to given value.

### HasKratosSelfserviceFlowsLogoutAfterDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsLogoutAfterDefaultBrowserReturnUrl() bool`

HasKratosSelfserviceFlowsLogoutAfterDefaultBrowserReturnUrl returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsRecoveryAfterDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsRecoveryAfterDefaultBrowserReturnUrl() string`

GetKratosSelfserviceFlowsRecoveryAfterDefaultBrowserReturnUrl returns the KratosSelfserviceFlowsRecoveryAfterDefaultBrowserReturnUrl field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsRecoveryAfterDefaultBrowserReturnUrlOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsRecoveryAfterDefaultBrowserReturnUrlOk() (*string, bool)`

GetKratosSelfserviceFlowsRecoveryAfterDefaultBrowserReturnUrlOk returns a tuple with the KratosSelfserviceFlowsRecoveryAfterDefaultBrowserReturnUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsRecoveryAfterDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsRecoveryAfterDefaultBrowserReturnUrl(v string)`

SetKratosSelfserviceFlowsRecoveryAfterDefaultBrowserReturnUrl sets KratosSelfserviceFlowsRecoveryAfterDefaultBrowserReturnUrl field to given value.

### HasKratosSelfserviceFlowsRecoveryAfterDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsRecoveryAfterDefaultBrowserReturnUrl() bool`

HasKratosSelfserviceFlowsRecoveryAfterDefaultBrowserReturnUrl returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsRecoveryEnabled

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsRecoveryEnabled() bool`

GetKratosSelfserviceFlowsRecoveryEnabled returns the KratosSelfserviceFlowsRecoveryEnabled field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsRecoveryEnabledOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsRecoveryEnabledOk() (*bool, bool)`

GetKratosSelfserviceFlowsRecoveryEnabledOk returns a tuple with the KratosSelfserviceFlowsRecoveryEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsRecoveryEnabled

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsRecoveryEnabled(v bool)`

SetKratosSelfserviceFlowsRecoveryEnabled sets KratosSelfserviceFlowsRecoveryEnabled field to given value.

### HasKratosSelfserviceFlowsRecoveryEnabled

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsRecoveryEnabled() bool`

HasKratosSelfserviceFlowsRecoveryEnabled returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsRecoveryLifespan

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsRecoveryLifespan() string`

GetKratosSelfserviceFlowsRecoveryLifespan returns the KratosSelfserviceFlowsRecoveryLifespan field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsRecoveryLifespanOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsRecoveryLifespanOk() (*string, bool)`

GetKratosSelfserviceFlowsRecoveryLifespanOk returns a tuple with the KratosSelfserviceFlowsRecoveryLifespan field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsRecoveryLifespan

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsRecoveryLifespan(v string)`

SetKratosSelfserviceFlowsRecoveryLifespan sets KratosSelfserviceFlowsRecoveryLifespan field to given value.

### HasKratosSelfserviceFlowsRecoveryLifespan

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsRecoveryLifespan() bool`

HasKratosSelfserviceFlowsRecoveryLifespan returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsRecoveryNotifyUnknownRecipients

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsRecoveryNotifyUnknownRecipients() bool`

GetKratosSelfserviceFlowsRecoveryNotifyUnknownRecipients returns the KratosSelfserviceFlowsRecoveryNotifyUnknownRecipients field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsRecoveryNotifyUnknownRecipientsOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsRecoveryNotifyUnknownRecipientsOk() (*bool, bool)`

GetKratosSelfserviceFlowsRecoveryNotifyUnknownRecipientsOk returns a tuple with the KratosSelfserviceFlowsRecoveryNotifyUnknownRecipients field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsRecoveryNotifyUnknownRecipients

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsRecoveryNotifyUnknownRecipients(v bool)`

SetKratosSelfserviceFlowsRecoveryNotifyUnknownRecipients sets KratosSelfserviceFlowsRecoveryNotifyUnknownRecipients field to given value.

### HasKratosSelfserviceFlowsRecoveryNotifyUnknownRecipients

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsRecoveryNotifyUnknownRecipients() bool`

HasKratosSelfserviceFlowsRecoveryNotifyUnknownRecipients returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsRecoveryUiUrl

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsRecoveryUiUrl() string`

GetKratosSelfserviceFlowsRecoveryUiUrl returns the KratosSelfserviceFlowsRecoveryUiUrl field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsRecoveryUiUrlOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsRecoveryUiUrlOk() (*string, bool)`

GetKratosSelfserviceFlowsRecoveryUiUrlOk returns a tuple with the KratosSelfserviceFlowsRecoveryUiUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsRecoveryUiUrl

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsRecoveryUiUrl(v string)`

SetKratosSelfserviceFlowsRecoveryUiUrl sets KratosSelfserviceFlowsRecoveryUiUrl field to given value.

### HasKratosSelfserviceFlowsRecoveryUiUrl

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsRecoveryUiUrl() bool`

HasKratosSelfserviceFlowsRecoveryUiUrl returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsRecoveryUse

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsRecoveryUse() string`

GetKratosSelfserviceFlowsRecoveryUse returns the KratosSelfserviceFlowsRecoveryUse field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsRecoveryUseOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsRecoveryUseOk() (*string, bool)`

GetKratosSelfserviceFlowsRecoveryUseOk returns a tuple with the KratosSelfserviceFlowsRecoveryUse field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsRecoveryUse

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsRecoveryUse(v string)`

SetKratosSelfserviceFlowsRecoveryUse sets KratosSelfserviceFlowsRecoveryUse field to given value.

### HasKratosSelfserviceFlowsRecoveryUse

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsRecoveryUse() bool`

HasKratosSelfserviceFlowsRecoveryUse returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsRegistrationAfterCodeDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsRegistrationAfterCodeDefaultBrowserReturnUrl() string`

GetKratosSelfserviceFlowsRegistrationAfterCodeDefaultBrowserReturnUrl returns the KratosSelfserviceFlowsRegistrationAfterCodeDefaultBrowserReturnUrl field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsRegistrationAfterCodeDefaultBrowserReturnUrlOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsRegistrationAfterCodeDefaultBrowserReturnUrlOk() (*string, bool)`

GetKratosSelfserviceFlowsRegistrationAfterCodeDefaultBrowserReturnUrlOk returns a tuple with the KratosSelfserviceFlowsRegistrationAfterCodeDefaultBrowserReturnUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsRegistrationAfterCodeDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsRegistrationAfterCodeDefaultBrowserReturnUrl(v string)`

SetKratosSelfserviceFlowsRegistrationAfterCodeDefaultBrowserReturnUrl sets KratosSelfserviceFlowsRegistrationAfterCodeDefaultBrowserReturnUrl field to given value.

### HasKratosSelfserviceFlowsRegistrationAfterCodeDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsRegistrationAfterCodeDefaultBrowserReturnUrl() bool`

HasKratosSelfserviceFlowsRegistrationAfterCodeDefaultBrowserReturnUrl returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsRegistrationAfterDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsRegistrationAfterDefaultBrowserReturnUrl() string`

GetKratosSelfserviceFlowsRegistrationAfterDefaultBrowserReturnUrl returns the KratosSelfserviceFlowsRegistrationAfterDefaultBrowserReturnUrl field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsRegistrationAfterDefaultBrowserReturnUrlOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsRegistrationAfterDefaultBrowserReturnUrlOk() (*string, bool)`

GetKratosSelfserviceFlowsRegistrationAfterDefaultBrowserReturnUrlOk returns a tuple with the KratosSelfserviceFlowsRegistrationAfterDefaultBrowserReturnUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsRegistrationAfterDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsRegistrationAfterDefaultBrowserReturnUrl(v string)`

SetKratosSelfserviceFlowsRegistrationAfterDefaultBrowserReturnUrl sets KratosSelfserviceFlowsRegistrationAfterDefaultBrowserReturnUrl field to given value.

### HasKratosSelfserviceFlowsRegistrationAfterDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsRegistrationAfterDefaultBrowserReturnUrl() bool`

HasKratosSelfserviceFlowsRegistrationAfterDefaultBrowserReturnUrl returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsRegistrationAfterOidcDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsRegistrationAfterOidcDefaultBrowserReturnUrl() string`

GetKratosSelfserviceFlowsRegistrationAfterOidcDefaultBrowserReturnUrl returns the KratosSelfserviceFlowsRegistrationAfterOidcDefaultBrowserReturnUrl field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsRegistrationAfterOidcDefaultBrowserReturnUrlOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsRegistrationAfterOidcDefaultBrowserReturnUrlOk() (*string, bool)`

GetKratosSelfserviceFlowsRegistrationAfterOidcDefaultBrowserReturnUrlOk returns a tuple with the KratosSelfserviceFlowsRegistrationAfterOidcDefaultBrowserReturnUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsRegistrationAfterOidcDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsRegistrationAfterOidcDefaultBrowserReturnUrl(v string)`

SetKratosSelfserviceFlowsRegistrationAfterOidcDefaultBrowserReturnUrl sets KratosSelfserviceFlowsRegistrationAfterOidcDefaultBrowserReturnUrl field to given value.

### HasKratosSelfserviceFlowsRegistrationAfterOidcDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsRegistrationAfterOidcDefaultBrowserReturnUrl() bool`

HasKratosSelfserviceFlowsRegistrationAfterOidcDefaultBrowserReturnUrl returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsRegistrationAfterPasskeyDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsRegistrationAfterPasskeyDefaultBrowserReturnUrl() string`

GetKratosSelfserviceFlowsRegistrationAfterPasskeyDefaultBrowserReturnUrl returns the KratosSelfserviceFlowsRegistrationAfterPasskeyDefaultBrowserReturnUrl field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsRegistrationAfterPasskeyDefaultBrowserReturnUrlOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsRegistrationAfterPasskeyDefaultBrowserReturnUrlOk() (*string, bool)`

GetKratosSelfserviceFlowsRegistrationAfterPasskeyDefaultBrowserReturnUrlOk returns a tuple with the KratosSelfserviceFlowsRegistrationAfterPasskeyDefaultBrowserReturnUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsRegistrationAfterPasskeyDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsRegistrationAfterPasskeyDefaultBrowserReturnUrl(v string)`

SetKratosSelfserviceFlowsRegistrationAfterPasskeyDefaultBrowserReturnUrl sets KratosSelfserviceFlowsRegistrationAfterPasskeyDefaultBrowserReturnUrl field to given value.

### HasKratosSelfserviceFlowsRegistrationAfterPasskeyDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsRegistrationAfterPasskeyDefaultBrowserReturnUrl() bool`

HasKratosSelfserviceFlowsRegistrationAfterPasskeyDefaultBrowserReturnUrl returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsRegistrationAfterPasswordDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsRegistrationAfterPasswordDefaultBrowserReturnUrl() string`

GetKratosSelfserviceFlowsRegistrationAfterPasswordDefaultBrowserReturnUrl returns the KratosSelfserviceFlowsRegistrationAfterPasswordDefaultBrowserReturnUrl field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsRegistrationAfterPasswordDefaultBrowserReturnUrlOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsRegistrationAfterPasswordDefaultBrowserReturnUrlOk() (*string, bool)`

GetKratosSelfserviceFlowsRegistrationAfterPasswordDefaultBrowserReturnUrlOk returns a tuple with the KratosSelfserviceFlowsRegistrationAfterPasswordDefaultBrowserReturnUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsRegistrationAfterPasswordDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsRegistrationAfterPasswordDefaultBrowserReturnUrl(v string)`

SetKratosSelfserviceFlowsRegistrationAfterPasswordDefaultBrowserReturnUrl sets KratosSelfserviceFlowsRegistrationAfterPasswordDefaultBrowserReturnUrl field to given value.

### HasKratosSelfserviceFlowsRegistrationAfterPasswordDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsRegistrationAfterPasswordDefaultBrowserReturnUrl() bool`

HasKratosSelfserviceFlowsRegistrationAfterPasswordDefaultBrowserReturnUrl returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsRegistrationAfterWebauthnDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsRegistrationAfterWebauthnDefaultBrowserReturnUrl() string`

GetKratosSelfserviceFlowsRegistrationAfterWebauthnDefaultBrowserReturnUrl returns the KratosSelfserviceFlowsRegistrationAfterWebauthnDefaultBrowserReturnUrl field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsRegistrationAfterWebauthnDefaultBrowserReturnUrlOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsRegistrationAfterWebauthnDefaultBrowserReturnUrlOk() (*string, bool)`

GetKratosSelfserviceFlowsRegistrationAfterWebauthnDefaultBrowserReturnUrlOk returns a tuple with the KratosSelfserviceFlowsRegistrationAfterWebauthnDefaultBrowserReturnUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsRegistrationAfterWebauthnDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsRegistrationAfterWebauthnDefaultBrowserReturnUrl(v string)`

SetKratosSelfserviceFlowsRegistrationAfterWebauthnDefaultBrowserReturnUrl sets KratosSelfserviceFlowsRegistrationAfterWebauthnDefaultBrowserReturnUrl field to given value.

### HasKratosSelfserviceFlowsRegistrationAfterWebauthnDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsRegistrationAfterWebauthnDefaultBrowserReturnUrl() bool`

HasKratosSelfserviceFlowsRegistrationAfterWebauthnDefaultBrowserReturnUrl returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsRegistrationEnableLegacyOneStep

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsRegistrationEnableLegacyOneStep() bool`

GetKratosSelfserviceFlowsRegistrationEnableLegacyOneStep returns the KratosSelfserviceFlowsRegistrationEnableLegacyOneStep field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsRegistrationEnableLegacyOneStepOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsRegistrationEnableLegacyOneStepOk() (*bool, bool)`

GetKratosSelfserviceFlowsRegistrationEnableLegacyOneStepOk returns a tuple with the KratosSelfserviceFlowsRegistrationEnableLegacyOneStep field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsRegistrationEnableLegacyOneStep

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsRegistrationEnableLegacyOneStep(v bool)`

SetKratosSelfserviceFlowsRegistrationEnableLegacyOneStep sets KratosSelfserviceFlowsRegistrationEnableLegacyOneStep field to given value.

### HasKratosSelfserviceFlowsRegistrationEnableLegacyOneStep

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsRegistrationEnableLegacyOneStep() bool`

HasKratosSelfserviceFlowsRegistrationEnableLegacyOneStep returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsRegistrationEnabled

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsRegistrationEnabled() bool`

GetKratosSelfserviceFlowsRegistrationEnabled returns the KratosSelfserviceFlowsRegistrationEnabled field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsRegistrationEnabledOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsRegistrationEnabledOk() (*bool, bool)`

GetKratosSelfserviceFlowsRegistrationEnabledOk returns a tuple with the KratosSelfserviceFlowsRegistrationEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsRegistrationEnabled

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsRegistrationEnabled(v bool)`

SetKratosSelfserviceFlowsRegistrationEnabled sets KratosSelfserviceFlowsRegistrationEnabled field to given value.

### HasKratosSelfserviceFlowsRegistrationEnabled

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsRegistrationEnabled() bool`

HasKratosSelfserviceFlowsRegistrationEnabled returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsRegistrationLifespan

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsRegistrationLifespan() string`

GetKratosSelfserviceFlowsRegistrationLifespan returns the KratosSelfserviceFlowsRegistrationLifespan field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsRegistrationLifespanOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsRegistrationLifespanOk() (*string, bool)`

GetKratosSelfserviceFlowsRegistrationLifespanOk returns a tuple with the KratosSelfserviceFlowsRegistrationLifespan field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsRegistrationLifespan

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsRegistrationLifespan(v string)`

SetKratosSelfserviceFlowsRegistrationLifespan sets KratosSelfserviceFlowsRegistrationLifespan field to given value.

### HasKratosSelfserviceFlowsRegistrationLifespan

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsRegistrationLifespan() bool`

HasKratosSelfserviceFlowsRegistrationLifespan returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsRegistrationLoginHints

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsRegistrationLoginHints() bool`

GetKratosSelfserviceFlowsRegistrationLoginHints returns the KratosSelfserviceFlowsRegistrationLoginHints field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsRegistrationLoginHintsOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsRegistrationLoginHintsOk() (*bool, bool)`

GetKratosSelfserviceFlowsRegistrationLoginHintsOk returns a tuple with the KratosSelfserviceFlowsRegistrationLoginHints field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsRegistrationLoginHints

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsRegistrationLoginHints(v bool)`

SetKratosSelfserviceFlowsRegistrationLoginHints sets KratosSelfserviceFlowsRegistrationLoginHints field to given value.

### HasKratosSelfserviceFlowsRegistrationLoginHints

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsRegistrationLoginHints() bool`

HasKratosSelfserviceFlowsRegistrationLoginHints returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsRegistrationUiUrl

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsRegistrationUiUrl() string`

GetKratosSelfserviceFlowsRegistrationUiUrl returns the KratosSelfserviceFlowsRegistrationUiUrl field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsRegistrationUiUrlOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsRegistrationUiUrlOk() (*string, bool)`

GetKratosSelfserviceFlowsRegistrationUiUrlOk returns a tuple with the KratosSelfserviceFlowsRegistrationUiUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsRegistrationUiUrl

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsRegistrationUiUrl(v string)`

SetKratosSelfserviceFlowsRegistrationUiUrl sets KratosSelfserviceFlowsRegistrationUiUrl field to given value.

### HasKratosSelfserviceFlowsRegistrationUiUrl

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsRegistrationUiUrl() bool`

HasKratosSelfserviceFlowsRegistrationUiUrl returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsSettingsAfterDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsSettingsAfterDefaultBrowserReturnUrl() string`

GetKratosSelfserviceFlowsSettingsAfterDefaultBrowserReturnUrl returns the KratosSelfserviceFlowsSettingsAfterDefaultBrowserReturnUrl field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsSettingsAfterDefaultBrowserReturnUrlOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsSettingsAfterDefaultBrowserReturnUrlOk() (*string, bool)`

GetKratosSelfserviceFlowsSettingsAfterDefaultBrowserReturnUrlOk returns a tuple with the KratosSelfserviceFlowsSettingsAfterDefaultBrowserReturnUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsSettingsAfterDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsSettingsAfterDefaultBrowserReturnUrl(v string)`

SetKratosSelfserviceFlowsSettingsAfterDefaultBrowserReturnUrl sets KratosSelfserviceFlowsSettingsAfterDefaultBrowserReturnUrl field to given value.

### HasKratosSelfserviceFlowsSettingsAfterDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsSettingsAfterDefaultBrowserReturnUrl() bool`

HasKratosSelfserviceFlowsSettingsAfterDefaultBrowserReturnUrl returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsSettingsAfterLookupSecretDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsSettingsAfterLookupSecretDefaultBrowserReturnUrl() string`

GetKratosSelfserviceFlowsSettingsAfterLookupSecretDefaultBrowserReturnUrl returns the KratosSelfserviceFlowsSettingsAfterLookupSecretDefaultBrowserReturnUrl field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsSettingsAfterLookupSecretDefaultBrowserReturnUrlOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsSettingsAfterLookupSecretDefaultBrowserReturnUrlOk() (*string, bool)`

GetKratosSelfserviceFlowsSettingsAfterLookupSecretDefaultBrowserReturnUrlOk returns a tuple with the KratosSelfserviceFlowsSettingsAfterLookupSecretDefaultBrowserReturnUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsSettingsAfterLookupSecretDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsSettingsAfterLookupSecretDefaultBrowserReturnUrl(v string)`

SetKratosSelfserviceFlowsSettingsAfterLookupSecretDefaultBrowserReturnUrl sets KratosSelfserviceFlowsSettingsAfterLookupSecretDefaultBrowserReturnUrl field to given value.

### HasKratosSelfserviceFlowsSettingsAfterLookupSecretDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsSettingsAfterLookupSecretDefaultBrowserReturnUrl() bool`

HasKratosSelfserviceFlowsSettingsAfterLookupSecretDefaultBrowserReturnUrl returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsSettingsAfterOidcDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsSettingsAfterOidcDefaultBrowserReturnUrl() string`

GetKratosSelfserviceFlowsSettingsAfterOidcDefaultBrowserReturnUrl returns the KratosSelfserviceFlowsSettingsAfterOidcDefaultBrowserReturnUrl field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsSettingsAfterOidcDefaultBrowserReturnUrlOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsSettingsAfterOidcDefaultBrowserReturnUrlOk() (*string, bool)`

GetKratosSelfserviceFlowsSettingsAfterOidcDefaultBrowserReturnUrlOk returns a tuple with the KratosSelfserviceFlowsSettingsAfterOidcDefaultBrowserReturnUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsSettingsAfterOidcDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsSettingsAfterOidcDefaultBrowserReturnUrl(v string)`

SetKratosSelfserviceFlowsSettingsAfterOidcDefaultBrowserReturnUrl sets KratosSelfserviceFlowsSettingsAfterOidcDefaultBrowserReturnUrl field to given value.

### HasKratosSelfserviceFlowsSettingsAfterOidcDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsSettingsAfterOidcDefaultBrowserReturnUrl() bool`

HasKratosSelfserviceFlowsSettingsAfterOidcDefaultBrowserReturnUrl returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsSettingsAfterPasskeyDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsSettingsAfterPasskeyDefaultBrowserReturnUrl() string`

GetKratosSelfserviceFlowsSettingsAfterPasskeyDefaultBrowserReturnUrl returns the KratosSelfserviceFlowsSettingsAfterPasskeyDefaultBrowserReturnUrl field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsSettingsAfterPasskeyDefaultBrowserReturnUrlOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsSettingsAfterPasskeyDefaultBrowserReturnUrlOk() (*string, bool)`

GetKratosSelfserviceFlowsSettingsAfterPasskeyDefaultBrowserReturnUrlOk returns a tuple with the KratosSelfserviceFlowsSettingsAfterPasskeyDefaultBrowserReturnUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsSettingsAfterPasskeyDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsSettingsAfterPasskeyDefaultBrowserReturnUrl(v string)`

SetKratosSelfserviceFlowsSettingsAfterPasskeyDefaultBrowserReturnUrl sets KratosSelfserviceFlowsSettingsAfterPasskeyDefaultBrowserReturnUrl field to given value.

### HasKratosSelfserviceFlowsSettingsAfterPasskeyDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsSettingsAfterPasskeyDefaultBrowserReturnUrl() bool`

HasKratosSelfserviceFlowsSettingsAfterPasskeyDefaultBrowserReturnUrl returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsSettingsAfterPasswordDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsSettingsAfterPasswordDefaultBrowserReturnUrl() string`

GetKratosSelfserviceFlowsSettingsAfterPasswordDefaultBrowserReturnUrl returns the KratosSelfserviceFlowsSettingsAfterPasswordDefaultBrowserReturnUrl field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsSettingsAfterPasswordDefaultBrowserReturnUrlOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsSettingsAfterPasswordDefaultBrowserReturnUrlOk() (*string, bool)`

GetKratosSelfserviceFlowsSettingsAfterPasswordDefaultBrowserReturnUrlOk returns a tuple with the KratosSelfserviceFlowsSettingsAfterPasswordDefaultBrowserReturnUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsSettingsAfterPasswordDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsSettingsAfterPasswordDefaultBrowserReturnUrl(v string)`

SetKratosSelfserviceFlowsSettingsAfterPasswordDefaultBrowserReturnUrl sets KratosSelfserviceFlowsSettingsAfterPasswordDefaultBrowserReturnUrl field to given value.

### HasKratosSelfserviceFlowsSettingsAfterPasswordDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsSettingsAfterPasswordDefaultBrowserReturnUrl() bool`

HasKratosSelfserviceFlowsSettingsAfterPasswordDefaultBrowserReturnUrl returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsSettingsAfterProfileDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsSettingsAfterProfileDefaultBrowserReturnUrl() string`

GetKratosSelfserviceFlowsSettingsAfterProfileDefaultBrowserReturnUrl returns the KratosSelfserviceFlowsSettingsAfterProfileDefaultBrowserReturnUrl field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsSettingsAfterProfileDefaultBrowserReturnUrlOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsSettingsAfterProfileDefaultBrowserReturnUrlOk() (*string, bool)`

GetKratosSelfserviceFlowsSettingsAfterProfileDefaultBrowserReturnUrlOk returns a tuple with the KratosSelfserviceFlowsSettingsAfterProfileDefaultBrowserReturnUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsSettingsAfterProfileDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsSettingsAfterProfileDefaultBrowserReturnUrl(v string)`

SetKratosSelfserviceFlowsSettingsAfterProfileDefaultBrowserReturnUrl sets KratosSelfserviceFlowsSettingsAfterProfileDefaultBrowserReturnUrl field to given value.

### HasKratosSelfserviceFlowsSettingsAfterProfileDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsSettingsAfterProfileDefaultBrowserReturnUrl() bool`

HasKratosSelfserviceFlowsSettingsAfterProfileDefaultBrowserReturnUrl returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsSettingsAfterTotpDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsSettingsAfterTotpDefaultBrowserReturnUrl() string`

GetKratosSelfserviceFlowsSettingsAfterTotpDefaultBrowserReturnUrl returns the KratosSelfserviceFlowsSettingsAfterTotpDefaultBrowserReturnUrl field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsSettingsAfterTotpDefaultBrowserReturnUrlOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsSettingsAfterTotpDefaultBrowserReturnUrlOk() (*string, bool)`

GetKratosSelfserviceFlowsSettingsAfterTotpDefaultBrowserReturnUrlOk returns a tuple with the KratosSelfserviceFlowsSettingsAfterTotpDefaultBrowserReturnUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsSettingsAfterTotpDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsSettingsAfterTotpDefaultBrowserReturnUrl(v string)`

SetKratosSelfserviceFlowsSettingsAfterTotpDefaultBrowserReturnUrl sets KratosSelfserviceFlowsSettingsAfterTotpDefaultBrowserReturnUrl field to given value.

### HasKratosSelfserviceFlowsSettingsAfterTotpDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsSettingsAfterTotpDefaultBrowserReturnUrl() bool`

HasKratosSelfserviceFlowsSettingsAfterTotpDefaultBrowserReturnUrl returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsSettingsAfterWebauthnDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsSettingsAfterWebauthnDefaultBrowserReturnUrl() string`

GetKratosSelfserviceFlowsSettingsAfterWebauthnDefaultBrowserReturnUrl returns the KratosSelfserviceFlowsSettingsAfterWebauthnDefaultBrowserReturnUrl field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsSettingsAfterWebauthnDefaultBrowserReturnUrlOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsSettingsAfterWebauthnDefaultBrowserReturnUrlOk() (*string, bool)`

GetKratosSelfserviceFlowsSettingsAfterWebauthnDefaultBrowserReturnUrlOk returns a tuple with the KratosSelfserviceFlowsSettingsAfterWebauthnDefaultBrowserReturnUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsSettingsAfterWebauthnDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsSettingsAfterWebauthnDefaultBrowserReturnUrl(v string)`

SetKratosSelfserviceFlowsSettingsAfterWebauthnDefaultBrowserReturnUrl sets KratosSelfserviceFlowsSettingsAfterWebauthnDefaultBrowserReturnUrl field to given value.

### HasKratosSelfserviceFlowsSettingsAfterWebauthnDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsSettingsAfterWebauthnDefaultBrowserReturnUrl() bool`

HasKratosSelfserviceFlowsSettingsAfterWebauthnDefaultBrowserReturnUrl returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsSettingsLifespan

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsSettingsLifespan() string`

GetKratosSelfserviceFlowsSettingsLifespan returns the KratosSelfserviceFlowsSettingsLifespan field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsSettingsLifespanOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsSettingsLifespanOk() (*string, bool)`

GetKratosSelfserviceFlowsSettingsLifespanOk returns a tuple with the KratosSelfserviceFlowsSettingsLifespan field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsSettingsLifespan

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsSettingsLifespan(v string)`

SetKratosSelfserviceFlowsSettingsLifespan sets KratosSelfserviceFlowsSettingsLifespan field to given value.

### HasKratosSelfserviceFlowsSettingsLifespan

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsSettingsLifespan() bool`

HasKratosSelfserviceFlowsSettingsLifespan returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsSettingsPrivilegedSessionMaxAge

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsSettingsPrivilegedSessionMaxAge() string`

GetKratosSelfserviceFlowsSettingsPrivilegedSessionMaxAge returns the KratosSelfserviceFlowsSettingsPrivilegedSessionMaxAge field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsSettingsPrivilegedSessionMaxAgeOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsSettingsPrivilegedSessionMaxAgeOk() (*string, bool)`

GetKratosSelfserviceFlowsSettingsPrivilegedSessionMaxAgeOk returns a tuple with the KratosSelfserviceFlowsSettingsPrivilegedSessionMaxAge field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsSettingsPrivilegedSessionMaxAge

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsSettingsPrivilegedSessionMaxAge(v string)`

SetKratosSelfserviceFlowsSettingsPrivilegedSessionMaxAge sets KratosSelfserviceFlowsSettingsPrivilegedSessionMaxAge field to given value.

### HasKratosSelfserviceFlowsSettingsPrivilegedSessionMaxAge

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsSettingsPrivilegedSessionMaxAge() bool`

HasKratosSelfserviceFlowsSettingsPrivilegedSessionMaxAge returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsSettingsRequiredAal

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsSettingsRequiredAal() string`

GetKratosSelfserviceFlowsSettingsRequiredAal returns the KratosSelfserviceFlowsSettingsRequiredAal field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsSettingsRequiredAalOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsSettingsRequiredAalOk() (*string, bool)`

GetKratosSelfserviceFlowsSettingsRequiredAalOk returns a tuple with the KratosSelfserviceFlowsSettingsRequiredAal field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsSettingsRequiredAal

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsSettingsRequiredAal(v string)`

SetKratosSelfserviceFlowsSettingsRequiredAal sets KratosSelfserviceFlowsSettingsRequiredAal field to given value.

### HasKratosSelfserviceFlowsSettingsRequiredAal

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsSettingsRequiredAal() bool`

HasKratosSelfserviceFlowsSettingsRequiredAal returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsSettingsUiUrl

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsSettingsUiUrl() string`

GetKratosSelfserviceFlowsSettingsUiUrl returns the KratosSelfserviceFlowsSettingsUiUrl field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsSettingsUiUrlOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsSettingsUiUrlOk() (*string, bool)`

GetKratosSelfserviceFlowsSettingsUiUrlOk returns a tuple with the KratosSelfserviceFlowsSettingsUiUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsSettingsUiUrl

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsSettingsUiUrl(v string)`

SetKratosSelfserviceFlowsSettingsUiUrl sets KratosSelfserviceFlowsSettingsUiUrl field to given value.

### HasKratosSelfserviceFlowsSettingsUiUrl

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsSettingsUiUrl() bool`

HasKratosSelfserviceFlowsSettingsUiUrl returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsVerificationAfterDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsVerificationAfterDefaultBrowserReturnUrl() string`

GetKratosSelfserviceFlowsVerificationAfterDefaultBrowserReturnUrl returns the KratosSelfserviceFlowsVerificationAfterDefaultBrowserReturnUrl field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsVerificationAfterDefaultBrowserReturnUrlOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsVerificationAfterDefaultBrowserReturnUrlOk() (*string, bool)`

GetKratosSelfserviceFlowsVerificationAfterDefaultBrowserReturnUrlOk returns a tuple with the KratosSelfserviceFlowsVerificationAfterDefaultBrowserReturnUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsVerificationAfterDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsVerificationAfterDefaultBrowserReturnUrl(v string)`

SetKratosSelfserviceFlowsVerificationAfterDefaultBrowserReturnUrl sets KratosSelfserviceFlowsVerificationAfterDefaultBrowserReturnUrl field to given value.

### HasKratosSelfserviceFlowsVerificationAfterDefaultBrowserReturnUrl

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsVerificationAfterDefaultBrowserReturnUrl() bool`

HasKratosSelfserviceFlowsVerificationAfterDefaultBrowserReturnUrl returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsVerificationEnabled

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsVerificationEnabled() bool`

GetKratosSelfserviceFlowsVerificationEnabled returns the KratosSelfserviceFlowsVerificationEnabled field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsVerificationEnabledOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsVerificationEnabledOk() (*bool, bool)`

GetKratosSelfserviceFlowsVerificationEnabledOk returns a tuple with the KratosSelfserviceFlowsVerificationEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsVerificationEnabled

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsVerificationEnabled(v bool)`

SetKratosSelfserviceFlowsVerificationEnabled sets KratosSelfserviceFlowsVerificationEnabled field to given value.

### HasKratosSelfserviceFlowsVerificationEnabled

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsVerificationEnabled() bool`

HasKratosSelfserviceFlowsVerificationEnabled returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsVerificationLifespan

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsVerificationLifespan() string`

GetKratosSelfserviceFlowsVerificationLifespan returns the KratosSelfserviceFlowsVerificationLifespan field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsVerificationLifespanOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsVerificationLifespanOk() (*string, bool)`

GetKratosSelfserviceFlowsVerificationLifespanOk returns a tuple with the KratosSelfserviceFlowsVerificationLifespan field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsVerificationLifespan

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsVerificationLifespan(v string)`

SetKratosSelfserviceFlowsVerificationLifespan sets KratosSelfserviceFlowsVerificationLifespan field to given value.

### HasKratosSelfserviceFlowsVerificationLifespan

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsVerificationLifespan() bool`

HasKratosSelfserviceFlowsVerificationLifespan returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsVerificationNotifyUnknownRecipients

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsVerificationNotifyUnknownRecipients() bool`

GetKratosSelfserviceFlowsVerificationNotifyUnknownRecipients returns the KratosSelfserviceFlowsVerificationNotifyUnknownRecipients field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsVerificationNotifyUnknownRecipientsOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsVerificationNotifyUnknownRecipientsOk() (*bool, bool)`

GetKratosSelfserviceFlowsVerificationNotifyUnknownRecipientsOk returns a tuple with the KratosSelfserviceFlowsVerificationNotifyUnknownRecipients field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsVerificationNotifyUnknownRecipients

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsVerificationNotifyUnknownRecipients(v bool)`

SetKratosSelfserviceFlowsVerificationNotifyUnknownRecipients sets KratosSelfserviceFlowsVerificationNotifyUnknownRecipients field to given value.

### HasKratosSelfserviceFlowsVerificationNotifyUnknownRecipients

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsVerificationNotifyUnknownRecipients() bool`

HasKratosSelfserviceFlowsVerificationNotifyUnknownRecipients returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsVerificationUiUrl

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsVerificationUiUrl() string`

GetKratosSelfserviceFlowsVerificationUiUrl returns the KratosSelfserviceFlowsVerificationUiUrl field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsVerificationUiUrlOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsVerificationUiUrlOk() (*string, bool)`

GetKratosSelfserviceFlowsVerificationUiUrlOk returns a tuple with the KratosSelfserviceFlowsVerificationUiUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsVerificationUiUrl

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsVerificationUiUrl(v string)`

SetKratosSelfserviceFlowsVerificationUiUrl sets KratosSelfserviceFlowsVerificationUiUrl field to given value.

### HasKratosSelfserviceFlowsVerificationUiUrl

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsVerificationUiUrl() bool`

HasKratosSelfserviceFlowsVerificationUiUrl returns a boolean if a field has been set.

### GetKratosSelfserviceFlowsVerificationUse

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsVerificationUse() string`

GetKratosSelfserviceFlowsVerificationUse returns the KratosSelfserviceFlowsVerificationUse field if non-nil, zero value otherwise.

### GetKratosSelfserviceFlowsVerificationUseOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceFlowsVerificationUseOk() (*string, bool)`

GetKratosSelfserviceFlowsVerificationUseOk returns a tuple with the KratosSelfserviceFlowsVerificationUse field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceFlowsVerificationUse

`func (o *NormalizedProjectRevision) SetKratosSelfserviceFlowsVerificationUse(v string)`

SetKratosSelfserviceFlowsVerificationUse sets KratosSelfserviceFlowsVerificationUse field to given value.

### HasKratosSelfserviceFlowsVerificationUse

`func (o *NormalizedProjectRevision) HasKratosSelfserviceFlowsVerificationUse() bool`

HasKratosSelfserviceFlowsVerificationUse returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsCaptchaConfigAllowedDomains

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsCaptchaConfigAllowedDomains() []string`

GetKratosSelfserviceMethodsCaptchaConfigAllowedDomains returns the KratosSelfserviceMethodsCaptchaConfigAllowedDomains field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsCaptchaConfigAllowedDomainsOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsCaptchaConfigAllowedDomainsOk() (*[]string, bool)`

GetKratosSelfserviceMethodsCaptchaConfigAllowedDomainsOk returns a tuple with the KratosSelfserviceMethodsCaptchaConfigAllowedDomains field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsCaptchaConfigAllowedDomains

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsCaptchaConfigAllowedDomains(v []string)`

SetKratosSelfserviceMethodsCaptchaConfigAllowedDomains sets KratosSelfserviceMethodsCaptchaConfigAllowedDomains field to given value.

### HasKratosSelfserviceMethodsCaptchaConfigAllowedDomains

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsCaptchaConfigAllowedDomains() bool`

HasKratosSelfserviceMethodsCaptchaConfigAllowedDomains returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsCaptchaConfigByo

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsCaptchaConfigByo() bool`

GetKratosSelfserviceMethodsCaptchaConfigByo returns the KratosSelfserviceMethodsCaptchaConfigByo field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsCaptchaConfigByoOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsCaptchaConfigByoOk() (*bool, bool)`

GetKratosSelfserviceMethodsCaptchaConfigByoOk returns a tuple with the KratosSelfserviceMethodsCaptchaConfigByo field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsCaptchaConfigByo

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsCaptchaConfigByo(v bool)`

SetKratosSelfserviceMethodsCaptchaConfigByo sets KratosSelfserviceMethodsCaptchaConfigByo field to given value.

### HasKratosSelfserviceMethodsCaptchaConfigByo

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsCaptchaConfigByo() bool`

HasKratosSelfserviceMethodsCaptchaConfigByo returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsCaptchaConfigCfTurnstileByoSecret

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsCaptchaConfigCfTurnstileByoSecret() string`

GetKratosSelfserviceMethodsCaptchaConfigCfTurnstileByoSecret returns the KratosSelfserviceMethodsCaptchaConfigCfTurnstileByoSecret field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsCaptchaConfigCfTurnstileByoSecretOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsCaptchaConfigCfTurnstileByoSecretOk() (*string, bool)`

GetKratosSelfserviceMethodsCaptchaConfigCfTurnstileByoSecretOk returns a tuple with the KratosSelfserviceMethodsCaptchaConfigCfTurnstileByoSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsCaptchaConfigCfTurnstileByoSecret

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsCaptchaConfigCfTurnstileByoSecret(v string)`

SetKratosSelfserviceMethodsCaptchaConfigCfTurnstileByoSecret sets KratosSelfserviceMethodsCaptchaConfigCfTurnstileByoSecret field to given value.

### HasKratosSelfserviceMethodsCaptchaConfigCfTurnstileByoSecret

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsCaptchaConfigCfTurnstileByoSecret() bool`

HasKratosSelfserviceMethodsCaptchaConfigCfTurnstileByoSecret returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsCaptchaConfigCfTurnstileByoSitekey

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsCaptchaConfigCfTurnstileByoSitekey() string`

GetKratosSelfserviceMethodsCaptchaConfigCfTurnstileByoSitekey returns the KratosSelfserviceMethodsCaptchaConfigCfTurnstileByoSitekey field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsCaptchaConfigCfTurnstileByoSitekeyOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsCaptchaConfigCfTurnstileByoSitekeyOk() (*string, bool)`

GetKratosSelfserviceMethodsCaptchaConfigCfTurnstileByoSitekeyOk returns a tuple with the KratosSelfserviceMethodsCaptchaConfigCfTurnstileByoSitekey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsCaptchaConfigCfTurnstileByoSitekey

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsCaptchaConfigCfTurnstileByoSitekey(v string)`

SetKratosSelfserviceMethodsCaptchaConfigCfTurnstileByoSitekey sets KratosSelfserviceMethodsCaptchaConfigCfTurnstileByoSitekey field to given value.

### HasKratosSelfserviceMethodsCaptchaConfigCfTurnstileByoSitekey

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsCaptchaConfigCfTurnstileByoSitekey() bool`

HasKratosSelfserviceMethodsCaptchaConfigCfTurnstileByoSitekey returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsCaptchaConfigCfTurnstileSecret

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsCaptchaConfigCfTurnstileSecret() string`

GetKratosSelfserviceMethodsCaptchaConfigCfTurnstileSecret returns the KratosSelfserviceMethodsCaptchaConfigCfTurnstileSecret field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsCaptchaConfigCfTurnstileSecretOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsCaptchaConfigCfTurnstileSecretOk() (*string, bool)`

GetKratosSelfserviceMethodsCaptchaConfigCfTurnstileSecretOk returns a tuple with the KratosSelfserviceMethodsCaptchaConfigCfTurnstileSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsCaptchaConfigCfTurnstileSecret

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsCaptchaConfigCfTurnstileSecret(v string)`

SetKratosSelfserviceMethodsCaptchaConfigCfTurnstileSecret sets KratosSelfserviceMethodsCaptchaConfigCfTurnstileSecret field to given value.

### HasKratosSelfserviceMethodsCaptchaConfigCfTurnstileSecret

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsCaptchaConfigCfTurnstileSecret() bool`

HasKratosSelfserviceMethodsCaptchaConfigCfTurnstileSecret returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsCaptchaConfigCfTurnstileSitekey

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsCaptchaConfigCfTurnstileSitekey() string`

GetKratosSelfserviceMethodsCaptchaConfigCfTurnstileSitekey returns the KratosSelfserviceMethodsCaptchaConfigCfTurnstileSitekey field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsCaptchaConfigCfTurnstileSitekeyOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsCaptchaConfigCfTurnstileSitekeyOk() (*string, bool)`

GetKratosSelfserviceMethodsCaptchaConfigCfTurnstileSitekeyOk returns a tuple with the KratosSelfserviceMethodsCaptchaConfigCfTurnstileSitekey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsCaptchaConfigCfTurnstileSitekey

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsCaptchaConfigCfTurnstileSitekey(v string)`

SetKratosSelfserviceMethodsCaptchaConfigCfTurnstileSitekey sets KratosSelfserviceMethodsCaptchaConfigCfTurnstileSitekey field to given value.

### HasKratosSelfserviceMethodsCaptchaConfigCfTurnstileSitekey

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsCaptchaConfigCfTurnstileSitekey() bool`

HasKratosSelfserviceMethodsCaptchaConfigCfTurnstileSitekey returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsCaptchaConfigLegacyInjectNode

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsCaptchaConfigLegacyInjectNode() bool`

GetKratosSelfserviceMethodsCaptchaConfigLegacyInjectNode returns the KratosSelfserviceMethodsCaptchaConfigLegacyInjectNode field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsCaptchaConfigLegacyInjectNodeOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsCaptchaConfigLegacyInjectNodeOk() (*bool, bool)`

GetKratosSelfserviceMethodsCaptchaConfigLegacyInjectNodeOk returns a tuple with the KratosSelfserviceMethodsCaptchaConfigLegacyInjectNode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsCaptchaConfigLegacyInjectNode

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsCaptchaConfigLegacyInjectNode(v bool)`

SetKratosSelfserviceMethodsCaptchaConfigLegacyInjectNode sets KratosSelfserviceMethodsCaptchaConfigLegacyInjectNode field to given value.

### HasKratosSelfserviceMethodsCaptchaConfigLegacyInjectNode

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsCaptchaConfigLegacyInjectNode() bool`

HasKratosSelfserviceMethodsCaptchaConfigLegacyInjectNode returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsCaptchaEnabled

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsCaptchaEnabled() bool`

GetKratosSelfserviceMethodsCaptchaEnabled returns the KratosSelfserviceMethodsCaptchaEnabled field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsCaptchaEnabledOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsCaptchaEnabledOk() (*bool, bool)`

GetKratosSelfserviceMethodsCaptchaEnabledOk returns a tuple with the KratosSelfserviceMethodsCaptchaEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsCaptchaEnabled

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsCaptchaEnabled(v bool)`

SetKratosSelfserviceMethodsCaptchaEnabled sets KratosSelfserviceMethodsCaptchaEnabled field to given value.

### HasKratosSelfserviceMethodsCaptchaEnabled

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsCaptchaEnabled() bool`

HasKratosSelfserviceMethodsCaptchaEnabled returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsCodeConfigAlphabet

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsCodeConfigAlphabet() string`

GetKratosSelfserviceMethodsCodeConfigAlphabet returns the KratosSelfserviceMethodsCodeConfigAlphabet field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsCodeConfigAlphabetOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsCodeConfigAlphabetOk() (*string, bool)`

GetKratosSelfserviceMethodsCodeConfigAlphabetOk returns a tuple with the KratosSelfserviceMethodsCodeConfigAlphabet field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsCodeConfigAlphabet

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsCodeConfigAlphabet(v string)`

SetKratosSelfserviceMethodsCodeConfigAlphabet sets KratosSelfserviceMethodsCodeConfigAlphabet field to given value.

### HasKratosSelfserviceMethodsCodeConfigAlphabet

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsCodeConfigAlphabet() bool`

HasKratosSelfserviceMethodsCodeConfigAlphabet returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsCodeConfigLength

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsCodeConfigLength() int64`

GetKratosSelfserviceMethodsCodeConfigLength returns the KratosSelfserviceMethodsCodeConfigLength field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsCodeConfigLengthOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsCodeConfigLengthOk() (*int64, bool)`

GetKratosSelfserviceMethodsCodeConfigLengthOk returns a tuple with the KratosSelfserviceMethodsCodeConfigLength field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsCodeConfigLength

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsCodeConfigLength(v int64)`

SetKratosSelfserviceMethodsCodeConfigLength sets KratosSelfserviceMethodsCodeConfigLength field to given value.

### HasKratosSelfserviceMethodsCodeConfigLength

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsCodeConfigLength() bool`

HasKratosSelfserviceMethodsCodeConfigLength returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsCodeConfigLifespan

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsCodeConfigLifespan() string`

GetKratosSelfserviceMethodsCodeConfigLifespan returns the KratosSelfserviceMethodsCodeConfigLifespan field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsCodeConfigLifespanOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsCodeConfigLifespanOk() (*string, bool)`

GetKratosSelfserviceMethodsCodeConfigLifespanOk returns a tuple with the KratosSelfserviceMethodsCodeConfigLifespan field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsCodeConfigLifespan

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsCodeConfigLifespan(v string)`

SetKratosSelfserviceMethodsCodeConfigLifespan sets KratosSelfserviceMethodsCodeConfigLifespan field to given value.

### HasKratosSelfserviceMethodsCodeConfigLifespan

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsCodeConfigLifespan() bool`

HasKratosSelfserviceMethodsCodeConfigLifespan returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsCodeConfigMaxSubmissions

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsCodeConfigMaxSubmissions() int64`

GetKratosSelfserviceMethodsCodeConfigMaxSubmissions returns the KratosSelfserviceMethodsCodeConfigMaxSubmissions field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsCodeConfigMaxSubmissionsOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsCodeConfigMaxSubmissionsOk() (*int64, bool)`

GetKratosSelfserviceMethodsCodeConfigMaxSubmissionsOk returns a tuple with the KratosSelfserviceMethodsCodeConfigMaxSubmissions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsCodeConfigMaxSubmissions

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsCodeConfigMaxSubmissions(v int64)`

SetKratosSelfserviceMethodsCodeConfigMaxSubmissions sets KratosSelfserviceMethodsCodeConfigMaxSubmissions field to given value.

### HasKratosSelfserviceMethodsCodeConfigMaxSubmissions

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsCodeConfigMaxSubmissions() bool`

HasKratosSelfserviceMethodsCodeConfigMaxSubmissions returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsCodeConfigMissingCredentialFallbackEnabled

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsCodeConfigMissingCredentialFallbackEnabled() bool`

GetKratosSelfserviceMethodsCodeConfigMissingCredentialFallbackEnabled returns the KratosSelfserviceMethodsCodeConfigMissingCredentialFallbackEnabled field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsCodeConfigMissingCredentialFallbackEnabledOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsCodeConfigMissingCredentialFallbackEnabledOk() (*bool, bool)`

GetKratosSelfserviceMethodsCodeConfigMissingCredentialFallbackEnabledOk returns a tuple with the KratosSelfserviceMethodsCodeConfigMissingCredentialFallbackEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsCodeConfigMissingCredentialFallbackEnabled

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsCodeConfigMissingCredentialFallbackEnabled(v bool)`

SetKratosSelfserviceMethodsCodeConfigMissingCredentialFallbackEnabled sets KratosSelfserviceMethodsCodeConfigMissingCredentialFallbackEnabled field to given value.

### HasKratosSelfserviceMethodsCodeConfigMissingCredentialFallbackEnabled

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsCodeConfigMissingCredentialFallbackEnabled() bool`

HasKratosSelfserviceMethodsCodeConfigMissingCredentialFallbackEnabled returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsCodeEnabled

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsCodeEnabled() bool`

GetKratosSelfserviceMethodsCodeEnabled returns the KratosSelfserviceMethodsCodeEnabled field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsCodeEnabledOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsCodeEnabledOk() (*bool, bool)`

GetKratosSelfserviceMethodsCodeEnabledOk returns a tuple with the KratosSelfserviceMethodsCodeEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsCodeEnabled

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsCodeEnabled(v bool)`

SetKratosSelfserviceMethodsCodeEnabled sets KratosSelfserviceMethodsCodeEnabled field to given value.

### HasKratosSelfserviceMethodsCodeEnabled

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsCodeEnabled() bool`

HasKratosSelfserviceMethodsCodeEnabled returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsCodeMfaEnabled

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsCodeMfaEnabled() bool`

GetKratosSelfserviceMethodsCodeMfaEnabled returns the KratosSelfserviceMethodsCodeMfaEnabled field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsCodeMfaEnabledOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsCodeMfaEnabledOk() (*bool, bool)`

GetKratosSelfserviceMethodsCodeMfaEnabledOk returns a tuple with the KratosSelfserviceMethodsCodeMfaEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsCodeMfaEnabled

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsCodeMfaEnabled(v bool)`

SetKratosSelfserviceMethodsCodeMfaEnabled sets KratosSelfserviceMethodsCodeMfaEnabled field to given value.

### HasKratosSelfserviceMethodsCodeMfaEnabled

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsCodeMfaEnabled() bool`

HasKratosSelfserviceMethodsCodeMfaEnabled returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsCodeMfaVia

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsCodeMfaVia() string`

GetKratosSelfserviceMethodsCodeMfaVia returns the KratosSelfserviceMethodsCodeMfaVia field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsCodeMfaViaOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsCodeMfaViaOk() (*string, bool)`

GetKratosSelfserviceMethodsCodeMfaViaOk returns a tuple with the KratosSelfserviceMethodsCodeMfaVia field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsCodeMfaVia

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsCodeMfaVia(v string)`

SetKratosSelfserviceMethodsCodeMfaVia sets KratosSelfserviceMethodsCodeMfaVia field to given value.

### HasKratosSelfserviceMethodsCodeMfaVia

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsCodeMfaVia() bool`

HasKratosSelfserviceMethodsCodeMfaVia returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsCodePasswordlessEnabled

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsCodePasswordlessEnabled() bool`

GetKratosSelfserviceMethodsCodePasswordlessEnabled returns the KratosSelfserviceMethodsCodePasswordlessEnabled field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsCodePasswordlessEnabledOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsCodePasswordlessEnabledOk() (*bool, bool)`

GetKratosSelfserviceMethodsCodePasswordlessEnabledOk returns a tuple with the KratosSelfserviceMethodsCodePasswordlessEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsCodePasswordlessEnabled

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsCodePasswordlessEnabled(v bool)`

SetKratosSelfserviceMethodsCodePasswordlessEnabled sets KratosSelfserviceMethodsCodePasswordlessEnabled field to given value.

### HasKratosSelfserviceMethodsCodePasswordlessEnabled

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsCodePasswordlessEnabled() bool`

HasKratosSelfserviceMethodsCodePasswordlessEnabled returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsCodePasswordlessLoginFallbackEnabled

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsCodePasswordlessLoginFallbackEnabled() bool`

GetKratosSelfserviceMethodsCodePasswordlessLoginFallbackEnabled returns the KratosSelfserviceMethodsCodePasswordlessLoginFallbackEnabled field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsCodePasswordlessLoginFallbackEnabledOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsCodePasswordlessLoginFallbackEnabledOk() (*bool, bool)`

GetKratosSelfserviceMethodsCodePasswordlessLoginFallbackEnabledOk returns a tuple with the KratosSelfserviceMethodsCodePasswordlessLoginFallbackEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsCodePasswordlessLoginFallbackEnabled

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsCodePasswordlessLoginFallbackEnabled(v bool)`

SetKratosSelfserviceMethodsCodePasswordlessLoginFallbackEnabled sets KratosSelfserviceMethodsCodePasswordlessLoginFallbackEnabled field to given value.

### HasKratosSelfserviceMethodsCodePasswordlessLoginFallbackEnabled

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsCodePasswordlessLoginFallbackEnabled() bool`

HasKratosSelfserviceMethodsCodePasswordlessLoginFallbackEnabled returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsCodePasswordlessVia

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsCodePasswordlessVia() string`

GetKratosSelfserviceMethodsCodePasswordlessVia returns the KratosSelfserviceMethodsCodePasswordlessVia field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsCodePasswordlessViaOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsCodePasswordlessViaOk() (*string, bool)`

GetKratosSelfserviceMethodsCodePasswordlessViaOk returns a tuple with the KratosSelfserviceMethodsCodePasswordlessVia field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsCodePasswordlessVia

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsCodePasswordlessVia(v string)`

SetKratosSelfserviceMethodsCodePasswordlessVia sets KratosSelfserviceMethodsCodePasswordlessVia field to given value.

### HasKratosSelfserviceMethodsCodePasswordlessVia

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsCodePasswordlessVia() bool`

HasKratosSelfserviceMethodsCodePasswordlessVia returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsDeviceauthnConfigAndroidAllowExpiredFactoryCertificates

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsDeviceauthnConfigAndroidAllowExpiredFactoryCertificates() bool`

GetKratosSelfserviceMethodsDeviceauthnConfigAndroidAllowExpiredFactoryCertificates returns the KratosSelfserviceMethodsDeviceauthnConfigAndroidAllowExpiredFactoryCertificates field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsDeviceauthnConfigAndroidAllowExpiredFactoryCertificatesOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsDeviceauthnConfigAndroidAllowExpiredFactoryCertificatesOk() (*bool, bool)`

GetKratosSelfserviceMethodsDeviceauthnConfigAndroidAllowExpiredFactoryCertificatesOk returns a tuple with the KratosSelfserviceMethodsDeviceauthnConfigAndroidAllowExpiredFactoryCertificates field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsDeviceauthnConfigAndroidAllowExpiredFactoryCertificates

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsDeviceauthnConfigAndroidAllowExpiredFactoryCertificates(v bool)`

SetKratosSelfserviceMethodsDeviceauthnConfigAndroidAllowExpiredFactoryCertificates sets KratosSelfserviceMethodsDeviceauthnConfigAndroidAllowExpiredFactoryCertificates field to given value.

### HasKratosSelfserviceMethodsDeviceauthnConfigAndroidAllowExpiredFactoryCertificates

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsDeviceauthnConfigAndroidAllowExpiredFactoryCertificates() bool`

HasKratosSelfserviceMethodsDeviceauthnConfigAndroidAllowExpiredFactoryCertificates returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsDeviceauthnConfigAndroidAppIds

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsDeviceauthnConfigAndroidAppIds() []string`

GetKratosSelfserviceMethodsDeviceauthnConfigAndroidAppIds returns the KratosSelfserviceMethodsDeviceauthnConfigAndroidAppIds field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsDeviceauthnConfigAndroidAppIdsOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsDeviceauthnConfigAndroidAppIdsOk() (*[]string, bool)`

GetKratosSelfserviceMethodsDeviceauthnConfigAndroidAppIdsOk returns a tuple with the KratosSelfserviceMethodsDeviceauthnConfigAndroidAppIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsDeviceauthnConfigAndroidAppIds

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsDeviceauthnConfigAndroidAppIds(v []string)`

SetKratosSelfserviceMethodsDeviceauthnConfigAndroidAppIds sets KratosSelfserviceMethodsDeviceauthnConfigAndroidAppIds field to given value.

### HasKratosSelfserviceMethodsDeviceauthnConfigAndroidAppIds

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsDeviceauthnConfigAndroidAppIds() bool`

HasKratosSelfserviceMethodsDeviceauthnConfigAndroidAppIds returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsDeviceauthnConfigFirstFactor

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsDeviceauthnConfigFirstFactor() bool`

GetKratosSelfserviceMethodsDeviceauthnConfigFirstFactor returns the KratosSelfserviceMethodsDeviceauthnConfigFirstFactor field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsDeviceauthnConfigFirstFactorOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsDeviceauthnConfigFirstFactorOk() (*bool, bool)`

GetKratosSelfserviceMethodsDeviceauthnConfigFirstFactorOk returns a tuple with the KratosSelfserviceMethodsDeviceauthnConfigFirstFactor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsDeviceauthnConfigFirstFactor

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsDeviceauthnConfigFirstFactor(v bool)`

SetKratosSelfserviceMethodsDeviceauthnConfigFirstFactor sets KratosSelfserviceMethodsDeviceauthnConfigFirstFactor field to given value.

### HasKratosSelfserviceMethodsDeviceauthnConfigFirstFactor

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsDeviceauthnConfigFirstFactor() bool`

HasKratosSelfserviceMethodsDeviceauthnConfigFirstFactor returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsDeviceauthnConfigInsecureAllowRelaxedAttestation

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsDeviceauthnConfigInsecureAllowRelaxedAttestation() bool`

GetKratosSelfserviceMethodsDeviceauthnConfigInsecureAllowRelaxedAttestation returns the KratosSelfserviceMethodsDeviceauthnConfigInsecureAllowRelaxedAttestation field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsDeviceauthnConfigInsecureAllowRelaxedAttestationOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsDeviceauthnConfigInsecureAllowRelaxedAttestationOk() (*bool, bool)`

GetKratosSelfserviceMethodsDeviceauthnConfigInsecureAllowRelaxedAttestationOk returns a tuple with the KratosSelfserviceMethodsDeviceauthnConfigInsecureAllowRelaxedAttestation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsDeviceauthnConfigInsecureAllowRelaxedAttestation

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsDeviceauthnConfigInsecureAllowRelaxedAttestation(v bool)`

SetKratosSelfserviceMethodsDeviceauthnConfigInsecureAllowRelaxedAttestation sets KratosSelfserviceMethodsDeviceauthnConfigInsecureAllowRelaxedAttestation field to given value.

### HasKratosSelfserviceMethodsDeviceauthnConfigInsecureAllowRelaxedAttestation

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsDeviceauthnConfigInsecureAllowRelaxedAttestation() bool`

HasKratosSelfserviceMethodsDeviceauthnConfigInsecureAllowRelaxedAttestation returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsDeviceauthnConfigIosAppIds

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsDeviceauthnConfigIosAppIds() []string`

GetKratosSelfserviceMethodsDeviceauthnConfigIosAppIds returns the KratosSelfserviceMethodsDeviceauthnConfigIosAppIds field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsDeviceauthnConfigIosAppIdsOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsDeviceauthnConfigIosAppIdsOk() (*[]string, bool)`

GetKratosSelfserviceMethodsDeviceauthnConfigIosAppIdsOk returns a tuple with the KratosSelfserviceMethodsDeviceauthnConfigIosAppIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsDeviceauthnConfigIosAppIds

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsDeviceauthnConfigIosAppIds(v []string)`

SetKratosSelfserviceMethodsDeviceauthnConfigIosAppIds sets KratosSelfserviceMethodsDeviceauthnConfigIosAppIds field to given value.

### HasKratosSelfserviceMethodsDeviceauthnConfigIosAppIds

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsDeviceauthnConfigIosAppIds() bool`

HasKratosSelfserviceMethodsDeviceauthnConfigIosAppIds returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsDeviceauthnConfigIosBiometricFirstFactor

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsDeviceauthnConfigIosBiometricFirstFactor() bool`

GetKratosSelfserviceMethodsDeviceauthnConfigIosBiometricFirstFactor returns the KratosSelfserviceMethodsDeviceauthnConfigIosBiometricFirstFactor field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsDeviceauthnConfigIosBiometricFirstFactorOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsDeviceauthnConfigIosBiometricFirstFactorOk() (*bool, bool)`

GetKratosSelfserviceMethodsDeviceauthnConfigIosBiometricFirstFactorOk returns a tuple with the KratosSelfserviceMethodsDeviceauthnConfigIosBiometricFirstFactor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsDeviceauthnConfigIosBiometricFirstFactor

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsDeviceauthnConfigIosBiometricFirstFactor(v bool)`

SetKratosSelfserviceMethodsDeviceauthnConfigIosBiometricFirstFactor sets KratosSelfserviceMethodsDeviceauthnConfigIosBiometricFirstFactor field to given value.

### HasKratosSelfserviceMethodsDeviceauthnConfigIosBiometricFirstFactor

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsDeviceauthnConfigIosBiometricFirstFactor() bool`

HasKratosSelfserviceMethodsDeviceauthnConfigIosBiometricFirstFactor returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsDeviceauthnConfigPinMaxAttempts

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsDeviceauthnConfigPinMaxAttempts() int64`

GetKratosSelfserviceMethodsDeviceauthnConfigPinMaxAttempts returns the KratosSelfserviceMethodsDeviceauthnConfigPinMaxAttempts field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsDeviceauthnConfigPinMaxAttemptsOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsDeviceauthnConfigPinMaxAttemptsOk() (*int64, bool)`

GetKratosSelfserviceMethodsDeviceauthnConfigPinMaxAttemptsOk returns a tuple with the KratosSelfserviceMethodsDeviceauthnConfigPinMaxAttempts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsDeviceauthnConfigPinMaxAttempts

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsDeviceauthnConfigPinMaxAttempts(v int64)`

SetKratosSelfserviceMethodsDeviceauthnConfigPinMaxAttempts sets KratosSelfserviceMethodsDeviceauthnConfigPinMaxAttempts field to given value.

### HasKratosSelfserviceMethodsDeviceauthnConfigPinMaxAttempts

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsDeviceauthnConfigPinMaxAttempts() bool`

HasKratosSelfserviceMethodsDeviceauthnConfigPinMaxAttempts returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsDeviceauthnEnabled

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsDeviceauthnEnabled() bool`

GetKratosSelfserviceMethodsDeviceauthnEnabled returns the KratosSelfserviceMethodsDeviceauthnEnabled field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsDeviceauthnEnabledOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsDeviceauthnEnabledOk() (*bool, bool)`

GetKratosSelfserviceMethodsDeviceauthnEnabledOk returns a tuple with the KratosSelfserviceMethodsDeviceauthnEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsDeviceauthnEnabled

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsDeviceauthnEnabled(v bool)`

SetKratosSelfserviceMethodsDeviceauthnEnabled sets KratosSelfserviceMethodsDeviceauthnEnabled field to given value.

### HasKratosSelfserviceMethodsDeviceauthnEnabled

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsDeviceauthnEnabled() bool`

HasKratosSelfserviceMethodsDeviceauthnEnabled returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsLinkConfigBaseUrl

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsLinkConfigBaseUrl() string`

GetKratosSelfserviceMethodsLinkConfigBaseUrl returns the KratosSelfserviceMethodsLinkConfigBaseUrl field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsLinkConfigBaseUrlOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsLinkConfigBaseUrlOk() (*string, bool)`

GetKratosSelfserviceMethodsLinkConfigBaseUrlOk returns a tuple with the KratosSelfserviceMethodsLinkConfigBaseUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsLinkConfigBaseUrl

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsLinkConfigBaseUrl(v string)`

SetKratosSelfserviceMethodsLinkConfigBaseUrl sets KratosSelfserviceMethodsLinkConfigBaseUrl field to given value.

### HasKratosSelfserviceMethodsLinkConfigBaseUrl

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsLinkConfigBaseUrl() bool`

HasKratosSelfserviceMethodsLinkConfigBaseUrl returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsLinkConfigLifespan

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsLinkConfigLifespan() string`

GetKratosSelfserviceMethodsLinkConfigLifespan returns the KratosSelfserviceMethodsLinkConfigLifespan field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsLinkConfigLifespanOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsLinkConfigLifespanOk() (*string, bool)`

GetKratosSelfserviceMethodsLinkConfigLifespanOk returns a tuple with the KratosSelfserviceMethodsLinkConfigLifespan field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsLinkConfigLifespan

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsLinkConfigLifespan(v string)`

SetKratosSelfserviceMethodsLinkConfigLifespan sets KratosSelfserviceMethodsLinkConfigLifespan field to given value.

### HasKratosSelfserviceMethodsLinkConfigLifespan

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsLinkConfigLifespan() bool`

HasKratosSelfserviceMethodsLinkConfigLifespan returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsLinkEnabled

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsLinkEnabled() bool`

GetKratosSelfserviceMethodsLinkEnabled returns the KratosSelfserviceMethodsLinkEnabled field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsLinkEnabledOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsLinkEnabledOk() (*bool, bool)`

GetKratosSelfserviceMethodsLinkEnabledOk returns a tuple with the KratosSelfserviceMethodsLinkEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsLinkEnabled

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsLinkEnabled(v bool)`

SetKratosSelfserviceMethodsLinkEnabled sets KratosSelfserviceMethodsLinkEnabled field to given value.

### HasKratosSelfserviceMethodsLinkEnabled

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsLinkEnabled() bool`

HasKratosSelfserviceMethodsLinkEnabled returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsLookupSecretEnabled

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsLookupSecretEnabled() bool`

GetKratosSelfserviceMethodsLookupSecretEnabled returns the KratosSelfserviceMethodsLookupSecretEnabled field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsLookupSecretEnabledOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsLookupSecretEnabledOk() (*bool, bool)`

GetKratosSelfserviceMethodsLookupSecretEnabledOk returns a tuple with the KratosSelfserviceMethodsLookupSecretEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsLookupSecretEnabled

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsLookupSecretEnabled(v bool)`

SetKratosSelfserviceMethodsLookupSecretEnabled sets KratosSelfserviceMethodsLookupSecretEnabled field to given value.

### HasKratosSelfserviceMethodsLookupSecretEnabled

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsLookupSecretEnabled() bool`

HasKratosSelfserviceMethodsLookupSecretEnabled returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsOidcConfigBaseRedirectUri

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsOidcConfigBaseRedirectUri() string`

GetKratosSelfserviceMethodsOidcConfigBaseRedirectUri returns the KratosSelfserviceMethodsOidcConfigBaseRedirectUri field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsOidcConfigBaseRedirectUriOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsOidcConfigBaseRedirectUriOk() (*string, bool)`

GetKratosSelfserviceMethodsOidcConfigBaseRedirectUriOk returns a tuple with the KratosSelfserviceMethodsOidcConfigBaseRedirectUri field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsOidcConfigBaseRedirectUri

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsOidcConfigBaseRedirectUri(v string)`

SetKratosSelfserviceMethodsOidcConfigBaseRedirectUri sets KratosSelfserviceMethodsOidcConfigBaseRedirectUri field to given value.

### HasKratosSelfserviceMethodsOidcConfigBaseRedirectUri

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsOidcConfigBaseRedirectUri() bool`

HasKratosSelfserviceMethodsOidcConfigBaseRedirectUri returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsOidcConfigProviders

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsOidcConfigProviders() []NormalizedProjectRevisionThirdPartyProvider`

GetKratosSelfserviceMethodsOidcConfigProviders returns the KratosSelfserviceMethodsOidcConfigProviders field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsOidcConfigProvidersOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsOidcConfigProvidersOk() (*[]NormalizedProjectRevisionThirdPartyProvider, bool)`

GetKratosSelfserviceMethodsOidcConfigProvidersOk returns a tuple with the KratosSelfserviceMethodsOidcConfigProviders field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsOidcConfigProviders

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsOidcConfigProviders(v []NormalizedProjectRevisionThirdPartyProvider)`

SetKratosSelfserviceMethodsOidcConfigProviders sets KratosSelfserviceMethodsOidcConfigProviders field to given value.

### HasKratosSelfserviceMethodsOidcConfigProviders

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsOidcConfigProviders() bool`

HasKratosSelfserviceMethodsOidcConfigProviders returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsOidcEnableAutoLinkPolicy

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsOidcEnableAutoLinkPolicy() bool`

GetKratosSelfserviceMethodsOidcEnableAutoLinkPolicy returns the KratosSelfserviceMethodsOidcEnableAutoLinkPolicy field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsOidcEnableAutoLinkPolicyOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsOidcEnableAutoLinkPolicyOk() (*bool, bool)`

GetKratosSelfserviceMethodsOidcEnableAutoLinkPolicyOk returns a tuple with the KratosSelfserviceMethodsOidcEnableAutoLinkPolicy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsOidcEnableAutoLinkPolicy

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsOidcEnableAutoLinkPolicy(v bool)`

SetKratosSelfserviceMethodsOidcEnableAutoLinkPolicy sets KratosSelfserviceMethodsOidcEnableAutoLinkPolicy field to given value.

### HasKratosSelfserviceMethodsOidcEnableAutoLinkPolicy

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsOidcEnableAutoLinkPolicy() bool`

HasKratosSelfserviceMethodsOidcEnableAutoLinkPolicy returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsOidcEnabled

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsOidcEnabled() bool`

GetKratosSelfserviceMethodsOidcEnabled returns the KratosSelfserviceMethodsOidcEnabled field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsOidcEnabledOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsOidcEnabledOk() (*bool, bool)`

GetKratosSelfserviceMethodsOidcEnabledOk returns a tuple with the KratosSelfserviceMethodsOidcEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsOidcEnabled

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsOidcEnabled(v bool)`

SetKratosSelfserviceMethodsOidcEnabled sets KratosSelfserviceMethodsOidcEnabled field to given value.

### HasKratosSelfserviceMethodsOidcEnabled

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsOidcEnabled() bool`

HasKratosSelfserviceMethodsOidcEnabled returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsPasskeyConfigAal2

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsPasskeyConfigAal2() string`

GetKratosSelfserviceMethodsPasskeyConfigAal2 returns the KratosSelfserviceMethodsPasskeyConfigAal2 field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsPasskeyConfigAal2Ok

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsPasskeyConfigAal2Ok() (*string, bool)`

GetKratosSelfserviceMethodsPasskeyConfigAal2Ok returns a tuple with the KratosSelfserviceMethodsPasskeyConfigAal2 field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsPasskeyConfigAal2

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsPasskeyConfigAal2(v string)`

SetKratosSelfserviceMethodsPasskeyConfigAal2 sets KratosSelfserviceMethodsPasskeyConfigAal2 field to given value.

### HasKratosSelfserviceMethodsPasskeyConfigAal2

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsPasskeyConfigAal2() bool`

HasKratosSelfserviceMethodsPasskeyConfigAal2 returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsPasskeyConfigAttestationPreference

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsPasskeyConfigAttestationPreference() string`

GetKratosSelfserviceMethodsPasskeyConfigAttestationPreference returns the KratosSelfserviceMethodsPasskeyConfigAttestationPreference field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsPasskeyConfigAttestationPreferenceOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsPasskeyConfigAttestationPreferenceOk() (*string, bool)`

GetKratosSelfserviceMethodsPasskeyConfigAttestationPreferenceOk returns a tuple with the KratosSelfserviceMethodsPasskeyConfigAttestationPreference field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsPasskeyConfigAttestationPreference

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsPasskeyConfigAttestationPreference(v string)`

SetKratosSelfserviceMethodsPasskeyConfigAttestationPreference sets KratosSelfserviceMethodsPasskeyConfigAttestationPreference field to given value.

### HasKratosSelfserviceMethodsPasskeyConfigAttestationPreference

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsPasskeyConfigAttestationPreference() bool`

HasKratosSelfserviceMethodsPasskeyConfigAttestationPreference returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsPasskeyConfigAuthenticatorSelectionAttachment

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsPasskeyConfigAuthenticatorSelectionAttachment() string`

GetKratosSelfserviceMethodsPasskeyConfigAuthenticatorSelectionAttachment returns the KratosSelfserviceMethodsPasskeyConfigAuthenticatorSelectionAttachment field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsPasskeyConfigAuthenticatorSelectionAttachmentOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsPasskeyConfigAuthenticatorSelectionAttachmentOk() (*string, bool)`

GetKratosSelfserviceMethodsPasskeyConfigAuthenticatorSelectionAttachmentOk returns a tuple with the KratosSelfserviceMethodsPasskeyConfigAuthenticatorSelectionAttachment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsPasskeyConfigAuthenticatorSelectionAttachment

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsPasskeyConfigAuthenticatorSelectionAttachment(v string)`

SetKratosSelfserviceMethodsPasskeyConfigAuthenticatorSelectionAttachment sets KratosSelfserviceMethodsPasskeyConfigAuthenticatorSelectionAttachment field to given value.

### HasKratosSelfserviceMethodsPasskeyConfigAuthenticatorSelectionAttachment

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsPasskeyConfigAuthenticatorSelectionAttachment() bool`

HasKratosSelfserviceMethodsPasskeyConfigAuthenticatorSelectionAttachment returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsPasskeyConfigAuthenticatorSelectionResidentKey

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsPasskeyConfigAuthenticatorSelectionResidentKey() string`

GetKratosSelfserviceMethodsPasskeyConfigAuthenticatorSelectionResidentKey returns the KratosSelfserviceMethodsPasskeyConfigAuthenticatorSelectionResidentKey field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsPasskeyConfigAuthenticatorSelectionResidentKeyOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsPasskeyConfigAuthenticatorSelectionResidentKeyOk() (*string, bool)`

GetKratosSelfserviceMethodsPasskeyConfigAuthenticatorSelectionResidentKeyOk returns a tuple with the KratosSelfserviceMethodsPasskeyConfigAuthenticatorSelectionResidentKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsPasskeyConfigAuthenticatorSelectionResidentKey

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsPasskeyConfigAuthenticatorSelectionResidentKey(v string)`

SetKratosSelfserviceMethodsPasskeyConfigAuthenticatorSelectionResidentKey sets KratosSelfserviceMethodsPasskeyConfigAuthenticatorSelectionResidentKey field to given value.

### HasKratosSelfserviceMethodsPasskeyConfigAuthenticatorSelectionResidentKey

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsPasskeyConfigAuthenticatorSelectionResidentKey() bool`

HasKratosSelfserviceMethodsPasskeyConfigAuthenticatorSelectionResidentKey returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsPasskeyConfigAuthenticatorSelectionUserVerification

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsPasskeyConfigAuthenticatorSelectionUserVerification() string`

GetKratosSelfserviceMethodsPasskeyConfigAuthenticatorSelectionUserVerification returns the KratosSelfserviceMethodsPasskeyConfigAuthenticatorSelectionUserVerification field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsPasskeyConfigAuthenticatorSelectionUserVerificationOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsPasskeyConfigAuthenticatorSelectionUserVerificationOk() (*string, bool)`

GetKratosSelfserviceMethodsPasskeyConfigAuthenticatorSelectionUserVerificationOk returns a tuple with the KratosSelfserviceMethodsPasskeyConfigAuthenticatorSelectionUserVerification field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsPasskeyConfigAuthenticatorSelectionUserVerification

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsPasskeyConfigAuthenticatorSelectionUserVerification(v string)`

SetKratosSelfserviceMethodsPasskeyConfigAuthenticatorSelectionUserVerification sets KratosSelfserviceMethodsPasskeyConfigAuthenticatorSelectionUserVerification field to given value.

### HasKratosSelfserviceMethodsPasskeyConfigAuthenticatorSelectionUserVerification

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsPasskeyConfigAuthenticatorSelectionUserVerification() bool`

HasKratosSelfserviceMethodsPasskeyConfigAuthenticatorSelectionUserVerification returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsPasskeyConfigRpDisplayName

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsPasskeyConfigRpDisplayName() string`

GetKratosSelfserviceMethodsPasskeyConfigRpDisplayName returns the KratosSelfserviceMethodsPasskeyConfigRpDisplayName field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsPasskeyConfigRpDisplayNameOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsPasskeyConfigRpDisplayNameOk() (*string, bool)`

GetKratosSelfserviceMethodsPasskeyConfigRpDisplayNameOk returns a tuple with the KratosSelfserviceMethodsPasskeyConfigRpDisplayName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsPasskeyConfigRpDisplayName

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsPasskeyConfigRpDisplayName(v string)`

SetKratosSelfserviceMethodsPasskeyConfigRpDisplayName sets KratosSelfserviceMethodsPasskeyConfigRpDisplayName field to given value.

### HasKratosSelfserviceMethodsPasskeyConfigRpDisplayName

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsPasskeyConfigRpDisplayName() bool`

HasKratosSelfserviceMethodsPasskeyConfigRpDisplayName returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsPasskeyConfigRpId

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsPasskeyConfigRpId() string`

GetKratosSelfserviceMethodsPasskeyConfigRpId returns the KratosSelfserviceMethodsPasskeyConfigRpId field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsPasskeyConfigRpIdOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsPasskeyConfigRpIdOk() (*string, bool)`

GetKratosSelfserviceMethodsPasskeyConfigRpIdOk returns a tuple with the KratosSelfserviceMethodsPasskeyConfigRpId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsPasskeyConfigRpId

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsPasskeyConfigRpId(v string)`

SetKratosSelfserviceMethodsPasskeyConfigRpId sets KratosSelfserviceMethodsPasskeyConfigRpId field to given value.

### HasKratosSelfserviceMethodsPasskeyConfigRpId

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsPasskeyConfigRpId() bool`

HasKratosSelfserviceMethodsPasskeyConfigRpId returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsPasskeyConfigRpOrigins

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsPasskeyConfigRpOrigins() []string`

GetKratosSelfserviceMethodsPasskeyConfigRpOrigins returns the KratosSelfserviceMethodsPasskeyConfigRpOrigins field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsPasskeyConfigRpOriginsOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsPasskeyConfigRpOriginsOk() (*[]string, bool)`

GetKratosSelfserviceMethodsPasskeyConfigRpOriginsOk returns a tuple with the KratosSelfserviceMethodsPasskeyConfigRpOrigins field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsPasskeyConfigRpOrigins

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsPasskeyConfigRpOrigins(v []string)`

SetKratosSelfserviceMethodsPasskeyConfigRpOrigins sets KratosSelfserviceMethodsPasskeyConfigRpOrigins field to given value.

### HasKratosSelfserviceMethodsPasskeyConfigRpOrigins

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsPasskeyConfigRpOrigins() bool`

HasKratosSelfserviceMethodsPasskeyConfigRpOrigins returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsPasskeyConfigTimeoutsLogin

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsPasskeyConfigTimeoutsLogin() string`

GetKratosSelfserviceMethodsPasskeyConfigTimeoutsLogin returns the KratosSelfserviceMethodsPasskeyConfigTimeoutsLogin field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsPasskeyConfigTimeoutsLoginOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsPasskeyConfigTimeoutsLoginOk() (*string, bool)`

GetKratosSelfserviceMethodsPasskeyConfigTimeoutsLoginOk returns a tuple with the KratosSelfserviceMethodsPasskeyConfigTimeoutsLogin field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsPasskeyConfigTimeoutsLogin

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsPasskeyConfigTimeoutsLogin(v string)`

SetKratosSelfserviceMethodsPasskeyConfigTimeoutsLogin sets KratosSelfserviceMethodsPasskeyConfigTimeoutsLogin field to given value.

### HasKratosSelfserviceMethodsPasskeyConfigTimeoutsLogin

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsPasskeyConfigTimeoutsLogin() bool`

HasKratosSelfserviceMethodsPasskeyConfigTimeoutsLogin returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsPasskeyConfigTimeoutsRegistration

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsPasskeyConfigTimeoutsRegistration() string`

GetKratosSelfserviceMethodsPasskeyConfigTimeoutsRegistration returns the KratosSelfserviceMethodsPasskeyConfigTimeoutsRegistration field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsPasskeyConfigTimeoutsRegistrationOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsPasskeyConfigTimeoutsRegistrationOk() (*string, bool)`

GetKratosSelfserviceMethodsPasskeyConfigTimeoutsRegistrationOk returns a tuple with the KratosSelfserviceMethodsPasskeyConfigTimeoutsRegistration field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsPasskeyConfigTimeoutsRegistration

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsPasskeyConfigTimeoutsRegistration(v string)`

SetKratosSelfserviceMethodsPasskeyConfigTimeoutsRegistration sets KratosSelfserviceMethodsPasskeyConfigTimeoutsRegistration field to given value.

### HasKratosSelfserviceMethodsPasskeyConfigTimeoutsRegistration

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsPasskeyConfigTimeoutsRegistration() bool`

HasKratosSelfserviceMethodsPasskeyConfigTimeoutsRegistration returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsPasskeyEnabled

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsPasskeyEnabled() bool`

GetKratosSelfserviceMethodsPasskeyEnabled returns the KratosSelfserviceMethodsPasskeyEnabled field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsPasskeyEnabledOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsPasskeyEnabledOk() (*bool, bool)`

GetKratosSelfserviceMethodsPasskeyEnabledOk returns a tuple with the KratosSelfserviceMethodsPasskeyEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsPasskeyEnabled

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsPasskeyEnabled(v bool)`

SetKratosSelfserviceMethodsPasskeyEnabled sets KratosSelfserviceMethodsPasskeyEnabled field to given value.

### HasKratosSelfserviceMethodsPasskeyEnabled

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsPasskeyEnabled() bool`

HasKratosSelfserviceMethodsPasskeyEnabled returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsPasswordConfigHaveibeenpwnedEnabled

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsPasswordConfigHaveibeenpwnedEnabled() bool`

GetKratosSelfserviceMethodsPasswordConfigHaveibeenpwnedEnabled returns the KratosSelfserviceMethodsPasswordConfigHaveibeenpwnedEnabled field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsPasswordConfigHaveibeenpwnedEnabledOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsPasswordConfigHaveibeenpwnedEnabledOk() (*bool, bool)`

GetKratosSelfserviceMethodsPasswordConfigHaveibeenpwnedEnabledOk returns a tuple with the KratosSelfserviceMethodsPasswordConfigHaveibeenpwnedEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsPasswordConfigHaveibeenpwnedEnabled

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsPasswordConfigHaveibeenpwnedEnabled(v bool)`

SetKratosSelfserviceMethodsPasswordConfigHaveibeenpwnedEnabled sets KratosSelfserviceMethodsPasswordConfigHaveibeenpwnedEnabled field to given value.

### HasKratosSelfserviceMethodsPasswordConfigHaveibeenpwnedEnabled

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsPasswordConfigHaveibeenpwnedEnabled() bool`

HasKratosSelfserviceMethodsPasswordConfigHaveibeenpwnedEnabled returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsPasswordConfigHaveibeenpwnedOnLogin

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsPasswordConfigHaveibeenpwnedOnLogin() bool`

GetKratosSelfserviceMethodsPasswordConfigHaveibeenpwnedOnLogin returns the KratosSelfserviceMethodsPasswordConfigHaveibeenpwnedOnLogin field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsPasswordConfigHaveibeenpwnedOnLoginOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsPasswordConfigHaveibeenpwnedOnLoginOk() (*bool, bool)`

GetKratosSelfserviceMethodsPasswordConfigHaveibeenpwnedOnLoginOk returns a tuple with the KratosSelfserviceMethodsPasswordConfigHaveibeenpwnedOnLogin field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsPasswordConfigHaveibeenpwnedOnLogin

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsPasswordConfigHaveibeenpwnedOnLogin(v bool)`

SetKratosSelfserviceMethodsPasswordConfigHaveibeenpwnedOnLogin sets KratosSelfserviceMethodsPasswordConfigHaveibeenpwnedOnLogin field to given value.

### HasKratosSelfserviceMethodsPasswordConfigHaveibeenpwnedOnLogin

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsPasswordConfigHaveibeenpwnedOnLogin() bool`

HasKratosSelfserviceMethodsPasswordConfigHaveibeenpwnedOnLogin returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsPasswordConfigIdentifierSimilarityCheckEnabled

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsPasswordConfigIdentifierSimilarityCheckEnabled() bool`

GetKratosSelfserviceMethodsPasswordConfigIdentifierSimilarityCheckEnabled returns the KratosSelfserviceMethodsPasswordConfigIdentifierSimilarityCheckEnabled field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsPasswordConfigIdentifierSimilarityCheckEnabledOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsPasswordConfigIdentifierSimilarityCheckEnabledOk() (*bool, bool)`

GetKratosSelfserviceMethodsPasswordConfigIdentifierSimilarityCheckEnabledOk returns a tuple with the KratosSelfserviceMethodsPasswordConfigIdentifierSimilarityCheckEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsPasswordConfigIdentifierSimilarityCheckEnabled

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsPasswordConfigIdentifierSimilarityCheckEnabled(v bool)`

SetKratosSelfserviceMethodsPasswordConfigIdentifierSimilarityCheckEnabled sets KratosSelfserviceMethodsPasswordConfigIdentifierSimilarityCheckEnabled field to given value.

### HasKratosSelfserviceMethodsPasswordConfigIdentifierSimilarityCheckEnabled

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsPasswordConfigIdentifierSimilarityCheckEnabled() bool`

HasKratosSelfserviceMethodsPasswordConfigIdentifierSimilarityCheckEnabled returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsPasswordConfigIgnoreNetworkErrors

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsPasswordConfigIgnoreNetworkErrors() bool`

GetKratosSelfserviceMethodsPasswordConfigIgnoreNetworkErrors returns the KratosSelfserviceMethodsPasswordConfigIgnoreNetworkErrors field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsPasswordConfigIgnoreNetworkErrorsOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsPasswordConfigIgnoreNetworkErrorsOk() (*bool, bool)`

GetKratosSelfserviceMethodsPasswordConfigIgnoreNetworkErrorsOk returns a tuple with the KratosSelfserviceMethodsPasswordConfigIgnoreNetworkErrors field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsPasswordConfigIgnoreNetworkErrors

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsPasswordConfigIgnoreNetworkErrors(v bool)`

SetKratosSelfserviceMethodsPasswordConfigIgnoreNetworkErrors sets KratosSelfserviceMethodsPasswordConfigIgnoreNetworkErrors field to given value.

### HasKratosSelfserviceMethodsPasswordConfigIgnoreNetworkErrors

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsPasswordConfigIgnoreNetworkErrors() bool`

HasKratosSelfserviceMethodsPasswordConfigIgnoreNetworkErrors returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsPasswordConfigMaxBreaches

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsPasswordConfigMaxBreaches() int64`

GetKratosSelfserviceMethodsPasswordConfigMaxBreaches returns the KratosSelfserviceMethodsPasswordConfigMaxBreaches field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsPasswordConfigMaxBreachesOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsPasswordConfigMaxBreachesOk() (*int64, bool)`

GetKratosSelfserviceMethodsPasswordConfigMaxBreachesOk returns a tuple with the KratosSelfserviceMethodsPasswordConfigMaxBreaches field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsPasswordConfigMaxBreaches

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsPasswordConfigMaxBreaches(v int64)`

SetKratosSelfserviceMethodsPasswordConfigMaxBreaches sets KratosSelfserviceMethodsPasswordConfigMaxBreaches field to given value.

### HasKratosSelfserviceMethodsPasswordConfigMaxBreaches

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsPasswordConfigMaxBreaches() bool`

HasKratosSelfserviceMethodsPasswordConfigMaxBreaches returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsPasswordConfigMinPasswordLength

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsPasswordConfigMinPasswordLength() int64`

GetKratosSelfserviceMethodsPasswordConfigMinPasswordLength returns the KratosSelfserviceMethodsPasswordConfigMinPasswordLength field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsPasswordConfigMinPasswordLengthOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsPasswordConfigMinPasswordLengthOk() (*int64, bool)`

GetKratosSelfserviceMethodsPasswordConfigMinPasswordLengthOk returns a tuple with the KratosSelfserviceMethodsPasswordConfigMinPasswordLength field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsPasswordConfigMinPasswordLength

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsPasswordConfigMinPasswordLength(v int64)`

SetKratosSelfserviceMethodsPasswordConfigMinPasswordLength sets KratosSelfserviceMethodsPasswordConfigMinPasswordLength field to given value.

### HasKratosSelfserviceMethodsPasswordConfigMinPasswordLength

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsPasswordConfigMinPasswordLength() bool`

HasKratosSelfserviceMethodsPasswordConfigMinPasswordLength returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsPasswordEnabled

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsPasswordEnabled() bool`

GetKratosSelfserviceMethodsPasswordEnabled returns the KratosSelfserviceMethodsPasswordEnabled field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsPasswordEnabledOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsPasswordEnabledOk() (*bool, bool)`

GetKratosSelfserviceMethodsPasswordEnabledOk returns a tuple with the KratosSelfserviceMethodsPasswordEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsPasswordEnabled

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsPasswordEnabled(v bool)`

SetKratosSelfserviceMethodsPasswordEnabled sets KratosSelfserviceMethodsPasswordEnabled field to given value.

### HasKratosSelfserviceMethodsPasswordEnabled

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsPasswordEnabled() bool`

HasKratosSelfserviceMethodsPasswordEnabled returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsProfileEnabled

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsProfileEnabled() bool`

GetKratosSelfserviceMethodsProfileEnabled returns the KratosSelfserviceMethodsProfileEnabled field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsProfileEnabledOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsProfileEnabledOk() (*bool, bool)`

GetKratosSelfserviceMethodsProfileEnabledOk returns a tuple with the KratosSelfserviceMethodsProfileEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsProfileEnabled

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsProfileEnabled(v bool)`

SetKratosSelfserviceMethodsProfileEnabled sets KratosSelfserviceMethodsProfileEnabled field to given value.

### HasKratosSelfserviceMethodsProfileEnabled

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsProfileEnabled() bool`

HasKratosSelfserviceMethodsProfileEnabled returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsSamlConfigProviders

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsSamlConfigProviders() []NormalizedProjectRevisionSAMLProvider`

GetKratosSelfserviceMethodsSamlConfigProviders returns the KratosSelfserviceMethodsSamlConfigProviders field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsSamlConfigProvidersOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsSamlConfigProvidersOk() (*[]NormalizedProjectRevisionSAMLProvider, bool)`

GetKratosSelfserviceMethodsSamlConfigProvidersOk returns a tuple with the KratosSelfserviceMethodsSamlConfigProviders field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsSamlConfigProviders

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsSamlConfigProviders(v []NormalizedProjectRevisionSAMLProvider)`

SetKratosSelfserviceMethodsSamlConfigProviders sets KratosSelfserviceMethodsSamlConfigProviders field to given value.

### HasKratosSelfserviceMethodsSamlConfigProviders

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsSamlConfigProviders() bool`

HasKratosSelfserviceMethodsSamlConfigProviders returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsSamlEnabled

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsSamlEnabled() bool`

GetKratosSelfserviceMethodsSamlEnabled returns the KratosSelfserviceMethodsSamlEnabled field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsSamlEnabledOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsSamlEnabledOk() (*bool, bool)`

GetKratosSelfserviceMethodsSamlEnabledOk returns a tuple with the KratosSelfserviceMethodsSamlEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsSamlEnabled

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsSamlEnabled(v bool)`

SetKratosSelfserviceMethodsSamlEnabled sets KratosSelfserviceMethodsSamlEnabled field to given value.

### HasKratosSelfserviceMethodsSamlEnabled

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsSamlEnabled() bool`

HasKratosSelfserviceMethodsSamlEnabled returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsTotpConfigIssuer

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsTotpConfigIssuer() string`

GetKratosSelfserviceMethodsTotpConfigIssuer returns the KratosSelfserviceMethodsTotpConfigIssuer field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsTotpConfigIssuerOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsTotpConfigIssuerOk() (*string, bool)`

GetKratosSelfserviceMethodsTotpConfigIssuerOk returns a tuple with the KratosSelfserviceMethodsTotpConfigIssuer field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsTotpConfigIssuer

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsTotpConfigIssuer(v string)`

SetKratosSelfserviceMethodsTotpConfigIssuer sets KratosSelfserviceMethodsTotpConfigIssuer field to given value.

### HasKratosSelfserviceMethodsTotpConfigIssuer

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsTotpConfigIssuer() bool`

HasKratosSelfserviceMethodsTotpConfigIssuer returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsTotpEnabled

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsTotpEnabled() bool`

GetKratosSelfserviceMethodsTotpEnabled returns the KratosSelfserviceMethodsTotpEnabled field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsTotpEnabledOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsTotpEnabledOk() (*bool, bool)`

GetKratosSelfserviceMethodsTotpEnabledOk returns a tuple with the KratosSelfserviceMethodsTotpEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsTotpEnabled

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsTotpEnabled(v bool)`

SetKratosSelfserviceMethodsTotpEnabled sets KratosSelfserviceMethodsTotpEnabled field to given value.

### HasKratosSelfserviceMethodsTotpEnabled

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsTotpEnabled() bool`

HasKratosSelfserviceMethodsTotpEnabled returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsWebauthnConfigPasswordless

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsWebauthnConfigPasswordless() bool`

GetKratosSelfserviceMethodsWebauthnConfigPasswordless returns the KratosSelfserviceMethodsWebauthnConfigPasswordless field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsWebauthnConfigPasswordlessOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsWebauthnConfigPasswordlessOk() (*bool, bool)`

GetKratosSelfserviceMethodsWebauthnConfigPasswordlessOk returns a tuple with the KratosSelfserviceMethodsWebauthnConfigPasswordless field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsWebauthnConfigPasswordless

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsWebauthnConfigPasswordless(v bool)`

SetKratosSelfserviceMethodsWebauthnConfigPasswordless sets KratosSelfserviceMethodsWebauthnConfigPasswordless field to given value.

### HasKratosSelfserviceMethodsWebauthnConfigPasswordless

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsWebauthnConfigPasswordless() bool`

HasKratosSelfserviceMethodsWebauthnConfigPasswordless returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsWebauthnConfigRpDisplayName

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsWebauthnConfigRpDisplayName() string`

GetKratosSelfserviceMethodsWebauthnConfigRpDisplayName returns the KratosSelfserviceMethodsWebauthnConfigRpDisplayName field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsWebauthnConfigRpDisplayNameOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsWebauthnConfigRpDisplayNameOk() (*string, bool)`

GetKratosSelfserviceMethodsWebauthnConfigRpDisplayNameOk returns a tuple with the KratosSelfserviceMethodsWebauthnConfigRpDisplayName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsWebauthnConfigRpDisplayName

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsWebauthnConfigRpDisplayName(v string)`

SetKratosSelfserviceMethodsWebauthnConfigRpDisplayName sets KratosSelfserviceMethodsWebauthnConfigRpDisplayName field to given value.

### HasKratosSelfserviceMethodsWebauthnConfigRpDisplayName

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsWebauthnConfigRpDisplayName() bool`

HasKratosSelfserviceMethodsWebauthnConfigRpDisplayName returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsWebauthnConfigRpIcon

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsWebauthnConfigRpIcon() string`

GetKratosSelfserviceMethodsWebauthnConfigRpIcon returns the KratosSelfserviceMethodsWebauthnConfigRpIcon field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsWebauthnConfigRpIconOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsWebauthnConfigRpIconOk() (*string, bool)`

GetKratosSelfserviceMethodsWebauthnConfigRpIconOk returns a tuple with the KratosSelfserviceMethodsWebauthnConfigRpIcon field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsWebauthnConfigRpIcon

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsWebauthnConfigRpIcon(v string)`

SetKratosSelfserviceMethodsWebauthnConfigRpIcon sets KratosSelfserviceMethodsWebauthnConfigRpIcon field to given value.

### HasKratosSelfserviceMethodsWebauthnConfigRpIcon

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsWebauthnConfigRpIcon() bool`

HasKratosSelfserviceMethodsWebauthnConfigRpIcon returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsWebauthnConfigRpId

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsWebauthnConfigRpId() string`

GetKratosSelfserviceMethodsWebauthnConfigRpId returns the KratosSelfserviceMethodsWebauthnConfigRpId field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsWebauthnConfigRpIdOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsWebauthnConfigRpIdOk() (*string, bool)`

GetKratosSelfserviceMethodsWebauthnConfigRpIdOk returns a tuple with the KratosSelfserviceMethodsWebauthnConfigRpId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsWebauthnConfigRpId

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsWebauthnConfigRpId(v string)`

SetKratosSelfserviceMethodsWebauthnConfigRpId sets KratosSelfserviceMethodsWebauthnConfigRpId field to given value.

### HasKratosSelfserviceMethodsWebauthnConfigRpId

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsWebauthnConfigRpId() bool`

HasKratosSelfserviceMethodsWebauthnConfigRpId returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsWebauthnConfigRpOrigins

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsWebauthnConfigRpOrigins() []string`

GetKratosSelfserviceMethodsWebauthnConfigRpOrigins returns the KratosSelfserviceMethodsWebauthnConfigRpOrigins field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsWebauthnConfigRpOriginsOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsWebauthnConfigRpOriginsOk() (*[]string, bool)`

GetKratosSelfserviceMethodsWebauthnConfigRpOriginsOk returns a tuple with the KratosSelfserviceMethodsWebauthnConfigRpOrigins field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsWebauthnConfigRpOrigins

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsWebauthnConfigRpOrigins(v []string)`

SetKratosSelfserviceMethodsWebauthnConfigRpOrigins sets KratosSelfserviceMethodsWebauthnConfigRpOrigins field to given value.

### HasKratosSelfserviceMethodsWebauthnConfigRpOrigins

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsWebauthnConfigRpOrigins() bool`

HasKratosSelfserviceMethodsWebauthnConfigRpOrigins returns a boolean if a field has been set.

### GetKratosSelfserviceMethodsWebauthnEnabled

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsWebauthnEnabled() bool`

GetKratosSelfserviceMethodsWebauthnEnabled returns the KratosSelfserviceMethodsWebauthnEnabled field if non-nil, zero value otherwise.

### GetKratosSelfserviceMethodsWebauthnEnabledOk

`func (o *NormalizedProjectRevision) GetKratosSelfserviceMethodsWebauthnEnabledOk() (*bool, bool)`

GetKratosSelfserviceMethodsWebauthnEnabledOk returns a tuple with the KratosSelfserviceMethodsWebauthnEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSelfserviceMethodsWebauthnEnabled

`func (o *NormalizedProjectRevision) SetKratosSelfserviceMethodsWebauthnEnabled(v bool)`

SetKratosSelfserviceMethodsWebauthnEnabled sets KratosSelfserviceMethodsWebauthnEnabled field to given value.

### HasKratosSelfserviceMethodsWebauthnEnabled

`func (o *NormalizedProjectRevision) HasKratosSelfserviceMethodsWebauthnEnabled() bool`

HasKratosSelfserviceMethodsWebauthnEnabled returns a boolean if a field has been set.

### GetKratosSessionCookiePersistent

`func (o *NormalizedProjectRevision) GetKratosSessionCookiePersistent() bool`

GetKratosSessionCookiePersistent returns the KratosSessionCookiePersistent field if non-nil, zero value otherwise.

### GetKratosSessionCookiePersistentOk

`func (o *NormalizedProjectRevision) GetKratosSessionCookiePersistentOk() (*bool, bool)`

GetKratosSessionCookiePersistentOk returns a tuple with the KratosSessionCookiePersistent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSessionCookiePersistent

`func (o *NormalizedProjectRevision) SetKratosSessionCookiePersistent(v bool)`

SetKratosSessionCookiePersistent sets KratosSessionCookiePersistent field to given value.

### HasKratosSessionCookiePersistent

`func (o *NormalizedProjectRevision) HasKratosSessionCookiePersistent() bool`

HasKratosSessionCookiePersistent returns a boolean if a field has been set.

### GetKratosSessionCookieSameSite

`func (o *NormalizedProjectRevision) GetKratosSessionCookieSameSite() string`

GetKratosSessionCookieSameSite returns the KratosSessionCookieSameSite field if non-nil, zero value otherwise.

### GetKratosSessionCookieSameSiteOk

`func (o *NormalizedProjectRevision) GetKratosSessionCookieSameSiteOk() (*string, bool)`

GetKratosSessionCookieSameSiteOk returns a tuple with the KratosSessionCookieSameSite field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSessionCookieSameSite

`func (o *NormalizedProjectRevision) SetKratosSessionCookieSameSite(v string)`

SetKratosSessionCookieSameSite sets KratosSessionCookieSameSite field to given value.

### HasKratosSessionCookieSameSite

`func (o *NormalizedProjectRevision) HasKratosSessionCookieSameSite() bool`

HasKratosSessionCookieSameSite returns a boolean if a field has been set.

### GetKratosSessionLifespan

`func (o *NormalizedProjectRevision) GetKratosSessionLifespan() string`

GetKratosSessionLifespan returns the KratosSessionLifespan field if non-nil, zero value otherwise.

### GetKratosSessionLifespanOk

`func (o *NormalizedProjectRevision) GetKratosSessionLifespanOk() (*string, bool)`

GetKratosSessionLifespanOk returns a tuple with the KratosSessionLifespan field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSessionLifespan

`func (o *NormalizedProjectRevision) SetKratosSessionLifespan(v string)`

SetKratosSessionLifespan sets KratosSessionLifespan field to given value.

### HasKratosSessionLifespan

`func (o *NormalizedProjectRevision) HasKratosSessionLifespan() bool`

HasKratosSessionLifespan returns a boolean if a field has been set.

### GetKratosSessionWhoamiRequiredAal

`func (o *NormalizedProjectRevision) GetKratosSessionWhoamiRequiredAal() string`

GetKratosSessionWhoamiRequiredAal returns the KratosSessionWhoamiRequiredAal field if non-nil, zero value otherwise.

### GetKratosSessionWhoamiRequiredAalOk

`func (o *NormalizedProjectRevision) GetKratosSessionWhoamiRequiredAalOk() (*string, bool)`

GetKratosSessionWhoamiRequiredAalOk returns a tuple with the KratosSessionWhoamiRequiredAal field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSessionWhoamiRequiredAal

`func (o *NormalizedProjectRevision) SetKratosSessionWhoamiRequiredAal(v string)`

SetKratosSessionWhoamiRequiredAal sets KratosSessionWhoamiRequiredAal field to given value.

### HasKratosSessionWhoamiRequiredAal

`func (o *NormalizedProjectRevision) HasKratosSessionWhoamiRequiredAal() bool`

HasKratosSessionWhoamiRequiredAal returns a boolean if a field has been set.

### GetKratosSessionWhoamiRules

`func (o *NormalizedProjectRevision) GetKratosSessionWhoamiRules() []NormalizedProjectRevisionSessionRiskRule`

GetKratosSessionWhoamiRules returns the KratosSessionWhoamiRules field if non-nil, zero value otherwise.

### GetKratosSessionWhoamiRulesOk

`func (o *NormalizedProjectRevision) GetKratosSessionWhoamiRulesOk() (*[]NormalizedProjectRevisionSessionRiskRule, bool)`

GetKratosSessionWhoamiRulesOk returns a tuple with the KratosSessionWhoamiRules field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSessionWhoamiRules

`func (o *NormalizedProjectRevision) SetKratosSessionWhoamiRules(v []NormalizedProjectRevisionSessionRiskRule)`

SetKratosSessionWhoamiRules sets KratosSessionWhoamiRules field to given value.

### HasKratosSessionWhoamiRules

`func (o *NormalizedProjectRevision) HasKratosSessionWhoamiRules() bool`

HasKratosSessionWhoamiRules returns a boolean if a field has been set.

### GetKratosSessionWhoamiTokenizerTemplates

`func (o *NormalizedProjectRevision) GetKratosSessionWhoamiTokenizerTemplates() []NormalizedProjectRevisionTokenizerTemplate`

GetKratosSessionWhoamiTokenizerTemplates returns the KratosSessionWhoamiTokenizerTemplates field if non-nil, zero value otherwise.

### GetKratosSessionWhoamiTokenizerTemplatesOk

`func (o *NormalizedProjectRevision) GetKratosSessionWhoamiTokenizerTemplatesOk() (*[]NormalizedProjectRevisionTokenizerTemplate, bool)`

GetKratosSessionWhoamiTokenizerTemplatesOk returns a tuple with the KratosSessionWhoamiTokenizerTemplates field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKratosSessionWhoamiTokenizerTemplates

`func (o *NormalizedProjectRevision) SetKratosSessionWhoamiTokenizerTemplates(v []NormalizedProjectRevisionTokenizerTemplate)`

SetKratosSessionWhoamiTokenizerTemplates sets KratosSessionWhoamiTokenizerTemplates field to given value.

### HasKratosSessionWhoamiTokenizerTemplates

`func (o *NormalizedProjectRevision) HasKratosSessionWhoamiTokenizerTemplates() bool`

HasKratosSessionWhoamiTokenizerTemplates returns a boolean if a field has been set.

### GetName

`func (o *NormalizedProjectRevision) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *NormalizedProjectRevision) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *NormalizedProjectRevision) SetName(v string)`

SetName sets Name field to given value.


### GetOrganizations

`func (o *NormalizedProjectRevision) GetOrganizations() []Organization`

GetOrganizations returns the Organizations field if non-nil, zero value otherwise.

### GetOrganizationsOk

`func (o *NormalizedProjectRevision) GetOrganizationsOk() (*[]Organization, bool)`

GetOrganizationsOk returns a tuple with the Organizations field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganizations

`func (o *NormalizedProjectRevision) SetOrganizations(v []Organization)`

SetOrganizations sets Organizations field to given value.

### HasOrganizations

`func (o *NormalizedProjectRevision) HasOrganizations() bool`

HasOrganizations returns a boolean if a field has been set.

### GetProjectId

`func (o *NormalizedProjectRevision) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *NormalizedProjectRevision) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *NormalizedProjectRevision) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.

### HasProjectId

`func (o *NormalizedProjectRevision) HasProjectId() bool`

HasProjectId returns a boolean if a field has been set.

### GetProjectRevisionHooks

`func (o *NormalizedProjectRevision) GetProjectRevisionHooks() []NormalizedProjectRevisionHook`

GetProjectRevisionHooks returns the ProjectRevisionHooks field if non-nil, zero value otherwise.

### GetProjectRevisionHooksOk

`func (o *NormalizedProjectRevision) GetProjectRevisionHooksOk() (*[]NormalizedProjectRevisionHook, bool)`

GetProjectRevisionHooksOk returns a tuple with the ProjectRevisionHooks field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectRevisionHooks

`func (o *NormalizedProjectRevision) SetProjectRevisionHooks(v []NormalizedProjectRevisionHook)`

SetProjectRevisionHooks sets ProjectRevisionHooks field to given value.

### HasProjectRevisionHooks

`func (o *NormalizedProjectRevision) HasProjectRevisionHooks() bool`

HasProjectRevisionHooks returns a boolean if a field has been set.

### GetScimClients

`func (o *NormalizedProjectRevision) GetScimClients() []NormalizedProjectRevisionScimClient`

GetScimClients returns the ScimClients field if non-nil, zero value otherwise.

### GetScimClientsOk

`func (o *NormalizedProjectRevision) GetScimClientsOk() (*[]NormalizedProjectRevisionScimClient, bool)`

GetScimClientsOk returns a tuple with the ScimClients field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScimClients

`func (o *NormalizedProjectRevision) SetScimClients(v []NormalizedProjectRevisionScimClient)`

SetScimClients sets ScimClients field to given value.

### HasScimClients

`func (o *NormalizedProjectRevision) HasScimClients() bool`

HasScimClients returns a boolean if a field has been set.

### GetServeAdminCorsAllowedOrigins

`func (o *NormalizedProjectRevision) GetServeAdminCorsAllowedOrigins() []string`

GetServeAdminCorsAllowedOrigins returns the ServeAdminCorsAllowedOrigins field if non-nil, zero value otherwise.

### GetServeAdminCorsAllowedOriginsOk

`func (o *NormalizedProjectRevision) GetServeAdminCorsAllowedOriginsOk() (*[]string, bool)`

GetServeAdminCorsAllowedOriginsOk returns a tuple with the ServeAdminCorsAllowedOrigins field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServeAdminCorsAllowedOrigins

`func (o *NormalizedProjectRevision) SetServeAdminCorsAllowedOrigins(v []string)`

SetServeAdminCorsAllowedOrigins sets ServeAdminCorsAllowedOrigins field to given value.

### HasServeAdminCorsAllowedOrigins

`func (o *NormalizedProjectRevision) HasServeAdminCorsAllowedOrigins() bool`

HasServeAdminCorsAllowedOrigins returns a boolean if a field has been set.

### GetServeAdminCorsEnabled

`func (o *NormalizedProjectRevision) GetServeAdminCorsEnabled() bool`

GetServeAdminCorsEnabled returns the ServeAdminCorsEnabled field if non-nil, zero value otherwise.

### GetServeAdminCorsEnabledOk

`func (o *NormalizedProjectRevision) GetServeAdminCorsEnabledOk() (*bool, bool)`

GetServeAdminCorsEnabledOk returns a tuple with the ServeAdminCorsEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServeAdminCorsEnabled

`func (o *NormalizedProjectRevision) SetServeAdminCorsEnabled(v bool)`

SetServeAdminCorsEnabled sets ServeAdminCorsEnabled field to given value.

### HasServeAdminCorsEnabled

`func (o *NormalizedProjectRevision) HasServeAdminCorsEnabled() bool`

HasServeAdminCorsEnabled returns a boolean if a field has been set.

### GetServePublicCorsAllowedOrigins

`func (o *NormalizedProjectRevision) GetServePublicCorsAllowedOrigins() []string`

GetServePublicCorsAllowedOrigins returns the ServePublicCorsAllowedOrigins field if non-nil, zero value otherwise.

### GetServePublicCorsAllowedOriginsOk

`func (o *NormalizedProjectRevision) GetServePublicCorsAllowedOriginsOk() (*[]string, bool)`

GetServePublicCorsAllowedOriginsOk returns a tuple with the ServePublicCorsAllowedOrigins field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServePublicCorsAllowedOrigins

`func (o *NormalizedProjectRevision) SetServePublicCorsAllowedOrigins(v []string)`

SetServePublicCorsAllowedOrigins sets ServePublicCorsAllowedOrigins field to given value.

### HasServePublicCorsAllowedOrigins

`func (o *NormalizedProjectRevision) HasServePublicCorsAllowedOrigins() bool`

HasServePublicCorsAllowedOrigins returns a boolean if a field has been set.

### GetServePublicCorsEnabled

`func (o *NormalizedProjectRevision) GetServePublicCorsEnabled() bool`

GetServePublicCorsEnabled returns the ServePublicCorsEnabled field if non-nil, zero value otherwise.

### GetServePublicCorsEnabledOk

`func (o *NormalizedProjectRevision) GetServePublicCorsEnabledOk() (*bool, bool)`

GetServePublicCorsEnabledOk returns a tuple with the ServePublicCorsEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServePublicCorsEnabled

`func (o *NormalizedProjectRevision) SetServePublicCorsEnabled(v bool)`

SetServePublicCorsEnabled sets ServePublicCorsEnabled field to given value.

### HasServePublicCorsEnabled

`func (o *NormalizedProjectRevision) HasServePublicCorsEnabled() bool`

HasServePublicCorsEnabled returns a boolean if a field has been set.

### GetStrictSecurity

`func (o *NormalizedProjectRevision) GetStrictSecurity() bool`

GetStrictSecurity returns the StrictSecurity field if non-nil, zero value otherwise.

### GetStrictSecurityOk

`func (o *NormalizedProjectRevision) GetStrictSecurityOk() (*bool, bool)`

GetStrictSecurityOk returns a tuple with the StrictSecurity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStrictSecurity

`func (o *NormalizedProjectRevision) SetStrictSecurity(v bool)`

SetStrictSecurity sets StrictSecurity field to given value.

### HasStrictSecurity

`func (o *NormalizedProjectRevision) HasStrictSecurity() bool`

HasStrictSecurity returns a boolean if a field has been set.

### GetTalosCacheEnabled

`func (o *NormalizedProjectRevision) GetTalosCacheEnabled() bool`

GetTalosCacheEnabled returns the TalosCacheEnabled field if non-nil, zero value otherwise.

### GetTalosCacheEnabledOk

`func (o *NormalizedProjectRevision) GetTalosCacheEnabledOk() (*bool, bool)`

GetTalosCacheEnabledOk returns a tuple with the TalosCacheEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTalosCacheEnabled

`func (o *NormalizedProjectRevision) SetTalosCacheEnabled(v bool)`

SetTalosCacheEnabled sets TalosCacheEnabled field to given value.

### HasTalosCacheEnabled

`func (o *NormalizedProjectRevision) HasTalosCacheEnabled() bool`

HasTalosCacheEnabled returns a boolean if a field has been set.

### GetTalosCacheTtl

`func (o *NormalizedProjectRevision) GetTalosCacheTtl() string`

GetTalosCacheTtl returns the TalosCacheTtl field if non-nil, zero value otherwise.

### GetTalosCacheTtlOk

`func (o *NormalizedProjectRevision) GetTalosCacheTtlOk() (*string, bool)`

GetTalosCacheTtlOk returns a tuple with the TalosCacheTtl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTalosCacheTtl

`func (o *NormalizedProjectRevision) SetTalosCacheTtl(v string)`

SetTalosCacheTtl sets TalosCacheTtl field to given value.

### HasTalosCacheTtl

`func (o *NormalizedProjectRevision) HasTalosCacheTtl() bool`

HasTalosCacheTtl returns a boolean if a field has been set.

### GetTalosCredentialsApiKeysDefaultTtl

`func (o *NormalizedProjectRevision) GetTalosCredentialsApiKeysDefaultTtl() string`

GetTalosCredentialsApiKeysDefaultTtl returns the TalosCredentialsApiKeysDefaultTtl field if non-nil, zero value otherwise.

### GetTalosCredentialsApiKeysDefaultTtlOk

`func (o *NormalizedProjectRevision) GetTalosCredentialsApiKeysDefaultTtlOk() (*string, bool)`

GetTalosCredentialsApiKeysDefaultTtlOk returns a tuple with the TalosCredentialsApiKeysDefaultTtl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTalosCredentialsApiKeysDefaultTtl

`func (o *NormalizedProjectRevision) SetTalosCredentialsApiKeysDefaultTtl(v string)`

SetTalosCredentialsApiKeysDefaultTtl sets TalosCredentialsApiKeysDefaultTtl field to given value.

### HasTalosCredentialsApiKeysDefaultTtl

`func (o *NormalizedProjectRevision) HasTalosCredentialsApiKeysDefaultTtl() bool`

HasTalosCredentialsApiKeysDefaultTtl returns a boolean if a field has been set.

### GetTalosCredentialsApiKeysMaxTtl

`func (o *NormalizedProjectRevision) GetTalosCredentialsApiKeysMaxTtl() string`

GetTalosCredentialsApiKeysMaxTtl returns the TalosCredentialsApiKeysMaxTtl field if non-nil, zero value otherwise.

### GetTalosCredentialsApiKeysMaxTtlOk

`func (o *NormalizedProjectRevision) GetTalosCredentialsApiKeysMaxTtlOk() (*string, bool)`

GetTalosCredentialsApiKeysMaxTtlOk returns a tuple with the TalosCredentialsApiKeysMaxTtl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTalosCredentialsApiKeysMaxTtl

`func (o *NormalizedProjectRevision) SetTalosCredentialsApiKeysMaxTtl(v string)`

SetTalosCredentialsApiKeysMaxTtl sets TalosCredentialsApiKeysMaxTtl field to given value.

### HasTalosCredentialsApiKeysMaxTtl

`func (o *NormalizedProjectRevision) HasTalosCredentialsApiKeysMaxTtl() bool`

HasTalosCredentialsApiKeysMaxTtl returns a boolean if a field has been set.

### GetTalosCredentialsApiKeysPrefixCurrent

`func (o *NormalizedProjectRevision) GetTalosCredentialsApiKeysPrefixCurrent() string`

GetTalosCredentialsApiKeysPrefixCurrent returns the TalosCredentialsApiKeysPrefixCurrent field if non-nil, zero value otherwise.

### GetTalosCredentialsApiKeysPrefixCurrentOk

`func (o *NormalizedProjectRevision) GetTalosCredentialsApiKeysPrefixCurrentOk() (*string, bool)`

GetTalosCredentialsApiKeysPrefixCurrentOk returns a tuple with the TalosCredentialsApiKeysPrefixCurrent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTalosCredentialsApiKeysPrefixCurrent

`func (o *NormalizedProjectRevision) SetTalosCredentialsApiKeysPrefixCurrent(v string)`

SetTalosCredentialsApiKeysPrefixCurrent sets TalosCredentialsApiKeysPrefixCurrent field to given value.

### HasTalosCredentialsApiKeysPrefixCurrent

`func (o *NormalizedProjectRevision) HasTalosCredentialsApiKeysPrefixCurrent() bool`

HasTalosCredentialsApiKeysPrefixCurrent returns a boolean if a field has been set.

### GetTalosCredentialsApiKeysPrefixPublicCurrent

`func (o *NormalizedProjectRevision) GetTalosCredentialsApiKeysPrefixPublicCurrent() string`

GetTalosCredentialsApiKeysPrefixPublicCurrent returns the TalosCredentialsApiKeysPrefixPublicCurrent field if non-nil, zero value otherwise.

### GetTalosCredentialsApiKeysPrefixPublicCurrentOk

`func (o *NormalizedProjectRevision) GetTalosCredentialsApiKeysPrefixPublicCurrentOk() (*string, bool)`

GetTalosCredentialsApiKeysPrefixPublicCurrentOk returns a tuple with the TalosCredentialsApiKeysPrefixPublicCurrent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTalosCredentialsApiKeysPrefixPublicCurrent

`func (o *NormalizedProjectRevision) SetTalosCredentialsApiKeysPrefixPublicCurrent(v string)`

SetTalosCredentialsApiKeysPrefixPublicCurrent sets TalosCredentialsApiKeysPrefixPublicCurrent field to given value.

### HasTalosCredentialsApiKeysPrefixPublicCurrent

`func (o *NormalizedProjectRevision) HasTalosCredentialsApiKeysPrefixPublicCurrent() bool`

HasTalosCredentialsApiKeysPrefixPublicCurrent returns a boolean if a field has been set.

### GetTalosCredentialsApiKeysPrefixPublicRetired

`func (o *NormalizedProjectRevision) GetTalosCredentialsApiKeysPrefixPublicRetired() []string`

GetTalosCredentialsApiKeysPrefixPublicRetired returns the TalosCredentialsApiKeysPrefixPublicRetired field if non-nil, zero value otherwise.

### GetTalosCredentialsApiKeysPrefixPublicRetiredOk

`func (o *NormalizedProjectRevision) GetTalosCredentialsApiKeysPrefixPublicRetiredOk() (*[]string, bool)`

GetTalosCredentialsApiKeysPrefixPublicRetiredOk returns a tuple with the TalosCredentialsApiKeysPrefixPublicRetired field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTalosCredentialsApiKeysPrefixPublicRetired

`func (o *NormalizedProjectRevision) SetTalosCredentialsApiKeysPrefixPublicRetired(v []string)`

SetTalosCredentialsApiKeysPrefixPublicRetired sets TalosCredentialsApiKeysPrefixPublicRetired field to given value.

### HasTalosCredentialsApiKeysPrefixPublicRetired

`func (o *NormalizedProjectRevision) HasTalosCredentialsApiKeysPrefixPublicRetired() bool`

HasTalosCredentialsApiKeysPrefixPublicRetired returns a boolean if a field has been set.

### GetTalosCredentialsApiKeysPrefixRetired

`func (o *NormalizedProjectRevision) GetTalosCredentialsApiKeysPrefixRetired() []string`

GetTalosCredentialsApiKeysPrefixRetired returns the TalosCredentialsApiKeysPrefixRetired field if non-nil, zero value otherwise.

### GetTalosCredentialsApiKeysPrefixRetiredOk

`func (o *NormalizedProjectRevision) GetTalosCredentialsApiKeysPrefixRetiredOk() (*[]string, bool)`

GetTalosCredentialsApiKeysPrefixRetiredOk returns a tuple with the TalosCredentialsApiKeysPrefixRetired field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTalosCredentialsApiKeysPrefixRetired

`func (o *NormalizedProjectRevision) SetTalosCredentialsApiKeysPrefixRetired(v []string)`

SetTalosCredentialsApiKeysPrefixRetired sets TalosCredentialsApiKeysPrefixRetired field to given value.

### HasTalosCredentialsApiKeysPrefixRetired

`func (o *NormalizedProjectRevision) HasTalosCredentialsApiKeysPrefixRetired() bool`

HasTalosCredentialsApiKeysPrefixRetired returns a boolean if a field has been set.

### GetTalosCredentialsDerivedTokensDefaultTtl

`func (o *NormalizedProjectRevision) GetTalosCredentialsDerivedTokensDefaultTtl() string`

GetTalosCredentialsDerivedTokensDefaultTtl returns the TalosCredentialsDerivedTokensDefaultTtl field if non-nil, zero value otherwise.

### GetTalosCredentialsDerivedTokensDefaultTtlOk

`func (o *NormalizedProjectRevision) GetTalosCredentialsDerivedTokensDefaultTtlOk() (*string, bool)`

GetTalosCredentialsDerivedTokensDefaultTtlOk returns a tuple with the TalosCredentialsDerivedTokensDefaultTtl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTalosCredentialsDerivedTokensDefaultTtl

`func (o *NormalizedProjectRevision) SetTalosCredentialsDerivedTokensDefaultTtl(v string)`

SetTalosCredentialsDerivedTokensDefaultTtl sets TalosCredentialsDerivedTokensDefaultTtl field to given value.

### HasTalosCredentialsDerivedTokensDefaultTtl

`func (o *NormalizedProjectRevision) HasTalosCredentialsDerivedTokensDefaultTtl() bool`

HasTalosCredentialsDerivedTokensDefaultTtl returns a boolean if a field has been set.

### GetTalosCredentialsDerivedTokensJwtSigningKeyId

`func (o *NormalizedProjectRevision) GetTalosCredentialsDerivedTokensJwtSigningKeyId() string`

GetTalosCredentialsDerivedTokensJwtSigningKeyId returns the TalosCredentialsDerivedTokensJwtSigningKeyId field if non-nil, zero value otherwise.

### GetTalosCredentialsDerivedTokensJwtSigningKeyIdOk

`func (o *NormalizedProjectRevision) GetTalosCredentialsDerivedTokensJwtSigningKeyIdOk() (*string, bool)`

GetTalosCredentialsDerivedTokensJwtSigningKeyIdOk returns a tuple with the TalosCredentialsDerivedTokensJwtSigningKeyId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTalosCredentialsDerivedTokensJwtSigningKeyId

`func (o *NormalizedProjectRevision) SetTalosCredentialsDerivedTokensJwtSigningKeyId(v string)`

SetTalosCredentialsDerivedTokensJwtSigningKeyId sets TalosCredentialsDerivedTokensJwtSigningKeyId field to given value.

### HasTalosCredentialsDerivedTokensJwtSigningKeyId

`func (o *NormalizedProjectRevision) HasTalosCredentialsDerivedTokensJwtSigningKeyId() bool`

HasTalosCredentialsDerivedTokensJwtSigningKeyId returns a boolean if a field has been set.

### GetTalosCredentialsDerivedTokensJwtSigningKeysUrls

`func (o *NormalizedProjectRevision) GetTalosCredentialsDerivedTokensJwtSigningKeysUrls() []string`

GetTalosCredentialsDerivedTokensJwtSigningKeysUrls returns the TalosCredentialsDerivedTokensJwtSigningKeysUrls field if non-nil, zero value otherwise.

### GetTalosCredentialsDerivedTokensJwtSigningKeysUrlsOk

`func (o *NormalizedProjectRevision) GetTalosCredentialsDerivedTokensJwtSigningKeysUrlsOk() (*[]string, bool)`

GetTalosCredentialsDerivedTokensJwtSigningKeysUrlsOk returns a tuple with the TalosCredentialsDerivedTokensJwtSigningKeysUrls field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTalosCredentialsDerivedTokensJwtSigningKeysUrls

`func (o *NormalizedProjectRevision) SetTalosCredentialsDerivedTokensJwtSigningKeysUrls(v []string)`

SetTalosCredentialsDerivedTokensJwtSigningKeysUrls sets TalosCredentialsDerivedTokensJwtSigningKeysUrls field to given value.

### HasTalosCredentialsDerivedTokensJwtSigningKeysUrls

`func (o *NormalizedProjectRevision) HasTalosCredentialsDerivedTokensJwtSigningKeysUrls() bool`

HasTalosCredentialsDerivedTokensJwtSigningKeysUrls returns a boolean if a field has been set.

### GetTalosCredentialsDerivedTokensMacaroonPrefixCurrent

`func (o *NormalizedProjectRevision) GetTalosCredentialsDerivedTokensMacaroonPrefixCurrent() string`

GetTalosCredentialsDerivedTokensMacaroonPrefixCurrent returns the TalosCredentialsDerivedTokensMacaroonPrefixCurrent field if non-nil, zero value otherwise.

### GetTalosCredentialsDerivedTokensMacaroonPrefixCurrentOk

`func (o *NormalizedProjectRevision) GetTalosCredentialsDerivedTokensMacaroonPrefixCurrentOk() (*string, bool)`

GetTalosCredentialsDerivedTokensMacaroonPrefixCurrentOk returns a tuple with the TalosCredentialsDerivedTokensMacaroonPrefixCurrent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTalosCredentialsDerivedTokensMacaroonPrefixCurrent

`func (o *NormalizedProjectRevision) SetTalosCredentialsDerivedTokensMacaroonPrefixCurrent(v string)`

SetTalosCredentialsDerivedTokensMacaroonPrefixCurrent sets TalosCredentialsDerivedTokensMacaroonPrefixCurrent field to given value.

### HasTalosCredentialsDerivedTokensMacaroonPrefixCurrent

`func (o *NormalizedProjectRevision) HasTalosCredentialsDerivedTokensMacaroonPrefixCurrent() bool`

HasTalosCredentialsDerivedTokensMacaroonPrefixCurrent returns a boolean if a field has been set.

### GetTalosCredentialsDerivedTokensMacaroonPrefixRetired

`func (o *NormalizedProjectRevision) GetTalosCredentialsDerivedTokensMacaroonPrefixRetired() []string`

GetTalosCredentialsDerivedTokensMacaroonPrefixRetired returns the TalosCredentialsDerivedTokensMacaroonPrefixRetired field if non-nil, zero value otherwise.

### GetTalosCredentialsDerivedTokensMacaroonPrefixRetiredOk

`func (o *NormalizedProjectRevision) GetTalosCredentialsDerivedTokensMacaroonPrefixRetiredOk() (*[]string, bool)`

GetTalosCredentialsDerivedTokensMacaroonPrefixRetiredOk returns a tuple with the TalosCredentialsDerivedTokensMacaroonPrefixRetired field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTalosCredentialsDerivedTokensMacaroonPrefixRetired

`func (o *NormalizedProjectRevision) SetTalosCredentialsDerivedTokensMacaroonPrefixRetired(v []string)`

SetTalosCredentialsDerivedTokensMacaroonPrefixRetired sets TalosCredentialsDerivedTokensMacaroonPrefixRetired field to given value.

### HasTalosCredentialsDerivedTokensMacaroonPrefixRetired

`func (o *NormalizedProjectRevision) HasTalosCredentialsDerivedTokensMacaroonPrefixRetired() bool`

HasTalosCredentialsDerivedTokensMacaroonPrefixRetired returns a boolean if a field has been set.

### GetTalosCredentialsIssuer

`func (o *NormalizedProjectRevision) GetTalosCredentialsIssuer() string`

GetTalosCredentialsIssuer returns the TalosCredentialsIssuer field if non-nil, zero value otherwise.

### GetTalosCredentialsIssuerOk

`func (o *NormalizedProjectRevision) GetTalosCredentialsIssuerOk() (*string, bool)`

GetTalosCredentialsIssuerOk returns a tuple with the TalosCredentialsIssuer field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTalosCredentialsIssuer

`func (o *NormalizedProjectRevision) SetTalosCredentialsIssuer(v string)`

SetTalosCredentialsIssuer sets TalosCredentialsIssuer field to given value.

### HasTalosCredentialsIssuer

`func (o *NormalizedProjectRevision) HasTalosCredentialsIssuer() bool`

HasTalosCredentialsIssuer returns a boolean if a field has been set.

### GetTalosCredentialsIssuerRetired

`func (o *NormalizedProjectRevision) GetTalosCredentialsIssuerRetired() []string`

GetTalosCredentialsIssuerRetired returns the TalosCredentialsIssuerRetired field if non-nil, zero value otherwise.

### GetTalosCredentialsIssuerRetiredOk

`func (o *NormalizedProjectRevision) GetTalosCredentialsIssuerRetiredOk() (*[]string, bool)`

GetTalosCredentialsIssuerRetiredOk returns a tuple with the TalosCredentialsIssuerRetired field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTalosCredentialsIssuerRetired

`func (o *NormalizedProjectRevision) SetTalosCredentialsIssuerRetired(v []string)`

SetTalosCredentialsIssuerRetired sets TalosCredentialsIssuerRetired field to given value.

### HasTalosCredentialsIssuerRetired

`func (o *NormalizedProjectRevision) HasTalosCredentialsIssuerRetired() bool`

HasTalosCredentialsIssuerRetired returns a boolean if a field has been set.

### GetTalosCredentialsIssuerRetiredEntries

`func (o *NormalizedProjectRevision) GetTalosCredentialsIssuerRetiredEntries() []TalosRetiredValue`

GetTalosCredentialsIssuerRetiredEntries returns the TalosCredentialsIssuerRetiredEntries field if non-nil, zero value otherwise.

### GetTalosCredentialsIssuerRetiredEntriesOk

`func (o *NormalizedProjectRevision) GetTalosCredentialsIssuerRetiredEntriesOk() (*[]TalosRetiredValue, bool)`

GetTalosCredentialsIssuerRetiredEntriesOk returns a tuple with the TalosCredentialsIssuerRetiredEntries field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTalosCredentialsIssuerRetiredEntries

`func (o *NormalizedProjectRevision) SetTalosCredentialsIssuerRetiredEntries(v []TalosRetiredValue)`

SetTalosCredentialsIssuerRetiredEntries sets TalosCredentialsIssuerRetiredEntries field to given value.

### HasTalosCredentialsIssuerRetiredEntries

`func (o *NormalizedProjectRevision) HasTalosCredentialsIssuerRetiredEntries() bool`

HasTalosCredentialsIssuerRetiredEntries returns a boolean if a field has been set.

### GetTalosRateLimitEnabled

`func (o *NormalizedProjectRevision) GetTalosRateLimitEnabled() bool`

GetTalosRateLimitEnabled returns the TalosRateLimitEnabled field if non-nil, zero value otherwise.

### GetTalosRateLimitEnabledOk

`func (o *NormalizedProjectRevision) GetTalosRateLimitEnabledOk() (*bool, bool)`

GetTalosRateLimitEnabledOk returns a tuple with the TalosRateLimitEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTalosRateLimitEnabled

`func (o *NormalizedProjectRevision) SetTalosRateLimitEnabled(v bool)`

SetTalosRateLimitEnabled sets TalosRateLimitEnabled field to given value.

### HasTalosRateLimitEnabled

`func (o *NormalizedProjectRevision) HasTalosRateLimitEnabled() bool`

HasTalosRateLimitEnabled returns a boolean if a field has been set.

### GetTalosSecretsHmacCurrent

`func (o *NormalizedProjectRevision) GetTalosSecretsHmacCurrent() string`

GetTalosSecretsHmacCurrent returns the TalosSecretsHmacCurrent field if non-nil, zero value otherwise.

### GetTalosSecretsHmacCurrentOk

`func (o *NormalizedProjectRevision) GetTalosSecretsHmacCurrentOk() (*string, bool)`

GetTalosSecretsHmacCurrentOk returns a tuple with the TalosSecretsHmacCurrent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTalosSecretsHmacCurrent

`func (o *NormalizedProjectRevision) SetTalosSecretsHmacCurrent(v string)`

SetTalosSecretsHmacCurrent sets TalosSecretsHmacCurrent field to given value.

### HasTalosSecretsHmacCurrent

`func (o *NormalizedProjectRevision) HasTalosSecretsHmacCurrent() bool`

HasTalosSecretsHmacCurrent returns a boolean if a field has been set.

### GetTalosSecretsHmacRetired

`func (o *NormalizedProjectRevision) GetTalosSecretsHmacRetired() []string`

GetTalosSecretsHmacRetired returns the TalosSecretsHmacRetired field if non-nil, zero value otherwise.

### GetTalosSecretsHmacRetiredOk

`func (o *NormalizedProjectRevision) GetTalosSecretsHmacRetiredOk() (*[]string, bool)`

GetTalosSecretsHmacRetiredOk returns a tuple with the TalosSecretsHmacRetired field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTalosSecretsHmacRetired

`func (o *NormalizedProjectRevision) SetTalosSecretsHmacRetired(v []string)`

SetTalosSecretsHmacRetired sets TalosSecretsHmacRetired field to given value.

### HasTalosSecretsHmacRetired

`func (o *NormalizedProjectRevision) HasTalosSecretsHmacRetired() bool`

HasTalosSecretsHmacRetired returns a boolean if a field has been set.

### GetTalosSecretsHmacRetiredEntries

`func (o *NormalizedProjectRevision) GetTalosSecretsHmacRetiredEntries() []TalosRetiredValue`

GetTalosSecretsHmacRetiredEntries returns the TalosSecretsHmacRetiredEntries field if non-nil, zero value otherwise.

### GetTalosSecretsHmacRetiredEntriesOk

`func (o *NormalizedProjectRevision) GetTalosSecretsHmacRetiredEntriesOk() (*[]TalosRetiredValue, bool)`

GetTalosSecretsHmacRetiredEntriesOk returns a tuple with the TalosSecretsHmacRetiredEntries field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTalosSecretsHmacRetiredEntries

`func (o *NormalizedProjectRevision) SetTalosSecretsHmacRetiredEntries(v []TalosRetiredValue)`

SetTalosSecretsHmacRetiredEntries sets TalosSecretsHmacRetiredEntries field to given value.

### HasTalosSecretsHmacRetiredEntries

`func (o *NormalizedProjectRevision) HasTalosSecretsHmacRetiredEntries() bool`

HasTalosSecretsHmacRetiredEntries returns a boolean if a field has been set.

### GetUpdatedAt

`func (o *NormalizedProjectRevision) GetUpdatedAt() time.Time`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *NormalizedProjectRevision) GetUpdatedAtOk() (*time.Time, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *NormalizedProjectRevision) SetUpdatedAt(v time.Time)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *NormalizedProjectRevision) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


