# OryClient::RotateOAuth2ClientSecretBody

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **client_secret** | **String** | The new client secret. Must be at least 6 bytes long, and no longer than 72 bytes when the server hashes secrets with bcrypt.  If omitted, the server generates a cryptographically random secret. Supply a value only when the secret has to match one already issued elsewhere, such as when replicating a client into a second environment. | [optional] |

## Example

```ruby
require 'ory-client'

instance = OryClient::RotateOAuth2ClientSecretBody.new(
  client_secret: Zr8.Kq2~mN5xW7vB-yH3tL9pD4
)
```

