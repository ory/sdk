# OryClient::TrustedOAuth2JwtGrantJsonWebKey

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **kid** | **String** | The key ID of the trusted public key. It matches the &#x60;kid&#x60; header of the JWT assertions it verifies. | [optional] |
| **set** | **String** | The JSON Web Key Set that holds the trusted public key. It is always equal to &#x60;issuer&#x60;. Read the key with the &#x60;getJsonWebKey&#x60; operation. | [optional] |

## Example

```ruby
require 'ory-client'

instance = OryClient::TrustedOAuth2JwtGrantJsonWebKey.new(
  kid: b2b6c3f1-6e0a-4c4f-8a43-1f8c2d9e7a15,
  set: https://jwt-idp.example.com
)
```

