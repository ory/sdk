# OryClient::OAuth2ConsentRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **acr** | **String** | The Authentication Context Class Reference value that the login app set when it accepted the login request. | [optional] |
| **amr** | **Array&lt;String&gt;** | The Authentication Methods References values that the login app set when it accepted the login request. | [optional] |
| **challenge** | **String** | The consent challenge. Use it to get, accept, or reject the consent request. |  |
| **client** | [**OAuth2Client**](OAuth2Client.md) |  | [optional] |
| **consent_request_id** | **String** | The ID of the consent request. | [optional] |
| **context** | **Object** |  | [optional] |
| **login_challenge** | **String** | The internal ID of the authorization flow that this consent request belongs to. It differs from the &#x60;login_challenge&#x60; that the login UI received. To relate a login request and a consent request, use &#x60;login_session_id&#x60; or data that you pass in &#x60;context&#x60; when you accept the login request. | [optional] |
| **login_session_id** | **String** | The login session ID. It stays the same while the browser reuses a remembered login session, and is a new random value otherwise. Ory uses it as the &#x60;sid&#x60; claim of the ID token and in OpenID Connect front-channel and back-channel logout. Use it to associate consecutive login requests of the same end-user. | [optional] |
| **oidc_context** | [**OAuth2ConsentRequestOpenIDConnectContext**](OAuth2ConsentRequestOpenIDConnectContext.md) |  | [optional] |
| **request_url** | **String** | The original OAuth 2.0 authorization URL that the OAuth 2.0 client requested to start the authorization code or implicit flow. You typically don&#39;t need it, but it&#39;s useful to read additional request parameters. | [optional] |
| **requested_access_token_audience** | **Array&lt;String&gt;** | The access token audiences that the OAuth 2.0 client requested. | [optional] |
| **requested_resources** | **Array&lt;String&gt;** | The RFC 8707 resource indicators that the OAuth 2.0 client requested. Approve a resource by including its exact URI in &#x60;grant_access_token_audience&#x60;. | [optional] |
| **requested_scope** | **Array&lt;String&gt;** | The OAuth 2.0 scopes that the OAuth 2.0 client requested. | [optional] |
| **skip** | **Boolean** | True if a remembered consent covers all requested scopes, audiences, and resources. In that case, don&#39;t ask the end-user again, but still accept or reject the consent request. | [optional] |
| **subject** | **String** | The user ID of the end-user that authenticated, who now grants or denies the scopes that the OAuth 2.0 client requested. | [optional] |

## Example

```ruby
require 'ory-client'

instance = OryClient::OAuth2ConsentRequest.new(
  acr: aal2,
  amr: [&quot;password&quot;,&quot;totp&quot;],
  challenge: Yiou_TZPgW3E8p3aL7zNJWM3AOCGkqL5IOETK9cUYuLArlTFuXnrjCeud7Zo38p-,
  client: null,
  consent_request_id: 7c1e5a3f9b2d4c6e8a0f1b3d5e7c9a2b,
  context: null,
  login_challenge: 5d0a8f2c3b7e4a19b6c1d4e8f0a2b3c5,
  login_session_id: 3f1b5d7e-9a2c-4b6d-8e0f-1a3c5e7b9d2f,
  oidc_context: null,
  request_url: https://{slug}.projects.oryapis.com/oauth2/auth?client_id&#x3D;f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c&amp;response_type&#x3D;code&amp;redirect_uri&#x3D;https%3A%2F%2Fapp.example.com%2Foauth2%2Fcallback&amp;scope&#x3D;openid+offline_access&amp;state&#x3D;af0ifjsldkj&amp;nonce&#x3D;n-0S6_WzA2Mj&amp;code_challenge&#x3D;mDapWxPQskVIZyQvWwTeLPJ040lc5ffVvyNOCDaFKfU&amp;code_challenge_method&#x3D;S256,
  requested_access_token_audience: [&quot;https://api.example.com&quot;],
  requested_resources: [&quot;https://api.example.com&quot;],
  requested_scope: [&quot;openid&quot;,&quot;offline_access&quot;],
  skip: false,
  subject: d7ef54b1-ec15-46e6-bccb-524b82c035e6
)
```

