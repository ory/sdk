# OryClient::FrontdeskSubscription

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **current_interval** | **String** |  |  |
| **current_plan** | **String** |  |  |
| **id** | **String** |  |  |
| **interval_changes_to** | **String** |  | [optional] |
| **payed_until** | **Time** |  |  |
| **plan_changes_at** | **Time** |  | [optional] |
| **plan_changes_to** | **String** |  | [optional] |
| **status** | **String** |  |  |

## Example

```ruby
require 'ory-client'

instance = OryClient::FrontdeskSubscription.new(
  current_interval: null,
  current_plan: null,
  id: null,
  interval_changes_to: null,
  payed_until: null,
  plan_changes_at: null,
  plan_changes_to: null,
  status: null
)
```

