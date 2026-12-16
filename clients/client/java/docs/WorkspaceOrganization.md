

# WorkspaceOrganization


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**activeLink** | [**OnboardingPortalLink**](OnboardingPortalLink.md) |  |  [optional] |
|**createdAt** | **OffsetDateTime** |  |  |
|**defaultRegion** | [**DefaultRegionEnum**](#DefaultRegionEnum) | DefaultRegion sets the default region for identities provisioned into this organization, when the identity does not specify a region explictly. eu-central EUCentral asia-northeast AsiaNorthEast us-east USEast us-west USWest eu EU asia Asia us US global Global |  [optional] |
|**domainVerifications** | [**List&lt;DomainVerificationStatus&gt;**](DomainVerificationStatus.md) | The verification status of each organization domain, including the DNS TXT record the customer must publish to prove control. A domain that has no verification started yet still appears, with the TXT record name set and an empty status. |  [optional] |
|**domains** | **List&lt;String&gt;** | The list of organization&#39;s domains. |  |
|**id** | **String** | The organization&#39;s ID. |  |
|**label** | **String** | The organization&#39;s human-readable label. |  |
|**maxDomains** | **Long** | The maximum number of domains the organization can have. |  |
|**providers** | **List&lt;String&gt;** |  |  |
|**sessionLifespan** | **String** | SessionLifespan overrides the project-level session lifespan for sessions issued for this organization. A Go duration string between 1m and 8760h. A null (or zero) value means the project default applies. |  [optional] |



## Enum: DefaultRegionEnum

| Name | Value |
|---- | -----|
| EU_CENTRAL | &quot;eu-central&quot; |
| ASIA_NORTHEAST | &quot;asia-northeast&quot; |
| US_EAST | &quot;us-east&quot; |
| US_WEST | &quot;us-west&quot; |
| EU | &quot;eu&quot; |
| ASIA | &quot;asia&quot; |
| US | &quot;us&quot; |
| GLOBAL | &quot;global&quot; |



