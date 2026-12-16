# WorkspaceOrganization

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**active_link** | Option<[**models::OnboardingPortalLink**](onboardingPortalLink.md)> |  | [optional]
**created_at** | **String** |  | 
**default_region** | Option<**String**> | DefaultRegion sets the default region for identities provisioned into this organization, when the identity does not specify a region explictly. eu-central EUCentral asia-northeast AsiaNorthEast us-east USEast us-west USWest eu EU asia Asia us US global Global | [optional]
**domain_verifications** | Option<[**Vec<models::DomainVerificationStatus>**](domainVerificationStatus.md)> | The verification status of each organization domain, including the DNS TXT record the customer must publish to prove control. A domain that has no verification started yet still appears, with the TXT record name set and an empty status. | [optional]
**domains** | **Vec<String>** | The list of organization's domains. | 
**id** | **String** | The organization's ID. | 
**label** | **String** | The organization's human-readable label. | 
**max_domains** | **i64** | The maximum number of domains the organization can have. | 
**providers** | **Vec<String>** |  | 
**session_lifespan** | Option<**String**> | SessionLifespan overrides the project-level session lifespan for sessions issued for this organization. A Go duration string between 1m and 8760h. A null (or zero) value means the project default applies. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


