# OryClient::OAuth2RedirectTo

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **redirect_to** | **String** | The URL to redirect the end-user&#39;s browser to next. |  |

## Example

```ruby
require 'ory-client'

instance = OryClient::OAuth2RedirectTo.new(
  redirect_to: https://{slug}.projects.oryapis.com/oauth2/auth?client_id&#x3D;f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c&amp;code_challenge&#x3D;mDapWxPQskVIZyQvWwTeLPJ040lc5ffVvyNOCDaFKfU&amp;code_challenge_method&#x3D;S256&amp;login_verifier&#x3D;cgHj8xdOHXgeSc6atcg-5MPJ6tT2zalHKXX5sfXVcB5JLVmjVPDfekohIdzG8tIc&amp;nonce&#x3D;n-0S6_WzA2Mj&amp;redirect_uri&#x3D;https%3A%2F%2Fapp.example.com%2Foauth2%2Fcallback&amp;response_type&#x3D;code&amp;scope&#x3D;openid+offline_access&amp;state&#x3D;af0ifjsldkj
)
```

