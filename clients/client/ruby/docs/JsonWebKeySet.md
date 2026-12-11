# OryClient::JsonWebKeySet

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **keys** | [**Array&lt;JsonWebKey&gt;**](JsonWebKey.md) | List of JSON Web Keys  The JSON Web Keys of the set. | [optional] |

## Example

```ruby
require 'ory-client'

instance = OryClient::JsonWebKeySet.new(
  keys: null
)
```

