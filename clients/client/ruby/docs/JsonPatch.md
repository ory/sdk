# OryClient::JsonPatch

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **from** | **String** | The JSON Pointer to the source location of the \&quot;move\&quot; and \&quot;copy\&quot; operations, which are not supported. | [optional] |
| **op** | **String** | The operation to perform: \&quot;add\&quot;, \&quot;remove\&quot;, or \&quot;replace\&quot;. The operations \&quot;move\&quot;, \&quot;copy\&quot;, and \&quot;test\&quot; are not supported and fail the request. |  |
| **path** | **String** | The JSON Pointer to the target location, for example &#x60;/name&#x60;.  Learn more [about JSON Pointers](https://datatracker.ietf.org/doc/html/rfc6901#section-5). |  |
| **value** | **Object** | The value to add or to replace the target with. Not used by the \&quot;remove\&quot; operation. | [optional] |

## Example

```ruby
require 'ory-client'

instance = OryClient::JsonPatch.new(
  from: /name,
  op: replace,
  path: /name,
  value: foobar
)
```

