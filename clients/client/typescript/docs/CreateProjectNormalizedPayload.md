# CreateProjectNormalizedPayload

Create project (normalized) request payload

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**account_experience_contact_url** | **string** | Holds the URL to the account experience\&#39;s Contact page. This governs the \&quot;contact_url\&quot; setting. | [optional] [default to undefined]
**account_experience_custom_translations** | [**Array&lt;RevisionAccountExperienceCustomTranslation&gt;**](RevisionAccountExperienceCustomTranslation.md) | The Account Experience\&#39;s Custom Translations  Contains all Custom Translations for this project. | [optional] [default to undefined]
**account_experience_default_locale** | **string** | Holds the default locale for the account experience. This governs the \&quot;default_locale\&quot; setting. | [optional] [default to undefined]
**account_experience_enabled_locales** | **Array&lt;string&gt;** | The Account Experience\&#39;s Enabled Locales  This governs the locales that are available in the account experience. This governs the \&quot;enabled_locales\&quot; setting. | [optional] [default to undefined]
**account_experience_favicon_dark** | **string** | Holds the URL to the account experience\&#39;s dark theme favicon (currently unused). This governs the \&quot;favicon_dark\&quot; setting. | [optional] [default to undefined]
**account_experience_favicon_light** | **string** | Holds the URL to the account experience\&#39;s favicon. This governs the \&quot;favicon_light\&quot; setting. | [optional] [default to undefined]
**account_experience_hide_ory_branding** | **boolean** | Whether to hide the Ory branding badge on the account experience. This governs the \&quot;hide_ory_branding\&quot; setting. | [optional] [default to undefined]
**account_experience_hide_registration_link** | **boolean** | Whether to hide the registration link on the account experience login card. This governs the \&quot;hide_registration_link\&quot; setting. | [optional] [default to undefined]
**account_experience_index_route_mode** | **string** | Controls what the project\&#39;s domains serve at their index route \&quot;/\&quot;.  Leave empty to answer \&quot;/\&quot; with a 404 error. Set to \&quot;default_browser_return_url\&quot; to redirect to &#x60;kratos_selfservice_default_browser_return_url&#x60;, or to \&quot;redirect\&quot; to redirect to &#x60;account_experience_index_route_redirect_url&#x60;. This governs the \&quot;index_route.mode\&quot; setting. | [optional] [default to undefined]
**account_experience_index_route_redirect_url** | **string** | The target of the index route redirect.  An absolute http(s) URL, or a path on the project\&#39;s domain such as &#x60;/ui/login&#x60;. Used when &#x60;account_experience_index_route_mode&#x60; is \&quot;redirect\&quot;. This governs the \&quot;index_route.redirect_url\&quot; setting. | [optional] [default to undefined]
**account_experience_locale_behavior** | **string** | Holds the URL to the account experience\&#39;s language behavior.  Can be one of: - &#x60;respect_accept_language&#x60;: Respect the &#x60;Accept-Language&#x60; header. - &#x60;force_default&#x60;: Force the default language. This governs the \&quot;locale_behavior\&quot; setting. | [optional] [default to undefined]
**account_experience_logo_dark** | **string** | Holds the URL to the account experience\&#39;s dark theme logo (currently unused). This governs the \&quot;logo_dark\&quot; setting. | [optional] [default to undefined]
**account_experience_logo_light** | **string** | Holds the URL to the account experience\&#39;s logo. This governs the \&quot;logo_light\&quot; setting. | [optional] [default to undefined]
**account_experience_privacy_policy_url** | **string** | Holds the URL to the account experience\&#39;s Privacy Policy page. This governs the \&quot;privacy_policy_url\&quot; setting. | [optional] [default to undefined]
**account_experience_show_last_used_method** | **boolean** | Whether to show a \&quot;Last used\&quot; badge on the social sign-in or SSO button a user chose last time on this device. This governs the \&quot;show_last_used_method\&quot; setting. | [optional] [default to undefined]
**account_experience_terms_of_service_url** | **string** | Holds the URL to the account experience\&#39;s Terms of Service page. This governs the \&quot;terms_of_service_url\&quot; setting. | [optional] [default to undefined]
**account_experience_theme_variables_dark** | **string** | Holds the URL to the account experience\&#39;s dark theme variables. This governs the \&quot;theme_variables_dark\&quot; setting. | [optional] [default to undefined]
**account_experience_theme_variables_light** | **string** | Holds the URL to the account experience\&#39;s light theme variables. This governs the \&quot;theme_variables_light\&quot; setting. | [optional] [default to undefined]
**created_at** | **string** | The Project\&#39;s Revision Creation Date | [optional] [readonly] [default to undefined]
**disable_account_experience_welcome_screen** | **boolean** | Whether to disable the account experience welcome screen, which is hosted under &#x60;/ui/welcome&#x60;. This governs the \&quot;disable_welcome_screen\&quot; setting. | [optional] [default to undefined]
**enable_ax_v2** | **boolean** | Whether the new account experience is enabled and reachable. This governs the \&quot;enable_ax_v2\&quot; setting. | [optional] [default to undefined]
**environment** | **string** | prod Production stage Staging dev Development | [default to undefined]
**feature_flags** | **{ [key: string]: boolean; }** | The project\&#39;s feature flags. Keys are catalog flag keys such as &#x60;kratos.choose_recovery_address&#x60;. Responses contain every flag with its effective value; requests may set any subset. | [optional] [default to undefined]
**home_region** | **string** | eu-central EUCentral asia-northeast AsiaNorthEast us-east USEast us-west USWest eu EU asia Asia us US global Global | [optional] [default to undefined]
**hydra_oauth2_allowed_top_level_claims** | **Array&lt;string&gt;** | A list of custom claims which are allowed to be added top level to the Access Token. They cannot override reserved claims.  This governs the \&quot;oauth2.allowed_top_level_claims\&quot; setting. | [optional] [default to undefined]
**hydra_oauth2_client_credentials_default_grant_allowed_scope** | **boolean** | Automatically grant authorized OAuth2 Scope in OAuth2 Client Credentials Flow.  Each OAuth2 Client is allowed to request a predefined OAuth2 Scope (for example &#x60;read write&#x60;). If this option is enabled, the full scope is automatically granted when performing the OAuth2 Client Credentials flow.  If disabled, the OAuth2 Client has to request the scope in the OAuth2 request by providing the &#x60;scope&#x60; query parameter.  Setting this option to true is common if you need compatibility with MITREid.  This governs the \&quot;oauth2.client_credentials.default_grant_allowed_scope\&quot; setting. | [optional] [default to undefined]
**hydra_oauth2_client_id_metadata_document_allowed_url_patterns** | **Array&lt;string&gt;** | Configures the client ID metadata document URLs Ory Hydra accepts, for example \&quot;https://app.example.com/oauth/client.json\&quot;. The host and the path match exactly, except that the last path segment may be \&quot;*\&quot; for one segment or \&quot;**\&quot; for one or more.  This governs the \&quot;oauth2.client_id_metadata_document.allowed_url_patterns\&quot; setting. | [optional] [default to undefined]
**hydra_oauth2_client_id_metadata_document_audience** | **Array&lt;string&gt;** | Configures the audiences an OAuth2 client resolved from a client ID metadata document may request, for example the URL of an MCP server.  This governs the \&quot;oauth2.client_id_metadata_document.audience\&quot; setting. | [optional] [default to undefined]
**hydra_oauth2_client_id_metadata_document_mode** | **string** | Configures which client ID metadata document URLs Ory Hydra accepts as OAuth2 client IDs. \&quot;allowlist\&quot; accepts the URLs matching the allowed URL patterns, and \&quot;open\&quot; accepts any valid URL. Leave empty or \&quot;disabled\&quot; to accept none.  This governs the \&quot;oauth2.client_id_metadata_document.mode\&quot; setting. | [optional] [default to undefined]
**hydra_oauth2_client_id_metadata_document_scope** | **Array&lt;string&gt;** | Configures the scopes an OAuth2 client resolved from a client ID metadata document may request. Leave empty to keep Ory Hydra\&#39;s default, \&quot;openid\&quot; and \&quot;offline_access\&quot;.  This governs the \&quot;oauth2.client_id_metadata_document.scope\&quot; setting. | [optional] [default to undefined]
**hydra_oauth2_device_authorization_token_polling_interval** | **string** | Configures how often a non-interactive device should poll the OAuth 2.0 Device Authorization Grant token endpoint. Purely informational — the value is reported to the device in the \&quot;interval\&quot; response field of the device authorization response. Hydra defaults to 5s when this is left empty.  This is an Enterprise feature.  This governs the \&quot;oauth2.device_authorization.token_polling_interval\&quot; setting. | [optional] [default to undefined]
**hydra_oauth2_device_authorization_user_code_entropy_preset** | **string** | Picks a preset for the OAuth 2.0 Device Authorization Grant user_code length and character set. \&quot;high\&quot; produces the longest codes (most resistant to brute force); \&quot;low\&quot; the shortest (easiest for the end user to read and enter). Leave empty to keep Hydra\&#39;s default preset.  This is an Enterprise feature.  This governs the \&quot;oauth2.device_authorization.user_code.entropy_preset\&quot; setting. | [optional] [default to undefined]
**hydra_oauth2_exclude_not_before_claim** | **boolean** | Set to true if you want to omit the &#x60;nbf&#x60; (not valid before) claim in the access token.  This governs the \&quot;oauth2.exclude_not_before_claim\&quot; setting. | [optional] [default to undefined]
**hydra_oauth2_grant_jwt_iat_optional** | **boolean** | Configures if the issued at (&#x60;iat&#x60;) claim is required in the JSON Web Token (JWT) Profile for OAuth 2.0 Client Authentication and Authorization Grants (RFC7523).  If set to &#x60;false&#x60;, the &#x60;iat&#x60; claim is required. Set this value to &#x60;true&#x60; only after careful consideration.  This governs the \&quot;oauth2.grant.jwt.iat_optional\&quot; setting. | [optional] [default to undefined]
**hydra_oauth2_grant_jwt_jti_optional** | **boolean** | Configures if the JSON Web Token ID (&#x60;jti&#x60;) claim is required in the JSON Web Token (JWT) Profile for OAuth 2.0 Client Authentication and Authorization Grants (RFC7523).  If set to &#x60;false&#x60;, the &#x60;jti&#x60; claim is required. Set this value to &#x60;true&#x60; only after careful consideration.  This governs the \&quot;oauth2.grant.jwt.jti_optional\&quot; setting. | [optional] [default to undefined]
**hydra_oauth2_grant_jwt_max_ttl** | **string** | Configures what the maximum age of a JWT assertion used in the JSON Web Token (JWT) Profile for OAuth 2.0 Client Authentication and Authorization Grants (RFC7523) can be.  This feature uses the &#x60;exp&#x60; claim and &#x60;iat&#x60; claim to calculate assertion age. Assertions exceeding the max age will be denied.  Useful as a safety measure and recommended to keep below 720h.  This governs the \&quot;oauth2.grant.jwt.max_ttl\&quot; setting. | [optional] [default to '720h']
**hydra_oauth2_grant_jwt_omit_assertion_audience** | **boolean** | Configures whether the audience (&#x60;aud&#x60;) claim from the assertion JSON Web Token (JWT) in the JWT Profile for OAuth 2.0 Client Authentication and Authorization Grants (RFC7523) is omitted from the resulting access token.  When set to &#x60;true&#x60; (the default for new projects), the audience values from the inbound assertion JWT are not granted in the access token. Set to &#x60;false&#x60; to copy the assertion audience into the access token (the legacy behavior).  This governs the \&quot;oauth2.grant.jwt.omit_assertion_audience\&quot; setting. | [optional] [default to undefined]
**hydra_oauth2_grant_refresh_token_rotation_grace_period** | **string** | Configures the OAuth2 Grant Refresh Token Rotation Grace Period  If set to &#x60;null&#x60; or &#x60;\&quot;0s\&quot;&#x60;, the graceful refresh token rotation is disabled.  This governs the \&quot;oauth2.grant.refresh_token.rotation_grace_period\&quot; setting. | [optional] [default to undefined]
**hydra_oauth2_grant_refresh_token_rotation_grace_reuse_count** | **number** | Configures the OAuth2 Grant Refresh Token Rotation Grace Reuse Count.  The maximum number of times a refresh token can be reused within the grace period. If set to &#x60;null&#x60; or &#x60;0&#x60;, the limit is disabled.  This governs the \&quot;oauth2.grant.refresh_token.rotation_grace_reuse_count\&quot; setting. | [optional] [default to undefined]
**hydra_oauth2_mirror_top_level_claims** | **boolean** | Set to false if you don\&#39;t want to mirror custom claims under \&#39;ext\&#39;.  This governs the \&quot;oauth2.mirror_top_level_claims\&quot; setting. | [optional] [default to undefined]
**hydra_oauth2_pkce_enforced** | **boolean** | Configures whether PKCE should be enforced for all OAuth2 Clients.  This governs the \&quot;oauth2.pkce.enforced\&quot; setting. | [optional] [default to undefined]
**hydra_oauth2_pkce_enforced_for_public_clients** | **boolean** | Configures whether PKCE should be enforced for OAuth2 Clients without a client secret (public clients).  This governs the \&quot;oauth2.pkce.enforced_for_public_clients\&quot; setting. | [optional] [default to undefined]
**hydra_oauth2_preserve_ext_claims** | **boolean** | Set to true to keep custom claims that are not promoted to the top level in the \&#39;ext\&#39; claim. Only applies when mirror_top_level_claims is false.  This governs the \&quot;oauth2.preserve_ext_claims\&quot; setting. | [optional] [default to undefined]
**hydra_oauth2_refresh_token_hook** | **string** | Sets the Refresh Token Hook Endpoint. If set this endpoint will be called during the OAuth2 Token Refresh grant update the OAuth2 Access Token claims.  This governs the \&quot;oauth2.refresh_token_hook\&quot; setting. | [optional] [default to undefined]
**hydra_oauth2_token_hook** | **string** | Sets the token hook endpoint for all grant types. If set it will be called while providing token to customize claims.  This governs the \&quot;oauth2.token_hook.url\&quot; setting. | [optional] [default to undefined]
**hydra_oauth2_token_prefix** | **string** | Sets a per-project Access Token, Refresh Token, and Authorization Code prefix. The literal \&quot;%s\&quot; is replaced at issuance time with the token kind: \&quot;at\&quot; (access token), \&quot;rt\&quot; (refresh token), or \&quot;ac\&quot; (authorization code). For example, \&quot;acme_%s_\&quot; yields \&quot;acme_at_…\&quot;, \&quot;acme_rt_…\&quot;, and \&quot;acme_ac_…\&quot;.  Must be a fmt.Sprintf template with exactly one \&quot;%s\&quot; substitution. The rendered prefix may contain only ASCII letters, digits, and underscores — no other \&quot;%\&quot; directives (\&quot;%d\&quot;, \&quot;%%\&quot;, positional or width-flagged verbs), no hyphens, dots, slashes, whitespace, quotes, or non-ASCII characters. Leave empty to keep the default \&quot;ory_%s_\&quot; prefix.  This is an Enterprise feature.  This governs the \&quot;oauth2.token_prefix\&quot; setting. | [optional] [default to undefined]
**hydra_oidc_dynamic_client_registration_default_audience** | **Array&lt;string&gt;** | The audience allow list assigned during OpenID Connect Dynamic Client Registration when audience is omitted or null. An explicit audience, including an empty list, takes precedence. Defaults apply only during registration.  This governs the \&quot;oidc.dynamic_client_registration.default_audience\&quot; setting. | [optional] [default to undefined]
**hydra_oidc_dynamic_client_registration_default_scope** | **Array&lt;string&gt;** | The OpenID Connect Dynamic Client Registration specification has no concept of whitelisting OAuth 2.0 Scope. If you want to expose Dynamic Client Registration, you should set the default scope enabled for newly registered clients. Keep in mind that users can overwrite this default by setting the \&quot;scope\&quot; key in the registration payload, effectively disabling the concept of whitelisted scopes.  This governs the \&quot;oidc.dynamic_client_registration.default_scope\&quot; setting. | [optional] [default to undefined]
**hydra_oidc_dynamic_client_registration_enabled** | **boolean** | Configures OpenID Connect Dynamic Client Registration.  This governs the \&quot;oidc.dynamic_client_registration.enabled\&quot; setting. | [optional] [default to undefined]
**hydra_oidc_subject_identifiers_pairwise_salt** | **string** | Configures OpenID Connect Discovery and overwrites the pairwise algorithm  This governs the \&quot;oidc.subject_identifiers.pairwise_salt\&quot; setting. | [optional] [default to undefined]
**hydra_oidc_subject_identifiers_supported_types** | **Array&lt;string&gt;** | Configures OpenID Connect Discovery and overwrites the list of Subject Identifier Algorithms to enable.  This governs the \&quot;oidc.subject_identifiers.supported_types\&quot; setting. | [optional] [default to undefined]
**hydra_secrets_cookie** | **Array&lt;string&gt;** | Configures the Ory Hydra Cookie Secret  This governs the \&quot;secrets.cookie\&quot; setting. | [optional] [default to undefined]
**hydra_secrets_pagination** | **Array&lt;string&gt;** | Configures the Ory Hydra Pagination Secret  This governs the \&quot;secrets.pagination\&quot; setting. | [optional] [default to undefined]
**hydra_secrets_system** | **Array&lt;string&gt;** | Configures the Ory Hydra System Secret  This governs the \&quot;secrets.system\&quot; setting. | [optional] [default to undefined]
**hydra_serve_cookies_same_site_legacy_workaround** | **boolean** | Configures the Ory Hydra Cookie Same Site Legacy Workaround  This governs the \&quot;serve.cookies.same_site_legacy_workaround\&quot; setting. | [optional] [default to undefined]
**hydra_serve_cookies_same_site_mode** | **string** | Configures the Ory Hydra Cookie Same Site Mode  This governs the \&quot;serve.cookies.same_site_mode\&quot; setting. | [optional] [default to undefined]
**hydra_strategies_access_token** | **string** | Defines access token type  This governs the \&quot;strategies.access_token\&quot; setting. opaque Oauth2AccessTokenStrategyOpaque jwt Oauth2AccessTokenStrategyJwt | [optional] [default to HydraStrategiesAccessTokenEnum_Opaque]
**hydra_strategies_jwt_scope_claim** | **string** | Define the claim to use as the scope in the access token.  This governs the \&quot;strategies.jwt.scope_claim\&quot; setting.  - list: The scope claim is an array of strings named &#x60;scope&#x60;: &#x60;{ \&quot;scope\&quot;: [\&quot;read\&quot;, \&quot;write\&quot;] }&#x60; - string: The scope claim is a space delimited list of strings named &#x60;scp&#x60;: &#x60;{ \&quot;scp\&quot;: \&quot;read write\&quot; }&#x60; - both: The scope claim is both a space delimited list and an array of strings named &#x60;scope&#x60; and &#x60;scp&#x60;: &#x60;{ \&quot;scope\&quot;: [\&quot;read\&quot;, \&quot;write\&quot;], \&quot;scp\&quot;: \&quot;read write\&quot; }&#x60; list OAuth2JWTScopeClaimList string OAuth2JWTScopeClaimString both OAuth2JWTScopeClaimBoth | [optional] [default to HydraStrategiesJwtScopeClaimEnum_List]
**hydra_strategies_scope** | **string** | Defines how scopes are matched. For more details have a look at https://github.com/ory/fosite#scopes  This governs the \&quot;strategies.scope\&quot; setting. exact Oauth2ScopeStrategyExact wildcard Oauth2ScopeStrategyWildcard | [optional] [default to HydraStrategiesScopeEnum_Wildcard]
**hydra_ttl_access_token** | **string** | This governs the \&quot;ttl.access_token\&quot; setting. | [optional] [default to '30m']
**hydra_ttl_auth_code** | **string** | Configures how long refresh tokens are valid.  Set to -1 for refresh tokens to never expire. This is not recommended!  This governs the \&quot;ttl.auth_code\&quot; setting. | [optional] [default to '720h']
**hydra_ttl_device_user_code** | **string** | Configures how long the device_code and user_code in the OAuth 2.0 Device Authorization Grant remain valid. Larger values mean more database storage; shorter values mean users have less time to complete the second-device verification. Hydra defaults to 10m when this is left empty.  This is an Enterprise feature.  This governs the \&quot;ttl.device_user_code\&quot; setting. | [optional] [default to undefined]
**hydra_ttl_id_token** | **string** | This governs the \&quot;ttl.id_token\&quot; setting. | [optional] [default to '30m']
**hydra_ttl_login_consent_request** | **string** | Configures how long a user login and consent flow may take.  This governs the \&quot;ttl.login_consent_request\&quot; setting. | [optional] [default to '30m']
**hydra_ttl_refresh_token** | **string** | Configures how long refresh tokens are valid.  Set to -1 for refresh tokens to never expire. This is not recommended!  This governs the \&quot;ttl.refresh_token\&quot; setting. | [optional] [default to '720h']
**hydra_urls_consent** | **string** | Sets the OAuth2 Consent Endpoint URL of the OAuth2 User Login &amp; Consent flow.  Defaults to the Ory Account Experience if left empty.  This governs the \&quot;urls.consent\&quot; setting. | [optional] [default to undefined]
**hydra_urls_device_success** | **string** | Sets the URL the user is redirected to after successfully completing the OAuth 2.0 Device Authorization Grant user verification step. Defaults to the Ory Account Experience fallback page if left empty.  This is an Enterprise feature.  This governs the \&quot;urls.device.success\&quot; setting. | [optional] [default to undefined]
**hydra_urls_device_verification** | **string** | Sets the URL of the user verification page for the OAuth 2.0 Device Authorization Grant (RFC 8628). End users are redirected to this URL to enter the user_code shown on their device. Defaults to the Ory Account Experience fallback page if left empty.  This is an Enterprise feature.  This governs the \&quot;urls.device.verification\&quot; setting. | [optional] [default to undefined]
**hydra_urls_error** | **string** | Sets the OAuth2 Error URL of the OAuth2 User Login &amp; Consent flow.  Defaults to the Ory Account Experience if left empty.  This governs the \&quot;urls.error\&quot; setting. | [optional] [default to undefined]
**hydra_urls_login** | **string** | Sets the OAuth2 Login Endpoint URL of the OAuth2 User Login &amp; Consent flow.  Defaults to the Ory Account Experience if left empty.  This governs the \&quot;urls.login\&quot; setting. | [optional] [default to undefined]
**hydra_urls_logout** | **string** | Sets the logout endpoint.  Defaults to the Ory Account Experience if left empty.  This governs the \&quot;urls.logout\&quot; setting. | [optional] [default to undefined]
**hydra_urls_post_logout_redirect** | **string** | When an OAuth2-related user agent requests to log out, they will be redirected to this url afterwards per default.  Defaults to the Ory Account Experience in development and your application in production mode when a custom domain is connected.  This governs the \&quot;urls.post_logout_redirect\&quot; setting. | [optional] [default to undefined]
**hydra_urls_registration** | **string** | Sets the OAuth2 Registration Endpoint URL of the OAuth2 User Login &amp; Consent flow.  Defaults to the Ory Account Experience if left empty.  This governs the \&quot;urls.registration\&quot; setting. | [optional] [default to undefined]
**hydra_urls_self_issuer** | **string** | This value will be used as the issuer in access and ID tokens. It must be specified and using HTTPS protocol, unless the development mode is enabled.  On the Ory Network it will be very rare that you want to modify this value. If left empty, it will default to the correct value for the Ory Network.  This governs the \&quot;urls.self.issuer\&quot; setting. | [optional] [default to undefined]
**hydra_webfinger_jwks_broadcast_keys** | **Array&lt;string&gt;** | A list of JSON Web Keys that should be exposed at that endpoint. This is usually the public key for verifying OpenID Connect ID Tokens. However, you might want to add additional keys here as well.  This governs the \&quot;webfinger.jwks.broadcast_keys\&quot; setting. | [optional] [default to undefined]
**hydra_webfinger_oidc_discovery_auth_url** | **string** | Configures OpenID Connect Discovery and overwrites the OAuth2 Authorization URL.  This governs the \&quot;webfinger.oidc_discovery.auth_url\&quot; setting. | [optional] [default to undefined]
**hydra_webfinger_oidc_discovery_client_registration_url** | **string** | Configures OpenID Connect Discovery and overwrites the OpenID Connect Dynamic Client Registration Endpoint.  This governs the \&quot;webfinger.oidc_discovery.client_registration_url\&quot; setting. | [optional] [default to undefined]
**hydra_webfinger_oidc_discovery_device_authorization_url** | **string** | Override the OAuth 2.0 Device Authorization Endpoint URL that is advertised in the OpenID Connect discovery document (/.well-known/openid-configuration). Defaults to the project\&#39;s public base URL + /oauth2/device/auth.  This is an Enterprise feature.  This governs the \&quot;webfinger.oidc_discovery.device_authorization_url\&quot; setting. | [optional] [default to undefined]
**hydra_webfinger_oidc_discovery_jwks_url** | **string** | Configures OpenID Connect Discovery and overwrites the JWKS URL.  This governs the \&quot;webfinger.oidc_discovery.jwks_url\&quot; setting. | [optional] [default to undefined]
**hydra_webfinger_oidc_discovery_supported_claims** | **Array&lt;string&gt;** | Configures OpenID Connect Discovery and overwrites a list of supported claims to be broadcasted. Claim \&quot;sub\&quot; is always included.  This governs the \&quot;webfinger.oidc_discovery.supported_claims\&quot; setting. | [optional] [default to undefined]
**hydra_webfinger_oidc_discovery_supported_scope** | **Array&lt;string&gt;** | Configures OpenID Connect Discovery and overwrites the scope OAuth 2.0 Clients may request. Scope &#x60;offline&#x60;, &#x60;offline_access&#x60;, and &#x60;openid&#x60; are always included.  This governs the \&quot;webfinger.oidc_discovery.supported_scope\&quot; setting. | [optional] [default to undefined]
**hydra_webfinger_oidc_discovery_token_url** | **string** | Configures OpenID Connect Discovery and overwrites the OAuth2 Token URL.  This governs the \&quot;webfinger.oidc_discovery.token_url\&quot; setting. | [optional] [default to undefined]
**hydra_webfinger_oidc_discovery_userinfo_url** | **string** | Configures OpenID Connect Discovery and overwrites userinfo endpoint to be advertised at the OpenID Connect Discovery endpoint /.well-known/openid-configuration. Defaults to Ory Hydra\&#39;s userinfo endpoint at /userinfo. Set this value if you want to handle this endpoint yourself.  This governs the \&quot;webfinger.oidc_discovery.userinfo_url\&quot; setting. | [optional] [default to undefined]
**id** | **string** | The revision ID. | [optional] [readonly] [default to undefined]
**keto_feature_flags_strict_mode** | **boolean** | Configures Keto\&#39;s strict mode.  This governs the \&quot;feature_flags.strict_mode\&quot; setting. | [optional] [default to undefined]
**keto_namespace_configuration** | **string** | The Revisions\&#39; Keto Namespace Configuration  The string is a URL pointing to an OPL file with the configuration.  This governs the \&quot;namespaces.location\&quot; setting. | [optional] [default to undefined]
**keto_namespaces** | [**Array&lt;KetoNamespace&gt;**](KetoNamespace.md) |  | [optional] [default to undefined]
**keto_secrets_pagination** | **Array&lt;string&gt;** | Configures Keto\&#39;s pagination secrets.  This governs the \&quot;secrets.pagination\&quot; setting. | [optional] [default to undefined]
**keto_strict_mode_readonly** | **boolean** | When true, strict mode is locked: changes to it are rejected from any client (API, Console, config import), and the Console hides the toggle. NULL and false mean strict mode can be changed (existing projects during migration). New projects are created with this set to true, permanently enabling strict mode. This flag is backoffice metadata and is not part of the rendered Keto configuration. | [optional] [default to undefined]
**kratos_cookies_same_site** | **string** | Configures the Ory Kratos Cookie SameSite Attribute  This governs the \&quot;cookies.same_site\&quot; setting. | [optional] [default to undefined]
**kratos_courier_channels** | [**Array&lt;NormalizedProjectRevisionCourierChannel&gt;**](NormalizedProjectRevisionCourierChannel.md) |  | [optional] [default to undefined]
**kratos_courier_delivery_strategy** | **string** | The delivery strategy to use when sending emails  This governs the \&quot;courier.delivery_strategy\&quot; setting.  - &#x60;smtp&#x60;: Use SMTP server - &#x60;http&#x60;: Use the built in HTTP client to send the email to some remote service | [optional] [default to 'smtp']
**kratos_courier_http_request_config_auth_api_key_in** | **string** | The location of the API key to use in the HTTP email sending service\&#39;s authentication  - &#x60;header&#x60;: Send the key value pair as a header - &#x60;cookie&#x60;: Send the key value pair as a cookie This governs the \&quot;courier.http.request_config.auth.config.in\&quot; setting. | [optional] [default to undefined]
**kratos_courier_http_request_config_auth_api_key_name** | **string** | The name of the API key to use in the HTTP email sending service\&#39;s authentication  This governs the \&quot;courier.http.request_config.auth.config.name\&quot; setting. | [optional] [default to undefined]
**kratos_courier_http_request_config_auth_api_key_value** | **string** | The value of the API key to use in the HTTP email sending service\&#39;s authentication  This governs the \&quot;courier.http.request_config.auth.config.value\&quot; setting. | [optional] [default to undefined]
**kratos_courier_http_request_config_auth_basic_auth_password** | **string** | The password to use for basic auth in the HTTP email sending service\&#39;s authentication  This governs the \&quot;courier.http.request_config.auth.config.password\&quot; setting. | [optional] [default to undefined]
**kratos_courier_http_request_config_auth_basic_auth_user** | **string** | The user to use for basic auth in the HTTP email sending service\&#39;s authentication  This governs the \&quot;courier.http.request_config.auth.config.user\&quot; setting. | [optional] [default to undefined]
**kratos_courier_http_request_config_auth_type** | **string** | The authentication type to use while contacting the remote HTTP email sending service  This governs the \&quot;courier.http.request_config.auth.type\&quot; setting.  - &#x60;basic_auth&#x60;: Use Basic Authentication - &#x60;api_key&#x60;: Use API Key Authentication in a header or cookie | [optional] [default to 'empty (no authentication)']
**kratos_courier_http_request_config_body** | **string** | The Jsonnet template to generate the body to send to the remote HTTP email sending service  Should be valid Jsonnet and base64 encoded  This governs the \&quot;courier.http.request_config.body\&quot; setting. | [optional] [default to undefined]
**kratos_courier_http_request_config_headers** | **object** | Any additional headers to send to the remote HTTP email sending service  This governs the \&quot;courier.http.request_config.headers\&quot; setting. | [optional] [default to undefined]
**kratos_courier_http_request_config_method** | **string** | The http METHOD to use when calling the remote HTTP email sending service  This governs the \&quot;courier.http.request_config.method\&quot; setting. | [optional] [default to 'POST']
**kratos_courier_http_request_config_url** | **string** | The URL of the remote HTTP email sending service  This governs the \&quot;courier.http.request_config.url\&quot; setting. | [optional] [default to undefined]
**kratos_courier_smtp_connection_uri** | **string** | Configures the Ory Kratos SMTP Connection URI  This governs the \&quot;courier.smtp.connection_uri\&quot; setting. | [optional] [default to undefined]
**kratos_courier_smtp_from_address** | **string** | Configures the Ory Kratos SMTP From Address  This governs the \&quot;courier.smtp.from_address\&quot; setting. | [optional] [default to undefined]
**kratos_courier_smtp_from_name** | **string** | Configures the Ory Kratos SMTP From Name  This governs the \&quot;courier.smtp.from_name\&quot; setting. | [optional] [default to undefined]
**kratos_courier_smtp_headers** | **object** | Configures the Ory Kratos SMTP Connection Headers  This governs the \&quot;courier.smtp.headers\&quot; setting. | [optional] [default to undefined]
**kratos_courier_smtp_local_name** | **string** | Configures the local_name to use in SMTP connections  This governs the \&quot;courier.smtp.local_name\&quot; setting. | [optional] [default to undefined]
**kratos_courier_templates_login_code_valid_email_body_html** | **string** | Configures the Ory Kratos Valid Login via Code Email Body HTML Template  This governs the \&quot;courier.templates.login_code.valid.email.body.html\&quot; setting. | [optional] [default to undefined]
**kratos_courier_templates_login_code_valid_email_body_plaintext** | **string** | Configures the Ory Kratos Valid Login via Code Email Body Plaintext Template  This governs the \&quot;courier.templates.login_code.valid.email.body.plaintext\&quot; setting. | [optional] [default to undefined]
**kratos_courier_templates_login_code_valid_email_subject** | **string** | Configures the Ory Kratos Valid Login via Code Email Subject Template  This governs the \&quot;courier.templates.login_code.valid.email.subject\&quot; setting. | [optional] [default to undefined]
**kratos_courier_templates_login_code_valid_sms_body_plaintext** | **string** | Configures the Ory Kratos Valid Login via Code SMS plain text body  This governs the \&quot;courier.templates.login_code.valid.sms.body.plaintext\&quot; setting. | [optional] [default to undefined]
**kratos_courier_templates_recovery_code_invalid_email_body_html** | **string** | Configures the Ory Kratos Invalid Recovery via Code Email Body HTML Template  This governs the \&quot;courier.templates.recovery_code.invalid.email.body.html\&quot; setting. | [optional] [default to undefined]
**kratos_courier_templates_recovery_code_invalid_email_body_plaintext** | **string** | Configures the Ory Kratos Invalid Recovery via Code Email Body Plaintext Template  This governs the \&quot;courier.templates.recovery_code.invalid.email.body.plaintext\&quot; setting. | [optional] [default to undefined]
**kratos_courier_templates_recovery_code_invalid_email_subject** | **string** | Configures the Ory Kratos Invalid Recovery via Code Email Subject Template  This governs the \&quot;courier.templates.recovery_code.invalid.email.subject\&quot; setting. | [optional] [default to undefined]
**kratos_courier_templates_recovery_code_valid_email_body_html** | **string** | Configures the Ory Kratos Valid Recovery via Code Email Body HTML Template  This governs the \&quot;courier.templates.recovery_code.valid.email.body.html\&quot; setting. | [optional] [default to undefined]
**kratos_courier_templates_recovery_code_valid_email_body_plaintext** | **string** | Configures the Ory Kratos Valid Recovery via Code Email Body Plaintext Template  This governs the \&quot;courier.templates.recovery_code.valid.email.body.plaintext\&quot; setting. | [optional] [default to undefined]
**kratos_courier_templates_recovery_code_valid_email_subject** | **string** | Configures the Ory Kratos Valid Recovery via Code Email Subject Template  This governs the \&quot;courier.templates.recovery_code.valid.email.subject\&quot; setting. | [optional] [default to undefined]
**kratos_courier_templates_recovery_invalid_email_body_html** | **string** | Configures the Ory Kratos Invalid Recovery Email Body HTML Template  This governs the \&quot;courier.templates.recovery.invalid.email.body.html\&quot; setting. | [optional] [default to undefined]
**kratos_courier_templates_recovery_invalid_email_body_plaintext** | **string** | Configures the Ory Kratos Invalid Recovery Email Body Plaintext Template  This governs the \&quot;courier.templates.recovery.invalid.email.body.plaintext\&quot; setting. | [optional] [default to undefined]
**kratos_courier_templates_recovery_invalid_email_subject** | **string** | Configures the Ory Kratos Invalid Recovery Email Subject Template  This governs the \&quot;courier.templates.recovery.invalid.email.subject\&quot; setting. | [optional] [default to undefined]
**kratos_courier_templates_recovery_valid_email_body_html** | **string** | Configures the Ory Kratos Valid Recovery Email Body HTML Template  This governs the \&quot;courier.templates.recovery.valid.email.body.html\&quot; setting. | [optional] [default to undefined]
**kratos_courier_templates_recovery_valid_email_body_plaintext** | **string** | Configures the Ory Kratos Valid Recovery Email Body Plaintext Template  This governs the \&quot;courier.templates.recovery.valid.email.body.plaintext\&quot; setting. | [optional] [default to undefined]
**kratos_courier_templates_recovery_valid_email_subject** | **string** | Configures the Ory Kratos Valid Recovery Email Subject Template  This governs the \&quot;courier.templates.recovery.valid.email.subject\&quot; setting. | [optional] [default to undefined]
**kratos_courier_templates_registration_code_valid_email_body_html** | **string** | Configures the Ory Kratos Valid Registration via Code Email Body HTML Template  This governs the \&quot;courier.templates.registration_code.valid.email.body.html\&quot; setting. | [optional] [default to undefined]
**kratos_courier_templates_registration_code_valid_email_body_plaintext** | **string** | Configures the Ory Kratos Valid Registration via Code Email Body Plaintext Template  This governs the \&quot;courier.templates.registration_code.valid.email.body.plaintext\&quot; setting. | [optional] [default to undefined]
**kratos_courier_templates_registration_code_valid_email_subject** | **string** | Configures the Ory Kratos Valid Registration via Code Email Subject Template  This governs the \&quot;courier.templates.registration_code.valid.email.subject\&quot; setting. | [optional] [default to undefined]
**kratos_courier_templates_registration_code_valid_sms_body_plaintext** | **string** | Configures the Ory Kratos Valid Registration via Code SMS Body Plaintext Template  This governs the \&quot;courier.templates.registration_code.valid.sms.body.plaintext\&quot; setting. | [optional] [default to undefined]
**kratos_courier_templates_verifiable_address_changed_email_body_html** | **string** | Configures the Ory Kratos Verifiable Address Changed Email Body HTML Template  This governs the \&quot;courier.templates.verifiable_address_changed.email.body.html\&quot; setting. | [optional] [default to undefined]
**kratos_courier_templates_verifiable_address_changed_email_body_plaintext** | **string** | Configures the Ory Kratos Verifiable Address Changed Email Body Plaintext Template  This governs the \&quot;courier.templates.verifiable_address_changed.email.body.plaintext\&quot; setting. | [optional] [default to undefined]
**kratos_courier_templates_verifiable_address_changed_email_subject** | **string** | Configures the Ory Kratos Verifiable Address Changed Email Subject Template  This governs the \&quot;courier.templates.verifiable_address_changed.email.subject\&quot; setting. | [optional] [default to undefined]
**kratos_courier_templates_verifiable_address_changed_sms_body_plaintext** | **string** | Configures the Ory Kratos Verifiable Address Changed SMS Body Plaintext Template  This governs the \&quot;courier.templates.verifiable_address_changed.sms.body.plaintext\&quot; setting. | [optional] [default to undefined]
**kratos_courier_templates_verification_code_invalid_email_body_html** | **string** | Configures the Ory Kratos Invalid Verification via Code Email Body HTML Template  This governs the \&quot;courier.templates.verification_code.invalid.email.body.html\&quot; setting. | [optional] [default to undefined]
**kratos_courier_templates_verification_code_invalid_email_body_plaintext** | **string** | Configures the Ory Kratos Invalid Verification via Code Email Body Plaintext Template  This governs the \&quot;courier.templates.verification_code.invalid.email.body.plaintext\&quot; setting. | [optional] [default to undefined]
**kratos_courier_templates_verification_code_invalid_email_subject** | **string** | Configures the Ory Kratos Invalid Verification via Code Email Subject Template  This governs the \&quot;courier.templates.verification_code.invalid.email.subject\&quot; setting. | [optional] [default to undefined]
**kratos_courier_templates_verification_code_valid_email_body_html** | **string** | Configures the Ory Kratos Valid Verification via Code Email Body HTML Template  This governs the \&quot;courier.templates.verification_code.valid.email.body.html\&quot; setting. | [optional] [default to undefined]
**kratos_courier_templates_verification_code_valid_email_body_plaintext** | **string** | Configures the Ory Kratos Valid Verification via Code Email Body Plaintext Template  This governs the \&quot;courier.templates.verification_code.valid.email.body.plaintext\&quot; setting. | [optional] [default to undefined]
**kratos_courier_templates_verification_code_valid_email_subject** | **string** | Configures the Ory Kratos Valid Verification via Code Email Subject Template  This governs the \&quot;courier.templates.verification_code.valid.email.subject\&quot; setting. | [optional] [default to undefined]
**kratos_courier_templates_verification_code_valid_sms_body_plaintext** | **string** | Configures the Ory Kratos Valid Verification via Code SMS Body Plaintext  This governs the \&quot;courier.templates.verification_code.valid.sms.body.plaintext\&quot; setting. | [optional] [default to undefined]
**kratos_courier_templates_verification_invalid_email_body_html** | **string** | Configures the Ory Kratos Invalid Verification Email Body HTML Template  This governs the \&quot;courier.templates.verification.invalid.email.body.html\&quot; setting. | [optional] [default to undefined]
**kratos_courier_templates_verification_invalid_email_body_plaintext** | **string** | Configures the Ory Kratos Invalid Verification Email Body Plaintext Template  This governs the \&quot;courier.templates.verification.invalid.email.body.plaintext\&quot; setting. | [optional] [default to undefined]
**kratos_courier_templates_verification_invalid_email_subject** | **string** | Configures the Ory Kratos Invalid Verification Email Subject Template  This governs the \&quot;courier.templates.verification.invalid.email.subject\&quot; setting. | [optional] [default to undefined]
**kratos_courier_templates_verification_valid_email_body_html** | **string** | Configures the Ory Kratos Valid Verification Email Body HTML Template  This governs the \&quot;courier.templates.verification.valid.email.body.html\&quot; setting. | [optional] [default to undefined]
**kratos_courier_templates_verification_valid_email_body_plaintext** | **string** | Configures the Ory Kratos Valid Verification Email Body Plaintext Template  This governs the \&quot;courier.templates.verification.valid.email.body.plaintext\&quot; setting. | [optional] [default to undefined]
**kratos_courier_templates_verification_valid_email_subject** | **string** | Configures the Ory Kratos Valid Verification Email Subject Template  This governs the \&quot;courier.templates.verification.valid.email.subject\&quot; setting. | [optional] [default to undefined]
**kratos_feature_flags_cacheable_sessions** | **boolean** | Configures the Ory Kratos Session caching feature flag  This governs the \&quot;feature_flags.cacheable_sessions\&quot; setting. | [optional] [default to undefined]
**kratos_feature_flags_cacheable_sessions_max_age** | **string** | Configures the Ory Kratos Session caching max-age feature flag  This governs the \&quot;feature_flags.cacheable_sessions_max_age\&quot; setting. | [optional] [default to undefined]
**kratos_feature_flags_choose_recovery_address** | **boolean** | This governs the \&quot;feature_flags.choose_recovery_address\&quot; setting. | [optional] [default to undefined]
**kratos_feature_flags_faster_session_extend** | **boolean** | Configures the Ory Kratos Faster Session Extend setting  If enabled allows faster session extension by skipping the session lookup and returning 204 instead of 200. Disabling this feature will be deprecated in the future.  This governs the \&quot;feature_flags.faster_session_extend\&quot; setting. | [optional] [default to undefined]
**kratos_feature_flags_legacy_continue_with_verification_ui** | **boolean** | Always include show_verification_ui in continue_with  If true, restores the legacy behavior of always including &#x60;show_verification_ui&#x60; in the registration flow\&#39;s &#x60;continue_with&#x60; when verification is enabled. If set to false, &#x60;show_verification_ui&#x60; is only set in &#x60;continue_with&#x60; if the &#x60;show_verification_ui&#x60; hook is used. This flag will be removed in the future.  This governs the \&quot;feature_flags.legacy_continue_with_verification_ui\&quot; setting. | [optional] [default to undefined]
**kratos_feature_flags_legacy_oidc_registration_node_group** | **boolean** | Controls whether the UI nodes in an OIDC registration flow have group \&quot;oidc\&quot; in case required fields are not returned by the OIDC provider.  If set to true, the UI nodes will have group \&quot;oidc\&quot; and the flow will be considered successful if the user completes the flow. This is the legacy behavior.  This governs the \&quot;feature_flags.legacy_oidc_registration_node_group\&quot; setting. | [optional] [default to undefined]
**kratos_feature_flags_legacy_require_verified_login_error** | **boolean** | Return a form error if the login identifier is not verified  If true, the login flow will return a form error if the login identifier is not verified, which restores legacy behavior. If this value is false, the &#x60;continue_with&#x60; array will contain a &#x60;show_verification_ui&#x60; hook instead.  This flag is deprecated and will be removed in the future.  This governs the \&quot;feature_flags.legacy_require_verified_login_error\&quot; setting. | [optional] [default to undefined]
**kratos_feature_flags_refresh_login_choose_address** | **boolean** | Render an address picker on the code refresh login screen  If true, a code-strategy refresh (privileged re-authentication) login renders a \&quot;Send code to &lt;address&gt;\&quot; button per available code address instead of re-asking for the identifier. The identity is already fixed by the active session, so re-entering the identifier is unnecessary. It is safe to toggle this back and forth.  This governs the \&quot;feature_flags.refresh_login_choose_address\&quot; setting. | [optional] [default to undefined]
**kratos_feature_flags_use_continue_with_transitions** | **boolean** | Configures the Ory Kratos Session use_continue_with_transitions flag  This governs the \&quot;feature_flags.use_continue_with_transitions\&quot; setting. | [optional] [default to undefined]
**kratos_feature_flags_webhook_response_directives** | **boolean** | Honor flow directives in web hook responses  If true, a login &#x60;after&#x60; web hook whose &#x60;response.parse&#x60; is enabled may return &#x60;{\&quot;required_aal\&quot;:\&quot;aal2\&quot;}&#x60; to require step-up for that login. Identities without a second factor are routed to enrollment. Off by default, because a web hook that already returns a &#x60;required_aal&#x60; field has it ignored today and enabling that silently would change how existing logins end.  This governs the \&quot;feature_flags.webhook_response_directives\&quot; setting. | [optional] [default to undefined]
**kratos_identity_schemas** | [**Array&lt;NormalizedProjectRevisionIdentitySchema&gt;**](NormalizedProjectRevisionIdentitySchema.md) |  | [optional] [default to undefined]
**kratos_oauth2_provider_headers** | **object** | Configures the OAuth2 Provider Integration HTTP Headers  This governs the \&quot;oauth2_provider.headers\&quot; setting. | [optional] [default to undefined]
**kratos_oauth2_provider_override_return_to** | **boolean** | Kratos OAuth2 Provider Override Return To  Enabling this allows Kratos to set the return_to parameter automatically to the OAuth2 request URL on the login flow, allowing complex flows such as recovery to continue to the initial OAuth2 flow.  This governs the \&quot;oauth2_provider.override_return_to\&quot; setting. | [optional] [default to undefined]
**kratos_oauth2_provider_url** | **string** | The Revisions\&#39; OAuth2 Provider Integration URL  This governs the \&quot;oauth2_provider.url\&quot; setting. | [optional] [default to undefined]
**kratos_preview_default_read_consistency_level** | **string** | Configures the default read consistency level for identity APIs  The read consistency level determines the consistency guarantee for reads:  - strong (slow): The read is guaranteed to return the most recent data committed at the start of the read. - eventual (very fast): The result will return data that is about 4.8 seconds old.  Setting the default consistency level to &#x60;eventual&#x60; may cause regressions in the future as we add consistency controls to more APIs. Currently, the following APIs will be affected by this setting:  - &#x60;GET /admin/identities&#x60;  Defaults to \&quot;strong\&quot; for new and existing projects. This feature is in preview. Use with caution. This governs the \&quot;preview.default_read_consistency_level\&quot; setting. | [optional] [default to undefined]
**kratos_preview_enable_native_saml_engine** | **boolean** | Configures whether the native Ory Kratos SAML engine is enabled (preview).  This is the preview flag that gates the native SAML engine. While it is false or unset, native SAML providers are inert and the native endpoints respond with 404. In Ory Network, turning it on requires the native_saml_engine feature.  This governs the \&quot;preview.enable_native_saml_engine\&quot; setting. | [optional] [default to undefined]
**kratos_secrets_cipher** | **Array&lt;string&gt;** | Configures the Ory Kratos Cipher Secret  This governs the \&quot;secrets.cipher\&quot; setting. | [optional] [default to undefined]
**kratos_secrets_cookie** | **Array&lt;string&gt;** | Configures the Ory Kratos Cookie Secret  This governs the \&quot;secrets.cookie\&quot; setting. | [optional] [default to undefined]
**kratos_secrets_default** | **Array&lt;string&gt;** | Configures the Ory Kratos Default Secret  This governs the \&quot;secrets.default\&quot; setting. | [optional] [default to undefined]
**kratos_secrets_pagination** | **Array&lt;string&gt;** | Configures the Ory Kratos Pagination Secret  This governs the \&quot;secrets.pagination\&quot; setting. | [optional] [default to undefined]
**kratos_security_account_enumeration_mitigate** | **boolean** | Configures if account enumeration should be mitigated when using identifier first login.  This governs the \&quot;security.account_enumeration.mitigate\&quot; setting. | [optional] [default to undefined]
**kratos_security_restricted_origins** | **Array&lt;string&gt;** | Configures the Restricted Origins  Origins that may only check the session, use FedCM, and log out, such as pages that run third-party scripts. Responses to these origins never contain identity data. To let these origins read responses, also add them to the CORS allowed origins.  This governs the \&quot;security.restricted_origins\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_allowed_return_urls** | **Array&lt;string&gt;** | Configures the Ory Kratos Allowed Return URLs  This governs the \&quot;selfservice.allowed_return_urls\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_default_browser_return_url** | **string** | Configures the Ory Kratos Default Return URL  This governs the \&quot;selfservice.default_browser_return_url\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_error_ui_url** | **string** | Configures the Ory Kratos Error UI URL  This governs the \&quot;selfservice.flows.error.ui_url\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_login_after_code_default_browser_return_url** | **string** | Configures the Ory Kratos Login After Code Default Return URL  This governs the \&quot;selfservice.flows.login.after.code.default_browser_return_url\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_login_after_default_browser_return_url** | **string** | Configures the Ory Kratos Login Default Return URL  This governs the \&quot;selfservice.flows.login.after.default_browser_return_url\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_login_after_lookup_secret_default_browser_return_url** | **string** | Configures the Ory Kratos Login After Lookup Secret Default Return URL  This governs the \&quot;selfservice.flows.login.after.lookup_secret.default_browser_return_url\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_login_after_oidc_default_browser_return_url** | **string** | Configures the Ory Kratos Login After OIDC Default Return URL  This governs the \&quot;selfservice.flows.login.after.oidc.default_browser_return_url\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_login_after_passkey_default_browser_return_url** | **string** | Configures the Ory Kratos Login After Passkey Default Return URL  This governs the \&quot;selfservice.flows.login.after.passkey.default_browser_return_url\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_login_after_password_default_browser_return_url** | **string** | Configures the Ory Kratos Login After Password Default Return URL  This governs the \&quot;selfservice.flows.login.after.password.default_browser_return_url\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_login_after_totp_default_browser_return_url** | **string** | Configures the Ory Kratos Login After TOTP Default Return URL  This governs the \&quot;selfservice.flows.login.after.totp.default_browser_return_url\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_login_after_webauthn_default_browser_return_url** | **string** | Configures the Ory Kratos Login After WebAuthn Default Return URL  This governs the \&quot;selfservice.flows.login.after.webauthn.default_browser_return_url\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_login_brute_force_protection_enabled** | **boolean** | Configures whether failed sign-ins are throttled with exponential backoff  Turning it off keeps the thresholds, so it can be turned back on without entering them again. Requires an Enterprise plan.  This governs the \&quot;selfservice.flows.login.brute_force_protection.enabled\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_login_brute_force_protection_identifier_exponential_backoff_initial** | **string** | Configures the first delay for an identifier once its threshold is exceeded, for example \&quot;1s\&quot;  The delay doubles with every further failure.  This governs the \&quot;selfservice.flows.login.brute_force_protection.identifier.exponential_backoff.initial\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_login_brute_force_protection_identifier_exponential_backoff_max** | **string** | Configures the longest delay for an identifier, for example \&quot;15m\&quot;, at most \&quot;8760h\&quot;  This governs the \&quot;selfservice.flows.login.brute_force_protection.identifier.exponential_backoff.max\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_login_brute_force_protection_identifier_max_failures** | **number** | Configures how many failed sign-ins per identifier the window tolerates before delays start  This governs the \&quot;selfservice.flows.login.brute_force_protection.identifier.max_failures\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_login_brute_force_protection_identifier_window** | **string** | Configures how long the failure count of an identifier lives after its first failure, for example \&quot;5m\&quot;  This governs the \&quot;selfservice.flows.login.brute_force_protection.identifier.window\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_login_brute_force_protection_ip_exponential_backoff_initial** | **string** | Configures the first delay for a client IP once its threshold is exceeded, for example \&quot;1s\&quot;  The delay doubles with every further failure.  This governs the \&quot;selfservice.flows.login.brute_force_protection.ip.exponential_backoff.initial\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_login_brute_force_protection_ip_exponential_backoff_max** | **string** | Configures the longest delay for a client IP, for example \&quot;15m\&quot;, at most \&quot;8760h\&quot;  This governs the \&quot;selfservice.flows.login.brute_force_protection.ip.exponential_backoff.max\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_login_brute_force_protection_ip_max_failures** | **number** | Configures how many failed sign-ins per client IP the window tolerates before delays start  This governs the \&quot;selfservice.flows.login.brute_force_protection.ip.max_failures\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_login_brute_force_protection_ip_window** | **string** | Configures how long the failure count of a client IP lives after its first failure, for example \&quot;1m\&quot;  This governs the \&quot;selfservice.flows.login.brute_force_protection.ip.window\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_login_brute_force_protection_second_factor_exponential_backoff_initial** | **string** | Configures the first second-factor delay for an identity once its threshold is exceeded, for example \&quot;1s\&quot;  The delay doubles with every further failure.  This governs the \&quot;selfservice.flows.login.brute_force_protection.second_factor.exponential_backoff.initial\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_login_brute_force_protection_second_factor_exponential_backoff_max** | **string** | Configures the longest second-factor delay for an identity, for example \&quot;15m\&quot;, at most \&quot;8760h\&quot;  This governs the \&quot;selfservice.flows.login.brute_force_protection.second_factor.exponential_backoff.max\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_login_brute_force_protection_second_factor_max_failures** | **number** | Configures how many failed TOTP codes and lookup secrets per identity the window tolerates before delays start  TOTP codes and lookup secrets share one count.  This governs the \&quot;selfservice.flows.login.brute_force_protection.second_factor.max_failures\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_login_brute_force_protection_second_factor_window** | **string** | Configures how long the second-factor failure count of an identity lives after its first failure, for example \&quot;5m\&quot;  This governs the \&quot;selfservice.flows.login.brute_force_protection.second_factor.window\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_login_lifespan** | **string** | Configures the Ory Kratos Login Lifespan  This governs the \&quot;selfservice.flows.login.lifespan\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_login_style** | **string** | Configures the Ory Kratos Login Flow Style  This governs the \&quot;selfservice.flows.login.style\&quot; setting. Possible values are \&quot;unified\&quot; and \&quot;identifier_first\&quot;. | [optional] [default to undefined]
**kratos_selfservice_flows_login_ui_url** | **string** | Configures the Ory Kratos Login UI URL  This governs the \&quot;selfservice.flows.login.ui_url\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_logout_after_default_browser_return_url** | **string** | Configures the Ory Kratos Logout Default Return URL  This governs the \&quot;selfservice.flows.logout.after.default_browser_return_url\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_recovery_after_default_browser_return_url** | **string** | Configures the Ory Kratos Recovery Default Return URL  This governs the \&quot;selfservice.flows.recovery.after.default_browser_return_url\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_recovery_enabled** | **boolean** | Configures the Ory Kratos Recovery Enabled Setting  This governs the \&quot;selfservice.flows.recovery.enabled\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_recovery_lifespan** | **string** | Configures the Ory Kratos Recovery Lifespan  This governs the \&quot;selfservice.flows.recovery.lifespan\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_recovery_notify_unknown_recipients** | **boolean** | Configures whether to notify unknown recipients of a Ory Kratos recovery flow  This governs the \&quot;selfservice.flows.recovery.notify_unknown_recipients\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_recovery_ui_url** | **string** | Configures the Ory Kratos Recovery UI URL  This governs the \&quot;selfservice.flows.recovery.ui_url\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_recovery_use** | **string** | Configures the Ory Kratos Recovery strategy to use (\&quot;link\&quot; or \&quot;code\&quot;)  This governs the \&quot;selfservice.flows.recovery.use\&quot; setting. link SelfServiceMessageVerificationStrategyLink code SelfServiceMessageVerificationStrategyCode | [optional] [default to undefined]
**kratos_selfservice_flows_registration_after_code_default_browser_return_url** | **string** | Configures the Ory Kratos Registration After Code Default Return URL  This governs the \&quot;selfservice.flows.registration.after.code.default_browser_return_url\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_registration_after_default_browser_return_url** | **string** | Configures the Ory Kratos Registration Default Return URL  This governs the \&quot;selfservice.flows.registration.after.default_browser_return_url\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_registration_after_oidc_default_browser_return_url** | **string** | Configures the Ory Kratos Registration After OIDC Default Return URL  This governs the \&quot;selfservice.flows.registration.after.oidc.default_browser_return_url\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_registration_after_passkey_default_browser_return_url** | **string** | Configures the Ory Kratos Registration After Passkey Default Return URL  This governs the \&quot;selfservice.flows.registration.after.passkey.default_browser_return_url\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_registration_after_password_default_browser_return_url** | **string** | Configures the Ory Kratos Registration After Password Default Return URL  This governs the \&quot;selfservice.flows.registration.after.password.default_browser_return_url\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_registration_after_webauthn_default_browser_return_url** | **string** | Configures the Ory Kratos Registration After Webauthn Default Return URL  This governs the \&quot;selfservice.flows.registration.after.webauthn.default_browser_return_url\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_registration_enable_legacy_one_step** | **boolean** | Disable two-step registration  Two-step registration is a significantly improved sign up flow and recommended when using more than one sign up methods. To revert to one-step registration, set this to &#x60;true&#x60;.  This governs the \&quot;selfservice.flows.registration.enable_legacy_one_step\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_registration_enabled** | **boolean** | Configures the Whether Ory Kratos Registration is Enabled  This governs the \&quot;selfservice.flows.registration.enabled\&quot; setting.0 | [optional] [default to undefined]
**kratos_selfservice_flows_registration_lifespan** | **string** | Configures the Ory Kratos Registration Lifespan  This governs the \&quot;selfservice.flows.registration.lifespan\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_registration_login_hints** | **boolean** | Configures the Ory Kratos Registration Login Hints  Shows helpful information when a user tries to sign up with a duplicate account.  This governs the \&quot;selfservice.flows.registration.login_hints\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_registration_ui_url** | **string** | Configures the Ory Kratos Registration UI URL  This governs the \&quot;selfservice.flows.registration.ui_url\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_settings_after_default_browser_return_url** | **string** | Configures the Ory Kratos Settings Default Return URL  This governs the \&quot;selfservice.flows.settings.after.default_browser_return_url\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_settings_after_lookup_secret_default_browser_return_url** | **string** | Configures the Ory Kratos Settings Default Return URL After Updating Lookup Secrets  This governs the \&quot;selfservice.flows.settings.after.lookup_secret.default_browser_return_url\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_settings_after_oidc_default_browser_return_url** | **string** | Configures the Ory Kratos Settings Default Return URL After Updating Social Sign In  This governs the \&quot;selfservice.flows.settings.after.oidc.default_browser_return_url\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_settings_after_passkey_default_browser_return_url** | **string** | Configures the Ory Kratos Settings Default Return URL After Updating Passkey  This governs the \&quot;selfservice.flows.settings.after.passkey.default_browser_return_url\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_settings_after_password_default_browser_return_url** | **string** | Configures the Ory Kratos Settings Default Return URL After Updating Passwords  This governs the \&quot;selfservice.flows.settings.after.password.default_browser_return_url\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_settings_after_profile_default_browser_return_url** | **string** | Configures the Ory Kratos Settings Default Return URL After Updating Profiles  This governs the \&quot;selfservice.flows.settings.after.profile.default_browser_return_url\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_settings_after_totp_default_browser_return_url** | **string** | Configures the Ory Kratos Settings Default Return URL After Updating TOTP  This governs the \&quot;selfservice.flows.settings.after.totp.default_browser_return_url\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_settings_after_webauthn_default_browser_return_url** | **string** | Configures the Ory Kratos Settings Default Return URL After Updating WebAuthn  This governs the \&quot;selfservice.flows.settings.after.webauthn.default_browser_return_url\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_settings_lifespan** | **string** | Configures the Ory Kratos Settings Lifespan  This governs the \&quot;selfservice.flows.settings.lifespan\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_settings_privileged_session_max_age** | **string** | Configures the Ory Kratos Settings Privileged Session Max Age  This governs the \&quot;selfservice.flows.settings.privileged_session_max_age\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_settings_required_aal** | **string** | Configures the Ory Kratos Settings Required AAL  This governs the \&quot;selfservice.flows.settings.required_aal\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_settings_ui_url** | **string** | Configures the Ory Kratos Settings UI URL  This governs the \&quot;selfservice.flows.settings.ui_url\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_verification_after_default_browser_return_url** | **string** | Configures the Ory Kratos Verification Default Return URL  This governs the \&quot;selfservice.flows.verification.after.default_browser_return_url\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_verification_enabled** | **boolean** | Configures the Ory Kratos Verification Enabled Setting  This governs the \&quot;selfservice.flows.verification.enabled\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_verification_lifespan** | **string** | Configures the Ory Kratos Verification Lifespan  This governs the \&quot;selfservice.flows.verification.lifespan\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_verification_notify_unknown_recipients** | **boolean** | Configures whether to notify unknown recipients of a Ory Kratos verification flow  This governs the \&quot;selfservice.flows.verification.notify_unknown_recipients\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_verification_ui_url** | **string** | Configures the Ory Kratos Verification UI URL  This governs the \&quot;selfservice.flows.verification.ui_url\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_flows_verification_use** | **string** | Configures the Ory Kratos Strategy to use for Verification  This governs the \&quot;selfservice.flows.verification.use\&quot; setting. link SelfServiceMessageVerificationStrategyLink code SelfServiceMessageVerificationStrategyCode | [optional] [default to undefined]
**kratos_selfservice_methods_captcha_config_allowed_domains** | **Array&lt;string&gt;** | Configures the CAPTCHA allowed domains list  This governs the \&quot;selfservice.methods.captcha.config.allowed_domains\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_captcha_config_byo** | **boolean** | Configures whether to use BYO or managed widget  Reach out to your account manager to enable this feature.  This governs the \&quot;selfservice.methods.captcha.config.byo\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_captcha_config_cf_turnstile_byo_secret** | **string** | Configures the Cloudflare Turnstile site secret for Ory BYO CAPTCHA protection  The site secret is private and will be never be shared with the client. This key is write only and the value will not be returned in response to a read request.  Reach out to your account manager to enable this feature.  This governs the \&quot;selfservice.methods.captcha.config.cf_turnstile.secret\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_captcha_config_cf_turnstile_byo_sitekey** | **string** | Configures the Cloudflare Turnstile site key for Ory BYO CAPTCHA protection  The site key is public and will be shared with the client.  Reach out to your account manager to enable this feature.  This governs the \&quot;selfservice.methods.captcha.config.cf_turnstile.sitekey\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_captcha_config_cf_turnstile_secret** | **string** | Configures the Cloudflare Turnstile site secret for managed CAPTCHA protection  The site secret is private and will be never be shared with the client. This key is write only and the value will not be returned in response to a read request.  Reach out to your account manager to enable this feature.  This governs the \&quot;selfservice.methods.captcha.config.cf_turnstile.secret\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_captcha_config_cf_turnstile_sitekey** | **string** | Configures the Cloudflare Turnstile site key for managed CAPTCHA protection  The site key is public and will be shared with the client.  Reach out to your account manager to enable this feature.  This governs the \&quot;selfservice.methods.captcha.config.cf_turnstile.sitekey\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_captcha_config_legacy_inject_node** | **boolean** | Configures legacy CAPTCHA node injection behavior  Reach out to your account manager to enable this feature.  This governs the \&quot;selfservice.methods.captcha.config.legacy_inject_node\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_captcha_enabled** | **boolean** | Configures the Ory Kratos Self-Service Methods\&#39; Captcha Enabled Setting  Reach out to your account manager to enable this feature.  This governs the \&quot;selfservice.methods.captcha.enabled\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_code_config_alphabet** | **string** | Configures the characters that one-time codes sent by the code method are made of.  This governs the \&quot;selfservice.methods.code.config.alphabet\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_code_config_length** | **number** | Configures the number of characters in one-time codes sent by the code method.  This governs the \&quot;selfservice.methods.code.config.length\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_code_config_lifespan** | **string** | Configures the Ory Kratos Code Method\&#39;s lifespan  This governs the \&quot;selfservice.methods.code.config.lifespan\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_code_config_max_submissions** | **number** | Configures the maximum number of attempts to submit a one-time code in kratos.  This governs the \&quot;selfservice.methods.code.max_submissions\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_code_config_missing_credential_fallback_enabled** | **boolean** | Enables a fallback method required in certain legacy use cases.  This governs the \&quot;selfservice.methods.code.config.missing_credential_fallback_enabled\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_code_enabled** | **boolean** | Configures whether Ory Kratos Code Method is enabled  This governs the \&quot;selfservice.methods.code.enabled\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_code_mfa_enabled** | **boolean** | Configures whether the code method can be used to fulfil MFA flows  This governs the \&quot;selfservice.methods.code.mfa_enabled\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_code_mfa_via** | **string** | Configures which addresses can receive one-time codes for MFA: \&quot;any\&quot;, \&quot;email\&quot;, or \&quot;sms\&quot;.  Leave empty to allow all addresses. To enable passwordless login and MFA with the code method together, set this field to \&quot;sms\&quot; and kratos_selfservice_methods_code_passwordless_via to \&quot;email\&quot;, or the other way around.  This governs the \&quot;selfservice.methods.code.mfa_via\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_code_passwordless_enabled** | **boolean** | Configures whether Ory Kratos Passwordless should use the Code Method  This governs the \&quot;selfservice.methods.code.passwordless_enabled\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_code_passwordless_login_fallback_enabled** | **boolean** | This setting allows the code method to always login a user with code if they have registered with another authentication method such as password or social sign in.  This governs the \&quot;selfservice.methods.code.passwordless_login_fallback_enabled\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_code_passwordless_via** | **string** | Configures which addresses can receive one-time codes for passwordless login and registration: \&quot;any\&quot;, \&quot;email\&quot;, or \&quot;sms\&quot;.  Leave empty to allow all addresses. To enable passwordless login and MFA with the code method together, set this field to \&quot;email\&quot; and kratos_selfservice_methods_code_mfa_via to \&quot;sms\&quot;, or the other way around.  This governs the \&quot;selfservice.methods.code.passwordless_via\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_deviceauthn_config_android_allow_expired_factory_certificates** | **boolean** | Configures whether Ory Kratos Device authentication accepts expired certificates in Android factory attestation chains  When enabled, Android enrollment accepts expired CA certificates in factory-provisioned attestation chains that lead to a pinned Google root key. Devices launched before 2021 ship factory keyboxes whose certificates have expired but that Google documents as still trustworthy unless revoked. Revocation, signature, and leaf-validity checks still apply, and keys enrolled this way are first-class hardware-attested keys. Defaults to false.  This governs the \&quot;selfservice.methods.deviceauthn.config.android_allow_expired_factory_certificates\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_deviceauthn_config_android_app_ids** | **Array&lt;string&gt;** | Configures the allow-list of Android app signing-certificate digests that a device key may be bound to.  This governs the \&quot;selfservice.methods.deviceauthn.config.android_app_ids\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_deviceauthn_config_first_factor** | **boolean** | Configures whether device authentication may be used as the sole first factor.  When enabled, a confirmed device key with PIN or platform user verification can complete an AAL2 login in a single submission, without a password or code. Defaults to false, which keeps device keys usable only as a second factor (step-up).  This governs the \&quot;selfservice.methods.deviceauthn.config.first_factor\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_deviceauthn_config_insecure_allow_relaxed_attestation** | **boolean** | Configures whether Ory Kratos Device authentication accepts relaxed attestations for testing  Only allowed on development projects and forced off otherwise. Keys enrolled under relaxation are short-lived and refused once this is turned off.  This governs the \&quot;selfservice.methods.deviceauthn.config.insecure_allow_relaxed_attestation\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_deviceauthn_config_ios_app_ids** | **Array&lt;string&gt;** | Configures the allow-list of Apple App IDs that a device key may be bound to.  This governs the \&quot;selfservice.methods.deviceauthn.config.ios_app_ids\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_deviceauthn_config_ios_biometric_first_factor** | **boolean** | Configures whether an iOS biometric device key may be used as the sole first factor.  Apple App Attest cannot prove biometric gating, so iOS keys with \&quot;platform\&quot; user verification count as a first factor only with this explicit opt-in. Android keys are unaffected, as their user verification is attestation-verified. Defaults to false.  This governs the \&quot;selfservice.methods.deviceauthn.config.ios_biometric_first_factor\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_deviceauthn_config_pin_max_attempts** | **number** | Configures the number of consecutive wrong-PIN attempts before a device key is locked.  Defaults to 5; must be between 1 and 10. Once locked, the key\&#39;s pin_secret is invalidated and the key can no longer be used to log in until the user rotates its secret through the fallback login.  This governs the \&quot;selfservice.methods.deviceauthn.config.pin_max_attempts\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_deviceauthn_enabled** | **boolean** | Configures whether Ory Kratos Device authentication is enabled  This governs the \&quot;selfservice.methods.deviceauthn.enabled\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_link_config_base_url** | **string** | Configures the Base URL which Recovery, Verification, and Login Links Point to  It is recommended to leave this value empty. It will be appropriately configured to the best matching domain (e.g. when using custom domains) automatically.  This governs the \&quot;selfservice.methods.link.config.base_url\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_link_config_lifespan** | **string** | Configures the Ory Kratos Link Method\&#39;s lifespan  This governs the \&quot;selfservice.methods.link.config.lifespan\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_link_enabled** | **boolean** | Configures whether Ory Kratos Link Method is enabled  This governs the \&quot;selfservice.methods.link.enabled\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_lookup_secret_enabled** | **boolean** | Configures whether Ory Kratos TOTP Lookup Secret is enabled  This governs the \&quot;selfservice.methods.lookup_secret.enabled\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_oidc_config_base_redirect_uri** | **string** | Configures the Ory Kratos Third Party / OpenID Connect base redirect URI  This governs the \&quot;selfservice.methods.oidc.config.base_redirect_uri\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_oidc_config_providers** | [**Array&lt;NormalizedProjectRevisionThirdPartyProvider&gt;**](NormalizedProjectRevisionThirdPartyProvider.md) |  | [optional] [default to undefined]
**kratos_selfservice_methods_oidc_enable_auto_link_policy** | **boolean** | Configures whether Ory Kratos allows auto-linking of OIDC credentials without a subject  This governs the \&quot;selfservice.methods.oidc.enable_auto_link_policy\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_oidc_enabled** | **boolean** | Configures whether Ory Kratos Third Party / OpenID Connect Login is enabled  This governs the \&quot;selfservice.methods.oidc.enabled\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_passkey_config_aal2** | **string** | Configures when a passkey satisfies AAL2: never or if_user_verified.  This governs the \&quot;selfservice.methods.passkey.config.aal2\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_passkey_config_attestation_preference** | **string** | Configures the attestation conveyance preference for passkey registration.  This governs the \&quot;selfservice.methods.passkey.config.attestation.preference\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_passkey_config_authenticator_selection_attachment** | **string** | Configures which authenticator attachment modality is eligible for passkey registration.  This governs the \&quot;selfservice.methods.passkey.config.authenticator_selection.attachment\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_passkey_config_authenticator_selection_resident_key** | **string** | Configures whether the authenticator must create a client-side discoverable passkey.  This governs the \&quot;selfservice.methods.passkey.config.authenticator_selection.resident_key\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_passkey_config_authenticator_selection_user_verification** | **string** | Configures whether passkey ceremonies require user verification such as biometrics or a PIN.  This governs the \&quot;selfservice.methods.passkey.config.authenticator_selection.user_verification\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_passkey_config_rp_display_name** | **string** | Configures the Ory Kratos Passkey RP Display Name  This governs the \&quot;selfservice.methods.passkey.config.rp.display_name\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_passkey_config_rp_id** | **string** | Configures the Ory Kratos Passkey RP ID  This governs the \&quot;selfservice.methods.passkey.config.rp.id\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_passkey_config_rp_origins** | **Array&lt;string&gt;** | Configures the Ory Kratos Passkey RP Origins  This governs the \&quot;selfservice.methods.passkey.config.rp.origins\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_passkey_config_timeouts_login** | **string** | Configures the passkey login ceremony timeout.  This governs the \&quot;selfservice.methods.passkey.config.timeouts.login\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_passkey_config_timeouts_registration** | **string** | Configures the passkey registration ceremony timeout.  This governs the \&quot;selfservice.methods.passkey.config.timeouts.registration\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_passkey_enabled** | **boolean** | Configures whether Ory Kratos Passkey authentication is enabled  This governs the \&quot;selfservice.methods.passkey.enabled\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_password_config_haveibeenpwned_enabled** | **boolean** | Configures whether Ory Kratos Password HIBP Checks is enabled  This governs the \&quot;selfservice.methods.password.config.haveibeenpwned_enabled\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_password_config_haveibeenpwned_on_login** | **boolean** | Configures whether Ory Kratos looks up passwords in Have I Been Pwned at login  This governs the \&quot;selfservice.methods.password.config.haveibeenpwned_on_login\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_password_config_identifier_similarity_check_enabled** | **boolean** | Configures whether Ory Kratos Password should disable the similarity policy.  This governs the \&quot;selfservice.methods.password.config.identifier_similarity_check_enabled\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_password_config_ignore_network_errors** | **boolean** | Configures whether Ory Kratos Password Should ignore HIBPWND Network Errors  This governs the \&quot;selfservice.methods.password.config.ignore_network_errors\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_password_config_max_breaches** | **number** | Configures Ory Kratos Password Max Breaches Detection  This governs the \&quot;selfservice.methods.password.config.max_breaches\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_password_config_min_password_length** | **number** | Configures the minimum length of passwords.  This governs the \&quot;selfservice.methods.password.config.min_password_length\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_password_enabled** | **boolean** | Configures whether Ory Kratos Password Method is enabled  This governs the \&quot;selfservice.methods.password.enabled\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_profile_enabled** | **boolean** | Configures whether Ory Kratos Profile Method is enabled  This governs the \&quot;selfservice.methods.profile.enabled\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_saml_config_providers** | [**Array&lt;NormalizedProjectRevisionSAMLProvider&gt;**](NormalizedProjectRevisionSAMLProvider.md) |  | [optional] [default to undefined]
**kratos_selfservice_methods_saml_enabled** | **boolean** | Configures whether Ory Kratos SAML Login is enabled  This governs the \&quot;selfservice.methods.saml.enabled\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_totp_config_issuer** | **string** | Configures Ory Kratos TOTP Issuer  This governs the \&quot;selfservice.methods.totp.config.issuer\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_totp_enabled** | **boolean** | Configures whether Ory Kratos TOTP Method is enabled  This governs the \&quot;selfservice.methods.totp.enabled\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_webauthn_config_passwordless** | **boolean** | Configures whether Ory Kratos Webauthn is used for passwordless flows  This governs the \&quot;selfservice.methods.webauthn.config.passwordless\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_webauthn_config_rp_display_name** | **string** | Configures the Ory Kratos Webauthn RP Display Name  This governs the \&quot;selfservice.methods.webauthn.config.rp.display_name\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_webauthn_config_rp_icon** | **string** | Configures the Ory Kratos Webauthn RP Icon  This governs the \&quot;selfservice.methods.webauthn.config.rp.icon\&quot; setting. Deprecated: This value will be ignored due to security considerations. | [optional] [default to undefined]
**kratos_selfservice_methods_webauthn_config_rp_id** | **string** | Configures the Ory Kratos Webauthn RP ID  This governs the \&quot;selfservice.methods.webauthn.config.rp.id\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_webauthn_config_rp_origins** | **Array&lt;string&gt;** | Configures the Ory Kratos Webauthn RP Origins  This governs the \&quot;selfservice.methods.webauthn.config.rp.origins\&quot; setting. | [optional] [default to undefined]
**kratos_selfservice_methods_webauthn_enabled** | **boolean** | Configures whether Ory Kratos Webauthn is enabled  This governs the \&quot;selfservice.methods.webauthn.enabled\&quot; setting. | [optional] [default to undefined]
**kratos_session_cookie_persistent** | **boolean** | Configures the Ory Kratos Session Cookie Persistent Attribute  This governs the \&quot;session.cookie.persistent\&quot; setting. | [optional] [default to undefined]
**kratos_session_cookie_same_site** | **string** | Configures the Ory Kratos Session Cookie SameSite Attribute  This governs the \&quot;session.cookie.same_site\&quot; setting. | [optional] [default to undefined]
**kratos_session_lifespan** | **string** | Configures the Ory Kratos Session Lifespan  This governs the \&quot;session.lifespan\&quot; setting. | [optional] [default to undefined]
**kratos_session_whoami_required_aal** | **string** | Configures the Ory Kratos Session Whoami AAL requirement  This governs the \&quot;session.whoami.required_aal\&quot; setting. | [optional] [default to undefined]
**kratos_session_whoami_rules** | [**Array&lt;NormalizedProjectRevisionSessionRiskRule&gt;**](NormalizedProjectRevisionSessionRiskRule.md) | Rules evaluated on every session check. When several rules match, the strongest action wins. | [optional] [default to undefined]
**kratos_session_whoami_tokenizer_templates** | [**Array&lt;NormalizedProjectRevisionTokenizerTemplate&gt;**](NormalizedProjectRevisionTokenizerTemplate.md) |  | [optional] [default to undefined]
**name** | **string** | The project\&#39;s name. | [default to undefined]
**organizations** | [**Array&lt;Organization&gt;**](Organization.md) |  | [optional] [default to undefined]
**project_id** | **string** | The Revision\&#39;s Project ID | [optional] [default to undefined]
**project_revision_hooks** | [**Array&lt;NormalizedProjectRevisionHook&gt;**](NormalizedProjectRevisionHook.md) |  | [optional] [default to undefined]
**scim_clients** | [**Array&lt;NormalizedProjectRevisionScimClient&gt;**](NormalizedProjectRevisionScimClient.md) |  | [optional] [default to undefined]
**serve_admin_cors_allowed_origins** | **Array&lt;string&gt;** | Configures the CORS Allowed Origins on admin APIs  This governs the \&quot;serve.admin.cors.allowed_origins\&quot; setting. | [optional] [default to undefined]
**serve_admin_cors_enabled** | **boolean** | Enable CORS headers on all admin APIs  This governs the \&quot;serve.admin.cors.enabled\&quot; setting. | [optional] [default to undefined]
**serve_public_cors_allowed_origins** | **Array&lt;string&gt;** | Configures the CORS Allowed Origins on public APIs  This governs the \&quot;serve.public.cors.allowed_origins\&quot; setting. | [optional] [default to undefined]
**serve_public_cors_enabled** | **boolean** | Enable CORS headers on all public APIs  This governs the \&quot;serve.public.cors.enabled\&quot; setting. | [optional] [default to undefined]
**strict_security** | **boolean** | Whether the project should employ strict security measures. Setting this to true is recommended for going into production. | [optional] [default to undefined]
**talos_cache_enabled** | **boolean** | Talos cache enabled.  When true, API key verification results are cached. Revoked keys may be accepted until the cached entry expires. When false, every verification reads the database and revocations take effect immediately. | [optional] [default to undefined]
**talos_cache_ttl** | **string** | Talos cache TTL controls how long API key verification results are cached. | [optional] [default to undefined]
**talos_credentials_api_keys_default_ttl** | **string** | Talos API keys default TTL. | [optional] [default to undefined]
**talos_credentials_api_keys_max_ttl** | **string** | Talos API keys max TTL. | [optional] [default to undefined]
**talos_credentials_api_keys_prefix_current** | **string** | Talos API keys prefix (current). | [optional] [default to undefined]
**talos_credentials_api_keys_prefix_public_current** | **string** | Talos API keys public prefix (current). | [optional] [default to undefined]
**talos_credentials_api_keys_prefix_public_retired** | **Array&lt;string&gt;** | Talos API keys public prefix (retired).  Previously active public API key prefixes kept for verification of outstanding tokens. The first element of this list was the most recently retired active prefix. | [optional] [default to undefined]
**talos_credentials_api_keys_prefix_retired** | **Array&lt;string&gt;** | Talos API keys prefix (retired).  Previously active API key prefixes kept for verification of outstanding tokens. The first element of this list was the most recently retired active prefix. | [optional] [default to undefined]
**talos_credentials_derived_tokens_default_ttl** | **string** | Talos derived tokens default TTL (applies to both JWT and macaroon tokens). | [optional] [default to undefined]
**talos_credentials_derived_tokens_jwt_signing_key_id** | **string** | Talos derived tokens JWT signing key ID (kid). | [optional] [default to undefined]
**talos_credentials_derived_tokens_jwt_signing_keys_urls** | **Array&lt;string&gt;** | Talos derived tokens JWT signing key URLs. | [optional] [default to undefined]
**talos_credentials_derived_tokens_macaroon_prefix_current** | **string** | Talos derived tokens macaroon prefix (current). | [optional] [default to undefined]
**talos_credentials_derived_tokens_macaroon_prefix_retired** | **Array&lt;string&gt;** | Talos derived tokens macaroon prefix (retired).  Previously active macaroon prefixes kept for verification of outstanding tokens. The first element of this list was the most recently retired active prefix. | [optional] [default to undefined]
**talos_credentials_issuer** | **string** | Talos credentials issuer URL. | [optional] [default to undefined]
**talos_credentials_issuer_retired** | **Array&lt;string&gt;** | Talos credentials retired issuer URLs (deprecated).  Deprecated: values-only view of talos_credentials_issuer_retired_entries, kept so already-released SDKs that decode this field as an array of strings keep working. Reads are derived from the entries field. A full-body create or update that omits talos_credentials_issuer_retired_entries or sends null copies this list into it; otherwise writes to this field are ignored. Use talos_credentials_issuer_retired_entries instead. | [optional] [readonly] [default to undefined]
**talos_credentials_issuer_retired_entries** | [**Array&lt;TalosRetiredValue&gt;**](TalosRetiredValue.md) | TalosRetiredValues is the list of retired values — retired HMAC secrets or retired issuer URLs — for a Talos project. A retired value stays valid for verification until its optional expiry passes, so operators can bound how long an old credential keeps working after a rotation instead of keeping it forever. Legacy bare-string entries are accepted on write and normalized to the object form. | [optional] [default to undefined]
**talos_rate_limit_enabled** | **boolean** | Talos rate limit enabled.  When true, server-side rate limiting is enforced for API key verifications. | [optional] [default to undefined]
**talos_secrets_hmac_current** | **string** | TalosSecretsHMACCurrent stores the current HMAC symmetric key as a plain secret string. | [optional] [default to undefined]
**talos_secrets_hmac_retired** | **Array&lt;string&gt;** | TalosSecretsHMACRetired stores previously active HMAC symmetric keys as an array of strings (deprecated).  Deprecated: values-only view of talos_secrets_hmac_retired_entries, kept so already-released SDKs that decode this field as an array of strings keep working. It is output only and writes to it are ignored. HMAC secrets are server-managed and redacted on output, so this field is always empty on the wire. Use talos_secrets_hmac_retired_entries instead. | [optional] [readonly] [default to undefined]
**talos_secrets_hmac_retired_entries** | [**Array&lt;TalosRetiredValue&gt;**](TalosRetiredValue.md) | TalosRetiredValues is the list of retired values — retired HMAC secrets or retired issuer URLs — for a Talos project. A retired value stays valid for verification until its optional expiry passes, so operators can bound how long an old credential keeps working after a rotation instead of keeping it forever. Legacy bare-string entries are accepted on write and normalized to the object form. | [optional] [default to undefined]
**updated_at** | **string** | Last Time Project\&#39;s Revision was Updated | [optional] [readonly] [default to undefined]
**workspace_id** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { CreateProjectNormalizedPayload } from '@ory/client';

const instance: CreateProjectNormalizedPayload = {
    account_experience_contact_url,
    account_experience_custom_translations,
    account_experience_default_locale,
    account_experience_enabled_locales,
    account_experience_favicon_dark,
    account_experience_favicon_light,
    account_experience_hide_ory_branding,
    account_experience_hide_registration_link,
    account_experience_index_route_mode,
    account_experience_index_route_redirect_url,
    account_experience_locale_behavior,
    account_experience_logo_dark,
    account_experience_logo_light,
    account_experience_privacy_policy_url,
    account_experience_show_last_used_method,
    account_experience_terms_of_service_url,
    account_experience_theme_variables_dark,
    account_experience_theme_variables_light,
    created_at,
    disable_account_experience_welcome_screen,
    enable_ax_v2,
    environment,
    feature_flags,
    home_region,
    hydra_oauth2_allowed_top_level_claims,
    hydra_oauth2_client_credentials_default_grant_allowed_scope,
    hydra_oauth2_client_id_metadata_document_allowed_url_patterns,
    hydra_oauth2_client_id_metadata_document_audience,
    hydra_oauth2_client_id_metadata_document_mode,
    hydra_oauth2_client_id_metadata_document_scope,
    hydra_oauth2_device_authorization_token_polling_interval,
    hydra_oauth2_device_authorization_user_code_entropy_preset,
    hydra_oauth2_exclude_not_before_claim,
    hydra_oauth2_grant_jwt_iat_optional,
    hydra_oauth2_grant_jwt_jti_optional,
    hydra_oauth2_grant_jwt_max_ttl,
    hydra_oauth2_grant_jwt_omit_assertion_audience,
    hydra_oauth2_grant_refresh_token_rotation_grace_period,
    hydra_oauth2_grant_refresh_token_rotation_grace_reuse_count,
    hydra_oauth2_mirror_top_level_claims,
    hydra_oauth2_pkce_enforced,
    hydra_oauth2_pkce_enforced_for_public_clients,
    hydra_oauth2_preserve_ext_claims,
    hydra_oauth2_refresh_token_hook,
    hydra_oauth2_token_hook,
    hydra_oauth2_token_prefix,
    hydra_oidc_dynamic_client_registration_default_audience,
    hydra_oidc_dynamic_client_registration_default_scope,
    hydra_oidc_dynamic_client_registration_enabled,
    hydra_oidc_subject_identifiers_pairwise_salt,
    hydra_oidc_subject_identifiers_supported_types,
    hydra_secrets_cookie,
    hydra_secrets_pagination,
    hydra_secrets_system,
    hydra_serve_cookies_same_site_legacy_workaround,
    hydra_serve_cookies_same_site_mode,
    hydra_strategies_access_token,
    hydra_strategies_jwt_scope_claim,
    hydra_strategies_scope,
    hydra_ttl_access_token,
    hydra_ttl_auth_code,
    hydra_ttl_device_user_code,
    hydra_ttl_id_token,
    hydra_ttl_login_consent_request,
    hydra_ttl_refresh_token,
    hydra_urls_consent,
    hydra_urls_device_success,
    hydra_urls_device_verification,
    hydra_urls_error,
    hydra_urls_login,
    hydra_urls_logout,
    hydra_urls_post_logout_redirect,
    hydra_urls_registration,
    hydra_urls_self_issuer,
    hydra_webfinger_jwks_broadcast_keys,
    hydra_webfinger_oidc_discovery_auth_url,
    hydra_webfinger_oidc_discovery_client_registration_url,
    hydra_webfinger_oidc_discovery_device_authorization_url,
    hydra_webfinger_oidc_discovery_jwks_url,
    hydra_webfinger_oidc_discovery_supported_claims,
    hydra_webfinger_oidc_discovery_supported_scope,
    hydra_webfinger_oidc_discovery_token_url,
    hydra_webfinger_oidc_discovery_userinfo_url,
    id,
    keto_feature_flags_strict_mode,
    keto_namespace_configuration,
    keto_namespaces,
    keto_secrets_pagination,
    keto_strict_mode_readonly,
    kratos_cookies_same_site,
    kratos_courier_channels,
    kratos_courier_delivery_strategy,
    kratos_courier_http_request_config_auth_api_key_in,
    kratos_courier_http_request_config_auth_api_key_name,
    kratos_courier_http_request_config_auth_api_key_value,
    kratos_courier_http_request_config_auth_basic_auth_password,
    kratos_courier_http_request_config_auth_basic_auth_user,
    kratos_courier_http_request_config_auth_type,
    kratos_courier_http_request_config_body,
    kratos_courier_http_request_config_headers,
    kratos_courier_http_request_config_method,
    kratos_courier_http_request_config_url,
    kratos_courier_smtp_connection_uri,
    kratos_courier_smtp_from_address,
    kratos_courier_smtp_from_name,
    kratos_courier_smtp_headers,
    kratos_courier_smtp_local_name,
    kratos_courier_templates_login_code_valid_email_body_html,
    kratos_courier_templates_login_code_valid_email_body_plaintext,
    kratos_courier_templates_login_code_valid_email_subject,
    kratos_courier_templates_login_code_valid_sms_body_plaintext,
    kratos_courier_templates_recovery_code_invalid_email_body_html,
    kratos_courier_templates_recovery_code_invalid_email_body_plaintext,
    kratos_courier_templates_recovery_code_invalid_email_subject,
    kratos_courier_templates_recovery_code_valid_email_body_html,
    kratos_courier_templates_recovery_code_valid_email_body_plaintext,
    kratos_courier_templates_recovery_code_valid_email_subject,
    kratos_courier_templates_recovery_invalid_email_body_html,
    kratos_courier_templates_recovery_invalid_email_body_plaintext,
    kratos_courier_templates_recovery_invalid_email_subject,
    kratos_courier_templates_recovery_valid_email_body_html,
    kratos_courier_templates_recovery_valid_email_body_plaintext,
    kratos_courier_templates_recovery_valid_email_subject,
    kratos_courier_templates_registration_code_valid_email_body_html,
    kratos_courier_templates_registration_code_valid_email_body_plaintext,
    kratos_courier_templates_registration_code_valid_email_subject,
    kratos_courier_templates_registration_code_valid_sms_body_plaintext,
    kratos_courier_templates_verifiable_address_changed_email_body_html,
    kratos_courier_templates_verifiable_address_changed_email_body_plaintext,
    kratos_courier_templates_verifiable_address_changed_email_subject,
    kratos_courier_templates_verifiable_address_changed_sms_body_plaintext,
    kratos_courier_templates_verification_code_invalid_email_body_html,
    kratos_courier_templates_verification_code_invalid_email_body_plaintext,
    kratos_courier_templates_verification_code_invalid_email_subject,
    kratos_courier_templates_verification_code_valid_email_body_html,
    kratos_courier_templates_verification_code_valid_email_body_plaintext,
    kratos_courier_templates_verification_code_valid_email_subject,
    kratos_courier_templates_verification_code_valid_sms_body_plaintext,
    kratos_courier_templates_verification_invalid_email_body_html,
    kratos_courier_templates_verification_invalid_email_body_plaintext,
    kratos_courier_templates_verification_invalid_email_subject,
    kratos_courier_templates_verification_valid_email_body_html,
    kratos_courier_templates_verification_valid_email_body_plaintext,
    kratos_courier_templates_verification_valid_email_subject,
    kratos_feature_flags_cacheable_sessions,
    kratos_feature_flags_cacheable_sessions_max_age,
    kratos_feature_flags_choose_recovery_address,
    kratos_feature_flags_faster_session_extend,
    kratos_feature_flags_legacy_continue_with_verification_ui,
    kratos_feature_flags_legacy_oidc_registration_node_group,
    kratos_feature_flags_legacy_require_verified_login_error,
    kratos_feature_flags_refresh_login_choose_address,
    kratos_feature_flags_use_continue_with_transitions,
    kratos_feature_flags_webhook_response_directives,
    kratos_identity_schemas,
    kratos_oauth2_provider_headers,
    kratos_oauth2_provider_override_return_to,
    kratos_oauth2_provider_url,
    kratos_preview_default_read_consistency_level,
    kratos_preview_enable_native_saml_engine,
    kratos_secrets_cipher,
    kratos_secrets_cookie,
    kratos_secrets_default,
    kratos_secrets_pagination,
    kratos_security_account_enumeration_mitigate,
    kratos_security_restricted_origins,
    kratos_selfservice_allowed_return_urls,
    kratos_selfservice_default_browser_return_url,
    kratos_selfservice_flows_error_ui_url,
    kratos_selfservice_flows_login_after_code_default_browser_return_url,
    kratos_selfservice_flows_login_after_default_browser_return_url,
    kratos_selfservice_flows_login_after_lookup_secret_default_browser_return_url,
    kratos_selfservice_flows_login_after_oidc_default_browser_return_url,
    kratos_selfservice_flows_login_after_passkey_default_browser_return_url,
    kratos_selfservice_flows_login_after_password_default_browser_return_url,
    kratos_selfservice_flows_login_after_totp_default_browser_return_url,
    kratos_selfservice_flows_login_after_webauthn_default_browser_return_url,
    kratos_selfservice_flows_login_brute_force_protection_enabled,
    kratos_selfservice_flows_login_brute_force_protection_identifier_exponential_backoff_initial,
    kratos_selfservice_flows_login_brute_force_protection_identifier_exponential_backoff_max,
    kratos_selfservice_flows_login_brute_force_protection_identifier_max_failures,
    kratos_selfservice_flows_login_brute_force_protection_identifier_window,
    kratos_selfservice_flows_login_brute_force_protection_ip_exponential_backoff_initial,
    kratos_selfservice_flows_login_brute_force_protection_ip_exponential_backoff_max,
    kratos_selfservice_flows_login_brute_force_protection_ip_max_failures,
    kratos_selfservice_flows_login_brute_force_protection_ip_window,
    kratos_selfservice_flows_login_brute_force_protection_second_factor_exponential_backoff_initial,
    kratos_selfservice_flows_login_brute_force_protection_second_factor_exponential_backoff_max,
    kratos_selfservice_flows_login_brute_force_protection_second_factor_max_failures,
    kratos_selfservice_flows_login_brute_force_protection_second_factor_window,
    kratos_selfservice_flows_login_lifespan,
    kratos_selfservice_flows_login_style,
    kratos_selfservice_flows_login_ui_url,
    kratos_selfservice_flows_logout_after_default_browser_return_url,
    kratos_selfservice_flows_recovery_after_default_browser_return_url,
    kratos_selfservice_flows_recovery_enabled,
    kratos_selfservice_flows_recovery_lifespan,
    kratos_selfservice_flows_recovery_notify_unknown_recipients,
    kratos_selfservice_flows_recovery_ui_url,
    kratos_selfservice_flows_recovery_use,
    kratos_selfservice_flows_registration_after_code_default_browser_return_url,
    kratos_selfservice_flows_registration_after_default_browser_return_url,
    kratos_selfservice_flows_registration_after_oidc_default_browser_return_url,
    kratos_selfservice_flows_registration_after_passkey_default_browser_return_url,
    kratos_selfservice_flows_registration_after_password_default_browser_return_url,
    kratos_selfservice_flows_registration_after_webauthn_default_browser_return_url,
    kratos_selfservice_flows_registration_enable_legacy_one_step,
    kratos_selfservice_flows_registration_enabled,
    kratos_selfservice_flows_registration_lifespan,
    kratos_selfservice_flows_registration_login_hints,
    kratos_selfservice_flows_registration_ui_url,
    kratos_selfservice_flows_settings_after_default_browser_return_url,
    kratos_selfservice_flows_settings_after_lookup_secret_default_browser_return_url,
    kratos_selfservice_flows_settings_after_oidc_default_browser_return_url,
    kratos_selfservice_flows_settings_after_passkey_default_browser_return_url,
    kratos_selfservice_flows_settings_after_password_default_browser_return_url,
    kratos_selfservice_flows_settings_after_profile_default_browser_return_url,
    kratos_selfservice_flows_settings_after_totp_default_browser_return_url,
    kratos_selfservice_flows_settings_after_webauthn_default_browser_return_url,
    kratos_selfservice_flows_settings_lifespan,
    kratos_selfservice_flows_settings_privileged_session_max_age,
    kratos_selfservice_flows_settings_required_aal,
    kratos_selfservice_flows_settings_ui_url,
    kratos_selfservice_flows_verification_after_default_browser_return_url,
    kratos_selfservice_flows_verification_enabled,
    kratos_selfservice_flows_verification_lifespan,
    kratos_selfservice_flows_verification_notify_unknown_recipients,
    kratos_selfservice_flows_verification_ui_url,
    kratos_selfservice_flows_verification_use,
    kratos_selfservice_methods_captcha_config_allowed_domains,
    kratos_selfservice_methods_captcha_config_byo,
    kratos_selfservice_methods_captcha_config_cf_turnstile_byo_secret,
    kratos_selfservice_methods_captcha_config_cf_turnstile_byo_sitekey,
    kratos_selfservice_methods_captcha_config_cf_turnstile_secret,
    kratos_selfservice_methods_captcha_config_cf_turnstile_sitekey,
    kratos_selfservice_methods_captcha_config_legacy_inject_node,
    kratos_selfservice_methods_captcha_enabled,
    kratos_selfservice_methods_code_config_alphabet,
    kratos_selfservice_methods_code_config_length,
    kratos_selfservice_methods_code_config_lifespan,
    kratos_selfservice_methods_code_config_max_submissions,
    kratos_selfservice_methods_code_config_missing_credential_fallback_enabled,
    kratos_selfservice_methods_code_enabled,
    kratos_selfservice_methods_code_mfa_enabled,
    kratos_selfservice_methods_code_mfa_via,
    kratos_selfservice_methods_code_passwordless_enabled,
    kratos_selfservice_methods_code_passwordless_login_fallback_enabled,
    kratos_selfservice_methods_code_passwordless_via,
    kratos_selfservice_methods_deviceauthn_config_android_allow_expired_factory_certificates,
    kratos_selfservice_methods_deviceauthn_config_android_app_ids,
    kratos_selfservice_methods_deviceauthn_config_first_factor,
    kratos_selfservice_methods_deviceauthn_config_insecure_allow_relaxed_attestation,
    kratos_selfservice_methods_deviceauthn_config_ios_app_ids,
    kratos_selfservice_methods_deviceauthn_config_ios_biometric_first_factor,
    kratos_selfservice_methods_deviceauthn_config_pin_max_attempts,
    kratos_selfservice_methods_deviceauthn_enabled,
    kratos_selfservice_methods_link_config_base_url,
    kratos_selfservice_methods_link_config_lifespan,
    kratos_selfservice_methods_link_enabled,
    kratos_selfservice_methods_lookup_secret_enabled,
    kratos_selfservice_methods_oidc_config_base_redirect_uri,
    kratos_selfservice_methods_oidc_config_providers,
    kratos_selfservice_methods_oidc_enable_auto_link_policy,
    kratos_selfservice_methods_oidc_enabled,
    kratos_selfservice_methods_passkey_config_aal2,
    kratos_selfservice_methods_passkey_config_attestation_preference,
    kratos_selfservice_methods_passkey_config_authenticator_selection_attachment,
    kratos_selfservice_methods_passkey_config_authenticator_selection_resident_key,
    kratos_selfservice_methods_passkey_config_authenticator_selection_user_verification,
    kratos_selfservice_methods_passkey_config_rp_display_name,
    kratos_selfservice_methods_passkey_config_rp_id,
    kratos_selfservice_methods_passkey_config_rp_origins,
    kratos_selfservice_methods_passkey_config_timeouts_login,
    kratos_selfservice_methods_passkey_config_timeouts_registration,
    kratos_selfservice_methods_passkey_enabled,
    kratos_selfservice_methods_password_config_haveibeenpwned_enabled,
    kratos_selfservice_methods_password_config_haveibeenpwned_on_login,
    kratos_selfservice_methods_password_config_identifier_similarity_check_enabled,
    kratos_selfservice_methods_password_config_ignore_network_errors,
    kratos_selfservice_methods_password_config_max_breaches,
    kratos_selfservice_methods_password_config_min_password_length,
    kratos_selfservice_methods_password_enabled,
    kratos_selfservice_methods_profile_enabled,
    kratos_selfservice_methods_saml_config_providers,
    kratos_selfservice_methods_saml_enabled,
    kratos_selfservice_methods_totp_config_issuer,
    kratos_selfservice_methods_totp_enabled,
    kratos_selfservice_methods_webauthn_config_passwordless,
    kratos_selfservice_methods_webauthn_config_rp_display_name,
    kratos_selfservice_methods_webauthn_config_rp_icon,
    kratos_selfservice_methods_webauthn_config_rp_id,
    kratos_selfservice_methods_webauthn_config_rp_origins,
    kratos_selfservice_methods_webauthn_enabled,
    kratos_session_cookie_persistent,
    kratos_session_cookie_same_site,
    kratos_session_lifespan,
    kratos_session_whoami_required_aal,
    kratos_session_whoami_rules,
    kratos_session_whoami_tokenizer_templates,
    name,
    organizations,
    project_id,
    project_revision_hooks,
    scim_clients,
    serve_admin_cors_allowed_origins,
    serve_admin_cors_enabled,
    serve_public_cors_allowed_origins,
    serve_public_cors_enabled,
    strict_security,
    talos_cache_enabled,
    talos_cache_ttl,
    talos_credentials_api_keys_default_ttl,
    talos_credentials_api_keys_max_ttl,
    talos_credentials_api_keys_prefix_current,
    talos_credentials_api_keys_prefix_public_current,
    talos_credentials_api_keys_prefix_public_retired,
    talos_credentials_api_keys_prefix_retired,
    talos_credentials_derived_tokens_default_ttl,
    talos_credentials_derived_tokens_jwt_signing_key_id,
    talos_credentials_derived_tokens_jwt_signing_keys_urls,
    talos_credentials_derived_tokens_macaroon_prefix_current,
    talos_credentials_derived_tokens_macaroon_prefix_retired,
    talos_credentials_issuer,
    talos_credentials_issuer_retired,
    talos_credentials_issuer_retired_entries,
    talos_rate_limit_enabled,
    talos_secrets_hmac_current,
    talos_secrets_hmac_retired,
    talos_secrets_hmac_retired_entries,
    updated_at,
    workspace_id,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
