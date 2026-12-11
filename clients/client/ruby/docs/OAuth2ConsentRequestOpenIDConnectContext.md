# OryClient::OAuth2ConsentRequestOpenIDConnectContext

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **acr_values** | **Array&lt;String&gt;** | The Authentication Context Class Reference values requested in the OAuth 2.0 authorization request. OpenID Connect defines this parameter to express which level of authentication, such as two-factor authentication, is required.  OpenID Connect defines it as follows: &gt; Requested Authentication Context Class Reference values. Space-separated string that specifies the acr values that the Authorization Server is being requested to use for processing this Authentication Request, with the values appearing in order of preference. The Authentication Context Class satisfied by the authentication performed is returned as the acr Claim Value, as specified in OpenID Connect Core 1.0, Section 2. The acr Claim is requested as a Voluntary Claim by this parameter. | [optional] |
| **display** | **String** | Specifies how the Authorization Server displays the authentication and consent user interface pages to the End-User. The defined values are: - page: The Authorization Server SHOULD display the authentication and consent UI consistent with a full User Agent page view. If the display parameter is not specified, this is the default display mode. - popup: The Authorization Server SHOULD display the authentication and consent UI consistent with a popup User Agent window. The popup User Agent window should be of an appropriate size for a login-focused dialog and should not obscure the entire window that it is popping up over. - touch: The Authorization Server SHOULD display the authentication and consent UI consistent with a device that leverages a touch interface. - wap: The Authorization Server SHOULD display the authentication and consent UI consistent with a \&quot;feature phone\&quot; type display.  The Authorization Server MAY also attempt to detect the capabilities of the User Agent and present an appropriate display. | [optional] |
| **id_token_hint_claims** | **Hash&lt;String, Object&gt;** | The claims of the ID token that the client sent in the &#x60;id_token_hint&#x60; parameter as a hint about the End-User&#39;s current or past authenticated session with the client. | [optional] |
| **login_hint** | **String** | A hint about the login identifier the End-User might use to log in, if necessary. This hint can be used by an RP if it first asks the End-User for their e-mail address (or other identifier) and then wants to pass that value as a hint to the discovered authorization service. This value MAY also be a phone number in the format specified for the phone_number Claim. The use of this parameter is optional. | [optional] |
| **ui_locales** | **Array&lt;String&gt;** | The End-User&#39;s preferred languages and scripts for the user interface, from the space-separated &#x60;ui_locales&#x60; parameter of the authorization request, ordered by preference. Each value is a BCP 47 (RFC 5646) language tag. For instance, the request value \&quot;fr-CA fr en\&quot; represents a preference for French as spoken in Canada, then French (without a region designation), followed by English (without a region designation). An error SHOULD NOT result if some or all of the requested locales are not supported by the OpenID Provider. | [optional] |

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

