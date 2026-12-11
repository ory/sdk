
# OAuth2RedirectTo

Contains a redirect URL used to complete a login, consent, or logout request.

## Properties

Name | Type
------------ | -------------
`redirect_to` | string

## Example

```typescript
import type { OAuth2RedirectTo } from '@ory/client-fetch'

// TODO: Update the object below with actual values
const example = {
  "redirect_to": https://{slug}.projects.oryapis.com/oauth2/auth?client_id=f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c&code_challenge=mDapWxPQskVIZyQvWwTeLPJ040lc5ffVvyNOCDaFKfU&code_challenge_method=S256&login_verifier=cgHj8xdOHXgeSc6atcg-5MPJ6tT2zalHKXX5sfXVcB5JLVmjVPDfekohIdzG8tIc&nonce=n-0S6_WzA2Mj&redirect_uri=https%3A%2F%2Fapp.example.com%2Foauth2%2Fcallback&response_type=code&scope=openid+offline_access&state=af0ifjsldkj,
} satisfies OAuth2RedirectTo

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as OAuth2RedirectTo
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


