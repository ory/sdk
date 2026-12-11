# OryClient::AcceptOAuth2ConsentRequestSession

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **access_token** | **Object** | Custom claims for the access token and for the tokens that later refresh grants issue. Token introspection returns them in &#x60;ext&#x60;. If the client uses JWT access tokens, the claims are part of the token, so anyone who has the token can read them. Don&#39;t put secrets here. | [optional] |
| **id_token** | **Object** | Custom claims for the OpenID Connect ID token and the userinfo response. Anyone who has the ID token can read them, so don&#39;t put secrets here. They can&#39;t override standard claims such as &#x60;sub&#x60;, &#x60;iss&#x60;, &#x60;aud&#x60;, &#x60;exp&#x60;, &#x60;acr&#x60;, and &#x60;amr&#x60;. | [optional] |

## Example

```ruby
require 'ory-client'

instance = OryClient::AcceptOAuth2ConsentRequestSession.new(
  access_token: {&quot;roles&quot;:[&quot;admin&quot;]},
  id_token: {&quot;email&quot;:&quot;jane.doe@example.com&quot;,&quot;email_verified&quot;:true,&quot;name&quot;:&quot;Jane Doe&quot;}
)
```

