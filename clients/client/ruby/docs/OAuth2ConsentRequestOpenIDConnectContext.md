# OryClient::OAuth2ConsentRequestOpenIDConnectContext

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **acr_values** | **Array&lt;String&gt;** | The Authentication Context Class Reference values requested in the OAuth 2.0 authorization request. OpenID Connect defines this parameter to express which level of authentication, such as two-factor authentication, is required.  OpenID Connect defines it as follows: &gt; Requested Authentication Context Class Reference values. Space-separated string that specifies the acr values that the Authorization Server is being requested to use for processing this Authentication Request, with the values appearing in order of preference. The Authentication Context Class satisfied by the authentication performed is returned as the acr Claim Value, as specified in OpenID Connect Core 1.0, Section 2. The acr Claim is requested as a Voluntary Claim by this parameter. | [optional] |
| **display** | **String** | How the client asks to display the login and consent screens: &#x60;page&#x60; for a full page, the default, &#x60;popup&#x60; for a popup window, &#x60;touch&#x60; for a touch screen, or &#x60;wap&#x60; for a feature phone. Your app can also detect the device itself. | [optional] |
| **id_token_hint_claims** | **Hash&lt;String, Object&gt;** | The claims of the ID token that the client sent in the &#x60;id_token_hint&#x60; parameter as a hint about the End-User&#39;s current or past authenticated session with the client. | [optional] |
| **login_hint** | **String** | A hint about the end-user&#39;s login identifier, such as an email address or phone number, from the &#x60;login_hint&#x60; parameter of the authorization request. Use it to prefill the login form. | [optional] |
| **ui_locales** | **Array&lt;String&gt;** | The end-user&#39;s preferred languages for the login and consent screens, from the &#x60;ui_locales&#x60; parameter of the authorization request, as BCP 47 language tags in order of preference. Use the first language that your app supports, and fall back to your default language if it supports none of them. | [optional] |

## Example

```ruby
require 'ory-client'

instance = OryClient::OAuth2ConsentRequestOpenIDConnectContext.new(
  acr_values: [&quot;aal2&quot;],
  display: page,
  id_token_hint_claims: {&quot;aud&quot;:[&quot;f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c&quot;],&quot;auth_time&quot;:1796724900,&quot;exp&quot;:1796728530,&quot;iat&quot;:1796724930,&quot;iss&quot;:&quot;https://{slug}.projects.oryapis.com&quot;,&quot;jti&quot;:&quot;6b1f3a52-0c9e-4d27-b8a4-3e5f7c9d1b20&quot;,&quot;rat&quot;:1796724890,&quot;sid&quot;:&quot;3f1b5d7e-9a2c-4b6d-8e0f-1a3c5e7b9d2f&quot;,&quot;sub&quot;:&quot;d7ef54b1-ec15-46e6-bccb-524b82c035e6&quot;},
  login_hint: jane.doe@example.com,
  ui_locales: [&quot;fr-CA&quot;,&quot;fr&quot;,&quot;en&quot;]
)
```

