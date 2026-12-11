# OryClient::OAuth2ConsentSession

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **consent_request** | [**OAuth2ConsentRequest**](OAuth2ConsentRequest.md) |  | [optional] |
| **consent_request_id** | **String** | The ID of the consent request that started this consent session. | [optional] |
| **context** | **Object** |  | [optional] |
| **grant_access_token_audience** | **Array&lt;String&gt;** | Audience Granted  The access token audiences that the end-user approved, including resource URIs. | [optional] |
| **grant_scope** | **Array&lt;String&gt;** | Scope Granted  The scopes that the end-user granted to the client. | [optional] |
| **handled_at** | **Time** |  | [optional] |
| **remember** | **Boolean** | Remember Consent  Whether Ory reuses this consent for later authorization requests of the same client and end-user. | [optional] |
| **remember_for** | **Integer** | Remember Consent For  How long, in seconds, counted from the start of the authorization request, Ory reuses this consent. &#x60;0&#x60; means no limit. | [optional] |
| **session** | [**AcceptOAuth2ConsentRequestSession**](AcceptOAuth2ConsentRequestSession.md) |  | [optional] |

## Example

```ruby
require 'ory-client'

instance = OryClient::OAuth2ConsentSession.new(
  consent_request: null,
  consent_request_id: 7c1e5a3f9b2d4c6e8a0f1b3d5e7c9a2b,
  context: null,
  grant_access_token_audience: [&quot;https://api.example.com&quot;],
  grant_scope: [&quot;openid&quot;,&quot;offline_access&quot;],
  handled_at: null,
  remember: true,
  remember_for: 3600,
  session: null
)
```

