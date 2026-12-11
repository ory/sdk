# OryClient::FrontdeskSubscriptionDetails

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **effective** | [**FrontdeskEffectiveFeatures**](FrontdeskEffectiveFeatures.md) |  |  |
| **projects** | [**Array&lt;FrontdeskProject&gt;**](FrontdeskProject.md) |  |  |
| **subscription** | [**FrontdeskSubscription**](FrontdeskSubscription.md) |  |  |
| **workspaces** | [**Array&lt;FrontdeskWorkspace&gt;**](FrontdeskWorkspace.md) |  |  |

## Example

```ruby
require 'ory-client'

instance = OryClient::FrontdeskSubscriptionDetails.new(
  effective: null,
  projects: null,
  subscription: null,
  workspaces: null
)
```

