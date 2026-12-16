# OryClient::FrontdeskChangeResult

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **created** | [**Array&lt;FeatureOverrideRecord&gt;**](FeatureOverrideRecord.md) |  |  |
| **dry_run** | **Boolean** |  |  |
| **effective_after** | [**FrontdeskEffectiveFeatures**](FrontdeskEffectiveFeatures.md) |  |  |
| **effective_before** | [**FrontdeskEffectiveFeatures**](FrontdeskEffectiveFeatures.md) |  |  |
| **ended** | [**Array&lt;FeatureOverrideRecord&gt;**](FeatureOverrideRecord.md) | Ended holds the rows the change ends, with their new end. |  |
| **warnings** | **Array&lt;String&gt;** |  |  |

## Example

```ruby
require 'ory-client'

instance = OryClient::FrontdeskChangeResult.new(
  created: null,
  dry_run: null,
  effective_after: null,
  effective_before: null,
  ended: null,
  warnings: null
)
```

