# OryClient::WorkspaceOrganization

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **active_link** | [**OnboardingPortalLink**](OnboardingPortalLink.md) |  | [optional] |
| **created_at** | **Time** |  |  |
| **default_region** | **String** | DefaultRegion sets the default region for identities provisioned into this organization, when the identity does not specify a region explictly. eu-central EUCentral asia-northeast AsiaNorthEast us-east USEast us-west USWest eu EU asia Asia us US global Global | [optional] |
| **domain_verifications** | [**Array&lt;DomainVerificationStatus&gt;**](DomainVerificationStatus.md) | The verification status of each organization domain, including the DNS TXT record the customer must publish to prove control. A domain that has no verification started yet still appears, with the TXT record name set and an empty status. | [optional] |
| **domains** | **Array&lt;String&gt;** | The list of organization&#39;s domains. |  |
| **id** | **String** | The organization&#39;s ID. |  |
| **label** | **String** | The organization&#39;s human-readable label. |  |
| **max_domains** | **Integer** | The maximum number of domains the organization can have. |  |
| **providers** | **Array&lt;String&gt;** |  |  |
| **session_lifespan** | **String** | SessionLifespan overrides the project-level session lifespan for sessions issued for this organization. A Go duration string between 1m and 8760h. A null (or zero) value means the project default applies. | [optional] |

## Example

```ruby
require 'ory-client'

instance = OryClient::WorkspaceOrganization.new(
  active_link: null,
  created_at: null,
  default_region: null,
  domain_verifications: null,
  domains: null,
  id: null,
  label: null,
  max_domains: null,
  providers: null,
  session_lifespan: 24h
)
```

