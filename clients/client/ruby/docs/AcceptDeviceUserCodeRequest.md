# OryClient::AcceptDeviceUserCodeRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **user_code** | **String** | The user code that the end user entered on the device verification page. | [optional] |

## Example

```ruby
require 'ory-client'

instance = OryClient::AcceptDeviceUserCodeRequest.new(
  user_code: kT7pGx3M
)
```

