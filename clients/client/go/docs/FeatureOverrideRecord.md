# FeatureOverrideRecord

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AdditionalPrice** | Pointer to **int64** |  | [optional] 
**AdditionalPriceUnit** | Pointer to **string** |  | [optional] 
**BooleanUsage** | Pointer to **bool** |  | [optional] 
**Feature** | Pointer to **string** | production_projects ProductionProjects ai_assistant AIAssistant staging_projects StagingProjects development_projects DevelopmentProjects daily_active_users DailyActiveUsers custom_domains CustomDomains event_streams EventStreams event_stream_events EventStreamEvents sla SLA collaborator_seats CollaboratorSeats edge_cache EdgeCache branding_themes BrandingThemes zendesk_support ZendeskSupport zendesk_support_on_call ZendeskSupportOnCall project_metrics ProjectMetrics project_metrics_time_window ProjectMetricsTimeWindow project_metrics_events_history ProjectMetricsEventsHistory organizations Organizations rop_grant ResourceOwnerPasswordGrant concierge_onboarding ConciergeOnboarding credit Credit data_location_global DataLocationGlobal data_location_us DataLocationUS data_location_asiane DataLocationAsiaNorthEast m2m_token_issuance M2MTokenIssuance permission_checks PermissionChecks captcha Captcha captcha_byo CaptchaBYO hide_ory_branding HideOryBranding identity_search_api IdentitySearchAPI saml_sp SAMLSP saml_idp SAMLIDP native_saml_engine NativeSAMLEngine auto_link_policy AutoLinkPolicy scim_clients SCIMClients default_smtp_email_customization DefaultSMTPEmailCustomization onboarding_portal OnboardingPortal console_organization_sso ConsoleOrganizationSSO talos_api_keys TalosAPIKeys talos_rate_limit TalosRateLimit talos_cache TalosCache graceful_refresh_token_count GracefulRefreshTokenCount hydra_token_prefix HydraTokenPrefix hydra_device_authorization HydraDeviceAuthorization hydra_client_id_metadata_document HydraClientIDMetadataDocument kratos_oidc_front_channel_logout KratosOIDCFrontChannelLogout kratos_brute_force_protection KratosBruteForceProtection kratos_session_risk_rules KratosSessionRiskRules kratos_rules_hook KratosRulesHook deviceauthn Deviceauthn keto_allow_opl_permit_relation_collision KetoAllowOPLPermitRelationCollision exempts a subscription from rejecting OPL  that declares the same name as both a relation and a permit. keto_allow_opl_traverse_subject_set KetoAllowOPLTraverseSubjectSet exempts a subscription from rejecting OPL  that traverses a relation declared as a subject set. Override-only, for  legacy configurations; see the OPL reference for the supported shape. allow_insecure_origins AllowInsecureOrigins grandfathers a project past strict wildcard  enforcement (CORS origins + return URLs). Override-only; never sold. update_self_service_registration_rate_limit_tier RateLimitTierUpdateSelfServiceRegistration  Self-service rate limits update_self_service_recovery_rate_limit_tier RateLimitTierUpdateSelfServiceRecovery update_self_service_settings_rate_limit_tier RateLimitTierUpdateSelfServiceSettings update_self_service_verification_rate_limit_tier RateLimitTierUpdateSelfServiceVerification identities_create_rate_limit_tier RateLimitTierIdentitiesCreate identities_import_rate_limit_tier RateLimitTierIdentitiesImport fed_cm_parameters_rate_limit_tier RateLimitTierFedCMParameters data_location_regional DataLocationRegional  Required Features rate_limit_tier RateLimitTier session_rate_limit_tier RateLimitTierSessions identities_list_rate_limit_tier RateLimitTierIdentitiesList permission_checks_rate_limit_tier RateLimitTierPermissionChecks oauth2_introspect_rate_limit_tier RateLimitTierOAuth2Introspect create_recovery_admin_rate_limit_tier RateLimitTierCreateAdminRecovery scim_rate_limit_tier RateLimitTierSCIM hydra_admin_high_rate_limit_tier RateLimitTierHydraAdminHigh  Bucket-specific rate limit tiers hydra_admin_medium_rate_limit_tier RateLimitTierHydraAdminMedium hydra_admin_low_rate_limit_tier RateLimitTierHydraAdminLow hydra_public_high_rate_limit_tier RateLimitTierHydraPublicHigh hydra_public_medium_rate_limit_tier RateLimitTierHydraPublicMedium hydra_public_low_rate_limit_tier RateLimitTierHydraPublicLow keto_admin_low_rate_limit_tier RateLimitTierKetoAdminLow keto_admin_medium_rate_limit_tier RateLimitTierKetoAdminMedium keto_public_high_rate_limit_tier RateLimitTierKetoPublicHigh kratos_admin_high_rate_limit_tier RateLimitTierKratosAdminHigh kratos_admin_medium_rate_limit_tier RateLimitTierKratosAdminMedium kratos_admin_low_rate_limit_tier RateLimitTierKratosAdminLow kratos_public_high_rate_limit_tier RateLimitTierKratosPublicHigh kratos_public_medium_rate_limit_tier RateLimitTierKratosPublicMedium kratos_public_low_rate_limit_tier RateLimitTierKratosPublicLow polis_public_high_rate_limit_tier RateLimitTierPolisPublicHigh polis_public_medium_rate_limit_tier RateLimitTierPolisPublicMedium talos_admin_high_rate_limit_tier RateLimitTierTalosAdminHigh talos_admin_medium_rate_limit_tier RateLimitTierTalosAdminMedium talos_admin_low_rate_limit_tier RateLimitTierTalosAdminLow talos_public_high_rate_limit_tier RateLimitTierTalosPublicHigh talos_public_low_rate_limit_tier RateLimitTierTalosPublicLow unassigned_rate_limit_tier RateLimitTierUnassigned | [optional] 
**IncludedUsage** | Pointer to **int64** |  | [optional] 
**ProjectEnvironment** | Pointer to **string** |  | [optional] 
**StringUsage** | Pointer to **string** |  | [optional] 
**SubscriptionId** | Pointer to **string** |  | [optional] 
**ValidPeriodEnd** | Pointer to **time.Time** |  | [optional] 
**ValidPeriodStart** | Pointer to **time.Time** |  | [optional] 

## Methods

### NewFeatureOverrideRecord

`func NewFeatureOverrideRecord() *FeatureOverrideRecord`

NewFeatureOverrideRecord instantiates a new FeatureOverrideRecord object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFeatureOverrideRecordWithDefaults

`func NewFeatureOverrideRecordWithDefaults() *FeatureOverrideRecord`

NewFeatureOverrideRecordWithDefaults instantiates a new FeatureOverrideRecord object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAdditionalPrice

`func (o *FeatureOverrideRecord) GetAdditionalPrice() int64`

GetAdditionalPrice returns the AdditionalPrice field if non-nil, zero value otherwise.

### GetAdditionalPriceOk

`func (o *FeatureOverrideRecord) GetAdditionalPriceOk() (*int64, bool)`

GetAdditionalPriceOk returns a tuple with the AdditionalPrice field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdditionalPrice

`func (o *FeatureOverrideRecord) SetAdditionalPrice(v int64)`

SetAdditionalPrice sets AdditionalPrice field to given value.

### HasAdditionalPrice

`func (o *FeatureOverrideRecord) HasAdditionalPrice() bool`

HasAdditionalPrice returns a boolean if a field has been set.

### GetAdditionalPriceUnit

`func (o *FeatureOverrideRecord) GetAdditionalPriceUnit() string`

GetAdditionalPriceUnit returns the AdditionalPriceUnit field if non-nil, zero value otherwise.

### GetAdditionalPriceUnitOk

`func (o *FeatureOverrideRecord) GetAdditionalPriceUnitOk() (*string, bool)`

GetAdditionalPriceUnitOk returns a tuple with the AdditionalPriceUnit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdditionalPriceUnit

`func (o *FeatureOverrideRecord) SetAdditionalPriceUnit(v string)`

SetAdditionalPriceUnit sets AdditionalPriceUnit field to given value.

### HasAdditionalPriceUnit

`func (o *FeatureOverrideRecord) HasAdditionalPriceUnit() bool`

HasAdditionalPriceUnit returns a boolean if a field has been set.

### GetBooleanUsage

`func (o *FeatureOverrideRecord) GetBooleanUsage() bool`

GetBooleanUsage returns the BooleanUsage field if non-nil, zero value otherwise.

### GetBooleanUsageOk

`func (o *FeatureOverrideRecord) GetBooleanUsageOk() (*bool, bool)`

GetBooleanUsageOk returns a tuple with the BooleanUsage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBooleanUsage

`func (o *FeatureOverrideRecord) SetBooleanUsage(v bool)`

SetBooleanUsage sets BooleanUsage field to given value.

### HasBooleanUsage

`func (o *FeatureOverrideRecord) HasBooleanUsage() bool`

HasBooleanUsage returns a boolean if a field has been set.

### GetFeature

`func (o *FeatureOverrideRecord) GetFeature() string`

GetFeature returns the Feature field if non-nil, zero value otherwise.

### GetFeatureOk

`func (o *FeatureOverrideRecord) GetFeatureOk() (*string, bool)`

GetFeatureOk returns a tuple with the Feature field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFeature

`func (o *FeatureOverrideRecord) SetFeature(v string)`

SetFeature sets Feature field to given value.

### HasFeature

`func (o *FeatureOverrideRecord) HasFeature() bool`

HasFeature returns a boolean if a field has been set.

### GetIncludedUsage

`func (o *FeatureOverrideRecord) GetIncludedUsage() int64`

GetIncludedUsage returns the IncludedUsage field if non-nil, zero value otherwise.

### GetIncludedUsageOk

`func (o *FeatureOverrideRecord) GetIncludedUsageOk() (*int64, bool)`

GetIncludedUsageOk returns a tuple with the IncludedUsage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIncludedUsage

`func (o *FeatureOverrideRecord) SetIncludedUsage(v int64)`

SetIncludedUsage sets IncludedUsage field to given value.

### HasIncludedUsage

`func (o *FeatureOverrideRecord) HasIncludedUsage() bool`

HasIncludedUsage returns a boolean if a field has been set.

### GetProjectEnvironment

`func (o *FeatureOverrideRecord) GetProjectEnvironment() string`

GetProjectEnvironment returns the ProjectEnvironment field if non-nil, zero value otherwise.

### GetProjectEnvironmentOk

`func (o *FeatureOverrideRecord) GetProjectEnvironmentOk() (*string, bool)`

GetProjectEnvironmentOk returns a tuple with the ProjectEnvironment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectEnvironment

`func (o *FeatureOverrideRecord) SetProjectEnvironment(v string)`

SetProjectEnvironment sets ProjectEnvironment field to given value.

### HasProjectEnvironment

`func (o *FeatureOverrideRecord) HasProjectEnvironment() bool`

HasProjectEnvironment returns a boolean if a field has been set.

### GetStringUsage

`func (o *FeatureOverrideRecord) GetStringUsage() string`

GetStringUsage returns the StringUsage field if non-nil, zero value otherwise.

### GetStringUsageOk

`func (o *FeatureOverrideRecord) GetStringUsageOk() (*string, bool)`

GetStringUsageOk returns a tuple with the StringUsage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStringUsage

`func (o *FeatureOverrideRecord) SetStringUsage(v string)`

SetStringUsage sets StringUsage field to given value.

### HasStringUsage

`func (o *FeatureOverrideRecord) HasStringUsage() bool`

HasStringUsage returns a boolean if a field has been set.

### GetSubscriptionId

`func (o *FeatureOverrideRecord) GetSubscriptionId() string`

GetSubscriptionId returns the SubscriptionId field if non-nil, zero value otherwise.

### GetSubscriptionIdOk

`func (o *FeatureOverrideRecord) GetSubscriptionIdOk() (*string, bool)`

GetSubscriptionIdOk returns a tuple with the SubscriptionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubscriptionId

`func (o *FeatureOverrideRecord) SetSubscriptionId(v string)`

SetSubscriptionId sets SubscriptionId field to given value.

### HasSubscriptionId

`func (o *FeatureOverrideRecord) HasSubscriptionId() bool`

HasSubscriptionId returns a boolean if a field has been set.

### GetValidPeriodEnd

`func (o *FeatureOverrideRecord) GetValidPeriodEnd() time.Time`

GetValidPeriodEnd returns the ValidPeriodEnd field if non-nil, zero value otherwise.

### GetValidPeriodEndOk

`func (o *FeatureOverrideRecord) GetValidPeriodEndOk() (*time.Time, bool)`

GetValidPeriodEndOk returns a tuple with the ValidPeriodEnd field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValidPeriodEnd

`func (o *FeatureOverrideRecord) SetValidPeriodEnd(v time.Time)`

SetValidPeriodEnd sets ValidPeriodEnd field to given value.

### HasValidPeriodEnd

`func (o *FeatureOverrideRecord) HasValidPeriodEnd() bool`

HasValidPeriodEnd returns a boolean if a field has been set.

### GetValidPeriodStart

`func (o *FeatureOverrideRecord) GetValidPeriodStart() time.Time`

GetValidPeriodStart returns the ValidPeriodStart field if non-nil, zero value otherwise.

### GetValidPeriodStartOk

`func (o *FeatureOverrideRecord) GetValidPeriodStartOk() (*time.Time, bool)`

GetValidPeriodStartOk returns a tuple with the ValidPeriodStart field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValidPeriodStart

`func (o *FeatureOverrideRecord) SetValidPeriodStart(v time.Time)`

SetValidPeriodStart sets ValidPeriodStart field to given value.

### HasValidPeriodStart

`func (o *FeatureOverrideRecord) HasValidPeriodStart() bool`

HasValidPeriodStart returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


