# OryClient::CreateVerifiableCredentialRequestBody

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **format** | **String** | The format of the credential. Ory supports only &#x60;jwt_vc_json&#x60;. | [optional] |
| **proof** | [**VerifiableCredentialProof**](VerifiableCredentialProof.md) |  | [optional] |
| **types** | **Array&lt;String&gt;** | The types of the credential. Ory ignores this value and issues credentials of the types &#x60;VerifiableCredential&#x60; and &#x60;UserInfoCredential&#x60;. | [optional] |

## Example

```ruby
require 'ory-client'

instance = OryClient::CreateVerifiableCredentialRequestBody.new(
  format: jwt_vc_json,
  proof: null,
  types: [&quot;VerifiableCredential&quot;,&quot;UserInfoCredential&quot;]
)
```

