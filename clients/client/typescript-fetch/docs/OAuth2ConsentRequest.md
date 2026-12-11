
# OAuth2ConsentRequest


## Properties

Name | Type
------------ | -------------
`acr` | string
`amr` | Array&lt;string&gt;
`challenge` | string
`client` | [OAuth2Client](OAuth2Client.md)
`consent_request_id` | string
`context` | object
`login_challenge` | string
`login_session_id` | string
`oidc_context` | [OAuth2ConsentRequestOpenIDConnectContext](OAuth2ConsentRequestOpenIDConnectContext.md)
`request_url` | string
`requested_access_token_audience` | Array&lt;string&gt;
`requested_resources` | Array&lt;string&gt;
`requested_scope` | Array&lt;string&gt;
`skip` | boolean
`subject` | string

## Example

```typescript
import type { OAuth2ConsentRequest } from '@ory/client-fetch'

// TODO: Update the object below with actual values
const example = {
  "acr": aal2,
  "amr": ["password","totp"],
  "challenge": Yiou_TZPgW3E8p3aL7zNJWM3AOCGkqL5IOETK9cUYuLArlTFuXnrjCeud7Zo38p-,
  "client": null,
  "consent_request_id": 7c1e5a3f9b2d4c6e8a0f1b3d5e7c9a2b,
  "context": null,
  "login_challenge": 5d0a8f2c3b7e4a19b6c1d4e8f0a2b3c5,
  "login_session_id": 3f1b5d7e-9a2c-4b6d-8e0f-1a3c5e7b9d2f,
  "oidc_context": null,
  "request_url": https://{slug}.projects.oryapis.com/oauth2/auth?client_id=f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c&response_type=code&redirect_uri=https%3A%2F%2Fapp.example.com%2Foauth2%2Fcallback&scope=openid+offline_access&state=af0ifjsldkj&nonce=n-0S6_WzA2Mj&code_challenge=mDapWxPQskVIZyQvWwTeLPJ040lc5ffVvyNOCDaFKfU&code_challenge_method=S256,
  "requested_access_token_audience": ["https://api.example.com"],
  "requested_resources": ["https://api.example.com"],
  "requested_scope": ["openid","offline_access"],
  "skip": false,
  "subject": d7ef54b1-ec15-46e6-bccb-524b82c035e6,
} satisfies OAuth2ConsentRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as OAuth2ConsentRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


