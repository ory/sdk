# OryClient::FrontdeskEffectiveFeature

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **additional_price** | **Integer** |  | [optional] |
| **additional_price_unit** | **String** |  | [optional] |
| **boolean_usage** | **Boolean** |  | [optional] |
| **included_usage** | **Integer** |  | [optional] |
| **source** | **String** | Source tells where the value comes from. In an environment, shared_plan and shared_override mark a shared value that applies because the environment has no value of its own. |  |
| **string_usage** | **String** |  | [optional] |

## Example

```ruby
require 'ory-client'

instance = OryClient::FrontdeskEffectiveFeature.new(
  additional_price: null,
  additional_price_unit: null,
  boolean_usage: null,
  included_usage: null,
  source: null,
  string_usage: null
)
```

