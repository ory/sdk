# FrontdeskReplaceOverrideBody

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DryRun** | Pointer to **bool** |  | [optional] 
**End** | Pointer to **time.Time** |  | [optional] 
**Environment** | Pointer to **string** | Environment is \&quot;dev\&quot;, \&quot;stage\&quot;, \&quot;prod\&quot;, or empty for all environments. | [optional] 
**Feature** | **string** | production_projects ProductionProjects ai_assistant AIAssistant staging_projects StagingProjects development_projects DevelopmentProjects daily_active_users DailyActiveUsers custom_domains CustomDomains event_streams EventStreams event_stream_events EventStreamEvents sla SLA collaborator_seats CollaboratorSeats edge_cache EdgeCache branding_themes BrandingThemes zendesk_support ZendeskSupport zendesk_support_on_call ZendeskSupportOnCall project_metrics ProjectMetrics project_metrics_time_window ProjectMetricsTimeWindow project_metrics_events_history ProjectMetricsEventsHistory organizations Organizations rop_grant ResourceOwnerPasswordGrant concierge_onboarding ConciergeOnboarding credit Credit data_location_global DataLocationGlobal data_location_us DataLocationUS data_location_asiane DataLocationAsiaNorthEast m2m_token_issuance M2MTokenIssuance permission_checks PermissionChecks captcha Captcha captcha_byo CaptchaBYO hide_ory_branding HideOryBranding identity_search_api IdentitySearchAPI saml_sp SAMLSP saml_idp SAMLIDP native_saml_engine NativeSAMLEngine auto_link_policy AutoLinkPolicy scim_clients SCIMClients default_smtp_email_customization DefaultSMTPEmailCustomization onboarding_portal OnboardingPortal console_organization_sso ConsoleOrganizationSSO talos_api_keys TalosAPIKeys talos_rate_limit TalosRateLimit talos_cache TalosCache graceful_refresh_token_count GracefulRefreshTokenCount hydra_token_prefix HydraTokenPrefix hydra_device_authorization HydraDeviceAuthorization hydra_client_id_metadata_document HydraClientIDMetadataDocument kratos_oidc_front_channel_logout KratosOIDCFrontChannelLogout kratos_brute_force_protection KratosBruteForceProtection kratos_session_risk_rules KratosSessionRiskRules kratos_rules_hook KratosRulesHook deviceauthn Deviceauthn keto_allow_opl_permit_relation_collision KetoAllowOPLPermitRelationCollision exempts a subscription from rejecting OPL  that declares the same name as both a relation and a permit. keto_allow_opl_traverse_subject_set KetoAllowOPLTraverseSubjectSet exempts a subscription from rejecting OPL  that traverses a relation declared as a subject set. Override-only, for  legacy configurations; see the OPL reference for the supported shape. allow_insecure_origins AllowInsecureOrigins grandfathers a project past strict wildcard  enforcement (CORS origins + return URLs). Override-only; never sold. update_self_service_registration_rate_limit_tier RateLimitTierUpdateSelfServiceRegistration  Self-service rate limits update_self_service_recovery_rate_limit_tier RateLimitTierUpdateSelfServiceRecovery update_self_service_settings_rate_limit_tier RateLimitTierUpdateSelfServiceSettings update_self_service_verification_rate_limit_tier RateLimitTierUpdateSelfServiceVerification identities_create_rate_limit_tier RateLimitTierIdentitiesCreate identities_import_rate_limit_tier RateLimitTierIdentitiesImport fed_cm_parameters_rate_limit_tier RateLimitTierFedCMParameters data_location_regional DataLocationRegional  Required Features rate_limit_tier RateLimitTier session_rate_limit_tier RateLimitTierSessions identities_list_rate_limit_tier RateLimitTierIdentitiesList permission_checks_rate_limit_tier RateLimitTierPermissionChecks oauth2_introspect_rate_limit_tier RateLimitTierOAuth2Introspect create_recovery_admin_rate_limit_tier RateLimitTierCreateAdminRecovery scim_rate_limit_tier RateLimitTierSCIM hydra_admin_high_rate_limit_tier RateLimitTierHydraAdminHigh  Bucket-specific rate limit tiers hydra_admin_medium_rate_limit_tier RateLimitTierHydraAdminMedium hydra_admin_low_rate_limit_tier RateLimitTierHydraAdminLow hydra_public_high_rate_limit_tier RateLimitTierHydraPublicHigh hydra_public_medium_rate_limit_tier RateLimitTierHydraPublicMedium hydra_public_low_rate_limit_tier RateLimitTierHydraPublicLow keto_admin_low_rate_limit_tier RateLimitTierKetoAdminLow keto_admin_medium_rate_limit_tier RateLimitTierKetoAdminMedium keto_public_high_rate_limit_tier RateLimitTierKetoPublicHigh kratos_admin_high_rate_limit_tier RateLimitTierKratosAdminHigh kratos_admin_medium_rate_limit_tier RateLimitTierKratosAdminMedium kratos_admin_low_rate_limit_tier RateLimitTierKratosAdminLow kratos_public_high_rate_limit_tier RateLimitTierKratosPublicHigh kratos_public_medium_rate_limit_tier RateLimitTierKratosPublicMedium kratos_public_low_rate_limit_tier RateLimitTierKratosPublicLow polis_public_high_rate_limit_tier RateLimitTierPolisPublicHigh polis_public_medium_rate_limit_tier RateLimitTierPolisPublicMedium talos_admin_high_rate_limit_tier RateLimitTierTalosAdminHigh talos_admin_medium_rate_limit_tier RateLimitTierTalosAdminMedium talos_admin_low_rate_limit_tier RateLimitTierTalosAdminLow talos_public_high_rate_limit_tier RateLimitTierTalosPublicHigh talos_public_low_rate_limit_tier RateLimitTierTalosPublicLow unassigned_rate_limit_tier RateLimitTierUnassigned | 
**OverrideStart** | **time.Time** | OverrideStart is the start of the override to replace. The change fails with a conflict when another override is active at the start. | 
**Reference** | **string** |  | 
**Start** | Pointer to **time.Time** |  | [optional] 
**Value** | [**FrontdeskOverrideValue**](FrontdeskOverrideValue.md) |  | 

## Methods

### NewFrontdeskReplaceOverrideBody

`func NewFrontdeskReplaceOverrideBody(feature string, overrideStart time.Time, reference string, value FrontdeskOverrideValue, ) *FrontdeskReplaceOverrideBody`

NewFrontdeskReplaceOverrideBody instantiates a new FrontdeskReplaceOverrideBody object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFrontdeskReplaceOverrideBodyWithDefaults

`func NewFrontdeskReplaceOverrideBodyWithDefaults() *FrontdeskReplaceOverrideBody`

NewFrontdeskReplaceOverrideBodyWithDefaults instantiates a new FrontdeskReplaceOverrideBody object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDryRun

`func (o *FrontdeskReplaceOverrideBody) GetDryRun() bool`

GetDryRun returns the DryRun field if non-nil, zero value otherwise.

### GetDryRunOk

`func (o *FrontdeskReplaceOverrideBody) GetDryRunOk() (*bool, bool)`

GetDryRunOk returns a tuple with the DryRun field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDryRun

`func (o *FrontdeskReplaceOverrideBody) SetDryRun(v bool)`

SetDryRun sets DryRun field to given value.

### HasDryRun

`func (o *FrontdeskReplaceOverrideBody) HasDryRun() bool`

HasDryRun returns a boolean if a field has been set.

### GetEnd

`func (o *FrontdeskReplaceOverrideBody) GetEnd() time.Time`

GetEnd returns the End field if non-nil, zero value otherwise.

### GetEndOk

`func (o *FrontdeskReplaceOverrideBody) GetEndOk() (*time.Time, bool)`

GetEndOk returns a tuple with the End field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnd

`func (o *FrontdeskReplaceOverrideBody) SetEnd(v time.Time)`

SetEnd sets End field to given value.

### HasEnd

`func (o *FrontdeskReplaceOverrideBody) HasEnd() bool`

HasEnd returns a boolean if a field has been set.

### GetEnvironment

`func (o *FrontdeskReplaceOverrideBody) GetEnvironment() string`

GetEnvironment returns the Environment field if non-nil, zero value otherwise.

### GetEnvironmentOk

`func (o *FrontdeskReplaceOverrideBody) GetEnvironmentOk() (*string, bool)`

GetEnvironmentOk returns a tuple with the Environment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvironment

`func (o *FrontdeskReplaceOverrideBody) SetEnvironment(v string)`

SetEnvironment sets Environment field to given value.

### HasEnvironment

`func (o *FrontdeskReplaceOverrideBody) HasEnvironment() bool`

HasEnvironment returns a boolean if a field has been set.

### GetFeature

`func (o *FrontdeskReplaceOverrideBody) GetFeature() string`

GetFeature returns the Feature field if non-nil, zero value otherwise.

### GetFeatureOk

`func (o *FrontdeskReplaceOverrideBody) GetFeatureOk() (*string, bool)`

GetFeatureOk returns a tuple with the Feature field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFeature

`func (o *FrontdeskReplaceOverrideBody) SetFeature(v string)`

SetFeature sets Feature field to given value.


### GetOverrideStart

`func (o *FrontdeskReplaceOverrideBody) GetOverrideStart() time.Time`

GetOverrideStart returns the OverrideStart field if non-nil, zero value otherwise.

### GetOverrideStartOk

`func (o *FrontdeskReplaceOverrideBody) GetOverrideStartOk() (*time.Time, bool)`

GetOverrideStartOk returns a tuple with the OverrideStart field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOverrideStart

`func (o *FrontdeskReplaceOverrideBody) SetOverrideStart(v time.Time)`

SetOverrideStart sets OverrideStart field to given value.


### GetReference

`func (o *FrontdeskReplaceOverrideBody) GetReference() string`

GetReference returns the Reference field if non-nil, zero value otherwise.

### GetReferenceOk

`func (o *FrontdeskReplaceOverrideBody) GetReferenceOk() (*string, bool)`

GetReferenceOk returns a tuple with the Reference field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReference

`func (o *FrontdeskReplaceOverrideBody) SetReference(v string)`

SetReference sets Reference field to given value.


### GetStart

`func (o *FrontdeskReplaceOverrideBody) GetStart() time.Time`

GetStart returns the Start field if non-nil, zero value otherwise.

### GetStartOk

`func (o *FrontdeskReplaceOverrideBody) GetStartOk() (*time.Time, bool)`

GetStartOk returns a tuple with the Start field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStart

`func (o *FrontdeskReplaceOverrideBody) SetStart(v time.Time)`

SetStart sets Start field to given value.

### HasStart

`func (o *FrontdeskReplaceOverrideBody) HasStart() bool`

HasStart returns a boolean if a field has been set.

### GetValue

`func (o *FrontdeskReplaceOverrideBody) GetValue() FrontdeskOverrideValue`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *FrontdeskReplaceOverrideBody) GetValueOk() (*FrontdeskOverrideValue, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *FrontdeskReplaceOverrideBody) SetValue(v FrontdeskOverrideValue)`

SetValue sets Value field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


