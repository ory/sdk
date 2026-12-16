# # WorkspaceOrganization

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**activeLink** | [**\Ory\Client\Model\OnboardingPortalLink**](OnboardingPortalLink.md) |  | [optional]
**createdAt** | **\DateTime** |  |
**defaultRegion** | **string** | DefaultRegion sets the default region for identities provisioned into this organization, when the identity does not specify a region explictly. eu-central EUCentral asia-northeast AsiaNorthEast us-east USEast us-west USWest eu EU asia Asia us US global Global | [optional]
**domainVerifications** | [**\Ory\Client\Model\DomainVerificationStatus[]**](DomainVerificationStatus.md) | The verification status of each organization domain, including the DNS TXT record the customer must publish to prove control. A domain that has no verification started yet still appears, with the TXT record name set and an empty status. | [optional]
**domains** | **string[]** | The list of organization&#39;s domains. |
**id** | **string** | The organization&#39;s ID. |
**label** | **string** | The organization&#39;s human-readable label. |
**maxDomains** | **int** | The maximum number of domains the organization can have. |
**providers** | **string[]** |  |
**sessionLifespan** | **string** | SessionLifespan overrides the project-level session lifespan for sessions issued for this organization. A Go duration string between 1m and 8760h. A null (or zero) value means the project default applies. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
