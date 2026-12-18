# OryClient::CredentialSupportedDraft00

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **cryptographic_binding_methods_supported** | **Array&lt;String&gt;** | The methods that bind a credential to the key of its holder. | [optional] |
| **cryptographic_suites_supported** | **Array&lt;String&gt;** | The algorithms that Ory accepts for the signature of the proof of possession. | [optional] |
| **format** | **String** | The format of the credentials. | [optional] |
| **types** | **Array&lt;String&gt;** | The types of the credentials. | [optional] |

## Example

```ruby
require 'ory-client'

instance = OryClient::CredentialSupportedDraft00.new(
  cryptographic_binding_methods_supported: [&quot;jwk&quot;],
  cryptographic_suites_supported: [&quot;PS256&quot;,&quot;RS256&quot;,&quot;ES256&quot;,&quot;PS384&quot;,&quot;RS384&quot;,&quot;ES384&quot;,&quot;PS512&quot;,&quot;RS512&quot;,&quot;ES512&quot;,&quot;EdDSA&quot;,&quot;ML-DSA-44&quot;,&quot;ML-DSA-65&quot;,&quot;ML-DSA-87&quot;],
  format: jwt_vc_json,
  types: [&quot;VerifiableCredential&quot;,&quot;UserInfoCredential&quot;]
)
```

