# OryClient::TrustOAuth2JwtGrantIssuer

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **allow_any_subject** | **Boolean** | Whether JWT assertions from this issuer may have any subject. Set either &#x60;subject&#x60; or &#x60;allow_any_subject&#x60;, but not both. | [optional] |
| **expires_at** | **Time** | The time when the trust relationship expires. Ory rejects JWT assertions that rely on it after this time. Ory rounds it to whole seconds. |  |
| **issuer** | **String** | The issuer of the JWT assertions, matched against their &#x60;iss&#x60; claim. |  |
| **jwk** | [**JsonWebKey**](JsonWebKey.md) |  |  |
| **scope** | **Array&lt;String&gt;** | The scopes that JWT assertions from this issuer may request. A token request for a scope that none of these values allows fails with &#x60;invalid_scope&#x60;. |  |
| **subject** | **String** | The subject of the JWT assertions, matched against their &#x60;sub&#x60; claim. Set either &#x60;subject&#x60; or &#x60;allow_any_subject&#x60;, but not both. | [optional] |

## Example

```ruby
require 'ory-client'

instance = OryClient::TrustOAuth2JwtGrantIssuer.new(
  allow_any_subject: false,
  expires_at: 2027-12-08T10:15:30Z,
  issuer: https://jwt-idp.example.com,
  jwk: null,
  scope: [&quot;read&quot;,&quot;write&quot;],
  subject: jane.doe@example.com
)
```

