# OryClient::TrustedOAuth2JwtGrantIssuer

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **allow_any_subject** | **Boolean** | Whether JWT assertions from this issuer may have any subject. | [optional] |
| **created_at** | **Time** | The time when the trust relationship was created. | [optional] |
| **expires_at** | **Time** | The time when the trust relationship expires. Ory rejects JWT assertions that rely on it after this time. | [optional] |
| **id** | **String** | The ID of the trust relationship. | [optional] |
| **issuer** | **String** | The issuer of the JWT assertions, matched against their &#x60;iss&#x60; claim. | [optional] |
| **public_key** | [**TrustedOAuth2JwtGrantJsonWebKey**](TrustedOAuth2JwtGrantJsonWebKey.md) |  | [optional] |
| **scope** | **Array&lt;String&gt;** | The scopes that JWT assertions from this issuer may request. A token request for a scope that none of these values allows fails with &#x60;invalid_scope&#x60;. | [optional] |
| **subject** | **String** | The subject of the JWT assertions, matched against their &#x60;sub&#x60; claim. It is empty when &#x60;allow_any_subject&#x60; is true. | [optional] |

## Example

```ruby
require 'ory-client'

instance = OryClient::TrustedOAuth2JwtGrantIssuer.new(
  allow_any_subject: false,
  created_at: 2026-12-08T10:15:30Z,
  expires_at: 2027-12-08T10:15:30Z,
  id: c7e2a9d4-5b1f-4e8a-a3c6-9d0b2f4e6a81,
  issuer: https://jwt-idp.example.com,
  public_key: null,
  scope: [&quot;read&quot;,&quot;write&quot;],
  subject: jane.doe@example.com
)
```

