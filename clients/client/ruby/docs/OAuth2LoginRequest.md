# OryClient::OAuth2LoginRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **challenge** | **String** | The login challenge that this login request was fetched with, the &#x60;login_challenge&#x60; query parameter that Ory appended to the login UI URL. Use it to accept or reject the login request. |  |
| **client** | [**OAuth2Client**](OAuth2Client.md) |  |  |
| **oidc_context** | [**OAuth2ConsentRequestOpenIDConnectContext**](OAuth2ConsentRequestOpenIDConnectContext.md) |  | [optional] |
| **request_url** | **String** | The original OAuth 2.0 authorization URL that the OAuth 2.0 client requested to start the authorization code or implicit flow. You typically don&#39;t need it, but it&#39;s useful to read additional request parameters. |  |
| **requested_access_token_audience** | **Array&lt;String&gt;** | The access token audiences that the OAuth 2.0 client requested. | [optional] |
| **requested_resources** | **Array&lt;String&gt;** | The RFC 8707 resource indicators that the OAuth 2.0 client requested. | [optional] |
| **requested_scope** | **Array&lt;String&gt;** | The OAuth 2.0 scopes that the OAuth 2.0 client requested. | [optional] |
| **session_id** | **String** | The login session ID. It stays the same while the browser reuses a remembered login session, and is a new random value otherwise. Ory uses it as the &#x60;sid&#x60; claim of the ID token and in OpenID Connect front-channel and back-channel logout. Use it to associate consecutive login requests of the same end-user. | [optional] |
| **skip** | **Boolean** | True if the browser has a valid remembered login session for &#x60;subject&#x60;. In that case, don&#39;t ask the end-user to log in again: accept the login request with the same &#x60;subject&#x60;, or reject it. False if the end-user must authenticate. |  |
| **subject** | **String** | The subject of the remembered login session when &#x60;skip&#x60; is true, and empty otherwise. If you accept the login request with a different subject, Ory responds with a &#x60;redirect_to&#x60; URL that restarts the authorization request with &#x60;prompt&#x3D;login&#x60;, so the end-user must log in again. |  |

## Example

```ruby
require 'ory-client'

instance = OryClient::OAuth2LoginRequest.new(
  challenge: GvF-I-LLmN7vHXkbvI29eI4gPsLSA2YC8ODmBOTJ9Wmqdw2moMTC_1DCPZWvdAl0,
  client: null,
  oidc_context: null,
  request_url: https://{slug}.projects.oryapis.com/oauth2/auth?client_id&#x3D;f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c&amp;response_type&#x3D;code&amp;redirect_uri&#x3D;https%3A%2F%2Fapp.example.com%2Foauth2%2Fcallback&amp;scope&#x3D;openid+offline_access&amp;state&#x3D;af0ifjsldkj&amp;nonce&#x3D;n-0S6_WzA2Mj&amp;code_challenge&#x3D;mDapWxPQskVIZyQvWwTeLPJ040lc5ffVvyNOCDaFKfU&amp;code_challenge_method&#x3D;S256,
  requested_access_token_audience: [&quot;https://api.example.com&quot;],
  requested_resources: [&quot;https://api.example.com&quot;],
  requested_scope: [&quot;openid&quot;,&quot;offline_access&quot;],
  session_id: 3f1b5d7e-9a2c-4b6d-8e0f-1a3c5e7b9d2f,
  skip: true,
  subject: d7ef54b1-ec15-46e6-bccb-524b82c035e6
)
```

