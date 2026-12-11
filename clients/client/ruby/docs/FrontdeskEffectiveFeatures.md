# OryClient::FrontdeskEffectiveFeatures

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **dev** | [**Hash&lt;String, FrontdeskEffectiveFeature&gt;**](FrontdeskEffectiveFeature.md) |  |  |
| **prod** | [**Hash&lt;String, FrontdeskEffectiveFeature&gt;**](FrontdeskEffectiveFeature.md) |  |  |
| **shared** | [**Hash&lt;String, FrontdeskEffectiveFeature&gt;**](FrontdeskEffectiveFeature.md) |  |  |
| **stage** | [**Hash&lt;String, FrontdeskEffectiveFeature&gt;**](FrontdeskEffectiveFeature.md) |  |  |

## Example

```ruby
require 'ory-client'

instance = OryClient::FrontdeskEffectiveFeatures.new(
  dev: null,
  prod: null,
  shared: null,
  stage: null
)
```

