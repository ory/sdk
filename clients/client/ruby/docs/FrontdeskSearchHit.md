# OryClient::FrontdeskSearchHit

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **kind** | **String** | Kind is \&quot;workspace\&quot; or \&quot;subscription\&quot;. |  |
| **plan** | **String** |  | [optional] |
| **status** | **String** |  | [optional] |
| **subscription_id** | **String** |  | [optional] |
| **workspace_id** | **String** |  | [optional] |
| **workspace_name** | **String** |  | [optional] |

## Example

```ruby
require 'ory-client'

instance = OryClient::FrontdeskSearchHit.new(
  kind: null,
  plan: null,
  status: null,
  subscription_id: null,
  workspace_id: null,
  workspace_name: null
)
```

