
# OAuth2LoginRequest


## Properties

Name | Type
------------ | -------------
`challenge` | string
`client` | [OAuth2Client](OAuth2Client.md)
`oidc_context` | [OAuth2ConsentRequestOpenIDConnectContext](OAuth2ConsentRequestOpenIDConnectContext.md)
`request_url` | string
`requested_access_token_audience` | Array&lt;string&gt;
`requested_resources` | Array&lt;string&gt;
`requested_scope` | Array&lt;string&gt;
`session_id` | string
`skip` | boolean
`subject` | string

## Example

```typescript
import type { OAuth2LoginRequest } from '@ory/client-fetch'

// TODO: Update the object below with actual values
const example = {
  "challenge": GvF-I-LLmN7vHXkbvI29eI4gPsLSA2YC8ODmBOTJ9Wmqdw2moMTC_1DCPZWvdAl0,
  "client": null,
  "oidc_context": null,
  "request_url": https://{slug}.projects.oryapis.com/oauth2/auth?client_id=f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c&response_type=code&redirect_uri=https%3A%2F%2Fapp.example.com%2Foauth2%2Fcallback&scope=openid+offline_access&state=af0ifjsldkj&nonce=n-0S6_WzA2Mj&code_challenge=mDapWxPQskVIZyQvWwTeLPJ040lc5ffVvyNOCDaFKfU&code_challenge_method=S256,
  "requested_access_token_audience": ["https://api.example.com"],
  "requested_resources": ["https://api.example.com"],
  "requested_scope": ["openid","offline_access"],
  "session_id": 3f1b5d7e-9a2c-4b6d-8e0f-1a3c5e7b9d2f,
  "skip": true,
  "subject": d7ef54b1-ec15-46e6-bccb-524b82c035e6,
} satisfies OAuth2LoginRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as OAuth2LoginRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


