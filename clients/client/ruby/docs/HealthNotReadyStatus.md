# OryClient::HealthNotReadyStatus

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **errors** | **Hash&lt;String, String&gt;** | The errors that caused the not ready status. | [optional] |

## Example

```ruby
require 'ory-client'

instance = OryClient::HealthNotReadyStatus.new(
  errors: null
)
```

