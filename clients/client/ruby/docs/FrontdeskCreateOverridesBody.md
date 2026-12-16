# OryClient::FrontdeskCreateOverridesBody

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **dry_run** | **Boolean** |  | [optional] |
| **overrides** | [**Array&lt;FrontdeskOverrideInput&gt;**](FrontdeskOverrideInput.md) | Overrides are created together or not at all. A feature and environment must not be listed more than once. |  |
| **reference** | **String** |  |  |
| **start** | **Time** | Start is when the overrides start, now by default. Overrides for the same feature in different environments start a microsecond apart. | [optional] |

## Example

```ruby
require 'ory-client'

instance = OryClient::FrontdeskCreateOverridesBody.new(
  dry_run: null,
  overrides: null,
  reference: null,
  start: null
)
```

